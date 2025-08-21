# HR开聊王 - 落地页

基于Vue.js 3 + Tailwind CSS构建的现代化落地页，展示HR开聊王AI智能招聘助手的核心功能和价值。

## 🚀 快速开始

### 环境要求
- Node.js 16+
- npm 或 yarn

### 安装依赖
```bash
npm install
```

### 开发模式
```bash
npm run dev
```
访问 http://localhost:3000

### 构建生产版本
```bash
npm run build
```

### 预览生产版本
```bash
npm run preview
```

## 📋 项目结构

```
├── src/
│   ├── components/          # Vue组件
│   │   ├── Navigation.vue   # 导航栏
│   │   ├── HeroSection.vue  # 首屏区域
│   │   ├── FeaturesSection.vue      # 功能特性
│   │   ├── WorkflowSection.vue      # 使用流程
│   │   ├── ComparisonSection.vue    # 效果对比
│   │   ├── TestimonialsSection.vue  # 用户证言
│   │   ├── TechnicalSection.vue     # 技术优势
│   │   ├── PlatformsSection.vue     # 支持平台
│   │   ├── DownloadSection.vue      # 下载安装
│   │   ├── FAQSection.vue           # 常见问题
│   │   └── FooterSection.vue        # 页脚
│   ├── App.vue             # 主应用组件
│   ├── main.js             # 应用入口
│   └── style.css           # 全局样式
├── index.html              # HTML模板
├── package.json            # 项目配置
├── vite.config.js          # Vite配置
├── tailwind.config.js      # Tailwind配置
└── postcss.config.js       # PostCSS配置
```

## 🎨 设计特色

### 视觉设计
- **苹果风格**: 现代简约的设计理念
- **科技感**: 蓝紫色渐变主色调
- **毛玻璃效果**: 现代化的视觉层次
- **响应式设计**: 完美适配各种设备

### 交互体验
- **流畅动画**: CSS动画和过渡效果
- **渐进式加载**: 内容区域渐入效果
- **悬停反馈**: 丰富的交互反馈
- **平滑滚动**: 锚点导航平滑滚动

### 技术栈
- **Vue.js 3**: 现代化前端框架
- **Tailwind CSS**: 实用优先的CSS框架
- **Vite**: 快速的构建工具
- **PostCSS**: CSS后处理器

## 📱 响应式支持

- **桌面端**: 1200px+ 完整布局
- **平板端**: 768px-1199px 适配布局
- **移动端**: <768px 优化体验

## 🔧 自定义配置

### 颜色主题
在 `tailwind.config.js` 中修改颜色配置：

```javascript
colors: {
  primary: '#007AFF',      // 主色
  secondary: '#5856D6',    // 辅助色
  success: '#34C759',      // 成功色
  // ...
}
```

### 字体配置
在 `tailwind.config.js` 中修改字体配置：

```javascript
fontFamily: {
  'sf-pro': ['SF Pro Display', '-apple-system', 'BlinkMacSystemFont', 'sans-serif'],
  'pingfang': ['PingFang SC', '-apple-system', 'BlinkMacSystemFont', 'sans-serif']
}
```

## 📊 性能优化

- **图片懒加载**: 优化首屏加载速度
- **代码分割**: 按需加载组件
- **CSS优化**: 生产环境自动压缩
- **缓存策略**: 静态资源缓存优化

## 🚀 部署建议

### Vercel部署
1. 连接GitHub仓库
2. 自动检测Vite项目
3. 一键部署

### Netlify部署
1. 构建命令: `npm run build`
2. 发布目录: `dist`
3. 自动部署

### 自定义服务器
```bash
npm run build
# 将dist目录内容部署到服务器
```

## 📈 SEO优化

- **语义化HTML**: 正确的HTML结构
- **Meta标签**: 完整的页面元信息
- **结构化数据**: Schema.org标记
- **性能优化**: 快速加载速度

## 🔍 浏览器支持

- Chrome 88+
- Firefox 78+
- Safari 14+
- Edge 88+

## 📝 开发说明

### 添加新组件
1. 在 `src/components/` 创建新组件
2. 在 `App.vue` 中导入和使用
3. 遵循现有的设计规范

### 修改样式
1. 优先使用Tailwind CSS类
2. 自定义样式添加到 `src/style.css`
3. 保持设计一致性

### 性能监控
- 使用Chrome DevTools监控性能
- 定期检查Lighthouse评分
- 优化Core Web Vitals指标

## 🤝 贡献指南

1. Fork项目
2. 创建功能分支
3. 提交更改
4. 发起Pull Request

## 📄 许可证

MIT License - 详见LICENSE文件

## 📞 联系我们

- 邮箱: support@hrchatking.com
- 官网: https://hrchatking.com
- 文档: https://docs.hrchatking.com

---

**HR开聊王** - 让每一次开聊都精准有效 🚀