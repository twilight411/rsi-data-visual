# RSI 可视化编排框架

基于上游 @horsecoder/visual-core。适配包括 Memory 图的装载、视图快照、父子页面通信和平台首页画布读取。运行时由 [RSI 数据平台](https://github.com/twilight411/rsi-data-platform) 嵌入。

## 构建和查看演示

准备 nvm 管理的 Node.js 24.11.1、pnpm 10.32.1 和 Python 3。从本仓库根目录运行。

```powershell
pnpm.cmd dlx yarn@1.22.22 install --frozen-lockfile --ignore-scripts
pnpm.cmd dlx esbuild@0.25.12 demo/index.tsx --bundle --minify --platform=browser --target=es2020 --loader:.svg=dataurl --loader:.png=dataurl --loader:.jpg=dataurl --outfile=deploy/index.js
(Get-Content demo/index.html -Raw).Replace('./index.tsx', './index.js') | Set-Content deploy/index.html -Encoding utf8
python -m http.server 8090 --bind 127.0.0.1 --directory deploy
```

打开 [本地展示页](http://127.0.0.1:8090/) 查看示例画布。集成到前端时，按平台仓库的启动说明生成首页和 Memory 编辑器的两份入口产物。


## 上游说明

# 本地引用打包产物（dist）

## 1. 构建本项目

在本项目根目录执行：

```bash
yarn install
yarn build
```

修改源码后动态调试可运行 `yarn build:lib --watch`，保持该命令运行即可持续更新 `dist`。

## 2. 在使用方项目添加本地依赖

在使用方项目的 `package.json` 中，将依赖路径设为**本项目根目录**（不是 `dist` 目录）：

```json
{
  "dependencies": {
    "@horsecoder/visual-core": "file:../rsi-flow-visual"
  }
}
```

相对路径从使用方项目目录解析，也可改为本机绝对路径；保存后在使用方项目运行 `yarn install`，代码通过 `import VisualDiagram from '@horsecoder/visual-core'` 引用。动态调试希望改动自动同步时，使用 `yarn link`（先在本项目运行 `yarn link`，再在使用方运行 `yarn link @horsecoder/visual-core`）；使用方还需监听链接包的变化，并确保共用同一份 React。
