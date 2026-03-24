
![1774361080961](https://github.com/user-attachments/assets/0a21f706-8472-4c54-accf-f83d58bded39)


https://github.com/user-attachments/assets/8781e283-bcf0-4746-a2d5-d3baa6a5e8a0



# โปรเจคนี้ใช้ NGROK ในการเชื่อมต่อกับ LINE

# การตั้งค่า n8n แบบ Standalone

โฟลเดอร์นี้ประกอบด้วยไฟล์ `docker-compose.yml` แบบ standalone ที่เรียบง่าย โดยโฟกัสที่การรันเฉพาะ **n8n** (และใช้ PostgreSQL เป็น Database) เป็นหลัก

## ใช้งานผ่าน Docker Compose

ตั้งค่าระบบ n8n คู่กับฐานข้อมูล PostgreSQL ที่เสถียร โดยมีรูปแบบโครงสร้างคล้ายกับของโปรเจกต์หลัก แต่จะทำงานแยกส่วน (Isolated) ออกมา

1. ตรวจสอบให้แน่ใจว่าไฟล์ `.env` ของคุณมีตัวแปร (Variables) ที่ต้องการครบถ้วน (คุณสามารถแก้ไขค่า Default ที่ถูกสร้างขึ้นมาได้)

2. เริ่มการทำงานของ Container ด้วยคำสั่ง:
   ```bash
   docker-compose up -d
   ```
3. เข้าใช้งานระบบ n8n ได้ผ่าน URL: `http://localhost:5678`

หากต้องการหยุดการทำงานของ Containers ให้ใช้คำสั่ง:
```bash
docker-compose down
```

## วิธีที่ 2: การใช้คำสั่ง `docker run` รันโดยตรง (ไม่ใช้ Compose, ใช้ SQLite DB)

หากคุณต้องการรันแบบคำสั่งเดียวจบด้วย `docker run` ล้วนๆ โดยไม่ใช้ `docker-compose` หรือ `PostgreSQL` คุณสามารถใช้ฐานข้อมูลตัวเล็กอย่าง SQLite ที่ติดมาในตัว n8n ได้ โดยรันคำสั่งนี้:

```bash
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -e N8N_ENCRYPTION_KEY="your-secret-key-replace-me" \
  -e N8N_USER_MANAGEMENT_JWT_SECRET="your-jwt-secret-replace-me" \
  -e N8N_DIAGNOSTICS_ENABLED=false \
  -e N8N_PERSONALIZATION_ENABLED=false \
  -v n8n_data:/home/node/.n8n \
  n8nio/n8n:latest
```

*เพิ่ม Parameter `-v n8n_data:/home/node/.n8n` จะช่วยให้ Workflows และ Credentials ต่างๆ ถูกเก็บบันทึกอย่างถาวรใน Docker Volume ใหม่ โดยไม่เข้าไปปะปนกับข้อมูล Database ของโปรเจกต์ภายนอกอื่นๆ*
