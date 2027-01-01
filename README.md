# 翼龙江湖工具箱 · 插件仓库

本仓库是 **翼龙江湖工具箱** 的功能目录与插件包存放处：

- `catalog.json`：功能目录（宿主 App 拉取）
- `plugins/*.dex`：各工具插件的动态加载包（DEX，由对应插件模块编译打包）

## 功能目录格式（catalog.json）

```json
{
  "schema": 1,
  "hostVersion": "2.4",
  "updated": "2027-01-01",
  "tools": [
    {
      "id": "tomato",
      "name": "番茄混淆还原",
      "subtitle": "小番茄图片混淆 · 还原 / 混淆双向",
      "description": "……",
      "tag": "图片",
      "emoji": "🍅",
      "version": 1,
      "versionName": "1.0.0",
      "entry": "com.yilong.toolbox.plugin.tomato.TomatoPlugin",
      "dexUrl": "plugins/tomato.dex",
      "sizeBytes": 196884,
      "sha256": "……"
    }
  ]
}
```

- `dexUrl` 支持相对路径（相对 `catalog.json` 所在目录解析）或绝对 URL / `file://`
- 宿主下载插件后会校验 `sizeBytes` 与 `sha256`，不一致则拒绝安装
- 插件入口类实现 `com.yilong.toolbox.plugin.ToolPlugin`（可选实现 `ShareHandler` 处理外部分享；可选实现 v2.4 的 `ImmersiveHandler` 请求宿主隐藏标题栏/系统栏进入沉浸式全屏）

## 当前插件

| id | 名称 | 版本 | 说明 |
|---|---|---|---|
| `tomato` | 番茄混淆还原 | 1.0.0 | 小番茄图片混淆还原 / 混淆（同一工具顶部切换方向），批量、多选预览、自定义密钥与次数、旋转 180°、PNG/JPG |
| `gif` | GIF 逐帧播放器 | 1.0.0 | GIF 逐帧播放 / 暂停 / 拖动进度条 / 单帧 PNG 保存 |
| `qr` | 二维码生成解码 | 1.2.0 | 文本/网址生成二维码并保存相册；解码支持**摄像头实时扫码**（CameraX 预览 + ZXing，运行时申请相机权限）或从相册/文件选图识别，结果一键复制（ZXing core 随插件打包进 DEX，宿主无需内置）；v1.2.0 界面按移动端规范适配（安全区/输入法避让/大字号/触摸目标/二维码尺寸自适应） |
| `qrtransfer` | 二维码传输 | 1.1.0 | 多帧二维码传文本 / 文件（≤1MB）：发送端把文本或文件编码成多张二维码循环播放（慢/标准/快三档，可暂停），接收端用摄像头连续扫描还原（分块 + 序号 + 循环补收 + CRC32 校验），文本可复制、文件保存到下载目录；参考 TXQR / QRStream 分块思路（ZXing core 随插件打包进 DEX）；v1.1.0 界面按移动端规范适配（安全区/输入法避让/大字号/触摸目标/二维码尺寸自适应/接收全屏取景） |
| `player` | 视频播放器 | 1.0.0 | 本地通用播放器（libmpv 内核，HDR / Atmos 直通 / 多声道 / 字幕），需宿主 v2.4+ |
| `sudoku` | 数独 | 1.1.0 | 经典 9×9 数独，四档难度、唯一解校验；先选格再按数字、长按数字临时备注、剩余计数、备注/擦除模式、撤销/重做、提示、校验、暂停遮罩、显示答案 |
| `minesweeper` | 扫雷 | 1.0.0 | 经典扫雷，初级/中级/高级/自定义难度，首点安全、长按插旗、chord 快速展开、双指缩放/平移、触觉反馈、计时与存档 |

## 镜像 / 加速

宿主在 `raw.githubusercontent.com` 访问失败时会自动尝试 `gh-proxy.com` 与 `jsDelivr` 镜像。
