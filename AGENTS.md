# GitOps Vault 项目记忆

本仓库维护 gitops-vault 的 Go CLI 和发布构建。用法、配置、测试和发布相关文档从 [README](README.md) 查找。修改代码后在仓库根目录运行 `make test`，需要构建时按 [Makefile](Makefile) 的 `build` 入口执行。

开发和测试使用临时目录与测试数据。真实私钥、凭据和解密产物保留在原有受控位置。部署方的 Kubernetes 配置在 [GitOps](../gitops/AGENTS.md) 中维护。
