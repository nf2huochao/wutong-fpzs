<p align="right"><a href="README.md"><img src="assets/chinese.svg" height="34" alt="Simplified Chinese"></a></p>

# Wutong Trade Assistant · Product Listing Center

| Platform | Download | Quick start |
| --- | --- | --- |
| Windows V0.3.9 · 10 / 11 · 64-bit | [Windows installer (EXE)](https://github.com/nf2huochao/wutong-fpzs/releases/download/V0.3.9-b0013/wutong-setup-V0.3.9-b0013.exe) | [Windows V0.3.7 PDF in Chinese](docs/Wutong-Listing-Center-V0.3.7-Guide-zh.pdf) |
| Mac V0.3.9 public beta · Apple silicon · macOS 15+ | [Mac beta (DMG)](https://github.com/nf2huochao/wutong-fpzs/releases/download/V0.3.9-b0013/Wutong-0.3.9-macOS-arm64-beta.dmg) | [Mac V0.3.5 PDF in English](docs/Wutong-Listing-Center-V0.3.5-Mac-Guide-en.pdf) |

> **Mac public beta** requires Apple silicon and macOS 15 or later. Intel Macs are unsupported. The app has an ad hoc signature only, with no Apple Developer ID signature or notarization. If macOS blocks it, stop installation, keep security protections enabled and see [Apple guidance](https://support.apple.com/en-us/102445).

![Wutong Trade Assistant: From sourcing to global listings in one workspace](assets/posters/hero-en.png)

## In one sentence

**Prepare Alibaba.com listings from 1688 products. Collect in batches, edit images and English copy, check prices, publish and track review results in one workspace.**

[Illustrated user guide](docs/USER-GUIDE.en.md) · [Release notes](https://github.com/nf2huochao/wutong-fpzs/releases/tag/V0.3.9-b0013) · [Version history](#version-history)

Your account, plan and credits work on both platforms. Product files stay on each computer. To move them, back up first, then use 导入数据 (Import Data) on the new computer and check the results.

Screenshots show the Chinese-language app with demonstration products, accounts and statistics. Images of planned products are labeled as concepts.

## Real pain points

![Common listing difficulties: scattered data, inconsistent content and hard-to-track results](assets/posters/pain-en.png)

International listing involves more than copying a product link. Supplier information is scattered; English content, images, specifications, prices and platform review all need attention. Repeated batches increase the cost of missing data, inconsistent rules and revision work.

Wutong keeps original supplier data separate, reuses merchant-defined category settings and combines AI assistance with human review. **It does not replace the merchant's responsibility for accurate product information and platform compliance.**

## Download and installation

| Item | Details |
| --- | --- |
| Windows | Before upgrading, save your work, wait for tasks to finish and exit Wutong. Choose separate folders for the app and your data. You can create a desktop shortcut and launch Wutong when setup finishes. |
| Mac | Open the DMG and drag Wutong.app to Applications. Once copying finishes, eject the disk image and open Wutong from Applications. |
| Browser | Google Chrome or Microsoft Edge for the collector extension |
| First use | Follow the Home onboarding guide: email sign-in, trial or plan, extension, store authorization and AI / category settings. |

Sign in with an email verification code. Eligible accounts may claim 10 free listing credits once, with up to 5 per store and one month of validity. Paid Basic, Standard, Credit Pack, Six-Month Unlimited and Custom plans are also available. Current prices, discounts, eligibility, validity and refund terms are shown in the software at purchase. Software plans do not include AI subscriptions or usage fees.

## Core capabilities

![Actual workspace screens: product images, details, store/category configuration and published listings](assets/posters/features-en.png)

| Module | What it does |
| --- | --- |
| Batch collection from 1688 | Read available titles, images, properties, pricing and SKUs from signed-in product pages; manage collection history and supplement missing data. |
| Product workspace | Review and edit seven product sections, including images, properties, trade details and logistics; original supplier data is preserved separately. |
| AI assistance | Prepare English titles, selling points, properties and images against product facts and category rules; select tasks, track progress and retry items. |
| Pricing rules | Calculate prices using procurement cost, exchange rate, quantity tiers and merchant rules; flag missing information and abnormal prices for review. |
| Multiple stores and category profiles | Maintain parameters, generation rules, pricing rules and templates by store and category; generate initial rules with AI, edit manually or import/export JSON. |
| Alibaba.com publishing | Distinguish unprocessed, processing, incomplete and ready products; submit listings and read the actual result. |
| Published products | Search, paginate, inspect seven product sections and send multiple records back to the workspace for revision of the original listing ID; up to 50 rows/page and selections. |
| Backup and migration | Back up all store product data, restore on another computer, and import/export category profiles. |

The current workbench batch and pending additions can contain up to 50 products. AI is optional; merchants may complete the information manually.

## End-to-end listing workflow

![10-step workflow: five initial setup steps and five recurring daily listing steps](assets/posters/flow-en.png)

| First-time setup | Daily listing workflow |
| --- | --- |
| 01 Register and sign in | 06 Collect products in batches |
| 02 Claim trial or purchase a plan | 07 Prepare product content with AI or manually |
| 03 Install the collector extension | 08 Review and save product data |
| 04 Connect an Alibaba.com store | 09 Submit listings to Alibaba.com |
| 05 Configure AI and category profiles | 10 Review results and revise |

Reuse configured rules for subsequent batches. Select a step on Home to read its instructions. **Review product facts and prices before publishing. Credits are deducted when the platform accepts a listing; failed submissions do not consume credits, and corrections to items published by Wutong via Published Products use no further listing credit.**

[Open the illustrated step-by-step guide →](docs/USER-GUIDE.en.md)

### Existing listings and corrections

Updates from Published Products (`已发布商品`) to listings previously published by this software use no additional listing credit. Edit Original Product (`修改原商品`) reads an existing listing from the authorized store. Importing it into the workspace is free. When the platform accepts an update to an external listing through this path, one credit is used per item. If the update receipt is lost and a follow-up check still cannot confirm the outcome, the charge is waived. The app keeps the record and prevents duplicate submissions.

## Collector extension installation

On a signed-in 1688 product detail page, click **添加采集** to add the link to the current batch. Drag the round Wutong mark to move the control. Its badge shows the number of links in that batch; adding the same link again does not increase it.

![Actual in-app extension installation guide](assets/screenshots/extension-guide.png)

1. In Home, save the 1688 collector folder to the desktop, or obtain and unzip the extension package through the installation guide.
2. Open `chrome://extensions` in Chrome or `edge://extensions` in Edge.
3. Enable Developer mode, choose Load unpacked, and select the full folder containing `manifest.json`.
4. Launch Wutong and sign in. Copy the extension pairing code using the in-app guide and pair the extension. Open a signed-in 1688 product page.

**Update both the desktop app and the [1688 collector](https://github.com/nf2huochao/wutong-fpzs/releases/download/V0.3.9-b0013/wutong-1688-V0.3.9.zip) to V0.3.9.** Extract the ZIP into the existing extension folder, replacing matching files to preserve pairing. Reload the extension in Chrome or Edge, refresh the workspace and 1688 tabs.

## AI services and platform authorization

- Codex CLI, Tencent WorkBuddy, Google Antigravity, ArkCLI and MiniMax CLI support text and reference-based image generation. If you used Bailian CLI or DeepSeek Harness, choose another provider after upgrading.
- OpenAI and compatible APIs remain available. Volcengine Ark and SiliconFlow are experimental. End-to-end verification with live keys is pending. [Setup and limits](docs/USER-GUIDE.en.md#ai-037)
- Model availability, permissions, region, pricing and service availability depend on the AI provider. The software plan does not include third-party AI fees; comply with the provider's terms.
- Publishing requires a store you are authorized to manage and application permissions approved by Alibaba.com. The Home store API guide explains the application and connection steps.
- Review generated results manually. Use supplier images, product information and brands only with appropriate rights. The platform makes the final review and listing decision.

Wutong is independently operated and is not an official Alibaba, 1688, OpenAI or DeepSeek product or agent.

## Software updates

**Windows** — The app can check for updates on startup. You may also use Settings → Software Update or the Windows tray menu. After downloading, the app verifies the release manifest and installer before prompting you to launch the installation wizard.

**Mac public beta** — Save edits and wait for collection, AI and publishing to finish. Select 导出数据 (Export Data) on Home to back up your workspace. Choose 退出伍通外贸助手 (Quit) in the menu bar. Get the new DMG from [Releases](https://github.com/nf2huochao/wutong-fpzs/releases), check compatibility and manually replace Wutong.app in Applications.

## Data and privacy

- Original product data, editing results, category profiles and local settings are primarily kept in the local application data directory. Account, plan, order, device and store-registration information needed for their respective services is processed by the account service.
- When you deliberately use AI, email verification or Alibaba.com publishing, necessary information may be processed by the corresponding service. Review its terms and privacy policy; do not send unauthorized or unnecessary sensitive content.
- Personal information handler: **Chengdu Wutong Huanyu Technology Co., Ltd. (成都伍通寰宇科技有限公司)**. We process only the personal information necessary for account login, plan management and software services. Contact customer support within the software to request access, correction or deletion.
- The Terms of Service, Disclaimer and Privacy Policy remain available at Settings → About. Read and confirm the relevant documents when prompted for login, AI connection or purchase.

## Frequently asked questions

**Extension not connected?** Start the desktop assistant, sign in, enable and pair the matching collection extension, then follow the in-app installation guide.

**Another browser needs pairing?** Select 配对其他浏览器 (Pair Another Browser) from the Windows tray or Mac menu bar and follow the prompts in a trusted browser on this computer. Keep the one-time link private. The 1688 extension uses its own pairing code from Home.

**Can I publish immediately after collection?** Collection retrieves source data. Review missing items, category, content, images, specifications and sale prices, then save. Formal publishing is available when the local readiness criteria are met.

**Why did an AI task fail after connecting?** Check your AI account authorization, balance, model access, service URL and the actual error message. Retry the affected item when appropriate; third-party fees are not covered by the Wutong plan.

**Why is an accepted listing not live?** Platform acceptance and final review are separate stages. The app checks the result after the planned time; use the original listing ID for corrections when required.

**Moving to another PC?** Make an all-store backup on the old computer, install the software on the new one, and import the backup. Restore necessary account/store configuration as prompted. Never upload a backup publicly.

## Support and feedback

- Start with the Home onboarding guide and the [illustrated user guide](docs/USER-GUIDE.en.md).
- Current support contacts are displayed at Settings → About, or Account & Plans → Payment Instructions. For manual-payment orders, quote your order number to support.
- Include the version, affected screen, reproducible steps and a redacted screenshot. Never disclose verification codes, keys, pairing links, private sourcing data, customer records, ledgers or backups.

## About the Wutong trade software series

![Wutong series roadmap: current listing center and the planned DSH-AI trade workspace concept](assets/posters/series-en.png)

Wutong is gradually developing its trade software series. The Product Listing Center is available now. The next planned product is **Wutong DeepSeek Harness AI Trade Workspace (Wutong DSH-AI Trade Workspace)**, exploring a more comprehensive AI trade hub on the DSH platform. The concept is not a claim of released functionality; release timing and features are subject to official announcements.

## Software license and repository purpose

This is the public software distribution and update repository for Wutong Trade Assistant. It provides product documentation, user guidance, release notes and installers for Windows and Mac. It does not distribute application source code or grant an open-source license. Use is subject to the actual authorization and applicable service agreement. Third-party licenses and notices accompany the official installer.

## Version history

**V0.3.9 · Windows stable and Mac public beta** Set product groups, sales units, and volume discounts by category. Fixed an issue where unrelated products could inherit artificial flower categories, attributes, or content rules. Update the 1688 collector as well. Fixed known issues. [Release notes](https://github.com/nf2huochao/wutong-fpzs/releases/tag/V0.3.9-b0013)

**V0.3.8 · Windows stable and Mac public beta** Fixed known issues. [Release notes](https://github.com/nf2huochao/wutong-fpzs/releases/tag/V0.3.8-b0012)

**V0.3.7 · Windows stable and Mac public beta** WorkBuddy and Antigravity gain reference-based image generation. Adds experimental Ark and SiliconFlow APIs. Update the collector to V0.3.7 for per-variant pricing, missing costs and cost change checks. [Release notes](https://github.com/nf2huochao/wutong-fpzs/releases/tag/V0.3.7-b0011)

**December 20, 2026 · V0.3.6 for Windows and Mac (public beta on Mac)** Six additional CLI integrations and per-tool model settings. [Release notes](https://github.com/nf2huochao/wutong-fpzs/releases/tag/V0.3.6-b0010)

**December 16, 2026 · V0.3.5 Mac public beta** for Apple silicon. Read page 2 of the [Mac guide](docs/Wutong-Listing-Center-V0.3.5-Mac-Guide-en.pdf) before installing.

**December 14, 2026 · V0.3.5.** Faster dashboard and workbench, more complete 1688 variant capture, and a warning when higher quantities cost more per unit. [Release notes](https://github.com/nf2huochao/wutong-fpzs/releases/tag/V0.3.5-b0009)



**December 14, 2026 · V0.3.3.** The early-bird poster is included in the installer. Open Account & Plans to view it offline. It appears once per app session. [View the poster](assets/offers/early-bird-v033.webp) · [Release notes](https://github.com/nf2huochao/wutong-fpzs/releases/tag/V0.3.3-b0008)

**December 9, 2026 · V0.3.2.** Choose separate locations for the app and your data, create an optional desktop shortcut and launch Wutong when setup finishes. Offers in Account & Plans appear at most once per session. Press Esc to dismiss one. [Release notes](https://github.com/nf2huochao/wutong-fpzs/releases/tag/V0.3.2-b0007)

**December 6, 2026 · V0.3.1.** Home now shows service announcements and offers that you can dismiss. Account, plan and contact details appear from this device at startup. Later launches check for price and contact changes. Preview edits to imported store listings locally before confirming them for publication. [Release notes](https://github.com/nf2huochao/wutong-fpzs/releases/tag/V0.3.1-b0006)

**December 6, 2026 · First public release of V0.3.0 (build b0005).** This build improves purchase-unit conversion and checks for tiered and SKU pricing. When editing existing listings, image references stay aligned when you reorder or remove main images or add the first detail image. Replacement images upload after you confirm the edit. [Full release notes](https://github.com/nf2huochao/wutong-fpzs/releases/tag/V0.3.0-b0005)

**December 3, 2026 · V0.3.0 documentation refresh.** The desktop build adds the draggable collection entry, supports importing existing store listings, and checks procurement units, SKU prices and stock when editing. Home → Export Data and Import Data handle migration. End AI Processing stops queued requests. The version number remains V0.3.0.

| Version | Highlights | Status |
| --- | --- | --- |
| V0.3.9 | Category-specific listing rules and pricing. Fixed known issues. | Windows stable · Mac public beta |
| V0.3.8 | Fixed known issues. | Windows stable · Mac public beta |
| V0.3.7 | Variant pricing, missing costs, text checks and AI updates | Windows stable · Mac public beta |
| V0.3.6 | Six CLI integrations and model profiles | Windows stable · Mac public beta |
| V0.3.5 | Faster loading, variant checks and purchase price warnings | Windows stable · Mac public beta |
| V0.3.3 | Bundled early-bird poster with offline viewing | Released |
| V0.3.2 | Separate app and data folders, optional shortcut and launch, and offers in Account & Plans | Released |
| V0.3.1 | Home announcements, cached account details and local listing previews | Released |
| V0.3.0 (b0005) | Listing center, batch collection, AI assistance, pricing, store/category profiles, publishing status and revision, email accounts and plans, collector extension, software updates and onboarding guides | Released |

Subsequent fixes within the same display version use distinct build identifiers. See [Releases](https://github.com/nf2huochao/wutong-fpzs/releases) for the actual release date, build and change log.
