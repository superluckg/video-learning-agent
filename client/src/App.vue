<template>
  <div class="app-stage">
    <main class="main-container">
      <aside class="workspace-section" aria-labelledby="library-heading">
        <div class="library-content">
          <div class="section-header">
            <div class="library-title">
              <h2 id="library-heading">视频资料库</h2>
              <div v-if="list.length > 0" class="count-chip">{{ list.length }} 个视频</div>
            </div>
            <label v-if="list.length > 0" class="library-search">
              <svg
                width="17"
                height="17"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
                stroke-linecap="round"
              >
                <circle cx="11" cy="11" r="8"></circle>
                <line x1="21" y1="21" x2="16.65" y2="16.65"></line>
              </svg>
              <input
                v-model="searchQuery"
                type="search"
                placeholder="搜索视频名称"
                aria-label="搜索视频名称"
              />
            </label>
          </div>
          <div v-if="visibleList.length > 0" class="card-grid">
            <MediaCard
              v-for="item in visibleList"
              :key="item.id"
              :item="item"
              :task="activeTaskByMedia.get(String(item.id))"
              :deleting="deletingId === item.id"
              @delete="deleteItem"
              @download="downloadAudio"
              @transcribe="transcribe"
              @analyze="openAgent"
            />
          </div>
          <div v-if="list.length > 0 && visibleList.length === 0" class="library-empty">
            <p>没有找到“{{ searchQuery }}”</p>
            <button type="button" @click="searchQuery = ''">清除搜索</button>
          </div>

          <div
            v-if="currentUser && (listError || !list.length)"
            class="library-empty"
            role="status"
          >
            <p>
              {{
                listLoading
                  ? '正在加载视频资料库…'
                  : listError || '还没有视频，上传本地文件或粘贴视频链接即可开始分析。'
              }}
            </p>
            <button
              v-if="listError"
              type="button"
              :disabled="listLoading"
              @click="fetchList({ notify: true })"
            >
              重新加载
            </button>
          </div>
        </div>
        <footer class="account-footer">
          <button v-if="!currentUser" class="auth-btn" @click="openAuthModal">
            <span class="btn-icon">
              <svg
                width="16"
                height="16"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
                stroke-linecap="round"
                stroke-linejoin="round"
              >
                <path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"></path>
                <circle cx="12" cy="7" r="4"></circle>
              </svg>
            </span>
            登录 / 注册
          </button>

          <div v-else class="user-profile">
            <span class="user-name">{{ currentUser.nickname }}</span>
            <button class="logout-btn" @click="logout" title="退出登录" aria-label="退出登录">
              <svg
                width="16"
                height="16"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
              >
                <path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"></path>
                <polyline points="16 17 21 12 16 7"></polyline>
                <line x1="21" y1="12" x2="9" y2="12"></line>
              </svg>
            </button>
          </div>
        </footer>
      </aside>

      <section class="workspace-main" aria-labelledby="workspace-heading">
        <header class="workspace-header">
          <h1 id="workspace-heading">{{ analysisOpen ? sidebar.title : '添加视频' }}</h1>
          <button v-if="analysisOpen" class="upload-other" type="button" @click="closeSidebar">
            上传其他视频
          </button>
          <div
            v-else
            class="status-pill"
            :class="{ 'is-active': uploading }"
            role="status"
            aria-live="polite"
          >
            <div class="status-dot"></div>
            <span class="status-text">{{ systemStatusText }}</span>
          </div>
        </header>
        <transition name="toast-pop">
          <div
            v-if="message"
            class="notification-bar"
            :class="{ error: messageIsError }"
            :role="messageIsError ? 'alert' : 'status'"
            :aria-live="messageIsError ? 'assertive' : 'polite'"
            :title="messageIsError ? '点击关闭这条提示' : null"
            @click="dismissMessage"
          >
            {{ message }}
          </div>
        </transition>
        <div v-show="!analysisOpen" class="hero-section">
          <div class="upload-wrapper">
            <input
              type="file"
              id="file-input"
              @change="handleFileChange"
              accept=".mp4,.mov,.mkv,.avi,.webm,.m4v"
              hidden
            />

            <div
              class="upload-magnet"
              :class="{ processing: uploading, 'is-dragover': isDragOver }"
              @dragenter.prevent="handleDragEnter"
              @dragover.prevent="isDragOver = true"
              @dragleave.prevent="handleDragLeave"
              @drop.prevent="handleDrop"
            >
              <div class="split-container" v-if="!uploading">
                <label for="file-input" class="upload-option pane-local">
                  <div class="pane-content">
                    <div class="magnet-icon">
                      <svg
                        width="42"
                        height="42"
                        viewBox="0 0 24 24"
                        fill="none"
                        stroke="currentColor"
                        stroke-width="1.5"
                        stroke-linecap="round"
                        stroke-linejoin="round"
                      >
                        <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path>
                        <polyline points="17 8 12 3 7 8"></polyline>
                        <line x1="12" y1="3" x2="12" y2="15"></line>
                      </svg>
                    </div>
                    <span class="magnet-title">本地文件</span>
                    <span class="magnet-desc">{{
                      isDragOver ? '松手上传' : '点击 / 拖拽本地文件'
                    }}</span>
                  </div>
                </label>

                <div class="upload-option pane-url">
                  <div class="pane-content">
                    <div class="magnet-icon">
                      <svg
                        width="42"
                        height="42"
                        viewBox="0 0 24 24"
                        fill="none"
                        stroke="currentColor"
                        stroke-width="1.5"
                        stroke-linecap="round"
                        stroke-linejoin="round"
                      >
                        <circle cx="12" cy="12" r="10"></circle>
                        <line x1="2" y1="12" x2="22" y2="12"></line>
                        <path
                          d="M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1 4-10z"
                        ></path>
                      </svg>
                    </div>
                    <span class="magnet-title">视频链接</span>
                    <span class="magnet-desc">B站 / YouTube / 抖音</span>

                    <div class="url-input-box" @click.stop>
                      <input
                        v-model="videoUrl"
                        type="text"
                        inputmode="url"
                        autocomplete="off"
                        spellcheck="false"
                        placeholder="粘贴视频链接..."
                        aria-label="视频链接"
                        :disabled="uploading"
                        @keyup.enter="handleUrlUpload"
                      />
                      <button
                        class="url-go-btn"
                        :disabled="uploading"
                        @click="handleUrlUpload"
                        aria-label="解析视频链接"
                      >
                        <svg
                          width="16"
                          height="16"
                          viewBox="0 0 24 24"
                          fill="none"
                          stroke="currentColor"
                          stroke-width="3"
                          stroke-linecap="round"
                          stroke-linejoin="round"
                        >
                          <polyline points="9 18 15 12 9 6"></polyline>
                        </svg>
                      </button>
                    </div>
                  </div>
                </div>
              </div>

              <div class="magnet-content busy" v-else>
                <div class="quantum-loader"></div>
                <span class="busy-text">{{ uploadProgress.label }}</span>
                <span v-if="uploadProgress.filename" class="busy-file">{{
                  uploadProgress.filename
                }}</span>
                <div
                  v-if="uploadProgress.percent !== null"
                  class="upload-progress"
                  role="progressbar"
                  aria-label="视频上传进度"
                  aria-valuemin="0"
                  aria-valuemax="100"
                  :aria-valuenow="uploadProgress.percent"
                >
                  <span :style="{ width: `${uploadProgress.percent}%` }"></span>
                </div>
                <span v-if="uploadProgress.detail" class="busy-stat" aria-live="polite">{{
                  uploadProgress.detail
                }}</span>
                <span v-if="uploadProgress.warning" class="busy-warning" role="status">{{
                  uploadProgress.warning
                }}</span>
                <div v-if="uploadAbort" class="busy-actions">
                  <button type="button" @click="cancelUpload">取消上传</button>
                </div>
              </div>
            </div>

            <div v-if="resumableFile && !uploading" class="upload-resume" role="status">
              <span>{{ resumeHint }}</span>
              <button type="button" @click="resumeUpload">继续上传</button>
              <button type="button" @click="discardResumableUpload">重新开始</button>
            </div>
          </div>
        </div>
        <div class="sidebar-backdrop" v-if="textPanelOpen" @click="closeSidebar"></div>
        <div
          v-if="analysisOpen || sidebar.type === 'text'"
          ref="sidebarPanel"
          :class="analysisOpen ? 'analysis-panel' : ['sidebar-panel', { 'is-open': textPanelOpen }]"
          :inert="!sidebar.visible"
          :role="textPanelOpen ? 'dialog' : undefined"
          :aria-modal="textPanelOpen ? true : undefined"
          tabindex="-1"
          :aria-label="sidebar.title || '任务详情'"
          @keydown="textPanelOpen && trapPanelFocus($event, sidebarPanel)"
        >
          <div v-if="sidebar.type === 'text'" class="sidebar-header">
            <div class="sidebar-title">
              <span class="icon">
                <svg
                  width="24"
                  height="24"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="1.5"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                >
                  <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"></path>
                  <polyline points="14 2 14 8 20 8"></polyline>
                  <line x1="16" y1="13" x2="8" y2="13"></line>
                  <line x1="16" y1="17" x2="8" y2="17"></line>
                  <polyline points="10 9 9 9 8 9"></polyline>
                </svg>
              </span>
              {{ sidebar.title }}
            </div>
            <button class="close-btn" @click="closeSidebar" aria-label="关闭文字提取面板">×</button>
          </div>
          <div :class="analysisOpen ? 'analysis-body' : 'sidebar-body'">
            <div v-if="sidebar.type === 'ai'" class="video-evidence">
              <video
                v-if="sidebar.playbackUrl"
                ref="videoPlayer"
                :src="sidebar.playbackUrl"
                controls
                playsinline
                preload="metadata"
                @error="handlePlaybackError"
              ></video>
              <div v-else-if="sidebar.playbackLoading" class="video-evidence-loading">
                正在载入原视频...
              </div>
              <div v-else-if="sidebar.playbackError" class="video-evidence-error" role="alert">
                <span>{{ sidebar.playbackError }}</span>
                <button type="button" @click="retryPlayback">重新加载</button>
              </div>
              <p v-if="sidebar.playbackUrl">点击分析结果中的时间戳，可跳转到对应画面</p>
            </div>
            <div v-if="sidebar.type === 'ai' && sidebar.mode === 'compose'" class="agent-composer">
              <p class="agent-caption">选择分析模式（决定产物形态）</p>
              <div class="goal-presets agent-mode-row">
                <button
                  v-for="m in analysisModes"
                  :key="m.value"
                  :class="{ active: sidebar.analysisMode === m.value }"
                  @click="sidebar.analysisMode = m.value"
                >
                  <strong>{{ m.title }}</strong>
                  <span>{{ m.description }}</span>
                </button>
              </div>
              <p class="agent-caption">告诉 Agent 你希望从视频中得到什么产物</p>
              <p v-if="sidebar.error" class="inline-error" role="alert">{{ sidebar.error }}</p>
              <textarea
                v-model="sidebar.goal"
                aria-label="分析目标"
                maxlength="500"
                placeholder="例如：梳理核心观点，给出带时间戳的证据和可执行建议（Ctrl / ⌘ + Enter 提交）"
                @keydown.ctrl.enter.prevent="submitAgent"
                @keydown.meta.enter.prevent="submitAgent"
              ></textarea>
              <p v-if="sidebar.goal.length > 400" class="field-counter">
                已输入 {{ sidebar.goal.length }} / 500 字
              </p>
              <div class="goal-presets">
                <button
                  v-for="preset in goalPresets"
                  :key="preset.title"
                  :class="{ active: sidebar.goal === preset.prompt }"
                  @click="sidebar.goal = preset.prompt"
                >
                  <strong>{{ preset.title }}</strong>
                  <span>{{ preset.description }}</span>
                </button>
              </div>
              <button class="agent-run-btn" :disabled="!sidebar.goal.trim()" @click="submitAgent">
                {{ sidebar.error ? '重新分析' : '开始分析' }}
              </button>
            </div>

            <div v-else-if="sidebar.loading" class="agent-running">
              <div class="loading-state">
                <div class="quantum-loader small"></div>
                <p aria-live="polite">{{ loadingHeadline }}</p>
                <p v-if="sidebar.streamOffline" class="stream-offline" role="status">
                  连接中断，正在自动重连（第 {{ sidebar.streamRetry }} 次）· 任务仍在服务端继续
                </p>
                <p class="loading-hint">
                  {{
                    analysisOpen
                      ? '可以返回上传区，任务会在后台继续，完成后会通知你'
                      : '可以关闭本面板，任务会在后台继续，完成后会通知你'
                  }}
                </p>
              </div>
              <div v-if="sidebar.plan?.tasks?.length" class="agent-meta-block">
                <span class="meta-label">任务计划</span>
                <ol>
                  <li v-for="task in sidebar.plan.tasks" :key="task">{{ task }}</li>
                </ol>
              </div>
              <div v-if="traceStages.length" class="agent-meta-block">
                <span class="meta-label">已完成阶段</span>
                <div class="stage-list">
                  <span v-for="stage in traceStages" :key="stage[0]"
                    >{{ stage[0] }} · {{ stage[1] }}</span
                  >
                </div>
              </div>
            </div>

            <div v-else>
              <div v-if="sidebar.type === 'ai'">
                <p v-if="sidebar.error" class="inline-error" role="alert">{{ sidebar.error }}</p>
                <div class="result-actions">
                  <button type="button" @click="startNewAnalysis">更换产物</button>
                  <button type="button" :disabled="!sidebar.content" @click="copyResult">
                    复制结果
                  </button>
                  <button type="button" :disabled="!sidebar.content" @click="downloadResult">
                    导出 Markdown
                  </button>
                </div>
                <div class="evidence-search">
                  <div class="evidence-search-form">
                    <input
                      v-model="sidebar.evidenceQuery"
                      aria-label="视频证据检索"
                      maxlength="500"
                      placeholder="定位 PPT、字幕、代码或某段讲解"
                      @keyup.enter="searchEvidence"
                    />
                    <button
                      type="button"
                      :disabled="sidebar.evidenceLoading || !sidebar.evidenceQuery.trim()"
                      @click="searchEvidence"
                    >
                      {{ sidebar.evidenceLoading ? '检索中' : '定位证据' }}
                    </button>
                  </div>
                  <p v-if="sidebar.evidenceError" class="evidence-search-error" aria-live="polite">
                    {{ sidebar.evidenceError }}
                  </p>
                  <div
                    v-if="sidebar.evidenceResults.length"
                    class="evidence-search-results"
                    aria-live="polite"
                  >
                    <button
                      v-for="hit in sidebar.evidenceResults"
                      :key="`${hit.startMs}-${hit.endMs}`"
                      type="button"
                      :title="hit.snippet || '该时间段暂无可展示文本'"
                      @click="seekToEvidence(hit.startMs)"
                    >
                      <strong>{{ formatEvidenceTime(hit.startMs) }}</strong>
                      <small>{{ hit.source || '视频证据' }}</small>
                      <span>{{ hit.snippet || '该时间段暂无可展示文本' }}</span>
                    </button>
                  </div>
                </div>
                <div class="markdown-content" v-html="renderedMarkdown" @click="seekEvidence"></div>
                <details
                  v-if="sidebar.plan?.tasks?.length || traceStages.length"
                  class="agent-inspector"
                >
                  <summary>分析详情</summary>
                  <div class="agent-inspector-content">
                    <div v-if="sidebar.plan?.tasks?.length" class="agent-meta-block">
                      <span class="meta-label">Planner 任务</span>
                      <div v-if="sidebar.editingPlan" class="plan-editor">
                        <div
                          v-for="(_, index) in sidebar.planDraft"
                          :key="index"
                          class="plan-editor-row"
                        >
                          <input
                            v-model="sidebar.planDraft[index]"
                            maxlength="500"
                            :aria-label="`任务 ${index + 1}`"
                          />
                          <button type="button" title="删除任务" @click="removePlanTask(index)">
                            ×
                          </button>
                        </div>
                        <button
                          v-if="sidebar.planDraft.length < 5"
                          type="button"
                          @click="addPlanTask"
                        >
                          添加任务
                        </button>
                        <div class="plan-editor-actions">
                          <button type="button" @click="cancelPlanEdit">取消</button>
                          <button
                            type="button"
                            :disabled="sidebar.rerunLoading"
                            @click="rerunWithPlan"
                          >
                            {{ sidebar.rerunLoading ? '提交中' : '按新计划重跑' }}
                          </button>
                        </div>
                      </div>
                      <template v-else>
                        <ol>
                          <li v-for="task in sidebar.plan.tasks" :key="task">{{ task }}</li>
                        </ol>
                        <button type="button" class="plan-edit-trigger" @click="startPlanEdit">
                          调整计划
                        </button>
                      </template>
                    </div>
                    <div v-if="traceStages.length" class="agent-meta-block">
                      <span class="meta-label">执行轨迹</span>
                      <div class="stage-list">
                        <span v-for="stage in traceStages" :key="stage[0]"
                          >{{ stage[0] }} · {{ stage[1] }}</span
                        >
                      </div>
                    </div>
                    <div
                      v-if="sidebar.evaluation && Object.keys(sidebar.evaluation).length"
                      class="quality-row"
                    >
                      <span
                        >结构完整 {{ sidebar.evaluation.structuredValid ? '通过' : '待完善' }}</span
                      >
                      <span
                        >证据支持 {{ formatPercent(sidebar.evaluation.evidenceSupportRate) }}</span
                      >
                      <span
                        >Critic
                        {{ sidebar.evaluation.criticPassed ? '通过' : '达到轮次上限' }}</span
                      >
                    </div>
                  </div>
                </details>
                <div class="feedback-row">
                  <span>这个结果有帮助吗？</span>
                  <button
                    :disabled="sidebar.feedbackLoading"
                    :class="{ active: sidebar.feedback === 1 }"
                    :aria-pressed="sidebar.feedback === 1"
                    @click="sendFeedback(1)"
                    title="有帮助"
                  >
                    赞
                  </button>
                  <button
                    :disabled="sidebar.feedbackLoading"
                    :class="{ active: sidebar.feedback === -1 }"
                    :aria-pressed="sidebar.feedback === -1"
                    @click="sendFeedback(-1)"
                    title="需改进"
                  >
                    踩
                  </button>
                </div>
              </div>
              <div v-else class="text-content">
                <p v-if="sidebar.error" class="inline-error" role="alert">{{ sidebar.error }}</p>
                <template v-if="sidebar.content">
                  <div class="result-actions">
                    <button type="button" @click="copyResult">复制全文</button>
                    <button type="button" @click="downloadResult">导出文本</button>
                  </div>
                  <p class="text-meta">{{ transcriptMeta }}</p>
                  <pre>{{ sidebar.content }}</pre>
                </template>
                <p v-else-if="!sidebar.error" class="text-meta">这个视频还没有可展示的转写文本。</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <aside class="follow-up-panel" aria-labelledby="follow-up-heading">
        <header class="workspace-header">
          <h2 id="follow-up-heading">视频追问</h2>
        </header>
        <div ref="followUpBody" class="follow-up-body" :class="{ 'is-locked': !followUpReady }">
          <div v-if="!followUpReady" class="follow-up-guide">
            <h3>如何使用</h3>
            <ol>
              <li>选择本地文件或粘贴视频链接</li>
              <li>填写分析目标并开始分析</li>
              <li>查看报告，再针对视频追问</li>
            </ol>
          </div>
          <div v-else role="log" aria-label="追问记录" class="follow-up-messages">
            <p v-if="!renderedFollowUps.length" class="follow-up-empty">围绕当前报告继续提问</p>
            <div v-for="(turn, index) in renderedFollowUps" :key="index" class="follow-up-turn">
              <p class="follow-up-question">{{ turn.question }}</p>
              <div
                class="follow-up-answer markdown-content"
                v-html="turn.answer"
                @click="seekEvidence"
              ></div>
            </div>
          </div>
        </div>
        <div class="follow-up-box">
          <textarea
            v-if="followUpReady"
            v-model="sidebar.followUp"
            aria-label="基于视频继续追问"
            maxlength="500"
            placeholder="基于视频继续追问…"
            @keydown.ctrl.enter.prevent="submitFollowUp"
            @keydown.meta.enter.prevent="submitFollowUp"
          ></textarea>
          <textarea
            v-else
            aria-label="基于视频继续追问"
            placeholder="报告生成后可追问"
            disabled
          ></textarea>
          <button
            type="button"
            :disabled="!followUpReady || sidebar.followUpLoading || !sidebar.followUp.trim()"
            @click="submitFollowUp"
          >
            {{ sidebar.followUpLoading && followUpReady ? '分析中' : '追问' }}
          </button>
        </div>
      </aside>

      <div v-if="showAuthModal" class="auth-backdrop" @click.self="closeAuthModal">
        <div
          ref="authPanel"
          class="auth-panel"
          role="dialog"
          aria-modal="true"
          aria-labelledby="auth-title"
          @keydown="trapAuthFocus"
        >
          <div class="auth-header">
            <h2 id="auth-title" class="auth-title">
              {{ authMode === 'login' ? '用户登录' : '新用户注册' }}
            </h2>
            <button class="close-btn" @click="closeAuthModal" aria-label="关闭登录窗口">×</button>
          </div>
          <form class="auth-body" @submit.prevent="handleAuth">
            <div class="input-group">
              <label for="auth-username">用户名</label>
              <input
                id="auth-username"
                v-model="authForm.username"
                type="text"
                placeholder="输入账号"
                autocomplete="username"
                autofocus
              />
            </div>
            <div class="input-group">
              <label for="auth-password">密码</label>
              <input
                id="auth-password"
                v-model="authForm.password"
                type="password"
                placeholder="输入密码"
                :autocomplete="authMode === 'login' ? 'current-password' : 'new-password'"
              />
            </div>
            <div class="input-group" v-if="authMode === 'register'">
              <label for="auth-nickname">昵称</label>
              <input
                id="auth-nickname"
                v-model="authForm.nickname"
                type="text"
                placeholder="设置一个好听的名字"
                autocomplete="nickname"
              />
            </div>
            <div class="auth-action">
              <button type="submit" class="cyber-btn" :disabled="authLoading">
                <span v-if="!authLoading">{{
                  authMode === 'login' ? '立即登录' : '提交注册'
                }}</span>
                <span v-else>请求处理中...</span>
              </button>
            </div>
            <div class="auth-toggle">
              <span class="toggle-text">{{
                authMode === 'login' ? '没有账号?' : '已有账号?'
              }}</span>
              <button
                type="button"
                class="toggle-link"
                :disabled="authLoading"
                @click="switchAuthMode()"
              >
                {{ authMode === 'login' ? '去注册' : '去登录' }}
              </button>
            </div>
            <p
              v-if="authMessage"
              class="auth-msg"
              :class="{ error: authError }"
              :role="authError ? 'alert' : 'status'"
              aria-live="polite"
            >
              {{ authMessage }}
            </p>
          </form>
        </div>
      </div>
    </main>
  </div>
</template>

<script setup>
import { computed, nextTick, ref, watch, onMounted, onUnmounted } from 'vue'
import { apiRequest, captureAuthSession, clearAuthToken, hasAuthToken, setAuthToken } from './api'
import {
  forgetUploadProgress,
  formatBytes,
  formatDurationText,
  hasUploadProgress,
  uploadVideoInChunks,
  validateVideoFile,
} from './chunkUpload'
import { DEMO_ITEM } from './demoData'
import { createTaskStreams } from './taskEvents'
import { useAnalysisWorkspace } from './useAnalysisWorkspace'
import MediaCard from './components/MediaCard.vue'

// --- 变量定义 ---
const DEMO_MODE = new URLSearchParams(window.location.search).has('demo')
const MESSAGE_TIMEOUT_MS = 4000
const file = ref(null)
const videoUrl = ref('')
const message = ref('')
const messageIsError = ref(false)
const uploading = ref(false)
const uploadProgress = ref({
  label: '准备上传',
  filename: '',
  percent: null,
  detail: '',
  warning: '',
})
const uploadAbort = ref(null)
const resumableFile = ref(null)
const resumableChunks = ref({ done: 0, total: 0 })
const list = ref([])
const listLoading = ref(false)
const listError = ref('')
let listRequestVersion = 0
let uploadRequestVersion = 0
let authRequestVersion = 0
const searchQuery = ref('')
const videoPlayer = ref(null)
const sidebarPanel = ref(null)
const followUpBody = ref(null)
const authPanel = ref(null)
const deletingId = ref(null)
const isOffline = ref(typeof navigator !== 'undefined' && navigator.onLine === false)
const activeTasks = ref([])
const elapsedSeconds = ref(0)
const visibleList = computed(() => {
  const query = searchQuery.value.trim().toLocaleLowerCase()
  if (!query) return list.value
  return list.value.filter((item) => item.filename?.toLocaleLowerCase().includes(query))
})
const isDragOver = ref(false)
const currentUser = ref(null)
const showAuthModal = ref(false)
const authMode = ref('login')
const authLoading = ref(false)
const authMessage = ref('')
const authError = ref(false)
const authForm = ref({ username: '', password: '', nickname: '' })
const taskStreams = createTaskStreams({
  onActiveChange: (tasks) => {
    activeTasks.value = tasks
  },
})
let dragDepth = 0
let messageTimer = null
let elapsedTimer = null
let lastUploadProgress = {}
let focusBeforeAuth = null
let focusBeforeSidebar = null

// --- 状态展示 ---
const activeTaskByMedia = computed(() => {
  const tasks = new Map()
  for (const task of activeTasks.value) {
    const key = String(task.id)
    if (!tasks.has(key)) tasks.set(key, task)
  }
  return tasks
})

const systemStatusText = computed(() => {
  if (isOffline.value) return '网络已断开'
  if (uploading.value) {
    return uploadProgress.value.percent !== null
      ? `上传 ${uploadProgress.value.percent}%`
      : '处理中'
  }
  if (activeTasks.value.length) return `后台任务 ${activeTasks.value.length}`
  return '系统就绪'
})

const elapsedLabel = computed(() => {
  const total = elapsedSeconds.value
  if (total < 1) return ''
  const minutes = String(Math.floor(total / 60)).padStart(2, '0')
  return `${minutes}:${String(total % 60).padStart(2, '0')}`
})

const loadingHeadline = computed(() => {
  const fallback = sidebar.value.type === 'ai' ? 'Agent 正在分析视频证据' : '正在识别视频语音'
  const headline = sidebar.value.statusMessage || fallback
  // 用“已等待”而不是“已运行”：接管历史任务时计时是从打开面板算起的。
  return elapsedLabel.value ? `${headline} · 已等待 ${elapsedLabel.value}` : headline
})

const transcriptMeta = computed(() => {
  const length = sidebar.value.content?.length || 0
  if (!length) return ''
  return `共 ${length.toLocaleString('zh-CN')} 字`
})

const resumeHint = computed(() => {
  const target = resumableFile.value
  if (!target) return ''
  const { done, total } = resumableChunks.value
  const progress = total ? `已完成 ${Math.round((done / total) * 100)}%` : '已保留上传进度'
  return `${target.name} ${progress}，可继续未完成的上传`
})

// --- 核心业务逻辑 ---

const handleDragEnter = () => {
  dragDepth += 1
  isDragOver.value = true
}

// 拖过子元素也会触发 dragleave，用进出计数避免提示文案反复闪烁。
const handleDragLeave = () => {
  dragDepth = Math.max(0, dragDepth - 1)
  if (!dragDepth) isDragOver.value = false
}

const resetDragState = () => {
  dragDepth = 0
  isDragOver.value = false
}

/** 统一入口：登录、格式、体积三道校验全部在进入上传态之前完成。 */
const startUpload = async (selectedFile, extraFileCount = 0) => {
  if (uploading.value) {
    showMsg('已有上传任务在进行，请等当前任务结束', true)
    return
  }
  if (!currentUser.value) {
    showMsg('⚠️ 权限受限：请先登录系统', true)
    openAuthModal()
    return
  }
  if (!selectedFile) return
  const invalid = validateVideoFile(selectedFile)
  if (invalid) {
    showMsg(`⚠️ ${invalid}`, true)
    return
  }
  if (extraFileCount > 0) {
    showMsg(`一次只处理一个视频，已选择 ${selectedFile.name}，其余 ${extraFileCount} 个已忽略`)
  }
  file.value = selectedFile
  videoUrl.value = ''
  await uploadFile()
}

const handleFileChange = async (e) => {
  const selected = e.target.files
  await startUpload(selected?.[0], Math.max(0, (selected?.length || 0) - 1))
  e.target.value = ''
}

const handleDrop = async (e) => {
  resetDragState()
  const dropped = e.dataTransfer?.files
  if (!dropped?.length) return
  await startUpload(dropped[0], dropped.length - 1)
}

const buildUploadWarning = (progress) => {
  if (progress.retryingCount) {
    return `网络不稳定，正在重试 ${progress.retryingCount} 个分片（第 ${progress.retryAttempt}/${progress.retryMaxAttempts} 次）`
  }
  if (progress.resumedChunks) {
    return `已续传：跳过 ${progress.resumedChunks} 个此前完成的分片`
  }
  return ''
}

const applyUploadProgress = (progress) => {
  lastUploadProgress = progress
  const merging = progress.phase === 'merging'
  const detail = [`${formatBytes(progress.uploadedBytes)} / ${formatBytes(progress.totalBytes)}`]
  detail.push(`分片 ${progress.completedChunks}/${progress.totalChunks}`)
  if (!merging && progress.bytesPerSecond) {
    detail.push(`${formatBytes(progress.bytesPerSecond)}/s`)
    const eta = formatDurationText(progress.etaSeconds)
    if (eta) detail.push(`剩余约 ${eta}`)
  }
  uploadProgress.value = {
    label: merging ? '分片已全部送达，正在服务端合并' : '正在安全上传',
    filename: file.value?.name || uploadProgress.value.filename,
    percent: progress.percent,
    detail: detail.join(' · '),
    warning: buildUploadWarning(progress),
  }
}

const rememberResumableUpload = (target) => {
  if (!target || !hasUploadProgress(target, currentUser.value?.id)) {
    resumableFile.value = null
    return
  }
  resumableFile.value = target
  resumableChunks.value = {
    done: lastUploadProgress.completedChunks || 0,
    total: lastUploadProgress.totalChunks || 0,
  }
}

const uploadFile = async () => {
  const target = file.value
  if (!target) return
  if (DEMO_MODE) {
    showMsg('演示模式：已模拟完成分片上传')
    return
  }

  const controller = new AbortController()
  const requestVersion = ++uploadRequestVersion
  const isCurrentSession = captureAuthSession()
  const isCurrentUpload = () => requestVersion === uploadRequestVersion && isCurrentSession()
  uploadAbort.value = controller
  uploading.value = true
  resumableFile.value = null
  lastUploadProgress = {}
  const uploadUserId = currentUser.value?.id
  uploadProgress.value = {
    label: hasUploadProgress(target, uploadUserId) ? '正在核对已上传分片' : '准备分片上传',
    filename: target.name,
    percent: 0,
    detail: `0 B / ${formatBytes(target.size)}`,
    warning: '',
  }

  try {
    const uploadedMedia = await uploadVideoInChunks(
      target,
      (progress) => {
        if (isCurrentUpload()) applyUploadProgress(progress)
      },
      controller.signal,
      uploadUserId,
    )
    if (!isCurrentUpload()) return
    resumableFile.value = null
    showMsg(`✅ ${target.name} 上传完成`)
    await fetchList({ notify: true })
    if (!isCurrentUpload()) return
    openAgent(uploadedMedia)
  } catch (error) {
    if (!isCurrentUpload()) return
    rememberResumableUpload(target)
    if (error?.aborted) {
      showMsg('上传已取消，进度已保留，可点“继续上传”接着传')
      return
    }
    console.error(error)
    showMsg(
      resumableFile.value
        ? `❌ 上传中断：${error.message}（进度已保留，可继续上传）`
        : `❌ 上传失败：${error.message}`,
      true,
    )
  } finally {
    if (isCurrentUpload()) {
      uploading.value = false
      uploadAbort.value = null
      file.value = null
    }
  }
}

const cancelUpload = () => {
  if (!uploadAbort.value) return
  uploadProgress.value = { ...uploadProgress.value, label: '正在取消上传', warning: '' }
  uploadAbort.value.abort()
}

const resumeUpload = async () => {
  const target = resumableFile.value
  if (!target || uploading.value) return
  file.value = target
  await uploadFile()
}

const discardResumableUpload = () => {
  forgetUploadProgress(resumableFile.value, currentUser.value?.id)
  resumableFile.value = null
  resumableChunks.value = { done: 0, total: 0 }
  showMsg('已清除保留的上传进度，下次将从头开始')
}

const handleUrlUpload = async () => {
  const normalizedUrl = videoUrl.value.trim()
  if (!normalizedUrl) return
  if (uploading.value) {
    showMsg('已有上传任务在进行，请等当前任务结束', true)
    return
  }
  if (DEMO_MODE) {
    videoUrl.value = ''
    showMsg('演示模式：已模拟完成链接解析')
    return
  }

  if (!currentUser.value) {
    showMsg('⚠️ 权限受限：请先登录系统', true)
    openAuthModal()
    return
  }

  let parsedUrl
  try {
    parsedUrl = new URL(normalizedUrl)
  } catch {
    parsedUrl = null
  }
  if (!parsedUrl || !['http:', 'https:'].includes(parsedUrl.protocol)) {
    showMsg('⚠️ 请输入合法的 http/https 链接', true)
    return
  }

  uploading.value = true
  const requestVersion = ++uploadRequestVersion
  const isCurrentSession = captureAuthSession()
  const isCurrentUpload = () => requestVersion === uploadRequestVersion && isCurrentSession()
  uploadProgress.value = {
    label: '正在解析视频链接',
    filename: parsedUrl.hostname,
    percent: null,
    detail: '服务端正在拉取源视频，时长取决于源站速度',
    warning: '',
  }
  messageIsError.value = false
  message.value = '正在解析链接并极速下载 (低码率模式)...'

  const formData = new FormData()
  formData.append('url', normalizedUrl)

  try {
    const res = await apiRequest('/media/upload-url', {
      method: 'POST',
      body: formData,
    })
    if (!res.ok) throw new Error(await res.text())
    const uploadedMedia = await res.json()
    if (!isCurrentUpload()) return

    showMsg('✅ 链接资源已入库')
    videoUrl.value = ''
    await fetchList({ notify: true })
    if (!isCurrentUpload()) return
    openAgent(uploadedMedia)
  } catch (error) {
    console.error(error)
    if (!isCurrentUpload()) return
    let errMsg = error.message
    if (errMsg.includes('Unsupported URL')) errMsg = '不支持该平台链接'
    showMsg('❌ 解析失败: ' + errMsg, true)
  } finally {
    if (isCurrentUpload()) uploading.value = false
  }
}

/** 成功提示自动消失；错误提示保留到用户点掉，避免关键失败原因 4 秒后就没了。 */
const showMsg = (msg, isError = false) => {
  clearTimeout(messageTimer)
  messageTimer = null
  message.value = msg
  messageIsError.value = isError
  if (isError) return
  messageTimer = setTimeout(() => {
    if (message.value !== msg) return
    message.value = ''
    messageIsError.value = false
  }, MESSAGE_TIMEOUT_MS)
}

const dismissMessage = () => {
  if (!messageIsError.value) return
  clearTimeout(messageTimer)
  messageTimer = null
  message.value = ''
  messageIsError.value = false
}

const fetchList = async ({ notify = false } = {}) => {
  const requestVersion = ++listRequestVersion
  const isCurrentSession = captureAuthSession()
  const isCurrentRequest = () => requestVersion === listRequestVersion && isCurrentSession()
  if (DEMO_MODE) return list.value
  if (!currentUser.value) {
    list.value = []
    return list.value
  }
  listLoading.value = true
  listError.value = ''
  try {
    // 带时间戳绕开浏览器缓存，避免删除/新增之后列表还是旧的。
    const res = await apiRequest(`/media/list?_t=${Date.now()}`)
    if (res.status === 401) return null
    if (!res.ok) throw new Error('加载视频列表失败')
    const media = await res.json()
    if (!isCurrentRequest()) return null
    list.value = media
  } catch (error) {
    if (!isCurrentRequest()) return null
    console.error(error)
    listError.value = '视频资料库加载失败，请稍后重试'
    if (notify) showMsg('视频资料库加载失败，请稍后刷新', true)
    return null
  } finally {
    if (isCurrentRequest()) listLoading.value = false
  }
  return list.value
}

const {
  sidebar,
  goalPresets,
  analysisModes,
  traceStages,
  renderedMarkdown,
  renderedFollowUps,
  transcribe,
  closeSidebar,
  openAgent,
  submitAgent,
  startNewAnalysis,
  showDemoResult,
  startPlanEdit,
  cancelPlanEdit,
  addPlanTask,
  removePlanTask,
  rerunWithPlan,
  submitFollowUp,
  searchEvidence,
  sendFeedback,
  retryPlayback,
  handlePlaybackError,
  resetWorkspace,
  discardMediaWorkspace,
  formatPercent,
} = useAnalysisWorkspace({
  demoMode: DEMO_MODE,
  taskStreams,
  showMessage: showMsg,
  refreshMediaList: fetchList,
  findMediaItem: (id) => list.value.find((item) => item.id === id),
  onAnswerAppended: async () => {
    await nextTick()
    followUpBody.value?.lastElementChild?.lastElementChild?.scrollIntoView({ block: 'nearest' })
  },
})

const analysisOpen = computed(() => sidebar.value.visible && sidebar.value.type === 'ai')
const textPanelOpen = computed(() => sidebar.value.visible && sidebar.value.type === 'text')
const followUpReady = computed(
  () => analysisOpen.value && sidebar.value.mode === 'result' && !sidebar.value.loading,
)

const seekVideo = (seconds) => {
  if (!Number.isFinite(seconds)) return
  const player = videoPlayer.value
  if (!player) {
    if (sidebar.value.playbackError) {
      showMsg('原视频加载失败，无法跳转，可先点“重新加载”', true)
    } else if (sidebar.value.playbackLoading) {
      showMsg('原视频还在载入，稍等一下再点这个时间戳')
    } else {
      showMsg('这个视频暂时没有可播放的原片，无法跳转', true)
    }
    return
  }
  if (player.readyState === 0) {
    player.addEventListener('loadedmetadata', () => seekVideo(seconds), { once: true })
    return
  }
  const duration = player.duration
  const maxTime = Number.isFinite(duration) ? Math.max(0, duration - 0.1) : Number.MAX_SAFE_INTEGER
  player.currentTime = Math.min(Math.max(0, seconds), maxTime)
  player.play().catch(() => {})
  player.scrollIntoView({ behavior: 'smooth', block: 'nearest' })
}

const seekEvidence = (event) => {
  const link = event.target.closest('a[href^="#video-t="]')
  if (!link) return
  event.preventDefault()
  seekVideo(Number(link.getAttribute('href').split('=')[1]))
}

const seekToEvidence = (timestampMs) => seekVideo(Number(timestampMs) / 1000)
const formatEvidenceTime = (timestampMs) => {
  const seconds = Math.max(0, Math.floor(Number(timestampMs) / 1000))
  const hours = Math.floor(seconds / 3600)
  const minutes = Math.floor((seconds % 3600) / 60)
  const time = `${String(minutes).padStart(2, '0')}:${String(seconds % 60).padStart(2, '0')}`
  return hours ? `${String(hours).padStart(2, '0')}:${time}` : time
}

/** Clipboard API 在非 HTTPS 环境不可用，这里保留一条降级路径，避免“复制失败”变成死路。 */
const copyToClipboard = async (text) => {
  try {
    await navigator.clipboard.writeText(text)
    return true
  } catch {
    // 继续走下面的降级方案。
  }
  try {
    const scratch = document.createElement('textarea')
    scratch.value = text
    scratch.setAttribute('readonly', '')
    scratch.style.position = 'fixed'
    scratch.style.top = '0'
    scratch.style.opacity = '0'
    document.body.appendChild(scratch)
    scratch.select()
    const copied = document.execCommand('copy')
    document.body.removeChild(scratch)
    return copied
  } catch {
    return false
  }
}

const copyResult = async () => {
  const content = sidebar.value.content
  if (!content) {
    showMsg('还没有可复制的内容', true)
    return
  }
  const label = sidebar.value.type === 'ai' ? '分析结果' : '转写全文'
  if (await copyToClipboard(content)) showMsg(`${label}已复制`)
  else showMsg('复制失败，请手动选中内容后复制', true)
}

const resultFileBaseName = () => {
  const title = sidebar.value.title || ''
  const raw = title.split(' · ').slice(1).join(' · ') || title
  const cleaned = raw
    .replace(/\.[^/.]+$/, '')
    .replace(/[\\/:*?"<>|]/g, '_')
    .trim()
  return cleaned || (sidebar.value.type === 'ai' ? 'analysis' : 'transcript')
}

const downloadResult = () => {
  const content = sidebar.value.content
  if (!content) {
    showMsg('还没有可导出的内容', true)
    return
  }
  const isMarkdown = sidebar.value.type === 'ai'
  const blob = new Blob([content], {
    type: isMarkdown ? 'text/markdown;charset=utf-8' : 'text/plain;charset=utf-8',
  })
  const url = URL.createObjectURL(blob)
  const link = document.createElement('a')
  link.href = url
  link.download = `${resultFileBaseName()}.${isMarkdown ? 'md' : 'txt'}`
  document.body.appendChild(link)
  link.click()
  document.body.removeChild(link)
  // 立刻 revoke 在部分浏览器会导致下载拿不到内容，延后一拍更稳。
  setTimeout(() => URL.revokeObjectURL(url), 0)
  showMsg(`已导出 ${link.download}`)
}

const deleteItem = async (item) => {
  if (DEMO_MODE) {
    list.value = list.value.filter((i) => i.id !== item.id)
    discardMediaWorkspace(item.id)
    showMsg('演示任务已移除')
    return
  }
  if (deletingId.value) return
  const runningTask = activeTaskByMedia.value.get(String(item.id))
  const warning = runningTask
    ? '\n\n注意：该视频还有任务正在后台执行，删除后这次的结果会丢失。'
    : ''
  if (!confirm(`确认要永久删除 "${item.filename}" 吗？${warning}`)) return
  deletingId.value = item.id
  const isCurrentSession = captureAuthSession()
  try {
    const res = await apiRequest(`/media/delete?id=${item.id}`, { method: 'DELETE' })
    const text = await res.text()
    if (!isCurrentSession()) return
    if (res.ok) {
      listRequestVersion += 1
      listLoading.value = false
      showMsg(`已删除 ${item.filename}`)
      list.value = list.value.filter((i) => i.id !== item.id)
      discardMediaWorkspace(item.id)
    } else {
      showMsg('❌ ' + text, true)
    }
  } catch (e) {
    if (!isCurrentSession()) return
    showMsg('❌ 删除请求失败', true)
  } finally {
    if (isCurrentSession()) deletingId.value = null
  }
}

const downloadAudio = async (item) => {
  if (DEMO_MODE) {
    showMsg(`演示模式：${item.filename} 音频已准备`)
    return
  }
  let fileName = item.filename || 'audio.mp3'
  fileName = fileName.replace(/\.[^/.]+$/, '') + '.mp3'
  try {
    showMsg('正在转码并下载...')
    const res = await apiRequest(`/analysis/download?id=${item.id}`)
    // 失败时后端返回的是 JSON 信封，api.js 会把 message 解包给 text()，
    // 这里读出来向上抛，避免把“视频不存在 / 无权访问 / 转码失败”统一显示成同一句话。
    if (!res.ok) throw new Error((await res.text()) || '请稍后重试')
    const blob = await res.blob()
    const downloadUrl = window.URL.createObjectURL(blob)
    const link = document.createElement('a')
    link.href = downloadUrl
    link.download = fileName
    document.body.appendChild(link)
    link.click()
    document.body.removeChild(link)
    window.URL.revokeObjectURL(downloadUrl)
    showMsg('✅ 下载完成')
  } catch (e) {
    showMsg('音频下载失败：' + (e?.message || '请稍后重试'), true)
  }
}

const restoreFocus = (element) => {
  if (element?.isConnected && typeof element.focus === 'function') element.focus()
}

const openAuthModal = () => {
  if (showAuthModal.value) return
  focusBeforeAuth = document.activeElement
  showAuthModal.value = true
  authMessage.value = ''
  authForm.value = { username: '', password: '', nickname: '' }
}
const closeAuthModal = () => {
  authRequestVersion += 1
  authLoading.value = false
  showAuthModal.value = false
  restoreFocus(focusBeforeAuth)
  focusBeforeAuth = null
}
const closeActiveOverlay = () => {
  if (showAuthModal.value) closeAuthModal()
  else if (sidebar.value.visible) closeSidebar()
}
const handleKeydown = (event) => {
  if (event.key === 'Escape') closeActiveOverlay()
}

/** 弹窗内循环 Tab，键盘用户不会一路跳到被遮住的背景里。 */
const trapAuthFocus = (event) => {
  trapPanelFocus(event, authPanel.value)
}
const trapPanelFocus = (event, panel) => {
  if (event.key !== 'Tab' || !panel) return
  const focusable = [
    ...panel.querySelectorAll(
      'button, input, textarea, select, a[href], summary, [tabindex]:not([tabindex="-1"])',
    ),
  ].filter((element) => !element.disabled && element.offsetParent !== null)
  if (!focusable.length) return
  const first = focusable[0]
  const last = focusable[focusable.length - 1]
  const active = document.activeElement
  if (event.shiftKey && (active === first || active === panel || !panel.contains(active))) {
    event.preventDefault()
    last.focus()
  } else if (!event.shiftKey && active === last) {
    event.preventDefault()
    first.focus()
  }
}

const switchAuthMode = ({ keepMessage = false } = {}) => {
  authMode.value = authMode.value === 'login' ? 'register' : 'login'
  if (!keepMessage) authMessage.value = ''
}
const handleAuth = async () => {
  if (authLoading.value) return
  if (!authForm.value.username || !authForm.value.password) {
    authMessage.value = '请输入完整的账号和密码'
    authError.value = true
    return
  }
  authLoading.value = true
  authMessage.value = ''
  const requestVersion = ++authRequestVersion
  const mode = authMode.value
  const endpoint = mode === 'login' ? '/user/login' : '/user/register'
  try {
    const res = await apiRequest(endpoint, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(authForm.value),
    })
    if (requestVersion !== authRequestVersion) return
    if (!res.ok) {
      const message = await res.text()
      if (requestVersion !== authRequestVersion) return
      authMessage.value = message || `请求失败（HTTP ${res.status}）`
      authError.value = true
      return
    }
    const data = await res.json().catch(() => null)
    if (requestVersion !== authRequestVersion) return
    if (!data?.userInfo) {
      authMessage.value = '服务端返回异常，请稍后重试'
      authError.value = true
      return
    }
    if (mode === 'login') {
      setAuthToken(data.token)
      currentUser.value = data.userInfo
      localStorage.setItem('user', JSON.stringify(data.userInfo))
      closeAuthModal()
      showMsg(`欢迎回来，${data.userInfo.nickname}`)
      fetchList({ notify: true })
    } else {
      authMessage.value = '注册成功，账号密码已保留，直接点“立即登录”即可'
      authError.value = false
      switchAuthMode({ keepMessage: true })
    }
  } catch (e) {
    if (requestVersion !== authRequestVersion) return
    console.error(e)
    authMessage.value = e?.message || '网络连接错误'
    authError.value = true
  } finally {
    if (requestVersion === authRequestVersion) authLoading.value = false
  }
}
/** 退出与登录失效走同一套清理，避免两处漏掉不同的字段。 */
const resetSessionState = () => {
  uploadRequestVersion += 1
  listRequestVersion += 1
  authRequestVersion += 1
  authLoading.value = false
  deletingId.value = null
  listLoading.value = false
  listError.value = ''
  uploadAbort.value?.abort()
  uploadAbort.value = null
  taskStreams.stopAll()
  resetWorkspace()
  currentUser.value = null
  list.value = []
  searchQuery.value = ''
  videoUrl.value = ''
  file.value = null
  resumableFile.value = null
  resumableChunks.value = { done: 0, total: 0 }
  uploading.value = false
  localStorage.removeItem('user')
}

const logout = () => {
  if (hasAuthToken()) {
    apiRequest('/user/logout', { method: 'POST' }).catch(() => {})
  }
  resetSessionState()
  clearAuthToken()
  showMsg('已退出系统')
}

const handleAuthExpired = () => {
  resetSessionState()
  showMsg('登录状态已失效，请重新登录', true)
  openAuthModal()
}

const handleOnline = () => {
  isOffline.value = false
  showMsg('网络已恢复，正在同步最新状态')
  if (currentUser.value) fetchList()
}

const handleOffline = () => {
  isOffline.value = true
  showMsg('网络已断开：上传会自动重试，后台任务会在恢复后继续', true)
}

// 上传中误关标签页会白丢已传分片，这里让浏览器先问一句。
const handleBeforeUnload = (event) => {
  if (!uploading.value) return
  event.preventDefault()
  event.returnValue = ''
}

// 打开弹层时挂上标记类，锁背景滚动的规则只在窄屏生效（见样式里的说明）。
const overlayOpen = computed(() => textPanelOpen.value || showAuthModal.value)
watch(overlayOpen, (open) => {
  document.body.classList.toggle('overlay-open', open)
})

watch(
  () => sidebar.value.visible,
  async (visible) => {
    if (visible) {
      focusBeforeSidebar = document.activeElement
      await nextTick()
      sidebarPanel.value?.focus()
      return
    }
    restoreFocus(focusBeforeSidebar)
    focusBeforeSidebar = null
  },
)

// 长任务给一个时间锚点，用户才不会怀疑是不是卡死了。
watch(
  () => sidebar.value.loading,
  (loading) => {
    clearInterval(elapsedTimer)
    elapsedTimer = null
    elapsedSeconds.value = 0
    if (!loading) return
    const startedAt = Date.now()
    elapsedTimer = setInterval(() => {
      elapsedSeconds.value = Math.floor((Date.now() - startedAt) / 1000)
    }, 1000)
  },
)

onMounted(() => {
  window.addEventListener('auth-expired', handleAuthExpired)
  window.addEventListener('keydown', handleKeydown)
  window.addEventListener('online', handleOnline)
  window.addEventListener('offline', handleOffline)
  window.addEventListener('beforeunload', handleBeforeUnload)
  if (DEMO_MODE) {
    currentUser.value = { id: 1, nickname: 'Agent Demo' }
    list.value = [DEMO_ITEM]
    openAgent(DEMO_ITEM)
    showDemoResult()
    return
  }
  const savedUser = localStorage.getItem('user')
  if (savedUser && hasAuthToken()) {
    try {
      currentUser.value = JSON.parse(savedUser)
    } catch (e) {}
  }
  fetchList({ notify: Boolean(currentUser.value) })
})
onUnmounted(() => {
  uploadRequestVersion += 1
  listRequestVersion += 1
  authRequestVersion += 1
  resetWorkspace()
  window.removeEventListener('auth-expired', handleAuthExpired)
  window.removeEventListener('keydown', handleKeydown)
  window.removeEventListener('online', handleOnline)
  window.removeEventListener('offline', handleOffline)
  window.removeEventListener('beforeunload', handleBeforeUnload)
  clearTimeout(messageTimer)
  clearInterval(elapsedTimer)
  uploadAbort.value?.abort()
  document.body.classList.remove('overlay-open')
  taskStreams.stopAll()
})
</script>

<style>
/* 字体已改为 index.html 里的非阻塞 <link> 加载，此处不再用 @import 阻塞首屏 CSSOM */

:root {
  --bg-deep: #f5f5fc;
  --bg-card: #fff;
  --surface-tint: #f7f7fd;
  --accent-primary: #5c4acb;
  --accent-secondary: #4735ac;
  --accent-tint: #efedff;
  --text-main: #252337;
  --text-sub: #605d74;
  --text-inverse: #fff;
  --border-tech: #e5e2f1;
  --shadow-float: 0 8px 24px rgba(58, 44, 108, 0.06);
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

.app-stage {
  min-height: 100dvh;
  background: var(--bg-deep);
  color: var(--text-main);
  font-family: 'Noto Sans SC', 'Space Grotesk', sans-serif;
}
.app-stage :is(button, input, textarea, summary):focus-visible {
  outline: 2px solid var(--accent-primary);
  outline-offset: 2px;
}
.main-container {
  display: grid;
  grid-template-columns: minmax(12.5rem, 17%) minmax(0, 1fr) minmax(17rem, 29%);
  gap: 16px;
  height: 100dvh;
  padding: 18px;
  max-width: 1680px;
  margin: 0 auto;
}
.workspace-section,
.workspace-main,
.follow-up-panel {
  display: flex;
  flex-direction: column;
  min-width: 0;
  min-height: 0;
  border: 1px solid var(--border-tech);
  border-radius: 16px;
  background: var(--bg-card);
  box-shadow: var(--shadow-float);
}
.workspace-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 10px;
  min-height: 66px;
  padding: 14px 22px;
  border-bottom: 1px solid var(--border-tech);
}
.workspace-header h1,
.workspace-header h2 {
  min-width: 0;
  overflow-wrap: anywhere;
  font-size: 1.125rem;
  font-weight: 700;
}
.workspace-header h1 {
  flex: 1 1 10rem;
}
.upload-other,
.auth-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  border: 1px solid var(--border-tech);
  border-radius: 8px;
  background: var(--accent-tint);
  color: var(--accent-primary);
  padding: 8px 12px;
  font-size: 0.82rem;
  font-weight: 600;
  cursor: pointer;
}
.upload-other:hover,
.auth-btn:hover {
  border-color: var(--accent-primary);
}
.auth-btn {
  width: 100%;
}
.auth-btn svg {
  display: block;
}
.account-footer {
  margin-top: auto;
  padding: 14px;
  border-top: 1px solid var(--border-tech);
}
.user-profile {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  font-size: 0.9rem;
  font-weight: 600;
}
.user-name {
  overflow-wrap: anywhere;
}
.logout-btn {
  flex: none;
  display: grid;
  place-items: center;
  padding: 8px;
  border: 0;
  border-radius: 6px;
  background: transparent;
  color: var(--text-sub);
  cursor: pointer;
}
.logout-btn:hover {
  color: #a72f48;
  background: #fff0f2;
}
.status-pill {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  padding: 5px 9px;
  border: 1px solid var(--border-tech);
  border-radius: 999px;
  color: var(--text-sub);
  font-size: 0.75rem;
}
.status-dot {
  width: 6px;
  height: 6px;
  background: var(--accent-primary);
  border-radius: 50%;
}
.status-pill.is-active .status-dot {
  animation: pulse-lime 1.5s infinite alternate;
}
.hero-section {
  flex: 1;
  display: grid;
  place-items: center;
  min-height: 0;
  padding: clamp(16px, 3vw, 40px);
  overflow: auto;
  text-align: center;
}
.upload-wrapper {
  width: min(100%, 660px);
}
.upload-magnet {
  display: grid;
  min-height: 252px;
}
.upload-magnet.is-dragover .pane-local {
  border-color: var(--accent-primary);
  background: var(--accent-tint);
}
.split-container {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 12px;
}
.upload-option {
  display: grid;
  place-items: center;
  min-width: 0;
  padding: 20px 12px;
  border: 1px solid var(--border-tech);
  border-radius: 12px;
  background: var(--surface-tint);
  transition:
    border-color 0.2s,
    background-color 0.2s;
}
.upload-option:hover,
.upload-option:focus-within {
  border-color: var(--accent-primary);
  background: var(--accent-tint);
}
.pane-local {
  cursor: pointer;
}
.pane-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 100%;
  min-width: 0;
}
.magnet-icon {
  display: grid;
  place-items: center;
  width: 52px;
  height: 52px;
  margin-bottom: 12px;
  border-radius: 12px;
  color: var(--accent-primary);
  background: var(--accent-tint);
}
.magnet-icon svg {
  width: 27px;
  height: 27px;
}
.magnet-title {
  font-size: 1rem;
  font-weight: 700;
}
.magnet-desc {
  margin-top: 6px;
  color: var(--text-sub);
  font-size: 0.8rem;
}
.url-input-box {
  display: flex;
  width: min(100%, 15rem);
  margin-top: 13px;
  border: 1px solid var(--border-tech);
  border-radius: 8px;
  background: var(--bg-card);
}
.url-input-box:focus-within {
  border-color: var(--accent-primary);
}
.url-input-box input {
  flex: 1;
  width: 100%;
  min-width: 0;
  padding: 8px;
  border: 0;
  background: transparent;
  color: var(--text-main);
  font-size: 0.8rem;
}
.url-go-btn {
  display: grid;
  place-items: center;
  padding: 0 6px;
  border: 0;
  background: transparent;
  color: var(--accent-primary);
  cursor: pointer;
}

/* 处理中状态 */
.magnet-content.busy {
  height: 100%;
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: var(--bg-card);
  position: relative;
  z-index: 50;
}
.busy-text {
  margin-top: 15px;
  color: var(--accent-primary);
  font-family: monospace;
  animation: pulse-lime 2s infinite;
}
.busy-file {
  max-width: 80%;
  margin-top: 8px;
  color: var(--text-sub);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.upload-progress {
  width: min(320px, 72%);
  height: 4px;
  margin-top: 20px;
  background: var(--border-tech);
  overflow: hidden;
}
.upload-progress span {
  display: block;
  height: 100%;
  background: var(--accent-primary);
  transition: width 0.25s ease;
}
.busy-stat {
  max-width: 82%;
  margin-top: 10px;
  color: var(--text-sub);
  font-family: monospace;
  font-size: 0.78rem;
  text-align: center;
}
.busy-warning {
  max-width: 82%;
  margin-top: 8px;
  color: #a72f48;
  font-family: monospace;
  font-size: 0.78rem;
  text-align: center;
}
.busy-actions {
  margin-top: 16px;
}
.busy-actions button {
  border: 1px solid var(--border-tech);
  border-radius: 4px;
  background: transparent;
  color: var(--text-sub);
  padding: 7px 14px;
  font-size: 0.8rem;
  cursor: pointer;
  transition: all 0.3s;
}
.busy-actions button:hover {
  border-color: #ff4757;
  color: #a72f48;
}
/* === [END] 重构结束 === */

.upload-resume {
  margin-top: 16px;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: center;
  gap: 10px;
  padding: 12px 16px;
  background: var(--bg-card);
  border: 1px solid var(--border-tech);
  border-left: 2px solid var(--accent-primary);
  color: var(--text-sub);
  font-size: 0.85rem;
  text-align: left;
}
.upload-resume button {
  border: 1px solid var(--border-tech);
  border-radius: 4px;
  background: transparent;
  color: var(--accent-primary);
  padding: 6px 12px;
  cursor: pointer;
}
.upload-resume button:hover {
  border-color: var(--accent-primary);
  background: var(--accent-tint);
}

.notification-bar {
  margin: 12px 14px 0;
  padding: 9px 12px;
  border-radius: 8px;
  background: var(--accent-tint);
  color: var(--accent-secondary);
  font-size: 0.85rem;
  overflow-wrap: anywhere;
}
.notification-bar.error {
  background: #fff0f2;
  color: #a72f48;
  cursor: pointer;
}

.quantum-loader {
  width: 50px;
  height: 50px;
  border: 4px solid var(--border-tech);
  border-top-color: var(--accent-primary);
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
  margin-bottom: 1rem;
  box-shadow: 0 0 10px var(--accent-primary);
}
.quantum-loader.small {
  width: 30px;
  height: 30px;
  margin: 0 auto;
}

.library-content {
  flex: 1;
  min-height: 0;
  padding: 16px 12px;
  overflow-y: auto;
}
.section-header {
  display: grid;
  gap: 12px;
  margin-bottom: 14px;
}
.library-title {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 7px;
}
.library-title h2 {
  font-size: 1rem;
}
.count-chip {
  padding: 3px 7px;
  border-radius: 6px;
  background: var(--accent-tint);
  color: var(--accent-secondary);
  font-size: 0.7rem;
}
.library-search {
  display: flex;
  align-items: center;
  gap: 7px;
  padding: 7px 8px;
  border: 1px solid var(--border-tech);
  border-radius: 8px;
  background: var(--surface-tint);
  color: var(--text-sub);
}
.library-search:focus-within {
  border-color: var(--accent-primary);
  color: var(--accent-primary);
}
.library-search svg {
  flex: none;
}
.library-search input {
  width: 100%;
  min-width: 0;
  border: 0;
  background: transparent;
  color: var(--text-main);
  font-size: 0.8rem;
}
.library-empty {
  padding: 16px 10px;
  border: 1px dashed var(--border-tech);
  border-radius: 8px;
  color: var(--text-sub);
  font-size: 0.8rem;
  line-height: 1.6;
}
.library-empty button {
  margin-top: 8px;
  border: 0;
  background: transparent;
  color: var(--accent-primary);
  cursor: pointer;
}
.card-grid {
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: 10px;
}
.analysis-panel,
.analysis-body {
  flex: 1;
  min-height: 0;
}
.analysis-panel {
  display: flex;
  flex-direction: column;
}
.analysis-body {
  padding: clamp(14px, 2vw, 24px);
  overflow-y: auto;
}

/* Sidebar */
.sidebar-backdrop {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.6);
  backdrop-filter: blur(4px);
  z-index: 998;
}
.sidebar-panel {
  position: fixed;
  top: 0;
  right: -920px;
  width: 880px;
  max-width: calc(100vw - 24px);
  height: 100%;
  background: var(--bg-card);
  border-left: 2px solid var(--accent-primary);
  z-index: 999;
  transition: right 0.4s cubic-bezier(0.19, 1, 0.22, 1);
  display: flex;
  flex-direction: column;
  box-shadow: -10px 0 40px rgba(0, 0, 0, 0.8);
}
.sidebar-panel.is-open {
  right: 0;
}
.sidebar-header {
  padding: 20px 30px;
  border-bottom: 1px solid var(--border-tech);
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: var(--surface-tint);
}
.sidebar-title {
  font-size: 1.4rem;
  font-weight: 700;
  color: var(--text-main);
  display: flex;
  align-items: center;
  gap: 10px;
}
.icon {
  color: var(--accent-primary);
  display: flex;
  align-items: center;
}
.close-btn {
  width: 40px;
  height: 40px;
  background: none;
  border: none;
  color: var(--text-sub);
  cursor: pointer;
  transition: color 0.3s;
  font-size: 1.35rem;
}
.close-btn:hover {
  color: var(--accent-primary);
}
.sidebar-body {
  flex: 1;
  overflow-y: auto;
  padding: 30px;
}
.loading-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  height: 100%;
  color: var(--text-sub);
  gap: 20px;
}
.markdown-content,
.text-content {
  line-height: 1.8;
  color: var(--text-main);
  font-size: 0.95rem;
}
.text-content pre {
  white-space: pre-wrap;
  font-family: monospace;
  background: var(--surface-tint);
  padding: 15px;
  border-radius: 8px;
  border: 1px solid var(--border-tech);
  color: var(--text-main);
}
.text-meta {
  margin-bottom: 10px;
  color: var(--text-sub);
  font-family: monospace;
  font-size: 0.8rem;
}
.markdown-content h1,
.markdown-content h2,
.markdown-content h3 {
  color: var(--accent-primary);
  margin-top: 1.5em;
  margin-bottom: 0.5em;
  font-family: 'Space Grotesk', sans-serif;
}
.markdown-content h1 {
  border-bottom: 1px solid var(--border-tech);
  padding-bottom: 10px;
}
.markdown-content ul {
  padding-left: 20px;
}
.markdown-content li {
  margin-bottom: 8px;
  color: var(--text-main);
}
.markdown-content strong {
  color: var(--accent-primary);
  font-weight: 700;
}
.markdown-content p {
  margin-bottom: 1em;
}
.markdown-content a[href^='#video-t='] {
  display: inline-block;
  padding: 1px 6px;
  border: 1px solid var(--border-tech);
  color: var(--accent-primary);
  text-decoration: none;
  font-family: monospace;
}
.markdown-content a[href^='#video-t=']:hover {
  background: var(--accent-primary);
  color: var(--text-inverse);
}
.result-actions {
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-end;
  gap: 8px;
  margin-bottom: 18px;
}
.result-actions button {
  border: 1px solid var(--border-tech);
  background: transparent;
  color: var(--text-sub);
  padding: 8px 10px;
  cursor: pointer;
}
.result-actions button:hover:not(:disabled) {
  border-color: var(--accent-primary);
  color: var(--accent-primary);
}
.result-actions button:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

/* Agent workspace */
.video-evidence {
  margin-bottom: 18px;
  background: var(--surface-tint);
  border-bottom: 1px solid var(--border-tech);
}
.video-evidence video {
  display: block;
  width: 100%;
  max-height: 420px;
  aspect-ratio: 16 / 9;
  background: #000;
  object-fit: contain;
}
.video-evidence p,
.video-evidence-loading {
  padding: 10px 30px;
  color: var(--text-sub);
  font-size: 0.8rem;
}
.video-evidence-loading {
  min-height: 110px;
  display: grid;
  place-items: center;
}
.video-evidence-error {
  min-height: 110px;
  padding: 18px 30px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  color: #a72f48;
}
.video-evidence-error button {
  border: 1px solid #ff4757;
  background: transparent;
  color: #a72f48;
  padding: 6px 10px;
  border-radius: 4px;
  cursor: pointer;
}
.agent-composer {
  display: flex;
  flex-direction: column;
  gap: 18px;
}
.agent-caption {
  color: var(--text-sub);
  line-height: 1.7;
}
.inline-error {
  padding: 11px 12px;
  border-left: 2px solid #ff4757;
  background: rgba(255, 71, 87, 0.08);
  color: #a72f48;
  line-height: 1.5;
}
.agent-composer textarea,
.follow-up-box textarea {
  width: 100%;
  min-height: 130px;
  resize: vertical;
  background: var(--surface-tint);
  color: var(--text-main);
  border: 1px solid var(--border-tech);
  border-radius: 6px;
  padding: 14px;
  line-height: 1.6;
  outline: none;
}
.agent-composer textarea:focus,
.follow-up-box textarea:focus {
  border-color: var(--accent-primary);
}
.field-counter {
  color: var(--text-sub);
  font-family: monospace;
  font-size: 0.76rem;
  text-align: right;
}
.goal-presets {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 8px;
}
.goal-presets button,
.feedback-row button {
  border: 1px solid var(--border-tech);
  border-radius: 4px;
  background: transparent;
  color: var(--text-sub);
  padding: 7px 10px;
  cursor: pointer;
}
.goal-presets button {
  min-height: 82px;
  padding: 12px;
  text-align: left;
}
.goal-presets strong,
.goal-presets span {
  display: block;
}
.goal-presets strong {
  margin-bottom: 6px;
  color: var(--text-main);
}
.goal-presets span {
  font-size: 0.76rem;
  line-height: 1.45;
}
.goal-presets button:hover,
.goal-presets button.active,
.feedback-row button:hover,
.feedback-row button.active {
  color: var(--accent-primary);
  border-color: var(--accent-primary);
  background: var(--accent-tint);
}
.goal-presets button:hover strong,
.goal-presets button.active strong {
  color: var(--accent-primary);
}
.agent-run-btn {
  border: 0;
  border-radius: 4px;
  padding: 13px 18px;
  background: var(--accent-primary);
  color: var(--text-inverse);
  font-weight: 700;
  cursor: pointer;
}
.agent-run-btn:disabled,
.follow-up-box button:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}
.evidence-search {
  margin: 18px 0 24px;
}
.evidence-search-form {
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto;
  gap: 8px;
}
.evidence-search-form input {
  min-width: 0;
  border: 1px solid var(--border-tech);
  border-radius: 4px;
  background: var(--surface-tint);
  color: var(--text-main);
  padding: 10px 12px;
  outline: none;
}
.evidence-search-form input:focus {
  border-color: var(--accent-primary);
}
.evidence-search-form button,
.evidence-search-results button {
  border: 1px solid var(--border-tech);
  border-radius: 4px;
  background: transparent;
  color: var(--text-sub);
  padding: 9px 11px;
  cursor: pointer;
}
.evidence-search-form button:hover,
.evidence-search-results button:hover {
  border-color: var(--accent-primary);
  color: var(--accent-primary);
}
.evidence-search-form button:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}
.evidence-search-error {
  margin-top: 8px;
  color: #a72f48;
  font-size: 0.82rem;
}
.evidence-search-results {
  display: grid;
  gap: 6px;
  margin-top: 8px;
}
.evidence-search-results button {
  display: grid;
  grid-template-columns: 58px 70px minmax(0, 1fr);
  gap: 10px;
  text-align: left;
}
.evidence-search-results strong {
  color: var(--accent-primary);
}
.evidence-search-results small {
  color: var(--accent-secondary);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.evidence-search-results span {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.agent-running {
  display: flex;
  flex-direction: column;
  gap: 20px;
}
.agent-running .loading-state {
  min-height: 210px;
  height: auto;
}
.loading-state p {
  max-width: 34rem;
  text-align: center;
}
.stream-offline {
  color: #a72f48;
  font-family: monospace;
  font-size: 0.82rem;
}
.loading-hint {
  color: var(--text-sub);
  font-size: 0.8rem;
  opacity: 0.85;
}
.agent-inspector {
  margin-top: 28px;
  border-top: 1px solid var(--border-tech);
  padding-top: 16px;
}
.agent-inspector summary {
  color: var(--text-sub);
  cursor: pointer;
  font-weight: 600;
  padding: 8px 0;
}
.agent-inspector summary:hover {
  color: var(--accent-primary);
}
.agent-inspector-content {
  padding-top: 14px;
}
.agent-meta-block {
  margin-bottom: 18px;
  padding: 14px;
  background: var(--surface-tint);
  border-left: 2px solid var(--accent-primary);
}
.meta-label {
  display: block;
  color: var(--accent-primary);
  font-size: 0.78rem;
  font-weight: 700;
  margin-bottom: 10px;
}
.agent-meta-block ol {
  padding-left: 20px;
  color: var(--text-sub);
}
.agent-meta-block li {
  margin: 7px 0;
}
.plan-editor {
  display: grid;
  gap: 8px;
  margin-top: 12px;
}
.plan-editor-row {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 34px;
  gap: 8px;
}
.plan-editor input {
  min-width: 0;
  border: 1px solid var(--border-tech);
  background: var(--surface-tint);
  color: var(--text-main);
  padding: 9px 10px;
}
.plan-editor button,
.plan-edit-trigger {
  border: 1px solid var(--border-tech);
  background: transparent;
  color: var(--text-sub);
  padding: 7px 10px;
  cursor: pointer;
}
.plan-editor button:hover,
.plan-edit-trigger:hover {
  color: var(--accent-primary);
  border-color: var(--accent-primary);
}
.plan-editor-actions {
  display: flex;
  justify-content: flex-end;
  gap: 8px;
}
.plan-edit-trigger {
  margin-top: 8px;
}
.stage-list {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}
.stage-list span,
.quality-row span {
  border: 1px solid var(--border-tech);
  border-radius: 4px;
  padding: 6px 8px;
  color: var(--text-sub);
  font-size: 0.78rem;
}
.quality-row {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}
.follow-up-body {
  flex: 1;
  min-height: 0;
  padding: 16px;
  overflow: auto;
}
.follow-up-body.is-locked {
  display: grid;
  place-items: center;
  background: var(--surface-tint);
}
.follow-up-guide {
  padding: 16px;
  border: 1px solid var(--border-tech);
  border-radius: 12px;
  background: var(--bg-card);
  color: var(--text-sub);
  font-size: 0.875rem;
  line-height: 1.65;
}
.follow-up-guide h3 {
  margin-bottom: 8px;
  color: var(--text-main);
  font-size: 0.95rem;
}
.follow-up-guide ol {
  padding-left: 1.25rem;
}
.follow-up-guide li + li {
  margin-top: 6px;
}
.follow-up-empty {
  padding: 16px 0;
  color: var(--text-sub);
  text-align: center;
  font-size: 0.85rem;
}
.follow-up-turn {
  display: grid;
  gap: 10px;
  margin-bottom: 16px;
}
.follow-up-question,
.follow-up-answer {
  max-width: 100%;
  padding: 10px 12px;
  border-radius: 10px;
  overflow-wrap: anywhere;
}
.follow-up-question {
  justify-self: end;
  background: var(--accent-tint);
  color: var(--accent-secondary);
  white-space: pre-wrap;
  font-size: 0.875rem;
}
.follow-up-answer {
  background: var(--surface-tint);
  border: 1px solid var(--border-tech);
  font-size: 0.875rem;
}
.follow-up-answer > :last-child {
  margin-bottom: 0;
}
.follow-up-box {
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto;
  gap: 8px;
  padding: 12px;
  border-top: 1px solid var(--border-tech);
}
.follow-up-box textarea {
  min-height: 60px;
  resize: vertical;
}
.follow-up-box textarea:disabled {
  cursor: not-allowed;
  background: var(--surface-tint);
}
.follow-up-box button {
  align-self: stretch;
  padding: 0 11px;
  border: 0;
  border-radius: 8px;
  color: var(--text-inverse);
  background: var(--accent-primary);
  cursor: pointer;
}

.feedback-row {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-top: 18px;
  color: var(--text-sub);
  font-size: 0.85rem;
}

/* 登录框 */
.auth-backdrop {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.8);
  backdrop-filter: blur(5px);
  z-index: 2000;
  display: flex;
  justify-content: center;
  align-items: center;
}
.auth-panel {
  width: 400px;
  max-width: 90vw;
  background: var(--bg-card);
  border: 1px solid var(--border-tech);
  border-top: 2px solid var(--accent-primary);
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.8);
  display: flex;
  flex-direction: column;
  animation: slideUpFade 0.3s forwards;
}
.auth-header {
  padding: 20px;
  border-bottom: 1px solid var(--border-tech);
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: var(--surface-tint);
}
.auth-title {
  font-family: 'Noto Sans SC', sans-serif;
  font-size: 1.2rem;
  color: var(--text-main);
  font-weight: 700;
  letter-spacing: 1px;
}
.auth-body {
  padding: 30px;
}
.input-group {
  margin-bottom: 20px;
}
.input-group label {
  display: block;
  font-family: 'Noto Sans SC', monospace;
  color: var(--text-sub);
  font-size: 0.75rem;
  margin-bottom: 8px;
  letter-spacing: 1px;
}
.input-group input {
  width: 100%;
  background: var(--surface-tint);
  border: 1px solid var(--border-tech);
  padding: 12px;
  color: var(--text-main);
  font-family: monospace;
  font-size: 1rem;
  outline: none;
  transition: all 0.3s;
}
.input-group input:focus {
  border-color: var(--accent-primary);
  box-shadow: 0 0 10px rgba(92, 74, 203, 0.13);
}
.cyber-btn {
  width: 100%;
  background: var(--text-main);
  color: var(--bg-deep);
  border: none;
  padding: 12px;
  font-weight: 700;
  font-family: 'Noto Sans SC', sans-serif;
  cursor: pointer;
  transition: all 0.3s;
  clip-path: polygon(5% 0%, 100% 0%, 95% 100%, 0% 100%);
  margin-bottom: 20px;
}
.cyber-btn:hover:not(:disabled) {
  background: var(--accent-primary);
  color: var(--text-inverse);
  box-shadow: 0 0 20px rgba(92, 74, 203, 0.2);
}
.cyber-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
.auth-toggle {
  text-align: center;
  font-size: 0.85rem;
  font-family: 'Noto Sans SC', sans-serif;
  color: var(--text-sub);
}
.toggle-link {
  background: none;
  border: none;
  color: var(--accent-primary);
  cursor: pointer;
  font-weight: 700;
  margin-left: 5px;
  text-decoration: underline;
}
.toggle-link:hover {
  color: #fff;
}
.auth-msg {
  margin-top: 15px;
  text-align: center;
  font-family: 'Noto Sans SC', monospace;
  font-size: 0.8rem;
  color: var(--accent-primary);
}
.auth-msg.error {
  color: #ff4757;
}

.url-input-box input:disabled,
.url-go-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

@media (max-width: 960px) {
  .main-container {
    grid-template-columns: minmax(11rem, 24%) minmax(0, 1fr);
    grid-template-rows: auto auto;
    height: auto;
    min-height: 100dvh;
    padding: 12px;
    gap: 12px;
  }
  .workspace-section {
    grid-row: span 2;
  }
  .follow-up-body {
    min-height: 180px;
    max-height: 440px;
  }
}

@media (max-width: 640px) {
  .main-container {
    grid-template-columns: minmax(0, 1fr);
    grid-template-rows: auto;
  }
  .workspace-section {
    grid-row: auto;
  }
  .library-content {
    max-height: 36dvh;
  }
  .workspace-header {
    padding: 12px 14px;
  }
  .split-container {
    grid-template-columns: minmax(0, 1fr);
  }
  .upload-option {
    padding: 18px 12px;
  }
  .sidebar-panel {
    width: 100%;
    max-width: 100vw;
    right: -100vw;
  }
  .sidebar-header {
    padding: 16px 18px;
  }
  .sidebar-title {
    font-size: 1rem;
    max-width: calc(100vw - 70px);
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }
  .sidebar-body {
    padding: 20px 16px;
  }
  .goal-presets,
  .evidence-search-form {
    grid-template-columns: 1fr;
  }
  .evidence-search-results button {
    grid-template-columns: 56px minmax(0, 1fr);
  }
  .evidence-search-results small {
    display: none;
  }
  .upload-resume {
    flex-direction: column;
    align-items: stretch;
    text-align: center;
  }
  body.overlay-open {
    overflow: hidden;
  }
}

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    scroll-behavior: auto !important;
    transition-duration: 0.01ms !important;
  }
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}
@keyframes slideUpFade {
  from {
    opacity: 0;
    transform: translateY(40px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
@keyframes pulse-lime {
  0% {
    opacity: 0.5;
    box-shadow: 0 0 5px var(--accent-primary);
  }
  100% {
    opacity: 1;
    box-shadow: 0 0 15px var(--accent-primary);
  }
}
@keyframes blink {
  50% {
    opacity: 0.5;
  }
}
</style>
