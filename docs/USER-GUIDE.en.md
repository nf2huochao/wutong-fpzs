<p align="right"><a href="USER-GUIDE.md"><img src="../assets/chinese.svg" height="34" alt="简体中文指南"></a></p>

# Wutong Trade Assistant · 0.4.2 user guide

[Product overview](../README.en.md) · [Windows installer](https://github.com/nf2huochao/wutong-fpzs/releases/download/V0.4.2-b0044/wutong-setup-V0.4.2-b0044.exe) · [Windows quick start PDF in Chinese](https://github.com/nf2huochao/wutong-fpzs/releases/download/V0.4.2-b0044/wutong-guide-V0.4.2.pdf) · [Mac installation and upgrades](#mac)

**Start with one representative product.** Use it to design rules for the category, then collect the same link in the workspace to review the result. To practice without publishing, stop after saving changes in step 8. Confirming publication sends the listing to your real store.

| Goal | Steps |
| --- | --- |
| Move from an earlier version | [Upgrade the app and collector](#upgrade) |
| Set up for the first time | [Install](#install) → [Pair the collector](#extension) → [Connect a store](#store) → [Select AI](#ai) → [Set rules](#rules) |
| Prepare a batch | [Collect](#collect) → [Process](#process) → [Review](#review) → [Submit and track](#publish) |
| Change a live listing | [Update the original product](#edit) |
| Resolve a problem or change computers | [Troubleshooting](#help) · [Backup and removal](#backup) |

The Chinese text in parentheses matches the controls in the Windows app.

<a id="upgrade"></a>

## Upgrade on Windows

1. Save changes in the workspace. Let collection, AI and publishing jobs finish. Export data (导出数据) on Home, store the backup securely and note your current data folder.
2. In Settings → Software Update, select 检查更新, 更新软件 and 确认更新. If the old app shows 启动安装程序, click it once. You can also open [the installer](https://github.com/nf2huochao/wutong-fpzs/releases/download/V0.4.2-b0044/wutong-setup-V0.4.2-b0044.exe) directly.
3. Use the same Windows account. When the installer finds your installation, it closes Wutong, keeps your folders and reopens the app. The progress bar follows file writes and setup steps. If tasks are busy, let them finish before retrying. Your PC stays on.
4. Under Software Update → Version information (版本信息), verify **0.4.2**. Check your stores, profiles and workspace products.
5. Keep using a working collector. If Home prompts you to update, select 保存扩展到桌面. Copy the contents of the new folder into the original extension folder, replacing matching files. Reload the extension and refresh Wutong and open 1688 tabs.

<a id="mac"></a>
## Mac installation and upgrades

**The 0.4.2 public beta requires Apple silicon and macOS 15 or later.** Intel Macs are unsupported. The app has an ad hoc signature and has not been signed with an Apple Developer ID or notarized. If macOS blocks the app, stop and keep your security settings in place.

1. When upgrading, save your work, wait for tasks to finish and back up with Export Data (导出数据) on Home. Quit Wutong from the Mac menu bar. New users can start at step 2.
2. Open the [Mac beta DMG](https://github.com/nf2huochao/wutong-fpzs/releases/download/V0.4.2-b0044/Wutong-0.4.2-macOS-arm64-beta.dmg) and drag Wutong.app to Applications. When upgrading, replace the old app and keep the data folder. Eject the disk image and open Wutong from Applications.
3. Sign in under My Account using your email code. Keep Wutong running in the menu bar. [Save and load the bundled collector](#extension), then refresh Home in the same browser and select 允许 (Allow). Use manual pairing only if the connection prompt is unavailable or the connection fails.

Use a new DMG for each Mac update. Open Settings → Software Update to verify version **0.4.2**. If the browser cannot copy a code or address automatically, press Command + C.

<a id="install"></a>

## 01　Install and sign in on Windows

Prepare a 64-bit Windows 10 or 11 PC, an email address, Chrome or Edge with access to 1688, and an Alibaba.com store you have permission to manage.

1. Use the Windows installer on [this release page](https://github.com/nf2huochao/wutong-fpzs/releases/tag/V0.4.2-b0044). It has no Windows publisher signature. If Windows reports an unknown publisher, check the source and compare the file with the checksum on the release page.
2. Select 立即安装 (Install now) or 自定义安装 (Custom install) to choose folders and shortcuts. Keep the desktop app running. You can reopen its page from the tray.
3. Sign in under My Account (我的账户) using the code sent to your email. Check trial eligibility, quota and expiry. Review the price and service terms before ordering. If a payment is pending, check My Orders (我的订单) before paying again.

**Trial quota.** Open 账户与套餐 and check both the account balance and 当前店铺可用 (available for this store). The account may have five credits left while this store has none. After a connection loss, select 刷新状态 and check the original batch before submitting again.

**Listing quota and AI charges are separate.** Generating rules, translations or images can use your provider’s quota. You can skip AI processing and edit by hand.

<details>
<summary>Sign-in example from an earlier version</summary>

![Email sign-in](../assets/screenshots/email-login.png)

</details>

<a id="extension"></a>

## 02　Install and pair the 1688 collector

1. On Home, choose 安装采集扩展 and click **保存扩展到桌面** (Save extension to desktop). Keep the folder at the displayed location. The default Windows folder is 伍通1688采集扩展插件. Repeated saves produce a separate copy.
2. Use the browser profile you normally use for 1688. Open `chrome://extensions/` in Chrome or `edge://extensions/` in Edge.
3. Enable developer mode, select Load unpacked and choose the **folder that directly contains `manifest.json`**. Enable only one Wutong collector in that browser profile.
4. Sign in and refresh Wutong Home in that browser. Click 允许 (Allow) when prompted, or choose 连接采集扩展 to reopen the prompt. If needed, copy the pairing code from the installation guide and enter it in the toolbar extension. Sign in to 1688 in the same browser.

**Check** that the collector shows Connected (已连接). Browser pairing links and extension pairing codes serve different purposes. Keep both private.

<a id="store"></a>

## 03　Authorize a store and select a category

### Connect the store

1. On Home, open the store API guide (店铺 API 申请). Apply for the app and permissions for your store. Have your App Key, App Secret and registered callback URL ready.
2. Open Settings → Store Connections → Add store (设置 → 店铺链接 → 新增店铺). Enter a recognizable name and the application details. The callback URL must exactly match the registered URL. Save the connection settings (保存连接设置).
3. Select 前往国际站授权 to authorize the store. Check which store is signed in and keep Wutong running. If prompted, paste the complete callback URL into Wutong and select 保存授权结果并检查连接.
4. Check the connection (检查连接设置) and verify the store name and status. Enter credentials only in the appropriate fields.

### Create a profile

A category profile (主结构) holds the rules for one category within a store. For example, create separate profiles for desk lamps and backpacks.

1. Under Store Connections, select Add profile (新增主结构), enter a name and choose the store.
2. Select the most specific Alibaba.com category. This determines the required fields. Choose a store group to control where buyers find the item in your store. Save (保存主结构).
3. Wutong requests the category requirements and lists required fields under Default platform attributes (默认平台属性). If the request fails, check the authorization and category. Ask the primary AI to read the requirements again during setup.

<a id="ai"></a>

## 04　Choose how to use AI

Open Settings → AI settings (设置 → AI 配置中心). The primary AI designs the rules. The workspace processes products using your saved plan. Different services can handle these tasks.

### Use my existing AI (使用我已有的 AI)

Install and sign in to Codex or Claude Code locally. Choose the tool. Leave its path blank unless automatic detection fails. Follow the prompts to fetch models, check the connection, review available settings and save (保存设置).

Codex can design rules and reference images in a dedicated conversation. Claude Code alone cannot translate or generate images in the workspace. For those tasks, use the pay-as-you-go mode and select suitable models.

### Pay as you go (使用 API 按量付费)

1. **Connect your services.** Sign in locally for a CLI tool. For an API, use Get key (获取密钥) to visit the provider. Enter the key, fetch models (拉取模型) and check the connection (检查连接) where available. Save the connection (保存连接).
2. **Select a primary AI.** Choose a connected CLI in the plan card. If you only have an API key, connect a compatible CLI before asking the primary AI to design rules.
3. **Choose a plan.** Available models depend on your provider and account permissions.

| Option | Image processing |
| --- | --- |
| Economy (经济优先) | Volcengine Ark generates images and Alibaba Cloud removes backgrounds. Use the dedicated Aidge key for background removal. No model download or paid test cutout is required. |
| Ark only (仅用火山方舟) | Ark handles image generation and white backgrounds. |
| Custom (自行配置方案) | Select text, standard image, complex image and cutout models. Standard and complex images can use the same model or different ones. |

**Review costs.** Hover over Cost details (费用明细). The estimate covers six main images, six detail images, five SKU images and text. A subtotal (小计) includes only models with known prices. Your provider determines the final charge.

**Save the plan.** Set concurrency, select Save settings (保存设置) on your chosen card and check the final selection (最终选择). Wutong allows up to 20 concurrent API jobs, 10 for Codex and one for WorkBuddy. The provider may impose a lower limit. Reduce concurrency if requests are throttled.

For another OpenAI-compatible provider, choose Add another API (添加其他 API). Verify the service address before entering your key. Fetch models, check the connection and save. The service gets its own card.

<a id="rules"></a>

## 05　Set rules with the primary AI

1. In Settings → Profile rules (设置 → 主结构规则), check the store, category and group. Select AI 配置规则 for a new setup or 重新配置 to revise an existing setup.
2. Open a suitable 1688 product page in the paired browser. In the sample product section (代表商品采集), use 更多采集方式 → 读取已打开的商品页. Select the page and click 采集到主结构. Wait for 已加入代表商品资料.
3. Describe the target market, buyers, desired main images and product detail priorities. Only include services and response times you can deliver. To keep your current images, select 仅配置规则，保留现有范图.
4. Select 交给主AI设计 to start. Follow the path for your chosen mode.

| Mode | What happens next |
| --- | --- |
| Dedicated AI conversation | Send your requirements in the conversation. If generating new reference images, inspect them before replying 确认回填. Return to Wutong, review the result and save (保存配置). |
| Pay as you go | Confirm sending the brief and sample product text. The primary AI drafts rules and prompts. If you want reference images, approve the cost separately. The selected image models generate them. Inspect the images and save the ones you select, or save just the rules. |

**已回填，待保存 means the draft still needs your approval.** Review the proposal and AI usage statement. Check the confirmation box and save. Once the profile shows 已生效, future jobs use the saved rules.

### Check fixed and product-specific attributes

Open 打开当前规则 → 商品参数 → 属性填入规则. Compare each required attribute with the permitted values and restrictions for the selected category.

- The default country of origin is China. Check the actual origin.
- For material, size or manufacturing process, choose 1688 优先 to use each product’s source data first. Only enter a fallback that you can verify for the category.
- Review title, selling point and image instructions under 生成规则, and reusable content under 模板. You can edit fields marked AI.

### Change only part of a profile

For the same store, profile and category, return to a dedicated conversation that previously sent rules back to Wutong. Be specific about what to keep.

> Update just the title and selling point rules. Start titles with the product type and material. Describe uses in the selling points. Keep all image slots, reference images and pricing. Do not regenerate images. Send the revised rules back for review.

Review and save in Wutong. You can also edit current rules directly, or open an earlier AI draft (AI 草稿) and select 应用到当前规则 to reuse it. Existing products are not reprocessed automatically.

<a id="collect"></a>

## 06　Collect products into the workspace

The sample product helps design your rules. **To edit and publish an item, add it to the workspace as well.**

1. Open 商品工作台 and check the store and profile. Choose 批量采集, enter the 1688 product links and select 开始采集. Alternatively, use ＋ 添加采集 on a 1688 product page to queue the link.
2. Complete any sign-in or verification in the browser. When collection finishes, choose 加入商品资料 and check the item count.
3. Toggle 原始采集数据 to compare source images, prices and variants with your edits. Use 补采缺失资料 to retrieve missing data when available. Check information absent from the listing with the supplier.

The workspace batch and items waiting to join it can total up to 50 products. The product count, number of AI calls and concurrent jobs are separate measures.

<a id="process"></a>

## 07　Prepare copy and images

1. Select products, click AI处理 and choose the text, attributes and images to process. Verify the number of items, scope and providers before choosing 开始处理. Providers will receive the data they need.
2. Open 任务明细 to track text and images separately. When you use a metered API in the workspace, Wutong waits up to five minutes for each image. It skips the image on timeout, but the provider may still charge for the request. If you see 图片待核对, review the original image.
3. Use 重新AI to retry an item. For a single image, hover over the star below the image and check its label. **Clicking 重做AI can immediately call the model and incur a charge.** To view earlier images, open 生成历史.
4. To restore an earlier result, expand 生成历史 and select the replacement icon at the lower right of the desired image. Check the corresponding slot. You can also upload a local image (本地上传图片).

Resolve expired logins, insufficient balance or local problems before resuming. A request already sent can return after you pause or stop the queue. Check AI 配置中心 → 用量记录 if a charge is unclear.

<a id="review"></a>

## 08　Check images, prices and company content

| Workspace section | Check before submitting |
| --- | --- |
| Category (商品类目) | Store, profile and final Alibaba.com category. |
| Basic information (基本信息) | Title, brand rights and store group. |
| Main images (商品主图) | Cover, design, color and order. Enlarge images to verify text and numbers. |
| Attributes (商品属性) | Required fields, allowed options, source data and custom attributes. |
| Trade information (交易信息) | Expand all variants to check photos, cost, USD price, stock, unit and minimum order. Check the calculation under 计算方式. |
| Product details (详情描述) | Check selling points and detail images. Choose a template in 公司模板 and check the introduction, company photos and FAQs separately. |
| Other (其他) | Lead times for each quantity range, packaging and logistics. |

**Check each variant’s cost.** Confirm missing prices with the supplier. For a carton priced at CNY 120 containing 12 pieces sold individually, the cost per piece is CNY 10. Account separately for freight, packaging and other costs.

**Check the template.** After switching templates, look for 已自动填入 on each row. Verify any manual changes that Wutong preserved. The original data view shows the supplier’s content. Return to edit mode to see your store’s template.

Run 一键检查, resolve missing items and click 保存修改. Review images and promises yourself. **Stop here if you are practicing.**

<a id="publish"></a>

## 09　Publish and track a new product

1. Select saved products and choose 发品, or open 国际站发品.
2. Check the store and number of eligible products. Return to the workspace to complete and save missing information.
3. Click 发布所选商品. Check the store, product count, prices and quota before confirming submission to the live store.
4. In 批次记录, select 查看批次 and check each item.

| Status | What to do |
| --- | --- |
| 审核中 | The platform is reviewing the submission. Even if 发布成功 also appears, wait for confirmation that it is live. |
| 待核对 or unknown | Check the existing batch and the store dashboard before taking further action. |
| 审核失败 | Read the reason and correct the original product. Use values allowed for the category. |
| 已上架 | Search by Alibaba.com product ID in 已发布商品. If images still need checking, query the existing record. |

<a id="edit"></a>

## 10　Update a product and keep its original link

Choose the path that matches where the listing was originally published. Both keep the Alibaba.com product ID.

| Origin | How to start | Submission and quota |
| --- | --- | --- |
| Published with Wutong | Search by ID in 已发布商品. Select the item, then choose 修改所选商品 → 加入商品工作台. | Choose 重新发布. Updating the original ID incurs no second listing charge. |
| Published outside Wutong | Open 修改原商品 → 读取数据, search by ID, select the item, choose 修改商品 and confirm import. | Choose 修改原有商品. Reading and importing are free. Each accepted update uses one listing credit. |

For a listing first published outside Wutong, submission reserves one credit. Wutong charges it upon acceptance or verified success and releases it after confirmed failure. If the result is unknown, check the original batch and the platform before retrying. The credit may still be on hold.

Verify the ID, edit and save. Review the changes and quota notice in the confirmation window. Choose 取消 to preview only. **Confirming changes the live product.** Track the result on 国际站发品. Verified updates show the revised title and cover in the current list. Historical details keep the original submission.

<a id="help"></a>

## Troubleshooting

| Problem | Check first |
| --- | --- |
| Collector disconnected | Confirm Wutong is running and the collector is enabled in the same browser profile as 1688. Reload it and refresh the pages. |
| Primary AI awaiting a check | Allow the startup check to finish. If signed out, sign in to the tool and check the connection again. |
| Cannot save a plan | Check the chosen CLI and the text, image and cutout channels. Alibaba Cloud cutout requires its dedicated Aidge key. |
| Rules appear unchanged | Check the current profile and whether it says 已生效 or 已回填，待保存. Review existing products individually. |
| Product missing from the list | Check the store, filters and platform ID. After changing computers, verify the original backup and store dashboard. |

<a id="backup"></a>

## Backup, transfer and removal

- **Change computers.** Export data (导出数据) on the old computer. Import (导入数据) on the new one. Check the preview, then verify stores, profiles, products and images. Exporting one profile covers only that configuration.
- **Uninstall.** Back up data and quit from the system tray. Use Windows Installed Apps or the [uninstaller](https://github.com/nf2huochao/wutong-fpzs/releases/download/V0.4.2-b0044/wutong-uninstall-V0.4.2-b0044.exe). Check the folders before confirming.
- **Get help.** Settings → About (设置 → 关于软件) lists support contacts, the agreement, privacy policy and disclaimer. Include your version, build, screen and steps. Redact keys, verification codes, pairing codes, callback URLs and private store information.

<a id="cli-036"></a>
<a id="ai-037"></a>

See [earlier AI instructions](https://github.com/nf2huochao/wutong-fpzs/blob/a10e1b012fc0fb2fba277a247e1d36f9a1da008a/docs/USER-GUIDE.en.md#ai-037) for older versions. [Return to the product page](../README.en.md)
