# 测试与诊断

在 [开发指南](../DEVELOPMENT.md) 中可找到后端、扩展和端到端测试的常用命令。

## 端到端测试

Playwright 使用已构建的扩展、合成数据及拦截的 API。每个测试通过
[扩展 fixture](../e2e/fixtures/extension.ts) 创建独立的临时 Chromium profile，
隔离 storage、路由和录像。当前套件使用 Playwright 默认的跨文件并行。

本地和 CI 均生成 HTML 报告，位于 `e2e/playwright-report/`。
CI 失败时上传该报告和 fixture 验收产物。Linux 无显示器时设置 `CI=true`
可启用扩展的 headless 模式，在 PowerShell 用 `$env:CI="true"` 设置。

### 录像生命周期

按 [端到端测试命令](../DEVELOPMENT.md#端到端测试) 安装依赖、构建扩展并安装 Chromium，
再在 `e2e/` 运行：

```bash
npm run test:fixtures
```

验证器启动串行和 2-worker 并行子 runner，检查各测试隔离、失败录像及 trace 附件、
中途关闭页面的录像、HTML 报告中的录像副本和成功用例录像的清理。子 runner 包含预设失败，
验证器成功时退出 0。产物位于 `e2e/test-results/fixture-contract/`。
[常规 E2E 工作流](../.github/workflows/ci-e2e.yml) 也执行该验证。

fixture 先关闭 persistent context，再把失败录像附加到报告或删除成功录像文件。
关闭 context 会断开浏览器连接，此后应直接处理本地文件，因为
`video.delete()` 仍依赖该连接。录像处理错误会使测试失败。

自定义 `PLAYWRIGHT_BROWSERS_PATH` 时应放在 Playwright 会清理的输出目录之外。
如需将浏览器缓存放在工作区内，可在 `e2e/` 用 PowerShell 设置
`$env:PLAYWRIGHT_BROWSERS_PATH="$PWD/.playwright-browsers"`，再运行
`npx playwright install chromium`。该目录已被 Git 忽略。

### 收尾诊断与并行评估

设置 `E2E_DIAGNOSTICS=1` 会在每个用例的输出目录生成 `lifecycle.jsonl`，
记录浏览器启动、context 关闭、录像路径获取、删除及附加的阶段和耗时，排除 URL 和 storage 内容。
如果某阶段只有开始事件，可用它定位阻塞，再结合浏览器日志排查根因。

在 `e2e/` 下可用零重试、显式启用 trace 的方式复测：

```bash
npx playwright test auth-page.spec.ts --workers=1 --retries=0 --trace=on --output=test-results/serial
npx playwright test auth-page.spec.ts --workers=2 --fully-parallel --retries=0 --trace=on --output=test-results/parallel
```

默认的 `on-first-retry` 在零重试时没有 trace。比较性能时关闭 trace 和诊断日志，
固定 worker 上限和构建产物，并对照单文件与完整套件。Linux 下可在 `e2e/` 运行
`python3 scripts/assess_parallel.py`。脚本在预热后交替测量两种调度，
采样 runner 进程树的 RSS，将环境、原始结果和汇总写入
`test-results/parallel-assessment/`。峰值采样可能遗漏瞬时峰值，进程间共享页也可能重复计数。

[Ubuntu 诊断工作流](../.github/workflows/e2e-assessment.yml) 支持手动触发，
也会在诊断分支 `codex/e2e-investigation` push 时触发，生成诊断日志、报告和性能数据。
历史评估中，文件内并行对完整套件的收益有限，已有收尾超时也未能重现，根因仍待确认。
历史数据和环境见 [上游 PR #28](https://github.com/storytellerF/TrailHost/pull/28) 和
[当时的开发指南](https://github.com/storytellerF/TrailHost/blob/bfe1d3fa38d765b19547d6fbd155d34d9ae59823/DEVELOPMENT.md#文件内并行评估上游-issue-19)。

## 扩展主题回归验证

三页共享 `extension/src/theme.css` 的语义配色，通过
`prefers-color-scheme` 自动跟随宿主，无需保存偏好或注册 JavaScript 监听器。

构建扩展后，在 `e2e/` 执行 `npx playwright test theme.spec.ts`。
测试使用独立临时 persistent profile、合成历史记录和拦截的 API；
在真实扩展 URL 上检查浅/深色首开、运行期双向切换、关闭后重新进入，
并读取 computed style、叠加祖先背景后检查文字对比度。
截图和颜色/对比度 JSON 附加到 Playwright HTML 报告。
Linux 无显示器时可使用 `CI=true` 启用现有 headless 扩展模式。

这些媒体查询模拟用例验证浏览器渲染与生命周期，不代表操作系统设置切换的验收。
发布前还应在目标 OS/浏览器上手动切换系统外观，确认三页即时更新。
