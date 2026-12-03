# Server Monitoring System

ระบบตรวจสอบสถานะเซิร์ฟเวอร์ (Flask + Docker Compose)

## สมาชิกผู้พัฒนา
- ชื่อ-นามสกุล (รหัสนักศึกษา 6814952003)

## วิธีติดตั้งและรันระบบ
1. Clone repository นี้
2. ตั้งค่าเซิร์ฟเวอร์ที่ต้องการทดสอบใน `config/servers.json`
3. รันคำสั่ง
```
docker compose up --build -d
```
4. เปิด http://localhost:8080

## ผลการทดสอบ

### ตอนปกติ (Online)
![Server Online](docs/screenshots/dashboard-online.png)

### ตอนจำลองการล่ม (Offline)
![Server Offline](docs/screenshots/dashboard-offline.png)