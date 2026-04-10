<script setup>
import { ref, onMounted } from 'vue'
import VueJsonPretty from 'vue-json-pretty'
import 'vue-json-pretty/lib/styles.css'
import { message } from 'ant-design-vue'

const MAX_LEN = 150
const ORIGINAL_DATA = new Map()

const jsonData = ref(null)
const rawJson = ref('')
const usePretty = ref(true)
const deep = ref(3)
const showLineNumbers = ref(true)
const showLength = ref(true)
const showIcon = ref(true)
const nodeStyle = ref('font-size: 14px;')
const modalVisible = ref(false)
const modalTitle = ref('')
const modalContent = ref('')
const modalSize = ref(0)
const jsonViewerRef = ref(null)

// 深度克隆并截断字符串
const cloneAndTruncate = (obj, path = 'root') => {
  if (typeof obj === 'string' && obj.length > MAX_LEN) {
    ORIGINAL_DATA.set(path, obj)
    return obj.slice(0, MAX_LEN) + '...'
  }
  if (Array.isArray(obj)) {
    return obj.map((item, i) => cloneAndTruncate(item, `${path}[${i}]`))
  }
  if (obj && typeof obj === 'object') {
    const result = {}
    for (const key in obj) {
      result[key] = cloneAndTruncate(obj[key], `${path}.${key}`)
    }
    return result
  }
  return obj
}

const handleContainerClick = (e) => {
  const target = e.target
  const tagName = target.tagName.toLowerCase()

  // 只处理 span 或 label 元素
  if (tagName !== 'span' && tagName !== 'label') return

  // 获取显示的文本
  const displayText = target.textContent || ''
  // 去掉引号和末尾的 ...
  const cleanDisplay = displayText.replace(/^"|"$/g, '').replace(/\.\.\.$/, '').trim()

  if (!cleanDisplay || cleanDisplay.length < 2) return

  // 在 ORIGINAL_DATA 中查找匹配的原始数据
  for (const [path, original] of ORIGINAL_DATA) {
    // 原始数据也去掉所有双引号后对比
    const rawOriginal = original.replace(/"/g, '')
    const rawClean = cleanDisplay.replace(/"/g, '')

    if (rawOriginal.includes(rawClean) || rawOriginal.startsWith(rawClean)) {
      modalTitle.value = `完整内容 (${(original.length / 1024).toFixed(2)} KB)`
      modalContent.value = original
      modalSize.value = original.length
      modalVisible.value = true
      return
    }
  }

  console.log('未匹配到:', cleanDisplay.slice(0, 30))
}

const generateCoords = (count, baseLng, baseLat) => {
  return Array.from({ length: count }, () => [
    baseLng + (Math.random() - 0.5) * 10,
    baseLat + (Math.random() - 0.5) * 8
  ])
}

const createGeoJsonString = (id, name) => JSON.stringify({
  type: 'Feature',
  properties: {
    name,
    label: {
      coordinates: [113 + id, 23 + id * 0.1],
      text: name,
      fontSize: 14 + id
    },
    adcode: 440000 + id * 100,
    parentAdcode: 440000
  },
  geometry: {
    type: 'MultiPolygon',
    coordinates: [
      [generateCoords(8, 113 + id, 23 + id * 0.1)],
      [generateCoords(6, 113 + id + 0.5, 23 + id * 0.1 - 0.3)],
      [generateCoords(10, 113 + id - 0.3, 23 + id * 0.1 + 0.5)]
    ]
  }
})

const generateLargeJson = () => {
  const rawData = [
    { name: '近三月', default: true, value: 100 },
    { name: '近半年', default: false, value: 180 },
    { name: '近一年', default: false, value: 365 },
    { name: '近两年', default: false, value: 730 },
    { name: '近三年', default: false, value: 1095 },
    { name: '广东省', default: false, value: createGeoJsonString(1, '广东省') },
    { name: '浙江省', default: false, value: createGeoJsonString(2, '浙江省') },
    { name: '江苏省', default: false, value: createGeoJsonString(3, '江苏省') },
    { name: '山东省', default: false, value: createGeoJsonString(4, '山东省') },
    { name: '河南省', default: false, value: createGeoJsonString(5, '河南省') },
    { name: '四川省', default: false, value: createGeoJsonString(6, '四川省') },
    { name: '湖北省', default: false, value: createGeoJsonString(7, '湖北省') },
    { name: '湖南省', default: false, value: createGeoJsonString(8, '湖南省') },
    { name: '全部', default: false, value: -1 }
  ]

  ORIGINAL_DATA.clear()
  jsonData.value = cloneAndTruncate(rawData)
  rawJson.value = JSON.stringify(rawData, null, 2)
}

const toggleView = () => {
  usePretty.value = !usePretty.value
}

const toggleCollapse = () => {
  deep.value = deep.value === 0 ? 10 : 0
}

const copyModalContent = () => {
  const contentToCopy = getFormattedContent()
  navigator.clipboard.writeText(contentToCopy).then(() => {
    message.success('内容已复制到剪贴板')
  }).catch(() => {
    message.error('复制失败')
  })
}

const getFormattedContent = () => {
  try {
    const parsed = JSON.parse(modalContent.value)
    return JSON.stringify(parsed, null, 2)
  } catch {
    return modalContent.value
  }
}

const isJsonString = (str) => {
  try {
    JSON.parse(str)
    return true
  } catch {
    return false
  }
}

onMounted(() => {
  generateLargeJson()
})
</script>

<template>
  <div class="container">
    <h1>JSON 大数据展示示例</h1>
    <p class="subtitle">使用 vue-json-pretty 组件处理大 JSON 数据的折叠、懒加载展示</p>

    <div class="controls">
      <button @click="toggleView">
        切换到: {{ usePretty ? '原始 JSON' : '格式化展示' }}
      </button>
      <button @click="toggleCollapse">
        {{ deep === 0 ? '默认展开' : '折叠深层' }}
      </button>
      <label>
        <input type="checkbox" v-model="showLineNumbers" />
        显示行号
      </label>
      <label>
        <input type="checkbox" v-model="showLength" />
        显示长度
      </label>
      <div class="info">
        JSON 大小: {{ (rawJson.length / 1024).toFixed(2) }} KB
      </div>
    </div>

    <div class="json-container" @click="handleContainerClick">
      <vue-json-pretty
        v-if="usePretty"
        ref="jsonViewerRef"
        :data="jsonData"
        :deep="deep"
        :show-line-number="showLineNumbers"
        :show-length="showLength"
        :show-icon="showIcon"
        :node-style="nodeStyle"
        path="root"
      />

      <pre v-else class="raw-json">{{ rawJson }}</pre>
    </div>

    <a-modal
      v-model:open="modalVisible"
      :title="modalTitle"
      :width="900"
      :footer="null"
    >
      <div class="modal-content-wrapper">
        <div class="modal-toolbar">
          <span>大小: {{ (modalSize / 1024).toFixed(2) }} KB</span>
          <a-button size="small" @click="copyModalContent">复制内容</a-button>
        </div>
        <pre class="modal-pre">{{ getFormattedContent() }}</pre>
      </div>
    </a-modal>

    <div class="comparison">
      <h2>对比说明</h2>
      <table>
        <thead>
          <tr>
            <th>特性</th>
            <th>JSON.stringify + pre</th>
            <th>vue-json-pretty</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>大数据渲染</td>
            <td>❌ 可能卡死</td>
            <td>✅ 懒加载虚拟化</td>
          </tr>
          <tr>
            <td>折叠展开</td>
            <td>❌ 不支持</td>
            <td>✅ 支持</td>
          </tr>
          <tr>
            <td>节点高亮</td>
            <td>❌ 不支持</td>
            <td>✅ 支持</td>
          </tr>
          <tr>
            <td>路径显示</td>
            <td>❌ 不支持</td>
            <td>✅ 支持</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<style>
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
}

h1 {
  color: #333;
}

.subtitle {
  color: #666;
  margin-bottom: 20px;
}

.controls {
  margin-bottom: 20px;
  padding: 15px;
  background: #f5f5f5;
  border-radius: 8px;
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  align-items: center;
}

.controls button {
  padding: 8px 16px;
  background: #4CAF50;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.controls button:hover {
  background: #45a049;
}

.controls label {
  display: flex;
  align-items: center;
  gap: 5px;
  cursor: pointer;
}

.controls .info {
  margin-left: auto;
  color: #666;
  font-size: 14px;
}

.json-container {
  background: #1e1e1e;
  border-radius: 8px;
  padding: 15px;
  max-height: 500px;
  overflow: auto;
}

.json-container .vjs-tree {
  color: #ccc;
}

.json-container .vjs-key {
  color: #9cdcfe;
}

.json-container .vjs-value-string {
  color: #ce9178 !important;
}

.json-container .vjs-value-boolean {
  color: #569cd6;
}

.json-container .vjs-value-number {
  color: #b5cea8;
}

.json-container .vjs-value-null {
  color: #569cd6;
}

.raw-json {
  color: #9cdcfe;
  font-size: 13px;
  line-height: 1.5;
  margin: 0;
  white-space: pre-wrap;
  word-break: break-all;
}

.comparison {
  margin-top: 30px;
}

.comparison table {
  width: 100%;
  border-collapse: collapse;
}

.comparison th, .comparison td {
  padding: 12px;
  text-align: left;
  border-bottom: 1px solid #ddd;
}

.comparison th {
  background: #f5f5f5;
}

.modal-content-wrapper {
  max-height: 60vh;
  overflow: hidden;
  display: flex;
  flex-direction: column;
}

.modal-toolbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: 10px;
  border-bottom: 1px solid #e8e8e8;
  margin-bottom: 10px;
  color: #666;
}

.modal-toolbar-actions {
  display: flex;
  gap: 8px;
}

.modal-pre {
  max-height: 50vh;
  overflow: auto;
  background: #f5f5f5;
  padding: 15px;
  border-radius: 4px;
  font-size: 13px;
  line-height: 1.5;
  white-space: pre-wrap;
  word-break: break-all;
  margin: 0;
}

.json-container .vjs-value-string {
  color: #e6db74 !important;
  cursor: pointer;
}
</style>