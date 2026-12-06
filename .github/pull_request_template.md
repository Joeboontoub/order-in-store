<!--
ชื่อ PR / PR title: "English / ไทย" เช่น "Add stock alert / เพิ่มแจ้งเตือนสต็อก" (ไม่เกินประมาณ 72 ตัวอักษร)
เขียนภาษาไทยก่อน แล้วเขียนเนื้อหาเดียวกันเป็นภาษาอังกฤษใต้เส้น ---
Write Thai first, then the same content in English below the --- line.
-->

## ทำอะไร

<!-- เปลี่ยนอะไร 1–2 ประโยค -->

## ทำไม

<!-- ปัญหาหรือเป้าหมาย  Closes #<เลข issue> -->

## ฝากผู้ตรวจ

<!-- จุดที่ไม่แน่ใจ, trade-off, งานที่จะทำต่อ -->

---

## What

<!-- What changes, in 1–2 sentences. -->

## Why

<!-- The problem or goal. Closes #<issue> -->

## Notes for the reviewer

<!-- Anything uncertain, trade-offs, follow-ups. -->

---

## ทดสอบอย่างไร / How I tested it

- [ ] `cd tests && npm test` (กฎ Firestore บน emulator / Firestore rules on the emulator)
- [ ] `node scripts/check-bilingual.mjs` (เอกสารสองภาษา / bilingual docs)
- [ ] แก้ `firestore.rules` แล้วเพิ่มเทสต์ทั้งกรณีที่ต้องผ่านและต้องถูกปฏิเสธ / Changed `firestore.rules` and added allow + deny tests
- [ ] แก้ Worker แล้วทดสอบด้วย `npx wrangler dev` / Changed the Worker and tried it with `npx wrangler dev`
- [ ] ดูหน้าเว็บบนจอมือถือ / Checked the pages on a phone-sized screen (UI changes)

<!-- ภาพหน้าจอเมื่อแก้ UI / Screenshots for UI changes -->
