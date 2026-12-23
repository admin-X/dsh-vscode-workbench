# 本地二次开发说明（0.6.3-fork.1）

本目录基于 MIT 许可的 [tingfeng347/dsh-vscode-workbench](https://github.com/tingfeng347/dsh-vscode-workbench) 0.6.3 源码构建，保留原作者版权与 `LICENSE`。

## 新增功能

### 自动保存

- 在「设置 → 工作台 → 保存」新增「自动保存」开关，默认开启。
- 停止输入约 **800 ms** 后自动保存当前工作台中的已修改文本标签。
- 继续输入会重新计时；保存失败或在等待保存期间继续输入时，不覆盖用户的新内容。
- 自动保存直接保存当前草稿，**不运行格式化**。
- 只处理普通的已加载文本标签；跳过只读引用、diff 虚拟标签、文档预览、图片、二进制与超大文件。

### 保存时自动格式化

- 在「设置 → 工作台 → 保存」新增「保存时自动格式化」开关，默认开启。
- 按 `Ctrl+S` / `⌘S` 手动保存时，先向当前文件已安装的语言服务请求
  `textDocument/formatting`，把返回的编辑应用到 Monaco model，再保存格式化后的文本。
- 支持由语言服务声明的格式化的语言（例如安装 Vue 语言服务后的 `.vue`）。
- 没有已安装的语言服务或格式化能力时，保持原样直接保存。
- 如果格式化请求期间 model 被继续编辑，语言服务返回的过期编辑会被丢弃，绝不会用旧内容覆盖新输入。
- 格式化请求沿用语言服务客户端的超时/错误处理；格式化不可用或失败时仍会保存当前内容。

设置保存在浏览器 `localStorage`：

- `dvw:auto-save`：`on` / `off`
- `dvw:format-on-save`：`on` / `off`

## 改动文件

- `src/client/workbench/Workbench.tsx`
  - 保存偏好、自动保存防抖、手动保存前的格式化调用。
- `src/client/lsp/lsp.ts`
  - `LspConnection.formatDocument` / `LspManager.formatDocument`：调用语言服务格式化并把编辑应用到 Monaco model。
- `src/client/settings/SettingsPanel.tsx`
  - 「保存」设置分区与两个开关。
- `tests/workbench/workbench-reliability.spec.tsx`
  - 自动保存防抖、关闭自动保存、设置开关持久化测试。
- `tests/lsp/lsp-client.spec.ts`
  - 语言服务格式化成功、无格式化能力、格式化期间内容变化的测试。
- `package.json`
  - 版本标记为 `0.6.3-fork.1`，描述标明本地 fork。

## 验证记录

- `tsc --noEmit`：通过。
- 重点回归：`tests/workbench/workbench-reliability.spec.tsx` 与 `tests/lsp/lsp-client.spec.ts`，**129 项通过**。
- 完整测试套件：99 个测试文件通过、**777 项通过**、24 项跳过；唯一失败的是 `tests/host/host.spec.ts` 中创建 Windows 符号链接的用例（当前 Windows 用户没有创建符号链接的权限，`EPERM`），与本次改动无关。
- 构建流程（`tsc -p tsconfig.build.json` + `tsdown`）：生成了新的 `lib/client.js`、`lib/index.js` 等产物。
- 实机验证：打开文本文件输入 ` auto-edited` 后不按 Ctrl+S，等待约 1.8 秒后自动写入磁盘；打开 `.vue` 文件按 Ctrl+S，Vue 语言服务器把 `const message="hello"`、`{{count}}` 等格式化为 `const message = "hello"`、`{{ count }}`；在模板 `{{ count }}` 处按 Ctrl+Space，出现包含 `count`、`greet`、`message` 等符号的语义补全列表。
- 实机设置页已确认「自动保存」「保存时自动格式化」两个开关默认开启。
