# FORK：为什么有这个仓库

这是 [`Tencent/WeKnora`](https://github.com/Tencent/WeKnora) 官方 DSH 插件
`packages/dsh-weknora`（npm：`@wxg-prc-cpg/dsh-weknora`）的**自维护分支**。

维护动机只有一个：**上游的节奏不归我管，而我的部署要按我的节奏走**。需要改一行行为、加一个
配置项、或者适配 DSH 的破坏性变更时，不必等上游合并。

> 只是"查知识库"的话，直接用官方包就够了，不需要这个分支：
> `dsh plugin ... add @wxg-prc-cpg/dsh-weknora`。

## 同步基点

| 项 | 值 |
|---|---|
| 上游仓库 | https://github.com/Tencent/WeKnora |
| 上游路径 | `packages/dsh-weknora` |
| 上游版本 | `0.1.0` |
| 上游 commit | `c3786353b79b0541ebd5c37b40b6fbd905053ef6` |
| 导入日期 | 2026-11-29 |

导入时除下列改动外与上游一致：`package.json` 的包名/作者/仓库地址指向本仓库，
README 顶部加了分支说明。**代码本身未改动。**

## 与上游的差异

每加一处差异，就在这张表里补一行，写清楚"改了哪里、为什么"。这张表就是这个仓库存在的理由，
也是将来回上游提 PR 的素材。

| 文件 | 差异 | 原因 |
|---|---|---|
| `package.json` | 包名 `dsh-weknora-search`，作者/仓库指向本分支 | fork 身份 |
| `cordis.patch.yml` | 插件包名 `name` 改为 `dsh-weknora-search` | 使 dsh 加载本包而非上游包 |
| `test/e2e/run-in-dsh.mjs` | E2E 断言中的包名改为 `dsh-weknora-search` | 与 `package.json` / `cordis.patch.yml` 一致 |
| `README*.md` | 顶部加分支提示，安装与配置示例中的包名指向 `dsh-weknora-search` | 避免读者误以为是官方包或复制错包名 |

<!-- 新差异加在这里 -->

## 如何同步上游

不要把上游目录整块覆盖进来 —— 那会悄无声息地冲掉上面的差异。按 diff 挑：

```bash
# 1) 把上游这个包取到临时目录（稀疏克隆，只拉这一个包）
git clone --depth 1 --filter=blob:none --sparse \
  https://github.com/Tencent/WeKnora.git ../weknora-upstream
git -C ../weknora-upstream sparse-checkout set packages/dsh-weknora

# 2) 看上游到底改了什么
diff -ru ../weknora-upstream/packages/dsh-weknora . \
  --exclude=.git --exclude=node_modules --exclude=dist \
  --exclude=package-lock.json

# 3) 挑需要的改动手工合并（src/ 优先，测试跟着走）
# 4) 更新本文件的「同步基点」和「与上游的差异」两张表
# 5) npm test / npm run typecheck / npm run e2e
```

## 本地配置不要提交

`cordis.patch.yml` 默认读 `WEKNORA_*` 环境变量，这是刻意的。你自己的部署地址和
API Key **留在 profile 的 patch 层**（`$DSH_HOME/profiles/<name>/cordis.patch.yml`），
不要写进这个仓库：

```yaml
# 部署方自己维护，不进版本库
- id: weknora
  name: dsh-weknora-search
  config:
    baseUrl: http://<your-host>/api/v1
    apiKey: !!js process.env.WEKNORA_API_KEY
```

## 发布

发布前请先确认 npm 上 `dsh-weknora-search` 包名未被占用（若已占用可改用带 scope 的包名）。

```bash
npm login                 # 或配 NPM_TOKEN 走 CI
npm publish --access public
# 安装：dsh 插件的安装入口装这个包名即可
```

## 许可与归属

上游为 MIT，fork 必须保留其版权声明。

- `LICENSE` —— 本分支自身的 MIT 许可（Copyright (c) 2026 Yifu）
- `LICENSES/Tencent-WeKnora-LICENSE.txt` —— 上游 Tencent 的 MIT 许可原文，**不要删除**
