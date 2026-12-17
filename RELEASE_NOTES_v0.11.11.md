# Ngs Paint 0.11.11（历史草案）

> 本页保留早期开发记录。安装请前往 [最新版下载页](https://cnb.cool/ngs-paint/Ngs-Paint-Release/-/releases/latest)，当前功能见 [项目介绍](README.md)。

> Android 平板 + 数位笔的原生绘画应用。本版本为免费闭源发布。

## 下载

- `NgsPaint-0.11.11.apk`
- `SHA256SUMS.txt`（发布时附上）

```text
SHA256: （发布时填写）
```

## 安装

1. Android 8.0（API 26）及以上，横屏使用；
2. 允许「安装未知来源应用」；
3. 安装后打开，无需登录、无需联网。

## 本版重点

- **手写笔与压感设置**：按设备保存压感曲线、压感平滑、笔尖/橡皮端映射。
- **顶部菜单补全**：编辑 / 图像 / 视图等菜单入口。
- **合并反馈**：合并图层时的动效与音效；撤销/删除不播放。
- **修复**：图层组整组消失（BUG-10 / BUG-11）、缩放白闪（BUG-09）、高倍长笔卡顿、状态栏 FPS 口径、画布外系统光标。
- **许可**：Ngs Paint Freeware License 1.1（免费使用，允许免费原样转发，禁止修改/售卖）。

## 已知限制

- 任一层使用非「正常」混合模式时拒绝合并；
- 双指缩放不支持（按设计只支持滚轮缩放）；
- 栅格化合并受 4096×4096 上限约束；
- 撤销栈不随 `.ngs` 保存；
- PNG / JPEG 导出尚未提供。

## 反馈

- Issues：<https://github.com/Nagisssa/ngs-paint-showcase/issues>
- 国内：Q 群（群号见 B 站视频简介）

提交问题时请附设备型号、Android 版本、应用版本与复现步骤；不要上传不希望公开的画作。

## 许可

Ngs Paint Freeware License 1.1。完整条款见仓库根目录 `LICENSE`；第三方组件声明见 `THIRD-PARTY-NOTICES.md`。
