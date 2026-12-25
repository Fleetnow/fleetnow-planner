# FleetNow Planner · ChatGPT 试用版 1.1.0

**[下载插件 ZIP（无需 GitHub 账号）](https://github.com/Fleetnow/fleetnow-planner/raw/refs/heads/main/FleetNow-Planner-1.1.0.zip)** · [打开 ChatGPT 插件页](https://chatgpt.com/plugins)

在 ChatGPT 查询大多伦多地区（GTA）的配送范围、比较取送时段、查询自己账户的订单进度。可同时比较最多 10 个目的地。此版本只读，连接的是你本人授权的 FleetNow 账户，不是模拟账户。不会创建、修改或取消订单，也不会付款。时段附加费不是运费总价。

## 只想把链接发给自己的 ChatGPT？

复制下面整段到 ChatGPT，让它带你完成安装。普通聊天不能代替你导入文件或授权。若 ChatGPT 无法打开 GitHub，直接按下方步骤操作。

> 请指导我安装 FleetNow Planner 只读插件。安装说明：https://github.com/Fleetnow/fleetnow-planner 。请先给我 ZIP 下载链接和 ChatGPT 插件页链接，然后一步步指导我导入、连接并验证。不要索取密码、验证码或密钥。没有连接成功前不要模拟查询结果。

## 个人安装（电脑网页版）

1. 点击页面顶部「下载插件 ZIP」，保存 **FleetNow-Planner-1.1.0.zip**，不要解压。不要用 GitHub 绿色 Code 菜单的 Download ZIP，那是整个仓库。
2. 登录 [ChatGPT 插件页](https://chatgpt.com/plugins)，选择 **Add ZIP file**（可能在「＋」菜单中），选择刚下载的文件。不要把 ZIP 作为普通聊天附件发送。
3. 检查名称是 **FleetNow Planner**，服务器是 `https://api.fleetnow.ca/planner/mcp`。阅读权限提示并按页面提示上传、安装或连接。如果没有上传选项，见下方。
4. 在 FleetNow 官方页面登录并确认只读授权；有时在第一次查询时才弹出授权。无需填写 API Key。不要把密码、验证码或授权链接发给任何人。
5. 新开对话，输入 **@**，从列表选择 **FleetNow Planner**，然后发送下方第一条消息。只有实际返回已连接才算成功。

### 试用消息

- 请检查我的 FleetNow 连接，只告诉我是否已连接。
- 明天从 L3R 1G6 取货，送到 M1W 1T8，帮我查可用时段，优先推荐当天最早且不加收时段费的组合。
- 请查询我账户下订单【替换成自己的完整单号】的配送状态和计划时间。

## 没有上传按钮或连接失败？

- 先确认使用电脑网页版，且选择了正确的 ChatGPT 工作区。公司账号可能需要管理员开放插件和 MCP 权限。
- 如果允许 **Add custom MCP server**，可改用该选项：名称 FleetNow Planner，服务器地址 `https://api.fleetnow.ca/planner/mcp`，认证 OAuth，选择动态注册（DCR），Client ID 和 Client Secret 留空。阅读提示后创建并连接。两种方式任选一种即可。
- 如果两种入口都没有，请联系工作区管理员。登录成功却查不到订单时，请确认使用的是下单账户。不要在 GitHub 公开提交订单号、地址或账号信息。
- 个人导入的 ZIP 是独立副本，不会自动同步新版。需要更新时请从本页下载新版并按 ChatGPT 的更新提示操作。

## 企业工作区管理员：直接导入 GitHub

在 [OpenAI 管理后台](https://admin.openai.com/) 选择工作区，在 Plugins → Marketplaces 中选择从 GitHub 导入，按提示连接 GitHub。

- Source：`https://github.com/Fleetnow/fleetnow-planner`
- Path：留空
- Branch：`main`（需要固定版本时填写审核过的 commit）

检查导入结果及工具权限，配置对成员的可见性和安装策略。分发插件不会自动授权成员账户，每位成员仍需本人登录 FleetNow。

[OpenAI：插件与 ZIP 安装](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt) · [GitHub 工作区导入](https://help.openai.com/en/articles/20001504-importing-and-syncing-plugin-marketplaces-from-github) · [FleetNow 隐私政策](https://articles.fleetnow.ca/privacy-policy/)
