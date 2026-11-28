# rsi-data-visual

课程前端编排框架的 Node.js 24 兼容修订，基于 [rsi-flow-visual](https://github.com/ymxiong/rsi-flow-visual) 的 `43b8f53`。入口、组件和编排协议沿用上游。前端 [rsi-data-platform](https://github.com/liutianyu269-cloud/rsi-data-workbench/tree/rsi-data-platform) 通过此分支构建的 `@horsecoder/visual-core` 加载课程框架。三分支的检出命令见[前端 README](https://github.com/liutianyu269-cloud/rsi-data-workbench/tree/rsi-data-platform#启动)。

锁文件中的 `deasync` 更新到 0.1.32，以匹配 Node.js 24。Rollup 的 TypeScript 插件锁定在 0.36.0，解决旧插件加载 `tslib/package.json` 时报错的问题。

## 构建

使用 nvm 选中 Node.js 24 后，在仓库根目录执行：

```powershell
node -v
npx --yes yarn@1.22.22 install --frozen-lockfile --non-interactive
npx --yes yarn@1.22.22 build:lib
```

成功时生成 `dist/index.js`。请将本目录命名为 `rsi-data-visual` 并放在前端的同级目录，随后安装前端依赖。上游组件接口见 [UPSTREAM.md](UPSTREAM.md)。
