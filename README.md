# fg

[![Recording of richmen.codes: 3D blocks write fg, a smiley, R$ and a heart, then rebuild themselves as the VulcanoPay and Religa logos](assets/blocks.gif)](https://richmen.codes)

dev full stack in Rio de Janeiro. I build products end to end: database, API, screens, deploy, and the bug I shipped with the deploy.

Those blocks are my site, [richmen.codes](https://richmen.codes). There are 738 of them, one per commit. Click them.

## VulcanoPay

[PIX gateway](https://vulcanopayments.com) for people who sell online. The merchant charges by API, payment link or checkout, follows the balance in a panel and withdraws to a PIX key. 582 of the 738 commits live here.

```sh
curl -X POST https://app.vulcanopayments.com/api/v1/charges \
  -H "Authorization: Bearer vk_test_example" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: order-1001" \
  -d '{"amount": 2590, "description": "Order 1001", "external_id": "1001"}'
```

- **Cents are integers.** `2590` is R$ 25,90. Nobody here does math with money in floats.
- **Retry all you want.** Same `Idempotency-Key`, same charge. The buyer does not pay for your timeout.
- **Webhooks are signed.** HMAC-SHA256 with a timestamp, and five retries when your server is having a day.
- **Test keys move no real money.** Break things there.

## Religa

[System for phone repair shops](https://religa.app). A cracked screen comes in and becomes a service order, with photos, parts, price and a technician.

- **Quotes on WhatsApp.** The message is already written. The customer opens a link and approves it, no account needed.
- **Stock that keeps up.** Use a part on an order and it leaves the stock. Cancel the order and it goes back.
- **Warranty with a countdown.** The shop sees what is still covered and for how many days.

First 95 commits in 2 days. `git push` without fear.

## Stack

| Tool | What it does here |
|---|---|
| TypeScript | Complains now, so production does not complain later |
| Next.js | Panel, checkout and API |
| React | Yes, one more `useEffect` |
| Node.js | On the server. It works, nobody touches it |
| PostgreSQL | Keeps the money. No `DELETE` without `WHERE` |
| three.js | The blocks up there |

## Say hi

[Site](https://richmen.codes), [Instagram](https://www.instagram.com/enzo.vulcano) or [TikTok](https://www.tiktok.com/@naovalidou). The code of both products is private, but I like talking about it.
