# 🧭 Survival Coach — Dashboard

> "ถ้าวันหนึ่ง AI หายไป ฉันต้องรอดเองได้"
> อ่านดีไซน์ทั้งหมดที่ [[design]]

ตารางด้านล่างต้องลง plugin **Dataview** ก่อน (Settings → Community plugins → Browse → "Dataview")

## 🔓 ปลดล็อกแล้ว
```dataview
TABLE pass1 AS "ผ่านครั้งที่ 1", pass2 AS "ผ่านครั้งที่ 2"
FROM "topics"
WHERE type = "topic" AND status = "unlocked"
SORT topic ASC
```

## 📗 ผ่านครั้งที่ 1 (รอผ่านอีกครั้ง ห่างกัน ≥ 3 วัน)
```dataview
TABLE pass1 AS "ผ่านครั้งที่ 1", explained AS "เขียนอธิบายแล้ว"
FROM "topics"
WHERE type = "topic" AND status = "pass1"
SORT pass1 ASC
```

## 📘 กำลังเรียน
```dataview
TABLE created AS "เริ่ม"
FROM "topics"
WHERE type = "topic" AND status = "learning"
SORT created ASC
```

## 💸 หนี้ค้าง
```dataview
TABLE topic AS "เรื่อง", created AS "ติดหนี้เมื่อ", reason AS "rush เพราะ"
FROM "debt"
WHERE type = "debt" AND status = "open"
SORT created ASC
```

## 🛠 ระบบ
- [[friction]] — จุดที่ระบบขัดใจ
- [[changelog]] — การแก้ระบบ
- คำสั่ง: `/rush <เหตุผล>` · `/rush off` · `/repay` · `/delegate` · `/delegate off` · `/friction <เรื่อง>`
