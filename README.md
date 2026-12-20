# cc-haha 增强修改版

1. 添加回了经典“暖色”与“暗色”。
2. 已同步上游 v0.9.6。
3. 未完待续。。。

> 基于 [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) v0.9.6 的社区增强构建。
> 不定期更新，只发布经过本机验证的稳定版本。

## 这是什么

「cc-haha 增强修改版」保留上游最新功能，重点做两件事：

1. **稳定性优先**：只挑选验证过的修复与增强，不追上游每一个提交。
2. **保留经典配色**：把 v0.3.2 的「经典暖色」和 v0.4.3 的「经典暗色」移植回 v0.9.6，与现有浅色/深色并存。

> 补一句：这两个颜色不是随便调的。暖色是旧版那种微微发黄的纸感，暗色是近黑底配一点暖金，久看不刺眼。喜欢的话，用就完了。

当前内置主题：

| 主题 | 底色 | 强调色 | 来源 |
| --- | --- | --- | --- |
| 经典暖色 | `#FAF9F5` 暖纸 | 赭红 | v0.3.2 |
| 经典暗色 | `#0E0E0E` 近黑 | 暖金 | v0.4.3 |

## 下载

前往本仓库 **Releases** 页面下载对应平台安装包：

- macOS：`CC-Haha-Enhanced-*-macOS-*.dmg` / `.zip`
- Windows：`CC-Haha-Enhanced-*-Windows-*-Setup.exe`
- Linux：`CC-Haha-Enhanced-*-Linux-*.AppImage` / `.deb`

> 本仓库构建**没有 Apple Developer ID 和 Windows 代码签名证书**。
> - macOS 首次打开：右键 App →「打开」，或执行 `xattr -cr "/Applications/Claude Code Haha.app"`。
> - Windows SmartScreen 提示时选择「更多信息 → 仍要运行」。

## 与上游的关系

- 上游：<https://github.com/NanmiCoder/cc-haha>
- 上游完整说明见 [README.upstream.md](README.upstream.md) / [README.upstream.en.md](README.upstream.en.md)
- 本仓库的全部修改都列在 [MODIFICATIONS.md](MODIFICATIONS.md)
- 许可证与第三方声明沿用上游：[LICENSE](LICENSE)、[NOTICE](NOTICE)、[THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md)

## 自动更新

增强版**默认关闭自动更新**。构建时写入的更新源是本仓库 `kang-zhongguo/cc-haha-enhanced`，不会再指向或拉到上游 Release，因此不会被官方版覆盖主题。建议手动下载新 Release 升级。

升级方式：手动下载本仓库新的 Release，退出 App 后替换安装。旧版本会保留在：

```
~/Library/Application Support/cc-haha-theme-restore/
```

## 本地构建

需要 Bun、Node.js 22 和对应平台的构建工具。

```bash
bun install
cd desktop && bun install --cpu="*"
cd ../adapters && bun install
cd ../mobile && bun install --frozen-lockfile

cd ../desktop
bun run prepare:ripgrep
bun run build:sidecars
bun run build
bun run build:electron
npx electron-builder --mac dmg zip --x64 --publish never
```

macOS 本地无签名构建会做 ad-hoc 签名；其他平台见 `.github/workflows/release-enhanced.yml`。

## 回滚

macOS 一键回滚到安装前版本：

```bash
~/cc-haha-build/install-themes.sh --rollback
```

## 未完待续

- 继续从老版本里捞回好用但被删掉的细节，先验证再合并
- 稳定性修复优先，崩溃和卡顿比新功能重要
- 主题继续打磨：对比度、终端配色、分享图
- Apple Silicon 的 macOS 包等 GitHub runner 稳定后补上
- 等有签名证书后，补上 macOS 公证和 Windows 签名

## 致谢

所有上游作者与贡献者。本项目仅做主题回归与稳定性增强，不主张上游代码版权。
