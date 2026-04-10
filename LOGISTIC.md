# JSON 大数据展示系统

## 项目概述

一个基于 Vue 2 + Vite 的 JSON 数据可视化组件，专注于解决大型 JSON 数据（尤其是包含大字符串字段）的展示问题。通过截断展示 + 点击弹窗查看完整内容的方式，避免大数据量导致的页面卡顿。

## 核心功能

### 1. 字符串截断展示
- **全局截断策略**：遍历 JSON 所有属性，字符串长度超过 150 字符自动截断
- **截断标记**：显示前 150 字符 + `...` 后缀
- **原始数据存储**：被截断的数据完整保存，不污染原始数据结构

### 2. 点击弹窗查看完整内容
- **点击交互**：点击截断的字符串值触发弹窗
- **内容还原**：展示原始完整数据
- **自动格式化**：如果是 JSON 字符串，自动格式化为缩进形式
- **复制功能**：弹窗内提供一键复制按钮

### 3. JSON 树形展示
- 使用 `vue-json-pretty` 组件实现树形结构
- 支持折叠/展开控制（`deep` 属性）
- 支持显示行号、长度、图标开关
- 支持切换原始 JSON 视图对比

## 数据结构示例

```javascript
[
  { name: '近三月', default: true, value: 100 },
  { name: '近半年', default: false, value: 180 },
  { name: '广东省', default: false, value: '{"type":"Feature","properties":{...},"geometry":{...}}' },
  // value 为大型 GeoJSON 字符串，超过150字符会被截断
]
```

## 操作逻辑

### 用户操作流程

1. **页面加载** → 自动生成测试数据，截断超过150字符的字符串
2. **查看列表** → 用户浏览 JSON 树形结构
3. **点击截断值** → 弹出模态框显示完整内容
4. **复制内容** → 点击复制按钮，内容写入剪贴板
5. **关闭弹窗** → 点击遮罩或取消按钮关闭

### 控制面板操作

| 操作 | 效果 |
|------|------|
| 切换视图 | 在树形视图与原始 JSON 文本间切换 |
| 折叠深层 | 将展开深度设为 0，所有节点折叠 |
| 显示行号 | 控制树形视图是否显示行号 |
| 显示长度 | 控制是否显示节点长度信息 |

## 技术实现逻辑

### 核心流程图

```
原始数据
    │
    ▼
cloneAndTruncate()  ──►  截断副本 ──► vue-json-pretty 渲染展示
    │                        │
    │                        ▼
    └────► ORIGINAL_DATA Map  ◄──► 用户点击匹配
                   │
                   ▼
            getFormattedContent()
                   │
                   ▼
              弹窗展示
```

### 关键方法说明

#### 1. cloneAndTruncate(obj, path)
**功能**：深度遍历数据，截断长字符串，存储原始数据

```javascript
cloneAndTruncate(obj, path = 'root') {
  if (typeof obj === 'string' && obj.length > MAX_LEN) {
    ORIGINAL_DATA.set(path, obj)      // 存储原始
    return obj.slice(0, MAX_LEN) + '...'  // 返回截断
  }
  // 递归处理数组和对象
}
```

**特点**：
- 不修改原始数据，只创建展示用的克隆
- 原始数据存入模块级 `Map` 对象
- 按路径索引，便于后续匹配

#### 2. handleNativeClick(e)
**功能**：处理用户在树形视图上的点击

```javascript
handleNativeClick(e) {
  // 1. 检测点击目标是否为字符串值
  if (target.classList.contains('vjs-value-string')) {
    // 2. 去掉显示文本的引号和 ... 后缀
    const pureText = target.textContent.replace(/"/g, '').replace(/\.\.\.$/, '')
    // 3. 遍历 ORIGINAL_DATA 查找匹配
    for (const [path, original] of ORIGINAL_DATA) {
      // 4. 原始数据也去掉引号后对比
      const rawOriginal = original.replace(/"([^"]+)":/g, '$1:').replace(/"([^"]+)"/g, '$1')
      if (rawOriginal.includes(pureText)) {
        // 5. 弹出模态框
      }
    }
  }
}
```

**引号处理关键**：
- vue-json-pretty 显示 `{id:1}` 无引号
- 原始存储为 `{"id":1}` 有引号
- 匹配时需统一格式才能正确对比

#### 3. getFormattedContent()
**功能**：格式化弹窗内容

```javascript
getFormattedContent() {
  try {
    const parsed = JSON.parse(this.modalContent)  // 先尝试解析
    return JSON.stringify(parsed, null, 2)        // 格式化输出
  } catch {
    return this.modalContent                      // 非JSON直接返回
  }
}
```

### 模块级变量

```javascript
const MAX_LEN = 150                    // 截断阈值
const ORIGINAL_DATA = new Map()         // 存储原始大字符串
```

## 依赖说明

| 依赖 | 版本 | 用途 |
|------|------|------|
| vue | ^2.7.16 | 核心框架 |
| vue-json-pretty | ^1.8.3 | JSON 树形可视化 |
| ant-design-vue | ^1.7.8 | UI 组件（Modal、Button） |
| vite | ^5.4.x | 构建工具 |
| @vitejs/plugin-vue2 | ^2.3.1 | Vite Vue2 插件 |

## 样式定制

### 深色主题适配
```css
.json-container {
  background: #1e1e1e;        /* 深色背景 */
}
.json-container .vjs-key { color: #9cdcfe; }     /* 键名-蓝色 */
.json-container .vjs-value-string { color: #e6db74; cursor: pointer; }  /* 字符串-黄色 */
.json-container .vjs-value-number { color: #b5cea8; }  /* 数字-绿色 */
.json-container .vjs-value-boolean { color: #569cd6; } /* 布尔-浅蓝 */
```

## 扩展建议

1. **截断阈值配置化**：将 `MAX_LEN` 暴露为组件 props
2. **路径匹配优化**：当前用内容匹配，可改为路径精确匹配提升性能
3. **批量截断配置**：支持指定哪些字段需要截断，非全局
4. **支持非JSON字符串**：目前假设大字符串都是JSON，可扩展普通长文本支持
