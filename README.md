# ArknightsAma-10Clock

一个基于 Vue 3、Vite 和 Three.js 制作的明日方舟风格 Ama-10 / Kal'tsit 时钟场景。

项目复刻了参考画面中的分层动态时钟效果，包括背景、椅子遮罩、纹理叠层、实时表针、内切扩散圆，以及中央缓慢旋转的青绿色晶体。

## 功能特性

- Vue 3 + Vite 单页应用
- 全屏 Three.js 场景
- 使用椅子 alpha mask 遮罩表盘内容，让表盘看起来位于椅子下方
- 背景图之上的独立纹理层，可调整缩放、旋转、位置、亮度和透明度
- 实时时针、分针、秒针
- GLB 晶体模型
- 自定义青绿色晶体材质，纹理会在特定切面角度下若隐若现
- 四角椭圆暗角模糊效果
- 参考图风格的发光、边线、刻度和动态扩散圆元素

## 说明

本项目在实现过程中使用了 vibe coding 的协作开发方式，部分视觉素材和辅助贴图使用 AI 生成或经过 AI 辅助处理。

## TODO

- 补充剩余纹理
- 添加闪烁青绿色三角矩阵
- 接入 Wallpaper Engine 接口自定义功能

## 开发

安装依赖：

```sh
npm install
```

启动本地开发服务器：

```sh
npm run dev
```

构建生产版本：

```sh
npm run build
```

预览生产构建：

```sh
npm run preview
```

## 资源文件

当前运行时使用的主要资源位于项目根目录：

- `background-clean-4k.png`：清理后的 4K 背景图
- `background-clean-4k-mask-alpha.png`：椅子 alpha 遮罩
- `green crystal 3d model.glb`：中央晶体模型
- `texture.png`：晶体斑驳纹理

`reference-sample/` 目录只作为本地参考素材使用，包含参考视频帧和拆分资源，不是生产运行所必需的内容，因此已加入 `.gitignore`，不建议提交到 GitHub。
