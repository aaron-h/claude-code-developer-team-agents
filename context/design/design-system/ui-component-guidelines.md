# UI组件设计指南

## 设计原则

### 一致性原则
- 使用统一的颜色、字体、间距系统
- 组件行为和交互保持一致
- 视觉层次和信息架构统一

### 可访问性原则
- 色彩对比度符合WCAG 2.1 AA标准
- 支持键盘导航
- 提供适当的ARIA标签
- 文字大小和行高适宜

### 响应式原则
- 适配不同屏幕尺寸
- 触摸友好的交互区域
- 流式布局设计

## 设计系统

### 颜色规范
```css
/* 主色调 */
--primary-color: #007bff;
--secondary-color: #6c757d;
--success-color: #28a745;
--warning-color: #ffc107;
--danger-color: #dc3545;

/* 中性色 */
--gray-100: #f8f9fa;
--gray-200: #e9ecef;
--gray-300: #dee2e6;
--gray-400: #ced4da;
--gray-500: #adb5bd;
```

### 字体规范
```css
/* 字体族 */
--font-family-base: 'Helvetica Neue', Arial, sans-serif;
--font-family-monospace: 'SF Mono', Monaco, monospace;

/* 字号 */
--font-size-xs: 0.75rem;   /* 12px */
--font-size-sm: 0.875rem;  /* 14px */
--font-size-base: 1rem;    /* 16px */
--font-size-lg: 1.125rem;  /* 18px */
--font-size-xl: 1.25rem;   /* 20px */
```

### 间距规范
```css
--spacing-xs: 0.25rem;  /* 4px */
--spacing-sm: 0.5rem;   /* 8px */
--spacing-md: 1rem;     /* 16px */
--spacing-lg: 1.5rem;   /* 24px */
--spacing-xl: 3rem;     /* 48px */
```

## 组件规范

### 按钮组件
- **尺寸**: 小(32px)、中(40px)、大(48px)
- **类型**: 主要、次要、文本、链接
- **状态**: 默认、悬停、激活、禁用、加载

### 表单组件
- **输入框**: 支持验证状态和错误提示
- **选择器**: 下拉选择、多选、单选
- **上传**: 拖拽上传、进度显示

### 导航组件
- **菜单**: 水平菜单、垂直菜单、面包屑
- **选项卡**: 基础选项卡、卡片选项卡
- **分页**: 简单分页、完整分页

## 交互规范

### 动画效果
- **过渡时间**: 快速(0.15s)、标准(0.3s)、缓慢(0.5s)
- **缓动函数**: ease-in-out、ease-out
- **触发时机**: 悬停、点击、页面切换

### 反馈机制
- **成功**: 绿色提示、检查图标
- **警告**: 黄色提示、警告图标
- **错误**: 红色提示、错误图标
- **信息**: 蓝色提示、信息图标