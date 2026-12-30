# Prism 官方插件市场（二进制分发仓）

本仓库为 **Prism** 智能家庭影视自动化中枢的官方预编译插件分发市场，仅包含：

- 经过 SHA-256 校验的插件索引清单（`index.json` / `plugins.json` / `bundles.json`）
- GitHub Releases 中的预编译双架构二进制归档（`linux/amd64`、`linux/arm64`）与 `SHA256SUMS.txt`

## 在 Prism 中添加本插件市场

打开 Prism 控制台 → **扩展中心** → **仓库管理** → **添加仓库**，直接填写：

```text
BruceSuen720/prism-plugins-dist
```

本仓库为公开分发仓，**无需填写 GitHub Token**，添加后即可在线安装、查看更新并自动校验 SHA-256 完整性。
