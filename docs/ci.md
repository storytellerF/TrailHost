# CI 与依赖维护

## 工作流

- [后端](../.github/workflows/ci-backend.yml) 在涉及 `backend/**`
  或工作流本身的 main push 和目标为 main 的 PR 上运行 `cargo test --locked`，
  也支持手动触发。
- [扩展](../.github/workflows/ci-extension.yml) 在涉及 `extension/**`
  且目标为 main 的 PR 上运行单元测试。
- [端到端测试](../.github/workflows/ci-e2e.yml) 在涉及 `extension/**`
  或 `e2e/**` 且目标为 main 的 PR 上构建扩展，验证 fixture 并运行 Playwright。
  单独的诊断工作流见 [测试与诊断](testing.md#收尾诊断与并行评估)。

## 依赖更新

[Dependabot](../.github/dependabot.yml) 分别使用 `docker-compose`
生态更新根目录的 Compose 镜像，使用 `docker` 生态更新 `backend/Dockerfile`。

## CI 缓存

Swatinem/rust-cache 的工作区设置为 `backend -> target`，在仓库根目录运行下方命令可核对
`target_directory` 是否为 `backend/target`：

```bash
cargo metadata --manifest-path backend/Cargo.toml --locked --no-deps --format-version 1
```

main 的后端作业生成 Rust 构建产物和 Testcontainers Docker 镜像缓存，供 PR 恢复。
Rust 缓存键包含 job、工具链、Cargo 清单和锁文件以及相关编译环境。
锁文件变化时可以回退恢复旧依赖，Cargo 仍会编译变化的依赖。工具链变化会生成不同的键，
缓存命中也会执行完整测试。扩展和 E2E 在现有 PR 作业中使用 npm 缓存。

### 缓存验收（上游 issue #27）

配置验证与 GitHub 缓存实测分开进行。本地 `actionlint` 和 Cargo metadata 可以验证
工作流和目录，但不能证明 GitHub 缓存命中或提速。合入后按以下步骤记录运行链接、
提交、runner 镜像和 `rustc -Vv`，避免把工具链或 runner 变化误认为缓存效果：

1. 首次在 main 运行后端工作流，检查 Rust cache 日志没有未知输入警告，路径包含
   `backend/target`，post 步骤成功保存依赖产物。仅没有可兼容缓存恢复时记作冷缓存；
   不为制造冷运行删除共享缓存。
2. 对相同 main 提交重新运行，记录恢复的缓存键、来源和大小，确认依赖编译产物被恢复。
   在一个新的、涉及后端的 PR 中复核恢复 main 缓存；已有 PR 的 merge-ref 命中不能
   单独证明跨 PR 复用。`cache-hit: false` 也可能表示前缀匹配恢复，须结合日志判断。
3. 在后续依赖更新的 PR 中检查锁文件改变后精确键变化、旧缓存可作为回退，且
   `cargo test --locked` 编译新依赖并通过；工具链变化时检查工具链键随之变化。
4. 分别记录冷/热运行的 Rust 缓存恢复与保存耗时、测试步骤耗时、完整 job 耗时，
   Docker 是否命中，以及缓存压缩大小。缓存大小取 action 日志或下方 API 的
   `size_in_bytes`，不能用测试后 target 的磁盘占用代替。
5. 记录新增 main 作业的实际耗时和运行次数；需要计费数据时使用仓库的 Actions
   用量报告，不能将单个测试步骤耗时当作完整新增成本。

```bash
gh workflow run ci-backend.yml --repo storytellerF/TrailHost --ref main
gh run list --repo storytellerF/TrailHost --workflow ci-backend.yml --limit 10
gh run view RUN_ID --repo storytellerF/TrailHost --log
gh api 'repos/storytellerF/TrailHost/actions/caches?ref=refs/heads/main' \
  --jq '.actions_caches[] | {key, ref, size_in_bytes, created_at, last_accessed_at}'
```

历史验收覆盖首次保存、main 热缓存、新 PR 从 main 恢复、锁文件变更后回退以及同一 PR 复跑。
样本受 runner 和编译耗时波动影响。工具链变化的键隔离采用 action 默认行为，未单独实测。
运行链接和完整指标见 [上游 PR #29](https://github.com/storytellerF/TrailHost/pull/29)
和 [当时的开发指南](https://github.com/storytellerF/TrailHost/blob/671374c00f26ca78bcc07a759b290cb15f7dfe86/DEVELOPMENT.md#fork-实测结果2026-10-28)。
