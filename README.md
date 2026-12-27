# EXP100 Global Parcel Tracking Widget & Multilingual API

[![Website](https://img.shields.io/badge/Live-exp100.com-ff6a00)](https://exp100.com/)
[![Languages](https://img.shields.io/badge/Languages-14%20Native%20Portals-1f6feb)](https://exp100.com/en/)
[![Carriers](https://img.shields.io/badge/Carriers-52%20Official%20Networks-2da44e)](https://exp100.com/zh/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

**Zero phone-number gates. 52 global & Southeast Asia carriers. Instant 14-language tracking milestone translation (including Khmer ↔ Chinese ↔ English).**

Embed a free, lightweight, responsive parcel tracking box into any **Shopify, WooCommerce, WordPress, Wix, or custom HTML** storefront with **1 line of HTML** — reduce *"Where Is My Order?" (WISMO)* support tickets immediately.

---

## 1. Quick Start — 1-Line Free Embed Widget

Paste the snippet below anywhere in your website HTML (supports `en`, `zh`, `km`, `th`, `vi`, `id`, `ms`, `ja`, `ko`, `fr`, `de`, `es`, `ar`, `zh-tw`):

```html
<iframe
  src="https://exp100.com/en/embed"
  title="EXP100 Global Parcel Tracking"
  style="width:100%;max-width:720px;height:420px;border:0;border-radius:14px;overflow:hidden;"
  loading="lazy">
</iframe>
```

- **Chinese portal embed**: `https://exp100.com/zh/embed`
- **Khmer (ភាសាខ្មែរ) portal embed**: `https://exp100.com/km/embed`
- **Live Widget Generator**: https://exp100.com/en/widget

Open [`demo.html`](./demo.html) locally in any browser to preview the live widget.

---

## 2. Public Zero-Phone4 Tracking & Translation API

- **OpenAPI 3.1 Spec**: https://exp100.com/openapi.json
- **LLM Knowledge Feed**: https://exp100.com/llms.txt

### Track a Parcel (Auto-Carrier Detection)
```bash
curl "https://exp100.com/api/v1/track?no=SF0206653274441&lang=en"
```

### Translate Foreign / Khmer Logistics Milestones to Chinese or English
```bash
curl "https://exp100.com/api/v1/translate?lang=zh&text=%E1%9E%80%E1%9F%86%E1%9E%96%E1%9E%BB%E1%9E%84%E1%9E%85%E1%9F%82%E1%9E%80%E1%9E%85%E1%9E%B6%E1%9E%99"
```

---

## 3. Featured China–Cambodia Cross-Border & Khmer Tracking Portals

| Portal | Description | URL |
| :--- | :--- | :--- |
| **China–Cambodia Consolidation** | Taobao / Pinduoduo / 1688 Guangzhou warehouse consolidation tracking (中柬集运快递查询) | https://exp100.com/zh/consolidation-tracking |
| **China to Cambodia Express** | Air, land/truck, sea & -18°C cold chain parcel tracking (中国到柬埔寨快递查询) | https://exp100.com/zh/china-to-cambodia-tracking |
| **Phnom Penh ↔ Sihanoukville** | Cambodia 25-province domestic parcel tracking (金边到西港快递查询) | https://exp100.com/zh/phnom-penh-to-sihanoukville-tracking |
| **Khmer Trajectory Translator** | 1-second Khmer to Chinese logistics milestone translator (高棉语轨迹一键翻译中文) | https://exp100.com/zh/khmer-tracking-translator |
| **Volumetric Weight / CBM Calculator** | Air & sea chargeable weight calculator | https://exp100.com/en/calculator |

---

## 4. Official Logistics Ecosystem

- **EXP100 Global Tracking**: https://exp100.com (`exp100.cn`)
- **V Express Retail Consolidation (China → Cambodia)**: https://www.vexpress.com.cn
- **V Global B2B Commercial Freight**: https://vet56.com
- **Business & Carrier API Onboarding**: `bd@exp100.com`

---

## License

MIT License — free for commercial and non-commercial websites.
