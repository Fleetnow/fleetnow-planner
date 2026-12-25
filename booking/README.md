# FleetNow Booking · GTA 交易版 1.0.0

与只读的 FleetNow Planner 分开安装。连接的是你的真实 FleetNow 账户。确认提交会创建真实订单或修改符合条件的订单；请勿用真实提交测试。付款由本人在 FleetNow Lite 完成，聊天中不收银行卡、验证码、密码或密钥。

## ChatGPT 客户试用

1. [下载 ChatGPT 安装包](https://github.com/Fleetnow/fleetnow-planner/raw/refs/heads/main/booking/FleetNow-Booking-chatgpt-1.0.0.zip)，无需解压。不要下载整个仓库。
2. 在支持导入的 [ChatGPT 插件页](https://chatgpt.com/plugins) 选择 Add ZIP file，导入并选择 FleetNow Booking。若仅支持自定义 MCP，服务器填 https://api.fleetnow.ca/mcp ，选择 OAuth 动态注册。无导入权限时请咨询工作区管理员。
3. 确认是交易版而非 Planner，使用自己的 FleetNow 账户登录并审核授权。切勿把授权链接或验证码发给他人。
4. 新对话选择 FleetNow Booking，先试：**检查连接，明天从 L3R 1G6 送到 M1W 1T8，推荐无时段附加费的最早组合，列出缺失信息。不要提交订单。**
5. 报价后核对地址、取送日期和时段、数量、附加费、折扣与总额。需要发货时才确认。下单后用同一账户打开返回的 Lite 付款链接，付款后请助手核实状态并提供打印链接。超时先查单，不要反复提交。

批量：上传客户端能读取的表格，每行一个目的地，先核对行数和识别结果。加单请提供原订单号，先查是否可加。修改联系人、地址或时间请提供完整订单号，先预览再确认；不符合条件或需重新计价时请回 Lite。请勿在 GitHub 留下个人或订单数据。

## 豆包 · 联调包，尚未开放正式授权

[下载豆包联调包](https://github.com/Fleetnow/fleetnow-planner/raw/refs/heads/main/booking/FleetNow-Booking-doubao-1.0.0.zip)。供开发联调，请勿作为已上线版本分发。使用支持完整插件导入的豆包开发环境，导入包含 plugin.json、mcp.json 和 skills 的 ZIP。仅上传 SKILL.md 不会连接账户。待正式 OAuth 回调核验、服务端启用和真机验证后才能使用。不要手工填写 Token。

[豆包官方 MCP 配置](https://open.doubao.com/document/plugin-docs-center/02-mcp/01-mcp-server/configuration-and-examples) · [原只读 Planner](../README.md)
