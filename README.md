# dsh-remote-engine

远程电脑的「客户端协议侧」独立包。把插件里与手机无关、启动器侧车可复用的配对、加密传输、选路、本机网页入口、绑定仓库和控制器收在一处，不依赖插件运行时，也不带服务端。

## 安装

```sh
npm install dsh-remote-engine
```

唯一运行时依赖是 `ws@8.23.0`（与插件一致）；其余只用 Node 内建模块。要求 Node 18 及以上。

## 用法

```js
const engine = require('dsh-remote-engine');

const store = engine.createRemoteStore({ file: '/path/to/remote-computers.json' });
const controller = engine.createRemoteController({
  store,
  transport: engine,
  name: 'my-launcher',
  tunnels: null, // 隧道候选由启动器自己接，包内不带 Go 助手
});
```

`transport` 传入实现了 `pairComputer` / `openRemoteStream` / `probeRemote` 的对象；直接传本包即可用内置实现。配对成功后返回的绑定里可能带 `directory`（`baseUrl`、`token`、`historyKey`），供本机零安装的启动器查线路；字段不齐时不会带出。

## 边界

包内只有客户端协议与本机入口，**不含**服务端（宿主、运行时、路由表、桌面壳、隧道助手、本地隧道），也不依赖本机 Go 助手。隧道候选通过 `createRemoteRouter` / `createRemoteController` 的 `tunnels` 参数注入。

## 发布

发布走本仓的 npm trusted publishing（OIDC），由 `.github/workflows/publish.yml` 执行，不在本地手动 publish。

**前置人肉步骤（只做一次）**：在 npmjs.com 的 `dsh-remote-engine` 包设置里登记 GitHub Actions 受信任发布者，仓库填 `WNLUO/dsh-remote-engine`，工作流文件名填 `publish.yml`。登记前发布会因 OIDC 未授权而失败。

发布步骤：

1. 确认 `package.json` 版本已抬到位（例如 `0.1.0`）。
2. 本地跑 `npm install --ignore-scripts --no-audit --no-fund` 和 `npm test`，全绿再打 tag。
3. `git tag engine-v0.1.0 && git push origin engine-v0.1.0`，tag 推送触发发布工作流；工作流先核对 tag 与 `package.json` 版本一致，再安装依赖、跑测试、`npm publish --access public`。
4. 也可在 Actions 页手动触发 `publish.yml`，输入与 `package.json` 一致的版本号（例如 `0.1.0`）。

测试：先在本仓根目录跑 `npm install --ignore-scripts --no-audit --no-fund`，再跑 `node --test test/*.test.cjs`；测试只监听 127.0.0.1。
