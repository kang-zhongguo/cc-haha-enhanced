# 修改说明（相对上游 v0.9.6）

上游基线：`NanmiCoder/cc-haha` tag `v0.9.6`。

本文件列出增强修改版相对上游的全部改动。所有改动均为本仓库维护者添加，按上游许可证发布；未修改的文件保持上游原样。原始主题补丁见 [`patches/classic-themes.patch`](patches/classic-themes.patch)。

## 1. 恢复经典主题

新增两个主题模式：

- `light` — 经典暖色（v0.3.2：暖纸底、赭红强调色）
- `dark-warm` — 经典暗色（v0.4.3：近黑底、暖金强调色）

涉及文件：

| 文件 | 修改 |
| --- | --- |
| `desktop/index.html` | 启动前内联主题脚本识别 `light` / `dark-warm`，避免白屏闪烁 |
| `desktop/src/theme/globals.css` | 新增两套主题 CSS 变量与组件配色（含上游新增的 `--cc-mg` 合并状态色） |
| `desktop/src/types/settings.ts` | 主题枚举、默认值、旧主题迁移 |
| `desktop/src/theme/systemAppearance.ts` | 深色判定包含 `dark-warm` |
| `desktop/src/pages/settings/GeneralSettings.tsx` | 设置页显示四个主题卡片，并纳入设置搜索 |
| `desktop/src/pages/settings/H5GeneralSettings.tsx` | 手机 H5 外观下拉框包含四个主题 |
| `desktop/src/dev/ComponentGallery.tsx` | 组件预览支持新主题 |
| `desktop/src/features/tokenUsage/ShareImageDialog.tsx` | 分享图配色适配新主题 |
| `desktop/src/i18n/locales/{zh,zh-TW,en,jp,kr}.ts` | 主题名称与说明文案 |
| `desktop/src/stores/uiStore.test.ts` | 主题单测更新 |
| `desktop/src/lib/persistenceMigrations.test.ts` | 旧主题迁移单测更新 |
| `desktop/src/theme/{bootstrapScript,contrast,globals,systemAppearance}.test.ts` | 主题、对比度、启动脚本测试 |
| `desktop/src/features/tokenUsage/ShareImageDialog.test.tsx` | 分享图测试 |
| `desktop/src/__tests__/generalSettings.test.tsx` | 设置页主题卡片单测 |

旧主题迁移规则：`paper` / `warm-classic` → `light`；`celadon` → `white`；`ink-blue` / `neutral-dark` → `dark`。（`light` 现在是正式主题名，不再迁移。）

## 2. 构建与发布

| 文件 | 修改 |
| --- | --- |
| `desktop/package.json` | 版本改为 `0.9.6-enhanced.1`；产物名前缀改为 `CC-Haha-Enhanced`；关闭公证；publish 指向本仓库 `kang-zhongguo/cc-haha-enhanced`，不再写入上游更新源 |
| `desktop/src/stores/settingsStore.ts` | 默认关闭自动更新，避免被上游 Release 覆盖 |
| `.github/workflows/release-enhanced.yml` | 新增：macOS/Windows/Linux 无签名构建与 Release 上传；macOS 复用上游 `v0.9.6` 已签名的 cu-helper |
| `desktop/scripts/build-sidecars.ts` | 支持 `CC_HAHA_SKIP_CU_HELPER_BUILD=1`，无证书构建时跳过需要稳定身份的 cu-helper Swift 重建 |
| `README.md` | 新增增强版说明；上游 README 保留为 `README.upstream.md` / `README.upstream.en.md` |
| `MODIFICATIONS.md` | 本文件 |
| `patches/classic-themes.patch` | 经典主题补丁原件，便于审阅和上游合并 |

## 3. 明确未做的事

- 没有移植 v0.3.2 的整体界面或功能，仅移植主题。
- 没有修改上游 `appId`、`productName`、用户数据目录，因此可与官方版共用会话数据。
- 没有内置任何遥测或额外网络请求。

## 4. 复现补丁

```bash
git clone --branch v0.9.6 https://github.com/NanmiCoder/cc-haha.git
cd cc-haha
git apply /path/to/patches/classic-themes.patch
```
