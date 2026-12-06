<h1 align="center">🤝 วิธีร่วมพัฒนา <sub>(Contributing)</sub></h1>

<p align="center">
  คู่มือนี้พาตั้งแต่ clone โปรเจกต์จนถึง merge pull request ได้โดยไม่ต้องถามใคร<br>
  <i>This guide takes you from a fresh clone to a merged pull request without having to ask anyone.</i>
</p>

<p align="center">
  <a href="README.md"><b>← README</b></a>
  &nbsp;·&nbsp;
  <a href="SECURITY.md"><b>🔒 SECURITY.md</b></a>
  &nbsp;·&nbsp;
  <a href="AGENTS.md"><b>🤖 AGENTS.md</b></a>
  &nbsp;·&nbsp;
  <a href="#english">English ↓</a>
</p>

> ⚠️ ไฟล์นี้มีสองภาษาในไฟล์เดียว **แก้ส่วนภาษาไทยต้องแก้ส่วนภาษาอังกฤษใน commit เดียวกันเสมอ** (และกลับกัน)
> This file is bilingual. **Change the Thai and English sections together, in the same commit.**

---

## 🇹🇭 ภาษาไทย

> 🛑 **หน้าเว็บเชื่อมกับฐานข้อมูลจริงของร้าน** แม้จะเปิดในเครื่อง อย่ากดปุ่มที่สร้าง แก้ หรือลบข้อมูล
> ทดสอบกฎฐานข้อมูลบน emulator เท่านั้น (`cd tests && npm test`)

### 1. ติดตั้ง

ต้องมี **Node.js 24**, **Java 21 ขึ้นไป** (สำหรับ Firestore emulator) และ Git

```bash
git clone https://github.com/Joeboontoub/order-in-store.git
cd order-in-store
cd tests && npm ci && npm test      # เทสต์กฎ Firestore บน emulator ในเครื่อง
cd ../worker && npm ci              # ถ้าจะแก้ Worker
```

### 2. โครงสร้างโปรเจกต์

```
public/               หน้าเว็บ (ไม่มีขั้นตอน build) ลูกค้า: index, cart  พนักงาน: orders, products, stock, summary, login
public/js/            โค้ดที่ใช้ร่วมกัน: firebase-config, staff-auth, escape-html, shop-api
firestore.rules       กฎว่าใครอ่านหรือเขียนอะไรได้
tests/                เทสต์ของกฎ ทั้งกรณีที่ต้องผ่านและต้องถูกปฏิเสธ (Firebase emulator)
worker/               Cloudflare Worker: แจ้งเตือน Telegram และค้นบิล
scripts/              check-bilingual.mjs ตรวจว่าเอกสารมีครบสองภาษา
```

### 3. การตัดสินใจด้านดีไซน์ (กรุณาคงไว้ หรือคุยกันก่อนเปลี่ยน)

| การตัดสินใจ | เหตุผล |
| --- | --- |
| ความลับทั้งหมดอยู่ใน Cloudflare Worker ไม่อยู่ในหน้าเว็บ | หน้าเว็บเป็นสาธารณะ token ที่เคยอยู่ใน `cart.html` หลุดและต้อง revoke |
| ลูกค้าสร้างออร์เดอร์ได้อย่างเดียว อ่านได้เฉพาะพนักงาน | ออร์เดอร์มีชื่อและเบอร์โทรลูกค้า (PDPA) |
| แก้ `firestore.rules` ต้องเพิ่มเทสต์ทั้งกรณีที่ผ่านและถูกปฏิเสธ | กฎที่ผิดจะเปิดข้อมูลลูกค้าให้ทุกคน และ CI จะไม่ให้ merge ถ้าเทสต์ล้ม |
| บัญชีบอทของ Worker มีสิทธิ์น้อยที่สุด | ถ้ารหัสบอทหลุด ความเสียหายจำกัด |
| HTML ธรรมดา ไม่มีขั้นตอน build | ร้านเล็ก แก้ไขง่าย deploy ได้ทันที |
| ทุกอย่างบน GitHub มีสองภาษา (ไทยก่อน แล้วอังกฤษ) | ให้คนที่ไม่เก่งภาษาอังกฤษตามงานได้ทุกขั้น และถ้าแยกไฟล์ ฉบับแปลจะค่อย ๆ ไม่ตรงกัน |

### 4. ขั้นตอนการแก้ไข

1. **เลือกหรือเปิด issue** ใช้ template แจ้งปัญหาหรือขอเพิ่ม และห้ามใส่ข้อมูลลูกค้า
2. **สร้าง branch** จาก `main` ล่าสุด: `git switch main && git pull && git switch -c fix/short-description`
3. **แก้งาน** ให้มีเรื่องเดียวต่อ PR
4. **ตรวจในเครื่อง** ด้วยคำสั่งเดียวกับที่ CI รัน:
   ```bash
   node scripts/check-bilingual.mjs
   cd tests && npm test
   cd ../worker && npx wrangler deploy --dry-run
   ```
5. **Commit** บรรทัดแรกใช้รูปแบบ `English / ไทย` ขึ้นต้นด้วยคำกริยา รวมไม่เกิน ~72 ตัวอักษร เช่น
   `Add stock alert / เพิ่มแจ้งเตือนสต็อก` ถ้ายาวเกิน ให้บรรทัดแรกเป็นอังกฤษ แล้วใส่ภาษาไทยเป็นบรรทัดแรกของเนื้อหา
   เนื้อหาอธิบายว่า*ทำไม* เป็นภาษาไทยก่อนแล้วตามด้วยอังกฤษ
6. **Push แล้วเปิด pull request** ตั้งชื่อ PR แบบเดียวกับ commit (PR จะถูก squash และชื่อ PR จะกลายเป็น commit บน `main`)
   เขียนภาษาไทยก่อน แล้วตามด้วยอังกฤษใต้เส้น `---` ใส่ `Closes #<เลข issue>`
7. **เอกสารสองภาษา** ถ้าแก้ README, CONTRIBUTING หรือ SECURITY ต้องแก้ทั้งสองภาษาใน commit เดียวกัน

### 5. รีวิวและปล่อยขึ้นระบบจริง

- **GitHub บังคับกฎเหล่านี้ด้วย ruleset:**

  | ตั้งค่า | ทำไม |
  | --- | --- |
  | `main`: ต้องผ่าน PR และ CI (`check-build`) ห้าม force push ห้ามลบ ใช้กับผู้ดูแลด้วย | กฎฐานข้อมูลหรือเอกสารที่ไม่ผ่านการตรวจจะเข้า `main` ไม่ได้ |
  | จำนวนคน approve ที่ต้องมี: **0** | ตอนนี้มีผู้ดูแลคนเดียว และ GitHub ไม่ให้ approve PR ของตัวเอง **เมื่อมีคนเข้าทีมเพิ่ม ให้เปลี่ยนเป็น 1** และเปิด "Require review from Code Owners" |
  | merge ได้แบบ squash อย่างเดียว และลบ branch อัตโนมัติหลัง merge | `main` มีหนึ่ง commit ต่อหนึ่งเรื่อง |
  | Dependabot, secret scanning และ push protection | ดู [SECURITY.md](SECURITY.md) |

- **การ deploy ทำด้วยมือโดยผู้ดูแลเท่านั้น และเปลี่ยนร้านจริงทันที:**
  ```bash
  firebase deploy --only firestore:rules   # กฎฐานข้อมูล (หลังเทสต์ผ่าน)
  firebase deploy --only hosting           # หน้าเว็บ
  cd worker && npx wrangler deploy         # Worker
  ```
  แก้ระบบที่ใช้งานจริงทีละขั้น: สำรองข้อมูลก่อน ทดสอบบน emulator หรือ preview channel แล้วค่อยขึ้นจริง

---

<a id="english"></a>

## 🇬🇧 English

> 🛑 **The pages talk to the shop's real database**, even when served locally. Do not click buttons that create,
> change or delete data. Test database rules on the emulator only (`cd tests && npm test`).

### 1. Set up

You need **Node.js 24**, **Java 21+** (for the Firestore emulator) and Git.

```bash
git clone https://github.com/Joeboontoub/order-in-store.git
cd order-in-store
cd tests && npm ci && npm test      # Firestore rules tests on the local emulator
cd ../worker && npm ci              # if you will change the Worker
```

### 2. How the project is organised

```
public/               the pages (no build step). Customer: index, cart. Staff: orders, products, stock, summary, login
public/js/            shared code: firebase-config, staff-auth, escape-html, shop-api
firestore.rules       who may read or write what
tests/                allow + deny tests for the rules (Firebase emulator)
worker/               Cloudflare Worker: Telegram alerts and bill lookup
scripts/              check-bilingual.mjs keeps the docs bilingual
```

### 3. Design decisions (please keep them, or discuss first)

| Decision | Why |
| --- | --- |
| All secrets live in the Cloudflare Worker, never in the pages | The pages are public; a token in `cart.html` once leaked and had to be revoked. |
| Customers may only create orders; only staff can read them | Orders contain customer names and phone numbers (PDPA). |
| Changes to `firestore.rules` need allow and deny tests | A wrong rule exposes customer data to anyone, and CI blocks the merge if tests fail. |
| Least-privilege bot account for the Worker | A leaked bot password does limited damage. |
| Plain HTML, no build step | A small shop's site: easy to change, deploys immediately. |
| Everything on GitHub is bilingual (Thai first, then English) | Teammates who are not strong in English can follow every step; separate translations drift. |

### 4. Making a change

1. **Pick or open an issue** with the bug or feature template, and leave customer data out of it.
2. **Create a branch** from an up-to-date `main`: `git switch main && git pull && git switch -c fix/short-description`
3. **Make the change.** One topic per PR.
4. **Check locally**, the same checks CI runs:
   ```bash
   node scripts/check-bilingual.mjs
   cd tests && npm test
   cd ../worker && npx wrangler deploy --dry-run
   ```
5. **Commit** with an `English / ไทย` subject, imperative, under ~72 characters, e.g.
   `Add stock alert / เพิ่มแจ้งเตือนสต็อก`. If both do not fit, English subject and Thai as the first body line.
   Explain _why_ in the body, in Thai and then English.
6. **Push and open a pull request.** Title it like a commit (PRs are squash-merged, so the title becomes the commit on
   `main`). Write Thai first, then English below the `---` line. Add `Closes #<issue>`.
7. **Bilingual docs.** When you change README, CONTRIBUTING or SECURITY, change both languages in the same commit.

### 5. Review and release

- **GitHub enforces these rules with rulesets:**

  | Setting | Why |
  | --- | --- |
  | `main`: pull request and passing CI (`check-build`) required; no force push or deletion; applies to the maintainer too | Rules or docs that fail the checks cannot reach `main`. |
  | Required approvals: **0** | There is one maintainer, and GitHub does not let you approve your own PR. **When a teammate joins, raise it to 1** and turn on "Require review from Code Owners". |
  | Squash merge only; branches deleted after merge | One commit per topic on `main`. |
  | Dependabot, secret scanning and push protection | See [SECURITY.md](SECURITY.md). |

- **Deploying is manual, done only by the maintainer, and changes the live shop immediately:**
  ```bash
  firebase deploy --only firestore:rules   # database rules (after the tests pass)
  firebase deploy --only hosting           # the pages
  cd worker && npx wrangler deploy         # the Worker
  ```
  Change a live system in small steps: back up first, test on the emulator or a preview channel, then release.
