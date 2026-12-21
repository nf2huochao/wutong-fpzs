<p align="right"><a href="USER-GUIDE.md"><img src="../assets/chinese.svg" height="34" alt="Simplified Chinese guide"></a></p>

# Wutong Trade Assistant · Illustrated listing guide

[Mac quick start (English PDF)](Wutong-Listing-Center-V0.3.5-Mac-Guide-en.pdf) · [Windows guide (V0.3.7, Chinese PDF)](Wutong-Listing-Center-V0.3.7-Guide-zh.pdf)

[Back to the product overview](../README.en.md) | [Downloads and releases](https://github.com/nf2huochao/wutong-fpzs/releases)

This guide follows the practical listing workflow in Windows V0.3.9 / Mac V0.3.9. The application currently uses a Simplified Chinese interface; key on-screen labels are included below. Screenshots show the actual software with isolated demonstration products, accounts, stores and statistics. Sample links and identifiers are illustrative; use only your own authorized product information. The Windows PDF includes a V0.3.7 update page. See this online guide for the latest changes. Screenshots and the Mac PDF show V0.3.5.

![End-to-end workflow](../assets/posters/flow-en.png)

## 01. Install and sign in

### Mac public beta

> **Mac public beta** requires Apple silicon and macOS 15 or later. Intel Macs are unsupported. The app has an ad hoc signature only, with no Apple Developer ID signature or notarization. If macOS blocks it, stop installation, keep security protections enabled and see [Apple guidance](https://support.apple.com/en-us/102445).

1. Check your chip and macOS version under About This Mac. Download the [Mac disk image (DMG)](https://github.com/nf2huochao/wutong-fpzs/releases/download/V0.3.9-b0013/Wutong-0.3.9-macOS-arm64-beta.dmg).
2. Open the DMG and drag Wutong.app to Applications. Once copying finishes, eject the disk image and open Wutong from Applications.
3. Wutong opens Home in a local browser. To reopen it, choose 打开首页 from the Wutong menu bar icon. Use Chrome or Edge for the collector. Try one product before starting a batch.

Your account, plan and credits work on both platforms. Product files stay on each computer. To move them, back up first, then use 导入数据 (Import Data) on the new computer and check the results.

**Another browser needs pairing?** Select 配对其他浏览器 (Pair Another Browser) from the Windows tray or Mac menu bar and follow the prompts in a trusted browser on this computer. Keep the one-time link private. The 1688 extension uses its own pairing code from Home.

### Windows stable

Download the [64-bit Windows installer](https://github.com/nf2huochao/wutong-fpzs/releases/download/V0.3.9-b0013/wutong-setup-V0.3.9-b0013.exe) from the [official release](https://github.com/nf2huochao/wutong-fpzs/releases/tag/V0.3.9-b0013). Save your work and exit any previous version before upgrading. Choose separate folders for the app and your data. To move existing data, export a backup first and select the new data folder in the wizard. Setup copies and checks your files and keeps a backup on the original drive. You can create a desktop shortcut and launch Wutong when setup finishes.

### Sign in on either platform

1. On Home (`首页`), review connection indicators and the onboarding guide. Each of the ten workflow steps opens a guide. Current announcements appear above the guide. Select the close button on the right to dismiss one.
2. Open Account & Plans (`账户与套餐`) from the lower-left account entry or Home. Select Email Login (`邮箱登录`). The early-bird poster comes with the app and can be viewed offline. Close it in the upper right or press Esc. It appears at most once per app session. Contact support to confirm eligibility and check the order amount before paying.
3. Enter an email address you control, read and confirm the Terms of Service and Privacy Policy, and select Get Verification Code (`获取验证码`). Enter the six-digit code from your mailbox and confirm. Never share the code with anyone.
4. Confirm that your account is signed in. To switch accounts, use `切换账号` and select a saved email. Choose Add Account (`新增账号`) to open email verification for a different account.

![Home and onboarding](../assets/screenshots/home.png)

![Email sign-in dialog](../assets/screenshots/email-login.png)

![Switch account dialog](../assets/screenshots/switch-account.png)

**Ready when:** the account page shows a signed-in account. New collection and AI processing require sign-in.

## 02. Claim trial or purchase a plan

Open Account & Plans. Eligible accounts can claim 10 free credits once, with up to five per store and one month of validity. Paid Basic, Standard, Credit Pack, Six-Month Unlimited and Custom plans are available according to current conditions.

![Account and plan overview](../assets/screenshots/account.png)

![Six plan types](../assets/screenshots/account-plans.png)

1. Choose the plan and review the actual quote, benefits, validity and refund rules. Credit packs are purchased in units of 50 credits.
2. Before creating an order, review the terms and disclaimer and confirm the specific purchase. A changed quantity or amount requires reconfirmation; replacing an existing Standard plan requires an additional confirmation when applicable.
3. Create a manual-payment order, contact the official support channel with its order number, and verify the exact payment information before making your own payment. Do not pay an unverified recipient.
4. The administrator activates rights after confirming receipt. Check My Orders (`我的订单`). Unpaid valid orders may be cancelled; for a paid or unclear order, check its status or contact support instead of paying twice.

![Quote and agreement confirmation before placing an order](../assets/screenshots/payment-order.png)

Software charges do not include AI fees. Listing credits are deducted on successful platform acceptance, not merely a failed submission. Corrections made via Published Products to items previously published by this app use no further listing credit. Refunds of eligible unused Basic credits and upgrades use the actual paid amount under the displayed rules.

**Ready when:** the account shows an available trial or the purchased rights.

Account & Plans initially displays locally cached information. Use Refresh Status for current prices and entitlements. If a pending order and the current price differ, you may continue with the old amount or confirm cancellation and create a new order. For the Custom plan, open and confirm its separate service agreement.

## 03. Install the collector extension

> **Update both the desktop app and the [1688 collector](https://github.com/nf2huochao/wutong-fpzs/releases/download/V0.3.9-b0013/wutong-1688-V0.3.9.zip) to V0.3.9.** Extract the ZIP into the existing extension folder, replacing matching files to preserve pairing. Reload the extension in Chrome or Edge, refresh the workspace and 1688 tabs.

Open the 1688 extension installation guide on Home (`扩展安装指南`).

![Actual extension guide](../assets/screenshots/extension-guide.png)

1. Save the complete extension folder to the desktop (`一键保存到桌面文件夹`), or download and extract the ZIP. Keep the folder containing `manifest.json`.
2. Open `chrome://extensions` in Chrome or `edge://extensions` in Edge. Turn on Developer mode and select Load unpacked. Select the extension folder.
3. Keep Wutong running and sign in. Use the in-app guide to copy the collector pairing code and confirm pairing in the browser extension. Do not share it.
4. Sign in to 1688 in the same browser and open an authorized product detail page. Pin the collector to the toolbar if convenient.

**Ready when:** Home shows the collector extension as connected. If not, verify installation, pairing, sign-in and the browser being used.

For this release, check that only one collector is enabled and that its version is 0.3.9.

On a signed-in 1688 product detail page, click **添加采集** to add the link to the current batch. Drag the round Wutong mark to move the control. Its badge shows the number of links in that batch; adding the same link again does not increase it.

## 04. Connect an Alibaba.com store

Wutong publishes through approved Alibaba.com application interfaces. Use a merchant account and store you are authorized to manage.

![Store API application guide](../assets/screenshots/shop-api-guide.png)

1. In Home, open the Store API Application guide (`店铺 API 申请`). Follow the official developer links to register and create an appropriate application.
2. Register the callback URL and request the permissions needed for authorization, categories, product forms, image upload, creation/modification and status queries. Actual permissions depend on platform approval.
3. After approval, find the application key, secret and registered callback URL. Keep the secret private.
4. Open Settings → Store Connection (`设置 → 店铺链接`). Add a store (`新增店铺`), enter the correct values and save connection settings.
5. Proceed to official store authorization, confirm the correct store and follow the official authorization page. Keep Wutong running, follow the callback guidance and check the connection settings.

![Store and category profiles](../assets/screenshots/shop-settings.png)

**Ready when:** the store connection shows success. Account store/device registration and swap restrictions are displayed in Account & Plans. A successful authorization does not automatically mean all publishing permissions have been approved.

## 05. Configure AI and category profiles

A category profile (`主结构`) is a repeatable merchant-defined rule set for products in a particular store and category. AI is optional; settings can be prepared manually.

### Keep categories separate

1. Under Settings → Category profiles, create a separate profile for each category, such as hotel beds and artificial flowers. Choose the store's international marketplace category. The product group is optional. Use the full path for duplicate group names.
2. Check the sales unit, minimum order quantity, and volume discounts. Enter 50 = 5 for 5% off from 50 sales units, or leave it blank for no discount. SKU-specific pricing does not stack with volume discounts.
3. If you buy by the piece and sell sets of two, enter 0.5 sets per piece in Trade information → Calculation. At CNY 70 per piece, a set costs CNY 140. The unit glossary affects English wording only.
4. For older products assigned to the wrong category, select the correct profile and choose Apply current profile under Workbench → Product category → Status / Actions. Read the prompt and review manual changes, especially photos, descriptions, and prices.

### Configure AI

1. Open Settings → AI Connection (`AI 连接`). Select your authorized CLI or API provider and fill in the required settings.
2. Read the AI risk notice before saving or checking a newly selected connection. Never disclose API keys publicly.
3. Check the connection. Under Models & Efficiency (`模型与效率`), select available text/image models and parallelism suitable for your account permissions, quota and network conditions.

<a id="cli-036"></a>
<a id="ai-037"></a>

### V0.3.9 · Use one provider for English copy and product images

If you used Bailian CLI or DeepSeek Harness, choose another provider under Settings → AI Connection. Wutong will not switch providers automatically.

**Local tools**　Install and authorize the command-line tool first. A desktop app alone may not include it. Codex CLI remains available. The four tools below support text and reference-based image generation. AI image review is unavailable for these four tools.

| Provider | Command | Check before use |
| --- | --- | --- |
| Tencent WorkBuddy | `codebuddy` | Sign in to WorkBuddy Code and check ImageGen access. For npm on Windows, enter the full path to `codebuddy.cmd` if needed. |
| Google Antigravity | `agy` | Sign in to the CLI and check access to the built-in image generator. |
| Volcengine ArkCLI | `arkcli` | Configure text and Seedream under one account. Check endpoint IDs and billing settings. |
| MiniMax CLI | `mmx` | Use a mainland China account with text and MiniMax-H3-Image editing access. |

1. Save the connection and click Check Program (检查程序). This checks local startup only. On Mac, use `command -v arkcli` or the relevant command and enter the returned path if needed.
2. Under Models & Efficiency, choose a preset or keep the tool default. Never enter a key in a model ID field.
3. Try one authorized product. Generate its English title, then click AI 一下 on one image. Check the results and charges before processing a batch. After a timeout, check the provider’s task history before retrying.

**API**　Select API and your provider under Settings → AI Connection. OpenAI and compatible interfaces remain available. Two new integrations are experimental. Offline tests do not establish end-to-end operation with live API keys. A web sign-in does not grant API access.

- **Volcengine Ark (Doubao)**　Enter an Ark API key and verify access to the text, image generation and image review models.
- **SiliconFlow**　Enter a SiliconFlow API key. When using Kolors, Wutong combines multiple references into one sheet. Review color and detail carefully.

Save and check the connection. Your provider may bill each task separately. A listed model does not guarantee access or free usage.

![AI connection settings](../assets/screenshots/ai-connection.png)

### Create a category profile

1. Go to Settings → Store Connection and add a category profile (`新增主结构`). Enter its name and owning store, and select the correct leaf category.
2. Set only accurate common defaults for stock, material, origin, dispatch time and other attributes. Leave unknown values unset.
3. Save the profile. If desired, edit it and choose `用 AI 生成本类目初版规则`, describe a representative product or select a previously collected item, then review and confirm the proposed initial rules.
4. Open Category Profile Rules (`主结构规则`) and select the intended profile. Review Product Parameters, Generation Rules and Templates (`商品参数`, `生成规则`, `模板`): image positions, SKU count, MOQ, titles, selling points, custom attributes, generation requirements, company templates and pricing.
5. Save each section. You can import/export a profile or all profiles from the store/profile list. Preview and check the store/category mapping before confirming an import.

![Configuration guide](../assets/screenshots/configuration-guide.png)

![Category profile rules](../assets/screenshots/structure-rules.png)

**Ready when:** the intended profile is saved; the selected AI connection checks successfully if you use AI.

## 06. Collect products in batches

1. In the Product Workspace (`商品工作台`), confirm the intended store and category profile.
2. On the signed-in 1688 product page, click the collector to add its link to batch collection. Alternatively, open `批量采集` and paste authorized product links directly.
3. Add input rows using `新增链接` as needed. Remove duplicates and keep the current batch plus pending additions within 50 products.
4. Choose Start Collection (`开始采集`), observe the queue and handle any login, incomplete or failed reads according to the interface. Continue unfinished collection when available.
5. Choose Add to Product Data (`加入商品资料`) after collection completes. Confirm that the products appear in the workspace. Check history or supplement missing data if needed.

![Batch collection dialog](../assets/screenshots/batch-collection.png)

Source data is limited to information available on the product page. Confirm supplier details, prices, stock, specifications and rights to use the images.

## 07. Prepare product information with AI

1. Select one or more products in the workspace and click AI Processing (`AI处理`).
2. In the scope dialog, select titles, properties, main images, selling points or detail images as needed. Confirm the task counts and click Start Processing (`开始处理`). Check the selected products, text tasks, newly generated images and reused images separately. Your AI provider may bill failed requests, timeouts and retries as well.
3. Monitor text/image progress and item status. End AI Processing (`结束 AI 处理`) cancels queued work. Requests already sent may finish and write back. Wait for them to finish before deleting, recollecting or publishing those items.
4. For images, review reference ordering, individual AI attempts, existing versions and local uploads. Check that generated images match the actual product, and preserve important manual edits.

![AI scope selection](../assets/screenshots/ai-selection.png)

![Main-image slots and individual processing](../assets/screenshots/workspace-images.png)

AI output is a draft, not verified fact. Do not invent materials, dimensions, certifications, stock, lead times, after-sales promises or brand information. You may skip AI completely and edit manually.

## 08. Review all sections, calculate prices and save

Variants can have different costs. Wutong calculates USD prices per variant and does not fill gaps with the lowest price. Same-cost items can still use quantity tiers. In 交易信息 → 计算方式, check the minimum order, purchase unit and sales unit. Confirm missing costs with the supplier and enter them for the matching variant or collect the item again. Review cost changes and manually edited prices before publishing.

| Section in the workspace | Review checklist |
| --- | --- |
| 商品类目 / Category | Correct store, profile and platform leaf category. |
| 基本信息 / Basic information | Accurate English title and product grouping; no unauthorized branding. |
| 商品主图 / Main images | Count, order, image quality and consistency with actual color/specification. |
| 商品属性 / Properties | Verified material, size, use, origin and platform/custom attributes. |
| 交易信息 / Trade | SKUs, available stock, selling units, MOQ, tier prices and exchange rate. |
| 详情描述 / Details | Selling points, product pictures, company content and FAQs matching product facts. |
| 其他 / Other | Dispatch time, packaging, shipping and actual trading terms. |

![Basic product information](../assets/screenshots/workspace-basic.png)

![Product and custom attributes](../assets/screenshots/workspace-attributes.png)

### Review pricing and SKU information

In Trade, check procurement cost and currency, source specifications, inventory, selling units and quantity tiers. Review the actual exchange rate, procurement basis and your saved pricing settings using the pricing entry. Confirm your costs and business rules instead of treating AI estimates as real purchase prices.

![Trade information and pricing](../assets/screenshots/workspace-trade.png)

### Review details and original source data

Use Original Collection Data (`原始采集数据`) to compare the source information, then return to editing. The original and edited data are stored separately. Ensure company templates describe your own real business.

![Product details and images](../assets/screenshots/workspace-details.png)

Run One-click Check (`一键检查`), resolve missing or incorrect items, and click Save Changes (`保存修改`). **Formal publishing uses saved product data.**

## 09. Submit to Alibaba.com

1. Select reviewed, saved products and enter the Alibaba.com Publishing page (`国际站发品`). Check the intended store and profile.
2. Review each product's readiness. Unprocessed, processing or incomplete products need further preparation. Ready to Submit (`可提交发布`) means local checks have passed; final platform validation still applies.
3. If information is incomplete, save it in the workspace. For publishing, select eligible products, click Publish Selected Products (`发布所选商品`), review the confirmation and only then submit.
4. Review batch records and results. On failure, uncertainty or reconciliation messages, inspect the existing batch and platform state before retrying. Do not create duplicate submissions.

![Publishing page and readiness statuses](../assets/screenshots/publish.png)

Formal publishing is an external business operation. Confirm rights, store, commodity information and prices. Credits are charged on successful platform acceptance, which is distinct from final listing approval.

## 10. Review platform results and revise

1. Submitted products remain on the publishing page until the platform confirms the published status. The app schedules a status read after about 30 minutes.
2. If still in review, wait or query status as prompted. For rejected listings, check the reason and follow the original-ID correction process rather than repeatedly creating new listings.
3. Open Published Products (`已发布商品`). Search by name or listing ID; inspect the seven product sections.
4. Select one or more items and choose Modify Selected Products (`修改所选商品`) to return them to the workspace with their original platform identifiers. There are up to 50 rows per page and 50 selected items across pages.
5. Review and save your corrections, resubmit through the original-ID revision process and verify the subsequent platform result.

![Published products, search, selection and pagination](../assets/screenshots/published.png)

**Ready when:** the platform result is confirmed, necessary corrections are addressed and batch records are available to review.

### Edit a listing that already exists in the store

Updates from Published Products (`已发布商品`) to listings previously published by this software use no additional listing credit. Edit Original Product (`修改原商品`) reads an existing listing from the authorized store. Importing it into the workspace is free. When the platform accepts an update to an external listing through this path, one credit is used per item. For a pending or uncertain outcome, check the original receipt before retrying.

Select the authorized store, read the list, search by platform ID, select the items and confirm import. Check the original ID, SKU prices and warehouse stock. Review each change and its cost before confirming. The receipt shows the outcome separately for every item.

![Confirmation before importing an existing listing](../assets/screenshots/original-import.png)

## Maintenance, backup and updates

### Backup and migration

From Home, make an all-store backup (`导出数据`) and store it securely. Install Wutong on the new computer, import the backup and restore required account/store settings according to the software prompts. Category profiles can also be exported/imported independently. Never publish merchant backups.

### Updating the app

**Mac public beta** — Save edits and wait for collection, AI and publishing to finish. Select 导出数据 (Export Data) on Home to back up your workspace. Choose 退出伍通外贸助手 (Quit) in the menu bar. Get the new DMG from [Releases](https://github.com/nf2huochao/wutong-fpzs/releases), check compatibility and manually replace Wutong.app in Applications.

**Windows** — Save edits and wait for AI/publishing tasks to finish. Open Settings → Software Update or use the Windows tray menu to check for updates. After download, verification and explicit installation confirmation, follow the wizard. Update the collector to V0.3.9 as described above.

![Software Update](../assets/screenshots/software-update.png)

### Uninstall

**Mac** — Back up your work and quit Wutong from the menu bar. Move Wutong.app from Applications to the Trash. Local data is stored separately in `~/Library/Application Support/WutongTradePublisher`.

**Windows** — Save edits and exit from the Windows tray. Launch the supplied uninstaller or use Windows Installed Apps. The wizard removes the software and shortcuts and keeps products, settings and account data.

### Terms, privacy and support

Settings → About (`关于软件`) contains the software version, Terms of Service, Disclaimer, Privacy Policy and current support contacts. Payment instructions also appear in Account & Plans. The personal information handler is Chengdu Wutong Huanyu Technology Co., Ltd. (成都伍通寰宇科技有限公司); use the in-app support channel for access, correction or deletion requests.

![About the software](../assets/screenshots/about.png)

[Back to the product overview](../README.en.md) | [Official releases](https://github.com/nf2huochao/wutong-fpzs/releases)
