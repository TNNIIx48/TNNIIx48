# Plaintext

> **คำศัพท์จาก:** [ISC2 CISSP Student Glossary](https://www.isc2.org/certifications/cissp/cissp-student-glossary)
> **หมวด:** Cryptography (วิทยาการเข้ารหัสลับ)
> **คำพ้อง:** Cleartext, Clear text

---

## 📖 1. นิยาม (Definition)

### นิยามต้นทางจาก ISC2 CISSP Glossary

> *"The message in its natural format has not been turned into a secret."*
> — ISC2, CISSP Glossary – Student Guide

### นิยามจากแหล่งอื่นที่น่าเชื่อถือ — NIST CSRC Glossary

| # | นิยาม | แหล่งที่มา |
|---|---|---|
| 1 | *"Intelligible data that has meaning and can be read or acted upon without the application of decryption."* (Also known as cleartext) | NIST SP 800-20; NIST SP 800-67 Rev. 2 |
| 2 | *"Intelligible data that has meaning and can be understood without the application of decryption."* | NIST SP 800-57 Part 1 Rev. 5 |
| 3 | *"Data that is input to an encryption process."* | CNSSI 4009-2022 (จาก IETF RFC 4949) |

🔗 อ้างอิง: <https://csrc.nist.gov/glossary/term/plaintext>

<!-- TODO: ถ้าผู้สอนต้องการนิยามจาก LPI Security Essentials หรือ CompTIA Courseware ให้เพิ่มแถวในตารางด้านบน -->

### 💡 สรุปความเข้าใจ

**Plaintext** คือ ข้อมูลในรูปแบบปกติที่ **คนหรือโปรแกรมอ่านและเข้าใจได้ทันที โดยไม่ต้องถอดรหัส**
เป็น **ข้อมูลขาเข้า (input)** ของกระบวนการเข้ารหัส (Encryption) และเป็น **ผลลัพธ์ (output)** ของกระบวนการถอดรหัส (Decryption)

```
 Plaintext  ──[ Encryption + Key ]──▶  Ciphertext
 "Hello"                               "8f3a9c..."

 Ciphertext ──[ Decryption + Key ]──▶  Plaintext
 "8f3a9c..."                           "Hello"
```

> ⚠️ Plaintext **ไม่ได้หมายถึงแค่ "ข้อความตัวอักษร"** — ไฟล์รูปภาพ เสียง หรือข้อมูลไบนารีใด ๆ ที่ยังไม่ถูกเข้ารหัส ก็นับเป็น plaintext ได้

---

## 🌐 2. คำแปลด้วย GenAI (อย่างน้อย 2 เครื่องมือ)

**Prompt ที่ใช้:**
```text
แปลคำว่า "Plaintext" ในบริบทของ Cybersecurity / Cryptography เป็นภาษาไทย
พร้อมอธิบายความหมายสั้น ๆ
```

| เครื่องมือ | คำแปล | คำอธิบายที่ได้ |
|---|---|---|
| **Claude** (Anthropic) | ข้อความธรรมดา หรือ ข้อความต้นฉบับ | ข้อมูลที่ยังไม่ได้เข้ารหัส อ่านและเข้าใจได้ทันที เมื่อนำไปเข้ารหัส (Encryption) ด้วยอัลกอริทึมและกุญแจ (Key) จะได้เป็น Ciphertext (ข้อความเข้ารหัส) และเมื่อถอดรหัส (Decryption) ก็จะได้ Plaintext กลับคืนมา |
| **ChatGPT** (OpenAI) | ข้อความธรรมดา (ข้อความต้นฉบับที่ยังไม่เข้ารหัส) | ข้อมูลหรือข้อความที่อยู่ในรูปแบบปกติ ซึ่งมนุษย์สามารถอ่านและเข้าใจได้ ก่อนที่จะถูกนำไปเข้ารหัส (Encryption) |
| **Gemini** (Google) | ข้อความธรรมดา | ข้อความธรรมดา หรือ ข้อมูลที่ยังไม่ถูกเข้ารหัส (ในทางเทคนิคมักนิยมเรียกทับศัพท์ว่า เพลนเท็กซ์) |

**ตัวอย่างผลลัพท์ Claude
![รูปผลลัพท์Claude](../images/Plaintext/Claude.png)

**ตัวอย่างผลลัพท์ Gpt
![รูปผลลัพท์Gpt](../images/Plaintext/Gpt.png)

**ตัวอย่างผลลัพท์ Gemini
![รูปผลลัพท์Gemini](../images/Plaintext/Gemini.png)

<!-- แนบภาพหน้าจอผลลัพธ์ของแต่ละเครื่องมือเป็นหลักฐาน เช่น ![ChatGPT](images/plaintext-chatgpt.png) -->

### 🔍 เปรียบเทียบคำแปล
- ทั้ง 3 เครื่องมือแปล Plaintext ตรงกันว่า "ข้อความธรรมดา" คือข้อมูลที่ยังไม่ถูกเข้ารหัส คนอ่านแล้วเข้าใจได้ทันที
- ในวงการไทยมักใช้ทับศัพท์ว่า **"เพลนเท็กซ์"** หรือแปลว่า **"ข้อความธรรมดา"** / **"ข้อความต้นฉบับ"**
- คำคู่ตรงข้ามคือ **Ciphertext = ข้อความไซเฟอร์ / ข้อความที่ถูกเข้ารหัส**

---

## 🌍 3. ตัวอย่างในโลกความเป็นจริง

### 🏠 ในชีวิตประจำวัน

**1. แชทใน LINE**
ข้อความ *"เย็นนี้กินข้าวที่ไหน?"* ที่เราพิมพ์ในแอปคือ **plaintext** เมื่อกดส่ง แอปจะเข้ารหัสเป็น ciphertext ก่อนส่งผ่านอินเทอร์เน็ต พอถึงเครื่องเพื่อน แอปจะถอดรหัสกลับเป็น plaintext ให้อ่าน

**2. เว็บไซต์ HTTP vs HTTPS**
- `http://` ➜ ข้อมูลส่งแบบ **plaintext** ถ้ามีคนดักฟังใน Wi-Fi สาธารณะ (ร้านกาแฟ สนามบิน) จะเห็นข้อมูลที่เรากรอกได้ทันที
- `https://` 🔒 ➜ ข้อมูลถูกเข้ารหัสก่อนส่ง ผู้ดักฟังเห็นแต่ ciphertext

**3. จดรหัสผ่านในแอป Notes**
การพิมพ์รหัสผ่านเก็บไว้ในโน้ตโทรศัพท์ = เก็บรหัสผ่านแบบ plaintext ถ้ามีคนหยิบมือถือไปเปิดดู จะเห็นรหัสทั้งหมด ควรใช้ Password Manager ที่เข้ารหัสข้อมูลแทน

### 💼 ในชีวิตการทำงาน (อนาคต)

**4. เก็บรหัสผ่านผู้ใช้ใน Database (Developer)**
```sql
-- ❌ ผิด: เก็บรหัสผ่านเป็น plaintext
INSERT INTO users (username, password) VALUES ('tanny', 'MyP@ss123');

-- ✅ ถูก: เก็บเป็นค่า hash (เช่น bcrypt)
INSERT INTO users (username, password)
VALUES ('tanny', '$2b$12$KIX0Q8...hashed...');
```
ถ้าฐานข้อมูลรั่ว รหัสผ่านที่เก็บแบบ plaintext จะถูกนำไปใช้ได้ทันที

**5. Secret ในโค้ดบน GitHub (Cloud / DevOps)**
```yaml
# ❌ ผิด: ใส่ API key เป็น plaintext แล้ว push ขึ้น GitHub
env:
  AWS_SECRET_ACCESS_KEY: "AKIA...xxxx"

# ✅ ถูก: ดึงจาก GitHub Secrets ที่ถูกเข้ารหัสไว้
env:
  AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
```
มีบอทสแกน GitHub หา key ที่หลุดเป็น plaintext ตลอดเวลา และอาจนำไปใช้เปิดเครื่อง Cloud จนเกิดค่าใช้จ่ายมหาศาล GitHub จึงมีฟีเจอร์ **Secret Scanning** คอยแจ้งเตือน

**6. โปรโตคอลเก่าที่ส่งข้อมูลแบบ plaintext (Network / SysAdmin)**

| ❌ ส่งแบบ Plaintext | ✅ ทางเลือกที่เข้ารหัส |
|---|---|
| Telnet | SSH |
| FTP | SFTP / FTPS |
| HTTP | HTTPS |

ใช้โปรแกรม **Wireshark** ดักแพ็กเก็ตของ Telnet จะเห็น username และ password เป็นตัวอักษรชัดเจน

---

## 🔗 คำศัพท์ที่เกี่ยวข้อง

| คำศัพท์ | ความหมายย่อ (ISC2 Glossary) |
|---|---|
| Ciphertext | รูปแบบของ plaintext ที่ถูกเปลี่ยนจนอ่านไม่ออก ยกเว้นผู้รับที่ตั้งใจไว้ |
| Encryption | กระบวนการแปลง plaintext ➜ ciphertext |
| Decryption | กระบวนการแปลง ciphertext ➜ plaintext โดยใช้อัลกอริทึมและกุญแจเดิม |
| Key | ข้อมูลขาเข้าที่ควบคุมการทำงานของอัลกอริทึมเข้ารหัส |

---

## 📚 แหล่งอ้างอิง

1. ISC2. *CISSP Glossary – Student Guide.* <https://www.isc2.org/certifications/cissp/cissp-student-glossary>
2. NIST Computer Security Resource Center. *Glossary: plaintext.* <https://csrc.nist.gov/glossary/term/plaintext>
3. NIST SP 800-57 Part 1 Rev. 5 — *Recommendation for Key Management*
4. CNSSI 4009-2022 — *Committee on National Security Systems (CNSS) Glossary*
