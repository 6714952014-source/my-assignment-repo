# ระบบตรวจสอบสถานะเซิร์ฟเวอร์ (Server Status Monitor)

ระบบสำหรับตรวจสอบสถานะการเชื่อมต่อของเซิร์ฟเวอร์แบบ Real-time

## สมาชิกผู้พัฒนา
- นายวีรภัทร สิทธิประเสริฐ (รหัสนักศึกษา 6714952014)

## วิธีการติดตั้งและรันระบบ
1. Clone repository นี้ไปยังเครื่องคอมพิวเตอร์ของคุณ
2. ตั้งค่าเซิร์ฟเวอร์ที่ต้องการทดสอบใน `config/servers.json`
3. รันคำสั่ง:
   ```bash
   docker-compose up -d
   ```

## ผลการทดสอบการทำงาน

### ภาพแสดงสถานะระบบตอนปกติ (Online)
<img width="1305" height="1018" alt="dashboard-online png" src="https://github.com/user-attachments/assets/4c007a89-3abc-4f18-bea0-cddfcffb6af5" />


### ภาพแสดงสถานะระบบตอนจำลองการล่ม (Offline)
<img width="1920" height="1080" alt="dashboard-offline png" src="https://github.com/user-attachments/assets/135e526a-e51a-4f98-80f9-e1e5839df547" />
