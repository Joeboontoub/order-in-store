<h1 align="center">🔒 ความปลอดภัย <sub>(Security policy)</sub></h1>

<p align="center">
  <a href="README.md"><b>← README</b></a>
  &nbsp;·&nbsp;
  <a href="#english">English ↓</a>
</p>

> ⚠️ ไฟล์นี้มีสองภาษาในไฟล์เดียว **แก้ภาษาหนึ่งต้องแก้อีกภาษาใน commit เดียวกัน**
> This file is bilingual. **Change the Thai and English sections together, in the same commit.**

---

## 🇹🇭 ภาษาไทย

### แจ้งช่องโหว่

**อย่าเปิด issue สาธารณะ** ให้แจ้งแบบส่วนตัวที่
[Security → Report a vulnerability](https://github.com/Joeboontoub/order-in-store/security/advisories/new)
ผู้ดูแลจะตอบกลับภายใน 7 วัน และจะเปิดเผยรายละเอียดหลังจากแก้ไขแล้วเท่านั้น
ห้ามทดสอบโดยการอ่าน แก้ หรือลบข้อมูลจริงในฐานข้อมูลของร้าน

### ขอบเขต

- เว็บ https://jojutjan.web.app, กฎ `firestore.rules` และ Cloudflare Worker ใน `worker/` (ดูแลเฉพาะ `main` ล่าสุด)
- ระบบเก็บ**ชื่อและเบอร์โทรลูกค้า** ช่องโหว่ที่ทำให้อ่านข้อมูลนี้ได้ถือเป็นเรื่องร้ายแรงที่สุด

### ความลับอยู่ที่ไหน

| ความลับ | เก็บที่ |
| --- | --- |
| `TELEGRAM_TOKEN`, `TELEGRAM_CHAT_ID`, `BOT_EMAIL`, `BOT_PASSWORD` | Cloudflare Worker secrets (`npx wrangler secret put`) ไม่อยู่ใน repo |
| Firebase web API key | อยู่ในหน้าเว็บและ `worker/wrangler.toml` **ไม่ใช่ความลับตามการออกแบบของ Firebase** การเข้าถึงข้อมูลถูกควบคุมด้วย `firestore.rules` และควรจำกัด key ใน Google Cloud Console ให้ใช้ได้เฉพาะจาก `jojutjan.web.app` และ `jojutjan.firebaseapp.com` |

### เหตุการณ์ที่ผ่านมา

token ของ Telegram bot เคยอยู่ใน `public/cart.html` (ส.ค.–พ.ย. 2026) token นั้น **ถูก revoke แล้ว** และยังคงเห็นได้ในประวัติ git แต่ใช้งานไม่ได้
ตอนนี้การส่งข้อความผ่าน Worker ที่เก็บ token ใหม่เป็นความลับ และเปิด secret scanning กับ push protection ไว้เพื่อบล็อกไม่ให้เกิดซ้ำ

### สิ่งที่ repo นี้ทำไว้แล้ว

| มาตรการ | ป้องกันอะไร |
| --- | --- |
| `firestore.rules` พร้อมเทสต์ทั้งกรณีที่ต้องผ่านและต้องถูกปฏิเสธ (รันใน CI) | ลูกค้าอ่านข้อมูลคนอื่นไม่ได้ และกฎที่ถูกแก้ผิดจะ merge ไม่ได้ |
| บัญชีบอทของ Worker มีสิทธิ์น้อยที่สุด | ถ้ารหัสของบอทหลุด ก็อ่านได้แค่ออร์เดอร์ แก้หรือลบไม่ได้ |
| `escapeHtml()` ทุกจุดที่แสดงข้อมูลลูกค้า | XSS ผ่านชื่อลูกค้า |
| Secret scanning + push protection | GitHub บล็อกการ push ที่มี token หรือ key |
| Dependabot alerts และ security updates | แจ้งเตือนและเปิด PR เมื่อ dependency มีช่องโหว่ |
| Ruleset ของ `main` | ต้องผ่าน pull request และ CI ห้าม force push และห้ามลบ branch |
| CI ใช้สิทธิ์แค่อ่าน ไม่มี secret ไม่ deploy และล็อก action ด้วย commit SHA | action ที่ถูกแก้ไขหรือถูกยึด tag จะไม่ถูกนำมารัน |

---

<a id="english"></a>

## 🇬🇧 English

### Reporting a vulnerability

**Do not open a public issue.** Report it privately at
[Security → Report a vulnerability](https://github.com/Joeboontoub/order-in-store/security/advisories/new).
The maintainer replies within 7 days and discloses details only after a fix is released.
Do not test by reading, changing or deleting real data in the shop's database.

### Scope

- The site https://jojutjan.web.app, `firestore.rules` and the Cloudflare Worker in `worker/` (latest `main` only).
- The system stores **customer names and phone numbers**. Anything that exposes them is the most serious kind of issue.

### Where secrets live

| Secret | Stored in |
| --- | --- |
| `TELEGRAM_TOKEN`, `TELEGRAM_CHAT_ID`, `BOT_EMAIL`, `BOT_PASSWORD` | Cloudflare Worker secrets (`npx wrangler secret put`), never in this repository |
| Firebase web API key | In the pages and `worker/wrangler.toml`. **Not a secret by Firebase's design**: data access is controlled by `firestore.rules`. Restrict the key in Google Cloud Console to `jojutjan.web.app` and `jojutjan.firebaseapp.com`. |

### Past incident

A Telegram bot token was embedded in `public/cart.html` (Aug–Nov 2026). That token **has been revoked**; it is still visible in git history but no longer works.
Alerts now go through the Worker, which holds a new token as a secret, and secret scanning with push protection is on to stop it happening again.

### What this repository already does

| Measure | Protects against |
| --- | --- |
| `firestore.rules` with allow and deny tests (run in CI) | Customers cannot read others' data, and a broken rule change cannot be merged |
| Least-privilege bot account for the Worker | A leaked bot password can only read orders, not change or delete them |
| `escapeHtml()` wherever customer data is shown | XSS through customer names |
| Secret scanning + push protection | GitHub blocks pushes that contain tokens or keys |
| Dependabot alerts and security updates | Alerts and opens PRs when a dependency has a vulnerability |
| Ruleset on `main` | Changes need a pull request and passing CI; no force pushes or deletion |
| CI with read-only permissions, no secrets, no deploys, actions pinned to commit SHAs | A modified or hijacked action tag cannot run |
