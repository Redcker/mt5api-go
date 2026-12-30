# v0.2.0 — Go module migration / Go 模块迁移

The module moved from the Caedrin account to `github.com/Redcker/mt5api-go`. The Go package name remains `mt5`. This release changes the module path, examples and documentation. The client implementation is unchanged.

模块已从 Caedrin 账号迁移至 `github.com/Redcker/mt5api-go`。Go 包名仍为 `mt5`。本次更新仅涉及模块路径、示例和文档，客户端实现未变。

## New projects / 新项目

```sh
go get github.com/Redcker/mt5api-go@latest
```

## Existing projects / 已有项目

If you keep the old import path, pin **v0.1.0**. Using `@latest` on that path can cause a module path mismatch. To upgrade, change every import of this module to the path below, update any matching `replace` directives, then run the commands from your project root.

继续使用旧路径的项目请固定在 **v0.1.0**。旧路径使用 `@latest` 可能导致模块路径不匹配。升级时，请先将项目中该模块的所有导入改为下面的新路径，同步调整相关的 `replace` 配置，再在项目根目录执行以下命令。

```go
import "github.com/Redcker/mt5api-go"
```

```sh
go get github.com/Redcker/mt5api-go@v0.2.0
go mod tidy
go test ./...
```
