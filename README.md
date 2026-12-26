# Shoplazza 纯扩展应用模版

纯扩展应用（extension-only app）只包含扩展，不需要应用服务器：没有 `app_url` / `redirect_url`，安装时不走 OAuth，也不读写店铺数据。适合结账扩展、购后页、主题扩展、function 这类只在店铺前台运行的功能。

需要读写店铺数据（订单、商品、客户等）时，请改用带服务器的应用：`shoplazza app init`。

## Quick start

### Prerequisites

1. [Node.js](https://nodejs.org/en/download/) 14.14.0 or higher
2. [Shoplazza 合作伙伴帐户](https://www.shoplazza.dev/reference/1create-a-developer-platform-login-account-and-register-as-a-partner)和一家开发店
3. [Shoplazza CLI](https://www.shoplazza.dev/docs/overview-3)

### 开发流程

```bash
shoplazza auth login
shoplazza app init --type extension-only      # 创建纯扩展应用和本项目
cd <app-name>
shoplazza app extension create                # 添加扩展：checkout / checkout_post_purchase / theme / function
shoplazza app dev                             # 推送到开发店调试，开发店自动装上应用
shoplazza app deploy                          # 发布版本
```

发布后，在合作伙伴后台的应用详情里打开「安装链接」，填入商家店铺域名，每家店会生成一个专属安装链接，发给对应商家即可安装。纯扩展应用不在应用市场（App Store）展示。

## 目录结构

```
shoplazza.app.toml   应用配置（client_id、partner_id、应用名称）
extensions/          扩展目录，每个扩展一个子目录
```

## Resources

- [Shoplazza CLI](https://www.shoplazza.dev/docs/overview-3)
- [How to create an app](https://www.shoplazza.dev/reference/overview-23)
