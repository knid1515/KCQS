# KCQS V1.0 — Test report
ทดสอบใน execution environment ไม่ได้ Deploy เข้าบัญชี Google

| การตรวจ | ผล |
|---|---|
| Node syntax: code.gs / Setup.gs / javascript.html / GitHub index | PASS |
| ตรวจจำนวน 22 ตาราง 100 ข้อ 20 ธีม 20 ตัวละคร 12 ประเภท 8 โหมด | PASS |
| การ login ด้วย mock, ปฏิเสธ admin ไม่มี token | PASS |
| session token, ไม่ส่งเฉลยใน next, สุ่มข้อไม่ซ้ำ | PASS |
| กันคำตอบซ้ำ, คำนวณคะแนนฝั่ง engine | PASS |
| โหมดสอบไม่ส่ง feedback | PASS |
| อัตนัยรอตรวจ และคำนวณคะแนนใหม่เมื่อครูตรวจ | PASS |
| เกียรติบัตรตามเกณฑ์, จำนวนครั้งสอบ | PASS |
| grading multi/fill/order/match/essay | PASS |
| GAS mock: เปิดชีตเดิม 22 ชีต, setup ซ้ำไม่ลบ, เลข 0 นำหน้า | PASS |
| เบราว์เซอร์จริง / Mobile layout / click / screenshot | BLOCKED — Chromium executable ไม่พบใน environment; Playwright เปิด browser ไม่ได้ |
| GAS Live: Deploy, permission, cache, hash cost, concurrency, Google Sheets write | NOT RUN — ต้องติดตั้งในบัญชีจริง |
| ทดสอบ GitHub Pages live และ Web App launch | NOT RUN — ยังไม่เผยแพร่ |
| ทดสอบพิมพ์ A4 / เกียรติบัตรจริงและเสียง | NOT RUN |
| 27 คนพร้อมกัน / 1,500 คำถาม | NOT RUN — ต้อง load test จริง |

คำสั่งที่ใช้: node tests/test-engine.js, node tests/test-gas-mock.js, node --check แต่ละ JS block
test-browser.py แนบเพื่อทดสอบต่อหลังติดตั้ง Playwright/Chromium; การทดสอบนี้ยังไม่ผ่านขั้นเปิดเบราว์เซอร์ จึงไม่อ้างว่า UI ทำงานผ่านแล้ว
