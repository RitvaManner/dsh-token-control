# dsh-token-control v0.2.1

**English** — Compatibility release for DeepSeek Harness 0.4.0. DSH 0.4.0-alpha.2 moved the Cordis timer service key from `timer` to `std:timer`; the plugin no longer names the old key in `inject`, so it activates on both generations.

---

## 这个版本做了什么

DSH 0.4.0-alpha.2 把 Cordis 的 timer 服务键从 `timer` 移到 `std:timer`。0.2.0 的 `inject` 清单里有 `timer`，于是在 0.4.0 上插件永远停在 `pending`，读数带不出现、余额接口也 404/401。

0.2.1 改为：

- `inject` 里不再写死 timer 键；
- `apply` 运行时按 `std:timer` → `timer` 的顺序取服务，两代 DSH 都能用；
- 服务都取不到时抛出明确错误，而不是静默挂起。

## 升级说明

- 只影响 Host 侧入口 `src/host/index.js`，Client bundle、ViewModel、路由、配置项均未改。
- 直接安装 0.2.1 即可；0.2.0 的 DSH 要求 `>= 0.2.0` 不变。
- 最小 DSH 版本说明仍见 README 的 Security 段（CVE-2026-82533 修复线是 `0.1.2-alpha.1`）。

## 本版验证

- 57 条单元断言全通过，`node scripts/check.mjs` 通过。
- desktop profile（DSH 0.4.0-rc.1）：插件行 `fiberPhase` 从 `pending` 变为 `active`，界面读数带恢复显示（本轮 token、¥0.0436、余额 ¥8.44）。
