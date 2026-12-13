# cumulo-util

Small, protocol-independent helpers shared by Cumulo applications.

## 0.0.65 候选：使用者需要注意

配套 Calcit / `@calcit/procs` 0.61.0 和正式 JS-FFI 0.2.37。公开 API、生命周期和存储协议保持；下游需等正式标签发布后统一依赖并重新生成 JS。既有本地 EDN 文件路径限制仍见 #48。

## 0.0.60 候选：使用者需要注意

配套 Calcit / `@calcit/procs` 0.57.0 和正式 JS-FFI 0.2.34。公开 API、生命周期和存储协议保持；下游需等正式标签发布后统一依赖并重新生成 JS。既有本地 EDN 文件路径限制仍见 #48。

## 0.0.58 候选：使用者需要注意

配套 Calcit / `@calcit/procs` 0.53.0 和正式 JS-FFI 0.2.31。公开 API、生命周期和存储协议保持；下游需在正式标签发布后统一依赖并重新生成 JS。既有本地 EDN 文件路径限制仍见 #48。

## 0.0.57：使用者需要注意

配套 Calcit / `@calcit/procs` 0.52.0 和正式 JS-FFI 0.2.29。公开 API、生命周期和存储协议保持；下游需在正式标签发布后统一依赖并重新生成 JS。既有本地 EDN 文件路径限制仍见 #48。

## 0.0.55：使用者需要注意

配套 Calcit / `@calcit/procs` 0.49.0 与正式 JS-FFI 0.2.27；已发布 0.0.53 仍配对 0.46.0 / JS-FFI 0.2.26。`page-online?` 已迁移为通过 `try-decode-map-as` 校验 `navigator.onLine` 布尔值，消除运行时 `bool?` 类型谓词；公开 API、生命周期和存储协议保持不变。下游需统一依赖并重新生成 JS，正式标签发布后再升级。

## 0.0.50：使用者需要注意

JS-FFI 对齐 0.2.23，Calcit 保持 0.44.0；下游需统一依赖并重新生成 JS。公开 API、生命周期和存储协议不变，请在正式标签发布后升级。

## 0.0.49：使用者需要注意

JS-FFI 对齐正式 0.2.22，Calcit 保持 0.44.0；下游需统一依赖并重新生成 JS。公开 API、生命周期和存储协议不变，正式标签发布前为候选。

## 0.0.48：使用者需要注意

JS-FFI 对齐正式 0.2.21，Calcit 继续使用 0.44.0；下游需统一依赖并重新生成 JS。公开 API、生命周期和存储协议不变。

## 0.0.47：使用者需要注意

JS-FFI 对齐正式 0.2.20，Calcit 继续使用 0.44.0；下游需统一依赖并重新生成 JS。公开 API、生命周期和存储协议不变。

## 0.0.46：使用者需要注意

JS-FFI 对齐正式 0.2.19，Calcit 继续使用 0.44.0；下游需统一依赖并重新生成 JS。公开 API、生命周期和存储协议不变。

## 0.0.45：使用者需要注意

候选版本将 Calcit 与 `@calcit/procs` 配对升级为正式 0.44.0，下游需重新安装依赖并生成 JS。
现有公开 API、生命周期与存储协议保持不变；请在正式标签发布后升级。

## 0.0.44：使用者需要注意

JS-FFI 更新到正式 **0.2.18**；下游使用 Caps strict 时需对齐依赖并重新生成 JS。
Calcit 保持 0.43.0，公开 API、生命周期和存储协议不变。

## 0.0.43：使用者需要注意

CLI 与 `@calcit/procs` 同步正式 **0.43.0**，JS-FFI 对齐正式 **0.2.16**。
下游需统一精确依赖图并重新生成 JS；调度状态、生命周期与存储协议保持原样。
`merge-local-edn!` 接收调用方的 `Map K V`，合并任意应用存档后仍返回异构 Map。
备份路径的独立 ESM 限制仍按 issue48 保留，不在工具链迁移中改变目录合同。
本轮精确验证结果见 PR；原工作流只测试和构建，不部署或发布 npm。
消费者检查使用正式 WS-EDN `0.2.0` 的源码夹具，覆盖浏览器和 Node 入口。

## 0.0.38 历史配对

候选 `0.0.38` 将 JS-FFI 精确依赖更新为正式 `0.2.10`，解除与现代 Respo/UI
消费者依赖图的冲突。CLI / `@calcit/procs` 继续配对正式 `0.34.2`。
使用者需等正式 Git tag 发布后同步完整版本图，不以 main/hash 或关闭 Caps strict 代替。

本轮不改 Snapshot、公开 schema、函数体、生命周期或存储协议；
`merge-local-edn!` 继续接受真实异构 Map，`write-mildly!` 继续返回 Unit。
原完整 strict、分入口公开检查、生命周期/内存存储/调度测试、WS-EDN 消费者 fixture、
文档和构建全部保留。精确验证结果以本 PR 和 CI 为准，不沿用旧版本通过数字。
本地 Caps strict/toolchain、immutable、完整 strict（diagnostics=[]）、browser 8 / node 30
个公开定义检查、原生命周期/内存存储/实时调度断言、文档和构建已通过。
Snapshot 与本次 base 逐字节相同；原 WS-EDN 消费者 fixture 等待精确提交 CI 复核。
原工作流只执行测试与构建，不部署服务或发布 npm。

`get-backup-path!` 在独立 ESM 下仍依赖未定义的 `__dirname`，其目录归属合同见
[issue48](https://github.com/Cumulo/cumulo-util.calcit/issues/48)。该已知限制尚未修复；
不能把 strict/codegen 通过作为该路径可部署的证据，也不能在迁移中默默改成 cwd。

## Browser lifecycle

```cirru.no-run
ns app.client $ :require $ cumulo-util.activity :refer (watch-browser-lifecycle!)

defn start-browser-sync! () $ watch-browser-lifecycle!
  fn (signal)
    match signal
      :visible $ println "|Send an active/snapshot request"
      :hidden $ println "|Mark this client idle"
      :online $ println "|Retry only if local retry state permits it"
      :offline $ println "|Pause outbound attempts"
      :touch $ println "|Refresh active client intent"
      :heartbeat $ println "|Refresh the active lease"
      _ $ println "|Unknown browser signal:" signal
  , (Option :some 3000)
```

`watch-browser-lifecycle!` immediately reports visibility and the browser online
hint, reports later transitions and throttled focus/resume touches, and emits
heartbeats only while the document is visible. It returns one cleanup function for
all listeners and timers. The online hint is not socket health. Transport messages,
reconnect policy, revision tracking, and snapshot/diff decisions intentionally stay
in the application.

Compatibility APIs remain available:

```cirru.no-check
cumulo-util.activity/page-visible?

cumulo-util.activity/page-online?

cumulo-util.activity/watch-page-activity! $ fn $ signal

cumulo-util.core/on-page-touch $ fn $

cumulo-util.core/visibility-heartbeat
  fn () $ println |heartbeat
  Option :some 3000
```

See [Browser lifecycle design](docs/browser-lifecycle.md) for integration and
server-side policy guidance.

See [Real-time scheduling primitives](docs/realtime-primitives.md) for
deterministic retry backoff, heartbeat leases, and one-timer coalescing state.

See [Durable file storage helpers](docs/file-storage.md) for atomic persistence,
Cirru EDN round-trip checks, and storage-boundary rules.

## Node.js file helpers

```cirru.no-check
cumulo-util.file/sh! |pwd

cumulo-util.file/write-mildly! path content

cumulo-util.file/get-backup-path!

cumulo-util.file/merge-local-edn! base filepath $ Option :some $ fn (found?) (println found?)
```

有明确键值类型的存档可使用 `merge-local-edn-with!`。文件存在时，解码器接收原始文本，返回与基础 Map 同类型的值。文件缺失时直接返回基础 Map。

```cirru.no-check
cumulo-util.file/merge-local-edn-with! defaults filepath None $ fn (text)
  hint-fn $ Fn String (-> (Map Tag Number))
  decode-map-as (parse-cirru-edn text) (Map Tag Number)
```

## 开发与验证

使用 Caps `0.1.1`、Node.js 24、Yarn `4.18.0`，CLI/runtime 与依赖图见开头和
`deps.cirru`。Yarn 的新包安装隔离期保持一小时，不新增逐包豁免。
浏览器生命周期使用 JS FFI 的数字 timer 合同；Node 文件适配器仅在 node 入口检查。
无新增强转、断言、预算、测试框架、编译器规则或验证脚本。

```bash
corepack enable
corepack prepare yarn@4.18.0 --activate
caps --version # must report caps 0.1.1
caps --strict --ci
yarn install --immutable
caps verify --toolchain
yarn watch-page   # terminal 1
yarn dev          # terminal 2
```

验证命令：

```bash
calcit calcit.cirru edit format
git diff --exit-code -- calcit.cirru
calcit calcit.cirru --check-only
calcit calcit.cirru --entry server --check-only
calcit fix --workflow strict --verify
calcit calcit.cirru --deny-migration-warnings --check-only --ns cumulo-util.activity --ns cumulo-util.core --ns cumulo-util.client --summary-only
calcit calcit.cirru --entry server --deny-migration-warnings --check-only --ns cumulo-util.app --ns cumulo-util.file --ns cumulo-util.realtime --summary-only
calcit calcit.cirru analyze weak-types --only coverage --summary-only
calcit calcit.cirru analyze weak-types --only deprecated-call
calcit docs check-md README.md --dep ./ --failures-only
calcit calcit.cirru js
calcit calcit.cirru --entry server js
yarn build
yarn test
```

浏览器生命周期 helper 使用 js-ffi 的数字 timer 合同，不依赖 Lilac。Node 入口通过同一模块加载 typed Node 文件适配器；它不会执行浏览器 lifecycle helper。两个入口分别验证和生成 JS。

六个项目命名空间按实际 browser/node 目标完整检查；不要在 browser 入口使用
`--all-defs`，它会错误地把 Node 专属文件适配器也交给 browser 目标。

模块和 js-ffi 使用精确正式 tag，不使用 main/hash。下游应在 cumulo-util 新标签发布后，再一起同步请求同一 JS-FFI 版本的依赖图，不能只改根依赖或关闭 strict。

CI 复用已发布正式 WS-EDN `0.3.6` 的源码作独立消费者回归：使用本模块已验证的
宿主 manifest、lock、runtime 和隔离模块视图，保留 browser/node 目标、完整 strict、
原 unit 测试及两入口 JS codegen。消费者先通过官方 format 规范化类型表示，
以规范化后的 Snapshot 为检查基准，后续检查/codegen 不得改动它；仅隔离夹具变换，
不修改已发布 tag。
这是源码兼容性 fixture，不等于 WS-EDN 自身 npm 发布图、JS 宿主/网络测试或真实
浏览器已验收。这里检查真实源码与本模块的兼容性，不修改其发布标签、上游仓库源码或独立 npm 图。
候选覆盖的审计支持另见 [Caps #15](https://github.com/calcit-lang/caps/issues/15)。

### 已有接口与边界

browser/node 入口显式区分，原两入口预处理、代码生成、Vite 构建、生命周期清理、
存储 Map/缺失值/回调和调度原语回归保留。当前提交的精确验证范围以 PR 为准，
不把旧版本检查数字当作本次验收。
`merge-local-edn!` 使用 `Map EdnValue EdnValue` 边界（键与值均为 `EdnValue`），不替应用定义业务数据模型；读取后必须
解码为 Map。缺失文件原样返回 base，存在时后读数据覆盖同键值；非 Map 数据报错。
若调用方需要合并具象类型的 Map（例如 `Map Tag Number`），请使用 `merge-local-edn-with!` 并提供自定义的 `decode-text` 解码器。
第三参数现在是 `Option<Fn(Bool) -> R>`，回调返回值仍忽略；省略或传 `Option :none`
表示无回调，旧裸函数/nil 调用必须迁移。此接口已包含在 `0.0.24` 发布版本中。
原 Node 测试入口同时检查这些存储行为，使用内存 fs fixture，不实际读写文件。
未执行 shell 命令助手或业务服务入口。严格检查是正确性门禁，`weak-types` 提供
覆盖率和旧 API 诊断；不通过预算例外掩盖存储边界。

Date 取值和命令输出通过正式 0.28 已支持的模块内 JS 适配器表达：
保留本地月/日、单次 `execSync`、默认 Buffer UTF-8 解码及异常对象，不增加
unchecked 强转。适配器的 String schema 是宿主接口声明，不是编译器对 JS 的证明。
历史上曾通过生成代码内存探针检查这些行为；当前原 CI 的持久 fixture 覆盖生命周期、
存储 Map/缺失值/回调及调度原语，不能冒充真实 shell、路径或文件写入的验收。
`get-backup-path!` 仍保留原宿主 `__dirname` 约定，未声称独立 ESM 部署已验收。
这些适配器沿用既有宿主合同，当前升级保持相同调用与求值行为。`write-mildly!` 的 Unit 返回与 `Map EdnValue EdnValue` 存储边界按现有真实合同保留；本轮精确结果以PR为准，不将历史计数当作本轮验收。

备份路径的独立 ESM 限制见开头 issue48。此迁移不执行真实 shell 或文件写入，
不新增永久脚本、权限豁免或编译器规则；宿主夹具的通过不替代业务部署验收。

## License

MIT
