<div align="center">

# DroploPay

### Automated payment gateway for Bangladesh 🇧🇩

Accept **bKash, Nagad, Rocket, Upay, Bangla QR & bank transfer** — verified automatically by SMS.<br>
Money goes straight to your own account. No merchant account needed.

[🌐 Website](https://droplopay.com) •
[🎁 Start free](https://droplopay.com/register.php) •
[🧪 Live demo](https://demo.droplopay.com/demo) •
[💬 Discord](https://discord.gg/kB5eECvszk)

</div>

---

## 🧩 Official plugins & SDKs

| Platform | Repository | Language |
|---|---|---|
| 🛒 WooCommerce | [droplopay-woocommerce](https://github.com/droplopay/droplopay-woocommerce) | PHP |
| 🖥️ WHMCS | [droplopay-whmcs](https://github.com/droplopay/droplopay-whmcs) | PHP |
| 🐘 PHP (any website) | [droplopay-php](https://github.com/droplopay/droplopay-php) | PHP |

More coming soon: Laravel, SMM panels, Node.js.

## ⚡ How it works

1. Customer pays with bKash / Nagad / Rocket on your DroploPay checkout page
2. The **DroploPay SMS app** on your phone reads the payment SMS
3. The payment is matched and your order is confirmed automatically — in seconds

## 🚀 Two ways to use DroploPay

- **Hosted** — we run everything for you. [Start with the free plan](https://droplopay.com/register.php)
- **Self-hosted** — pay once, run on your own server. [Lifetime licenses](https://droplopay.com/#pricing)

## 🔌 Quick API example

```bash
curl -X POST https://yourname.droplo.online/api/checkout-v2 \
  -H "DROPLOPAY-API-KEY: your-api-key" \
  -H "Content-Type: application/json" \
  -d '{"full_name":"John","email":"john@example.com","amount":"500",
       "redirect_url":"https://site.com/done","cancel_url":"https://site.com/cancel"}'
```

## 💬 Community & support

[![Discord](https://img.shields.io/badge/Discord-Join-5865F2?logo=discord&logoColor=white)](https://discord.gg/kB5eECvszk)
[![Facebook](https://img.shields.io/badge/Facebook-Follow-1877F2?logo=facebook&logoColor=white)](https://facebook.com/droplopay)
[![YouTube](https://img.shields.io/badge/YouTube-Subscribe-FF0000?logo=youtube&logoColor=white)](https://youtube.com/@drolopay)
[![Website](https://img.shields.io/badge/Website-droplopay.com-2f6bff)](https://droplopay.com)
