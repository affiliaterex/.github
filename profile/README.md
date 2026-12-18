<p align="center">
  <img src="https://github.com/affiliaterex/.github/raw/main/profile/icon.png" width="96" alt="AffiliateRex">
</p>

<h3 align="center">Affiliate programs for any product</h3>

<p align="center">
  Your affiliates bring customers. You decide what they earn.<br>
  Any payment gateway, and you pay per conversion. <a href="https://affiliaterex.com">affiliaterex.com</a>
</p>

---

AffiliateRex brings together products that pay for every customer and the people who bring them. It records each affiliate's clicks, attributes the customers they bring and works out their commissions: the first sale, recurring payments, the hold before approval and refunds. Affiliates can invite others, up to three levels per program.

Your product reports signups and payments with a few API calls, whatever it charges with: Stripe, Paddle, Redsys or a bank transfer. Clicks, affiliates and links cost nothing.

<p align="center">
  <img src="https://github.com/affiliaterex/.github/raw/main/profile/company-overview.webp" width="820" alt="An organization's overview in AffiliateRex: clicks, referred customers, commissions owed and its products">
</p>

## Integration

| Call | When |
|---|---|
| `POST /api/v1/programs/{slug}/referrals` | A visitor signs up, with the `aff_click` they arrived with or a coupon |
| `POST /api/v1/programs/{slug}/payments` | A referred customer pays |
| `POST /api/v1/programs/{slug}/refunds` | A payment is refunded, in full or in part |
| `POST /api/v1/programs/{slug}/clicks` | A visitor lands on your site with `?aff=` and no click recorded |

Every call is idempotent and answers with a `status`, so a product can report every customer and payment without checking first. Test keys (`arex_test_…`) keep test data apart from the real one.

`arex.js` records clicks that land straight on your own domain and fills in the signup form, with or without waiting for the visitor's consent.

## For affiliates

Free. Find a program, apply, and share your link, QR code or coupon. You see every click, customer and commission, and when each one is approved.

## Links

- [How it works](https://affiliaterex.com/how-it-works)
- [For companies](https://affiliaterex.com/for-companies) and [for affiliates](https://affiliaterex.com/for-affiliates)
- [Open programs](https://affiliaterex.com/programs)
- [Pricing](https://affiliaterex.com/pricing)
- [Blog](https://affiliaterex.com/blog)
