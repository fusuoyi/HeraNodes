# 中医针灸女性不孕预测系统前端

这是一个基于 Vue 3 + TypeScript + Element Plus 的前端预测系统。

## 功能
- 提供表单输入各项指标：
  - 综合美容情况 (1-4)
  - 生活习惯评分 (0-1)
  - 孕产史 (孕、产、流产)
  - 手术史 (宫腔、腹腔)
- 提供模拟的不孕风险预测功能。

## 安装与运行

1. 进入项目目录：
   ```bash
   cd infertility-prediction-frontend
   ```

2. 安装依赖：
   ```bash
   npm install
   ```

3. 启动开发服务器：
   ```bash
   npm run dev
   ```

4. 构建生产版本：
   ```bash
   npm run build
   ```

## 注意事项
- 当前预测逻辑仅为演示用的模拟算法，实际使用时请对接后端 API 或加载真实的机器学习模型。
- 指标字段基于提供的 Excel 表格数据设计。
