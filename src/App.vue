<script setup>
import { computed, onMounted, reactive, ref, watch, nextTick } from 'vue'
import { chapters } from './content.js'

const STORAGE_KEY = 'tam-learning-progress-v3'
const CHECKS_KEY = 'tam-learning-checks-v3'
const LAST_KEY = 'tam-learning-last-v3'

const currentIdx = ref(0)
const sidebarOpen = ref(false)
const keyword = ref('')
const activeToc = ref('')
const done = reactive(new Set(JSON.parse(localStorage.getItem(STORAGE_KEY) || '[]')))
const checks = reactive(JSON.parse(localStorage.getItem(CHECKS_KEY) || '{}'))
const mainEl = ref(null)

const chainNodes = ['接入', '①转发注入', '②写入提炼', '③召回检索', '④权限资产', '⑤Skill', '⑥知识']

function graphNode(block, id) {
  return (block.nodes || []).find((n) => n.id === id) || { x: 0, y: 0, w: 160, h: 62 }
}

function edgeGeom(block, edge) {
  const a = graphNode(block, edge.from)
  const b = graphNode(block, edge.to)
  const aw = a.w || 160
  const ah = a.h || 62
  const bw = b.w || 160
  const bh = b.h || 62
  const ax = a.x + aw / 2
  const ay = a.y + ah / 2
  const bx = b.x + bw / 2
  const by = b.y + bh / 2
  const dx = bx - ax
  const dy = by - ay
  const dist = Math.hypot(dx, dy) || 1
  const t1 = Math.min(aw / 2 / Math.abs(dx || 1e-6), ah / 2 / Math.abs(dy || 1e-6))
  const t2 = Math.min(bw / 2 / Math.abs(dx || 1e-6), bh / 2 / Math.abs(dy || 1e-6))
  const x1 = ax + dx * Math.min(0.5, t1)
  const y1 = ay + dy * Math.min(0.5, t1)
  const x2 = bx - dx * Math.min(0.5, t2)
  const y2 = by - dy * Math.min(0.5, t2)
  return {
    x1,
    y1,
    x2: x2 + (dx / dist) * 2,
    y2: y2 + (dy / dist) * 2,
    mx: (x1 + x2) / 2,
    my: (y1 + y2) / 2,
  }
}

const current = computed(() => chapters[currentIdx.value])
const progress = computed(() => Math.round((done.size / chapters.length) * 100))
const currentDone = computed(() => done.has(current.value.id))

const filteredChapters = computed(() => {
  const kw = keyword.value.trim().toLowerCase()
  return chapters
    .map((ch, idx) => ({ ch, idx }))
    .filter(({ ch }) => {
      if (!kw) return true
      return (
        ch.title.toLowerCase().includes(kw) ||
        ch.subtitle.toLowerCase().includes(kw) ||
        ch.num.includes(kw)
      )
    })
})

const toc = computed(() => {
  const items = []
  current.value.blocks.forEach((block, i) => {
    if (block.type === 'h3') {
      items.push({ id: 'sec-' + i, text: block.text })
    }
  })
  return items
})

function select(idx) {
  currentIdx.value = idx
  sidebarOpen.value = false
  activeToc.value = ''
  scrollTop()
}

function scrollTop() {
  if (mainEl.value) mainEl.value.scrollTo({ top: 0, behavior: 'instant' })
  window.scrollTo({ top: 0 })
}

function toggleDone() {
  const id = current.value.id
  if (done.has(id)) done.delete(id)
  else done.add(id)
  localStorage.setItem(STORAGE_KEY, JSON.stringify([...done]))
}

function checkKey(blockIdx, itemIdx) {
  return `${current.value.id}-${blockIdx}-${itemIdx}`
}

function toggleCheck(key) {
  checks[key] = !checks[key]
  localStorage.setItem(CHECKS_KEY, JSON.stringify(checks))
}

function next() {
  if (currentIdx.value < chapters.length - 1) select(currentIdx.value + 1)
}

function prev() {
  if (currentIdx.value > 0) select(currentIdx.value - 1)
}

function jumpTo(id) {
  activeToc.value = id
  const el = document.getElementById(id)
  if (el) el.scrollIntoView({ behavior: 'smooth', block: 'start' })
}

function escapeHtml(s) {
  return s.replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;')
}

function fmt(s) {
  if (!s) return ''
  let out = escapeHtml(s)
  out = out.replace(/\[\[必会\]\]/g, '<span class="pill must">必会</span>')
  out = out.replace(/\[\[了解\]\]/g, '<span class="pill opt">了解</span>')
  out = out.replace(/【电脑】/g, '<span class="path-tag pc">【电脑】</span>')
  out = out.replace(/【镜像】/g, '<span class="path-tag img">【镜像】</span>')
  out = out.replace(/【容器】/g, '<span class="path-tag ct">【容器】</span>')
  out = out.replace(/【卷】/g, '<span class="path-tag vol">【卷】</span>')
  out = out.replace(/`([^`]+)`/g, '<code>$1</code>')
  out = out.replace(/\*\*([^*]+)\*\*/g, '<strong>$1</strong>')
  return out
}

function splitLines(code) {
  return String(code)
    .split('\n')
    .map((raw) => {
      let must = false
      let text = raw
      const m = raw.match(/^\[(必会|了解)\]\s?/)
      if (m) {
        must = m[1] === '必会'
        text = raw.slice(m[0].length)
      }
      return { text, must }
    })
}

function copiedText(code) {
  return splitLines(code)
    .map((l) => l.text)
    .join('\n')
}

function copyCode(code, btn) {
  const text = copiedText(code)
  const finish = () => {
    const old = btn.dataset.label || '复制'
    btn.dataset.label = old
    btn.textContent = '已复制'
    btn.classList.add('copied')
    setTimeout(() => {
      btn.textContent = old
      btn.classList.remove('copied')
    }, 1400)
  }
  if (navigator.clipboard && navigator.clipboard.writeText) {
    navigator.clipboard.writeText(text).then(finish).catch(() => fallbackCopy(text, finish))
  } else {
    fallbackCopy(text, finish)
  }
}

function fallbackCopy(text, cb) {
  const ta = document.createElement('textarea')
  ta.value = text
  ta.style.position = 'fixed'
  ta.style.opacity = '0'
  document.body.appendChild(ta)
  ta.select()
  try {
    document.execCommand('copy')
    cb()
  } catch (e) {
    /* ignore */
  }
  document.body.removeChild(ta)
}

onMounted(() => {
  const last = Number(localStorage.getItem(LAST_KEY))
  if (!Number.isNaN(last) && last >= 0 && last < chapters.length) currentIdx.value = last
})

watch(currentIdx, (idx) => {
  localStorage.setItem(LAST_KEY, String(idx))
  nextTick(() => {
    activeToc.value = ''
  })
})
</script>

<template>
  <div class="app">
    <div class="top-progress" :style="{ width: progress + '%' }"></div>

    <header class="mobile-bar">
      <button class="menu-btn" @click="sidebarOpen = !sidebarOpen" aria-label="打开目录">
        <span></span><span></span><span></span>
      </button>
      <span class="mobile-title">TAM 学习手册</span>
      <span class="mobile-progress">已学 {{ done.size }}/{{ chapters.length }}</span>
    </header>

    <aside class="sidebar" :class="{ open: sidebarOpen }">
      <div class="brand">
        <div class="brand-badge">TAM</div>
        <div>
          <h1 class="brand-title">TencentDB<br />Agent Memory</h1>
          <p class="brand-sub">上手指南 · 全链路地图</p>
        </div>
      </div>

      <div class="progress-box">
        <div class="progress-head">
          <span>学习进度</span>
          <span class="progress-num">已学 {{ done.size }} / {{ chapters.length }}</span>
        </div>
        <div class="progress-track">
          <div class="progress-fill" :style="{ width: progress + '%' }"></div>
        </div>
      </div>

      <div class="sidebar-search">
        <input v-model="keyword" type="text" placeholder="筛选章节，如：去重 / JEV / 召回" />
      </div>

      <nav class="nav">
        <button
          v-for="{ ch, idx } in filteredChapters"
          :key="ch.id"
          class="nav-item"
          :class="{ active: idx === currentIdx, completed: done.has(ch.id) }"
          @click="select(idx)"
        >
          <span class="nav-num">{{ ch.num }}</span>
          <span class="nav-title">{{ ch.title }}</span>
          <span class="nav-check" :class="{ on: done.has(ch.id) }">{{ done.has(ch.id) ? '✓' : '' }}</span>
        </button>
        <p v-if="filteredChapters.length === 0" class="nav-empty">没有匹配的章节</p>
      </nav>

      <div class="sidebar-foot">
        <p>TAM 设计解读 · 从问题到实现</p>
      </div>
    </aside>

    <div class="overlay" v-if="sidebarOpen" @click="sidebarOpen = false"></div>

    <main class="main" ref="mainEl">
      <article class="article" :key="current.id">
        <header class="chapter-head">
          <div class="chapter-eyebrow">
            <span class="eyebrow-num">CHAPTER {{ current.num }}</span>
            <span class="eyebrow-line"></span>
            <span class="eyebrow-total">共 {{ chapters.length }} 章</span>
          </div>
          <h2 class="chapter-title">{{ current.title }}</h2>
          <p class="chapter-sub">{{ current.subtitle }}</p>
        </header>

        <section class="blocks">
          <template v-for="(block, bIdx) in current.blocks" :key="bIdx">
            <p v-if="block.type === 'p'" class="blk-p" v-html="fmt(block.text)"></p>

            <h3 v-else-if="block.type === 'h3'" class="blk-h3" :id="'sec-' + bIdx">
              <span class="h3-mark"></span>{{ block.text }}
            </h3>

            <div v-else-if="block.type === 'code'" class="blk-code">
              <div class="code-head">
                <span class="code-lang">{{ block.lang }}</span>
                <span class="code-title">{{ block.title || '' }}</span>
                <button class="copy-btn" @click="copyCode(block.code || block.lines.join('\n'), $event.currentTarget)">复制</button>
              </div>
              <pre><div
                v-for="(line, i) in splitLines((block.code || block.lines.join('\n')))"
                :key="i"
                class="code-line"
                :class="{ must: line.must }"
              ><span class="ln">{{ i + 1 }}</span><span class="lc">{{ line.text || ' ' }}</span></div></pre>
            </div>

            <div v-else-if="block.type === 'note'" class="blk-note" :class="'tone-' + block.tone">
              <div class="note-title">{{ block.title }}</div>
              <div class="note-body" v-html="fmt(block.text)"></div>
            </div>

            <!-- 本章一句话 -->
            <div v-else-if="block.type === 'keypoint'" class="blk-keypoint">
              <div class="kp-tag">先记这一句</div>
              <div class="kp-title">{{ block.title }}</div>
              <p class="kp-text" v-html="fmt(block.text)"></p>
            </div>

            <!-- 生活类比 -->
            <div v-else-if="block.type === 'analogy'" class="blk-analogy">
              <div class="ana-head">
                <span class="ana-icon" aria-hidden="true">💡</span>
                <span class="ana-title">{{ block.title || '用人话打个比方' }}</span>
              </div>
              <p class="ana-text" v-html="fmt(block.text)"></p>
              <div v-if="block.map && block.map.length" class="ana-map">
                <div v-for="(row, i) in block.map" :key="i" class="ana-row">
                  <span class="ana-life">{{ row[0] }}</span>
                  <span class="ana-arrow">对应</span>
                  <span class="ana-sys" v-html="fmt(row[1])"></span>
                </div>
              </div>
            </div>

            <!-- 自测 -->
            <div v-else-if="block.type === 'quiz'" class="blk-quiz">
              <div class="quiz-title">合上文档，先在心里答一遍</div>
              <ol class="quiz-list">
                <li v-for="(item, i) in block.items" :key="i" class="quiz-item">
                  <div class="quiz-q" v-html="fmt(item.q)"></div>
                  <div class="quiz-a" v-html="fmt(item.a)"></div>
                </li>
              </ol>
            </div>

            <div v-else-if="block.type === 'table'" class="blk-table-wrap">
              <table class="blk-table">
                <thead>
                  <tr>
                    <th v-for="(h, i) in block.head" :key="i">{{ h }}</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="(row, r) in block.rows" :key="r">
                    <td v-for="(cell, c) in row" :key="c" v-html="fmt(cell)"></td>
                  </tr>
                </tbody>
              </table>
            </div>

            <ol v-else-if="block.type === 'steps'" class="blk-steps">
              <li v-for="(item, i) in block.items" :key="i">
                <div class="step-title">
                  <span class="step-num">{{ i + 1 }}</span>
                  <span>{{ item.title }}</span>
                </div>
                <div class="step-text" v-html="fmt(item.text)"></div>
              </li>
            </ol>

            <div v-else-if="block.type === 'cards'" class="blk-cards">
              <div class="card" v-for="(item, i) in block.items" :key="i">
                <span class="card-tag" v-if="item.tag">{{ item.tag }}</span>
                <h4 class="card-title">{{ item.title }}</h4>
                <p class="card-text" v-html="fmt(item.text)"></p>
              </div>
            </div>

            <div v-else-if="block.type === 'flow'" class="blk-flow">
              <div class="flow-row">
                <template v-for="(item, i) in block.items" :key="i">
                  <div class="flow-node">
                    <div class="flow-label">{{ item.label }}</div>
                    <div class="flow-sub" v-html="fmt(item.sub)"></div>
                  </div>
                  <div v-if="i < block.items.length - 1" class="flow-arrow">→</div>
                </template>
              </div>
              <p v-if="block.note" class="flow-note" v-html="fmt(block.note)"></p>
            </div>

            <ul v-else-if="block.type === 'checklist'" class="blk-checklist">
              <li v-for="(item, i) in block.items" :key="i">
                <label class="check-item" :class="{ checked: checks[checkKey(bIdx, i)] }">
                  <input type="checkbox" :checked="!!checks[checkKey(bIdx, i)]" @change="toggleCheck(checkKey(bIdx, i))" />
                  <span class="check-box"></span>
                  <span class="check-text" v-html="fmt(item)"></span>
                </label>
              </li>
            </ul>

            <!-- 关系图 / 架构图 -->
            <div v-else-if="block.type === 'graph'" class="blk-graph">
              <div v-if="block.title" class="graph-title">{{ block.title }}</div>
              <svg class="graph-svg" :viewBox="block.viewBox || '0 0 980 460'" role="img" :aria-label="block.title || '关系图'">
                <defs>
                  <marker id="g-arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
                    <path d="M 0 0 L 10 5 L 0 10 z" fill="#8a8175" />
                  </marker>
                </defs>
                <g class="g-edges">
                  <template v-for="(e, i) in block.edges || []" :key="i">
                    <line
                      :x1="edgeGeom(block, e).x1"
                      :y1="edgeGeom(block, e).y1"
                      :x2="edgeGeom(block, e).x2"
                      :y2="edgeGeom(block, e).y2"
                      class="g-edge"
                      :class="{ dashed: e.dashed, bi: e.bi }"
                      marker-end="url(#g-arrow)"
                      :marker-start="e.bi ? 'url(#g-arrow)' : undefined"
                    />
                    <text
                      v-if="e.label"
                      :x="edgeGeom(block, e).mx"
                      :y="edgeGeom(block, e).my - 5"
                      class="g-edge-label"
                    >{{ e.label }}</text>
                  </template>
                </g>
                <g class="g-nodes">
                  <g v-for="n in block.nodes || []" :key="n.id" class="g-node">
                    <rect
                      :x="n.x"
                      :y="n.y"
                      :width="n.w || 160"
                      :height="n.h || 62"
                      rx="10"
                      class="g-rect"
                      :class="'tone-' + (n.tone || 'default')"
                    />
                    <text
                      :x="n.x + (n.w || 160) / 2"
                      :y="n.y + (n.h || 62) / 2 - (n.sub ? 8 : 0)"
                      class="g-label"
                      text-anchor="middle"
                    >{{ n.label }}</text>
                    <text
                      v-if="n.sub"
                      :x="n.x + (n.w || 160) / 2"
                      :y="n.y + (n.h || 62) / 2 + 12"
                      class="g-sub"
                      text-anchor="middle"
                    >{{ n.sub }}</text>
                  </g>
                </g>
              </svg>
              <p v-if="block.note" class="graph-note" v-html="fmt(block.note)"></p>
            </div>

            <!-- 金字塔分层 -->
            <div v-else-if="block.type === 'pyramid'" class="blk-pyramid">
              <div v-if="block.title" class="pyr-title">{{ block.title }}</div>
              <div class="pyr-rows">
                <div v-for="(layer, i) in block.layers" :key="i" class="pyr-row">
                  <div class="pyr-bar" :class="'pyr-' + layer.l" :style="{ width: (layer.width || 100) + '%' }">
                    <span class="pyr-l">{{ layer.l }}</span>
                    <span class="pyr-name">{{ layer.name }}</span>
                    <span class="pyr-desc" v-html="fmt(layer.desc)"></span>
                  </div>
                </div>
              </div>
              <div v-if="block.footUp || block.footDown" class="pyr-foot">
                <span>{{ block.footUp }}</span>
                <span>{{ block.footDown }}</span>
              </div>
            </div>

            <!-- 链路位置 -->
            <div v-else-if="block.type === 'chainpos'" class="blk-chainpos">
              <div class="chainpos-head">本章在请求链路的哪一块</div>
              <div class="chainpos-row">
                <span
                  v-for="(node, i) in chainNodes"
                  :key="i"
                  class="cp-node"
                  :class="{ active: block.active === i }"
                >{{ node }}</span>
              </div>
              <p class="chainpos-desc" v-html="fmt(block.desc)"></p>
            </div>

            <!-- 传统做法 vs 本项目 -->
            <div v-else-if="block.type === 'vs'" class="blk-vs">
              <div class="vs-col vs-left">
                <div class="vs-title">{{ block.left.title }}</div>
                <ul>
                  <li v-for="(p, i) in block.left.points" :key="i" v-html="fmt(p)"></li>
                </ul>
              </div>
              <div class="vs-col vs-right">
                <div class="vs-title">{{ block.right.title }}</div>
                <ul>
                  <li v-for="(p, i) in block.right.points" :key="i" v-html="fmt(p)"></li>
                </ul>
              </div>
            </div>

            <!-- 实操步骤块 -->
            <div v-else-if="block.type === 'task'" class="blk-task" :class="block.tag === '了解' ? 'is-opt' : 'is-must'">
              <div class="task-head">
                <span class="pill" :class="block.tag === '了解' ? 'opt' : 'must'">{{ block.tag }}</span>
                <h4 class="task-title">{{ block.title }}</h4>
              </div>
              <p class="task-why" v-html="fmt(block.why)"></p>
              <div v-if="block.code" class="blk-code task-code">
                <div class="code-head">
                  <span class="code-lang">{{ block.code.lang }}</span>
                  <span class="code-title">{{ block.code.title || '' }}</span>
                  <button class="copy-btn" @click="copyCode(block.code.lines.join('\n'), $event.currentTarget)">复制</button>
                </div>
                <pre><div
                  v-for="(line, i) in splitLines(block.code.lines.join('\n'))"
                  :key="i"
                  class="code-line"
                  :class="{ must: line.must }"
                ><span class="ln">{{ i + 1 }}</span><span class="lc">{{ line.text || ' ' }}</span></div></pre>
              </div>
              <div v-if="block.terms && block.terms.length" class="terms">
                <div class="terms-title">逐词解释</div>
                <div class="term-line" v-for="(t, i) in block.terms" :key="i">
                  <code class="term-arg">{{ t.arg }}</code>
                  <span class="term-eq">=</span>
                  <span class="term-def">{{ t.def }}</span>
                  <span class="term-colon">：</span>
                  <span class="term-desc">{{ t.desc }}</span>
                </div>
              </div>
              <div class="task-expect">
                <span class="expect-label">看到什么结果就对了</span>
                <span class="expect-text" v-html="fmt(block.expect)"></span>
              </div>
            </div>

            <!-- 做完再回看 -->
            <div v-else-if="block.type === 'glossary'" class="blk-glossary">
              <div class="glossary-title">{{ block.title || '做完再回看这几个词' }}</div>
              <div class="glossary-item" v-for="(item, i) in block.items" :key="i">
                <span class="glossary-term">{{ item.term }}</span>
                <span class="glossary-text" v-html="fmt(item.text)"></span>
              </div>
            </div>

            <!-- 记住这几件事 -->
            <div v-else-if="block.type === 'remember'" class="blk-remember">
              <div class="remember-title">记住这几件事</div>
              <ul>
                <li v-for="(item, i) in block.items" :key="i" v-html="fmt(item)"></li>
              </ul>
            </div>
          </template>
        </section>

        <footer class="chapter-foot">
          <button class="done-btn" :class="{ done: currentDone }" @click="toggleDone">
            <span class="done-icon">{{ currentDone ? '✓' : '' }}</span>
            {{ currentDone ? '本章已学完' : '标记本章已学完' }}
          </button>
          <div class="nav-btns">
            <button class="ghost-btn" :disabled="currentIdx === 0" @click="prev">← 上一章</button>
            <button v-if="currentIdx < chapters.length - 1" class="primary-btn" @click="next">
              下一章：{{ chapters[currentIdx + 1].title }} →
            </button>
            <button v-else class="primary-btn" @click="scrollTop">回到顶部 ↑</button>
          </div>
        </footer>
      </article>

      <aside class="toc" v-if="toc.length">
        <div class="toc-title">本页目录</div>
        <button
          v-for="item in toc"
          :key="item.id"
          class="toc-item"
          :class="{ active: activeToc === item.id }"
          @click="jumpTo(item.id)"
        >
          {{ item.text }}
        </button>
      </aside>
    </main>
  </div>
</template>
