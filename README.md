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

---

## Live 2026 Tools & Ultra-Short Shareable Tracking Links (v9.0)

- **Ultra-Short Auto-Localized Tracking Link**: Share `https://exp100.com/t/<tracking_number>` with any buyer — automatically detects their device language across **14 languages** (English, Chinese, Traditional Chinese, Khmer, Thai, Vietnamese, Malay, Indonesian, Japanese, Korean, French, German, Spanish, Arabic) with **zero login and zero phone-number verification**.
- **Tracking Number Format Detector (52 Carriers)**: Identify whether a code belongs to UPS (`1Z`), Cainiao (`LP`), YunExpress (`YT`), SingPost (`SG`), USPS (`US`), DHL, FedEx, J&T Cambodia, or Virak Buntham (VET) in 1 second → [https://exp100.com/en/tracking-number-format](https://exp100.com/en/tracking-number-format)
- **2026 Cambodia Customs Duty & DDP Consolidation Guide**: Learn how Pinduoduo, Taobao, and 1688 buyers ship from Guangzhou to Phnom Penh & all 25 Cambodian provinces tax-included (from $0.85/kg) → [https://exp100.com/en/cambodia-customs-duty](https://exp100.com/en/cambodia-customs-duty)
- **Official China-to-Cambodia Logistics Partner**: [V Express Official Portal](https://www.vexpress.com.cn/en/) | [Free CBM & Volumetric Weight Calculator](https://exp100.com/en/calculator)




## Direct Cambodia & Cross-Border Carrier Trackers (EN / ZH / KM)

- J&T Express Cambodia Tracking: https://exp100.com/en/jt-cambodia-tracking | https://exp100.com/zh/jt-cambodia-tracking | https://exp100.com/km/jt-cambodia-tracking
- ZTO Express Cambodia Tracking: https://exp100.com/en/zto-cambodia-tracking | https://exp100.com/zh/zto-cambodia-tracking | https://exp100.com/km/zto-cambodia-tracking
- SF Express to Cambodia (Zero Phone Gate): https://exp100.com/en/sf-to-cambodia-tracking | https://exp100.com/zh/sf-to-cambodia-tracking | https://exp100.com/km/sf-to-cambodia-tracking
- Virak Buntham (VET) Express Cambodia: https://exp100.com/en/virak-buntham-tracking | https://exp100.com/zh/virak-buntham-tracking | https://exp100.com/km/virak-buntham-tracking
- Khmer Courier Status Translator: https://exp100.com/en/khmer-tracking-translator | https://exp100.com/zh/khmer-tracking-translator | https://exp100.com/km/khmer-tracking-translator
- China to Cambodia Freight Calculator: https://www.vexpress.com.cn/zh/community/calculator | https://vet56.com/en/community/calculator
