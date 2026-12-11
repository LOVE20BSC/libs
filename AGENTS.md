# Agent 指引

- 开始前阅读[仓库 README](README.md)，再检查 `src/` 中受影响的库；当行为跨仓库时，同时检查 `core`、`action` 或 `group-chat` 中的调用方。
- 本仓维护共享 Solidity 基础库。跨仓约定请查阅[规格归属与迁移规则](https://github.com/LOVE20BSC/matt-gov/blob/main/docs/specification-structure.md)和[合约开发规范](https://github.com/LOVE20BSC/matt-gov/blob/main/docs/dev-standards.md)。
- 修改镜像集合或历史记录行为时，同步修改对应实现，并运行 `test/` 中相应的一致性测试。
- 使用 `forge build --force --deny warnings`、`forge lint` 和 `forge test` 验证改动。
