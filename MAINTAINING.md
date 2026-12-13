# 维护者说明

面向仓库维护者；使用者看 [README.md](README.md)。

## 推送白名单

`.githooks/pre-push` 只放行这些路径，其余改动会被拒绝：

```
package.json  README.md  LICENSE  cordis.patch.yml  .gitignore  MAINTAINING.md  CHANGELOG.md  lib/  test/  .githooks/  .github/
```

克隆后执行一次：

```bash
git config core.hooksPath .githooks
```

确需推送白名单外的文件（例如新增文档）时，先把它加进钩子的 `allow` 正则，或用一次性的
`PUSH_WHITELIST_ALLOW=1 git push` 绕过。

## 发版

1. 改 `package.json` 的 `version`，跑全部测试：`node test/resolver.mjs && node test/smoke.mjs && node test/start-failure.mjs`。
2. `npm publish`，然后 `npm pack` 并把产物命名为 `dsh-rea-dispatcher.tgz`（Release 资产名固定不带版本号，市场的 `tarball` 链接依赖它）。
3. 建 Release：`gh release create v<version> dsh-rea-dispatcher.tgz --title "v<version>" --notes "…"`，正文只写行为变化，不写流水账。
4. 本机装的是发布资产，改了代码要发版后 `plugin_manager remove_bundle` → `install_bundle` 才会生效；临时联调可把 profile 依赖改成 `link:F:/DSH/dsh-rea-dispatcher`。

## 文档分工

- README：使用者要的安装、用法、配置、边界、排错。
- MAINTAINING.md：推送白名单、发版步骤。
- CHANGELOG.md：版本行为变化，与 Release 正文同一口径。
