# Codex for LoongArch64 ABI 2.0

在 LoongArch64 宿主机上，通过 Docker 容器构建并打包 Codex CLI。

## 使用

```bash
./scripts/run_build.sh 0.163.0
```

## 注意
daemon 需要独立更新：
```bash
/path/to/codex app-server daemon update --from-cli
```
