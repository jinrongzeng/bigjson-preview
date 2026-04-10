# BigJSON Viewer

一个用于预览大型 JSON 数据的 Vue 3 组件，支持长字符串截断和点击展开查看完整内容。
即拿即用，只需要向APP.vue中传入字符串JSON或者解析后的JSON对象即可。

## 功能特性

- 支持大型 JSON 数据的懒加载展示
- 长字符串自动截断（150字符），点击查看完整内容
- 支持折叠/展开、显示行号、节点高亮
- 深色主题界面

## 技术栈

- Vue 3
- Vite 5
- vue-json-pretty - JSON 树形可视化
- ant-design-vue 4 - UI 组件

## 快速开始

```bash
# 安装依赖
npm install

# 启动开发服务器
npm run dev

# 构建生产版本
npm run build
```

## 项目结构

```
bigjson-viewer/
├── src/
│   ├── App.vue          # 主组件
│   ├── main.js          # 入口文件
│   └── style.css        # 全局样式
├── index.html
├── package.json
└── vite.config.js
```

## 使用说明

1. 运行项目后，页面会展示示例 JSON 数据
2. 点击长字符串可查看完整内容
3. 可通过控制按钮切换视图、展开/折叠节点

## License

MIT