# 项目编码标准

## 通用规范
- 使用UTF-8编码
- 行尾使用LF (Unix风格)
- 文件末尾保留空行
- 缩进使用2个空格，不使用Tab

## 命名规范
- 变量名：camelCase
- 常量名：UPPER_SNAKE_CASE
- 函数名：camelCase
- 类名：PascalCase
- 文件名：kebab-case

## 注释规范
- 所有公共API必须有JSDoc注释
- 复杂逻辑必须有行内注释
- TODO注释格式：`// TODO: 描述 (责任人)`

## Git提交规范
- feat: 新功能
- fix: 修复bug
- docs: 文档更新
- style: 代码格式调整
- refactor: 重构
- test: 测试相关
- chore: 构建过程或辅助工具变动