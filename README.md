# ระบบตรวจสอบสถานะเซิร์ฟเวอร์ (Server Status Monitor)

ระบบสำหรับตรวจสอบสถานะการเชื่อมต่อของเซิร์ฟเวอร์แบบ Real-time

## สมาชิกผู้พัฒนา
- Boonyali jantaon -6814951006

## วิธีการติดตั้งและรันระบบ
1. Clone repository นี้ไปยังเครื่องคอมพิวเตอร์ของคุณ
2. ตั้งค่าเซิร์ฟเวอร์ที่ต้องการทดสอบใน `config/servers.json`
3. รันคำสั่ง:
   ```bash
   docker-compose up -d --build
   ```
4. เปิดเบราว์เซอร์และเข้าไปที่ `http://localhost:8080`
##Load-Balance
<img width="1919" height="390" alt="image" src="https://github.com/user-attachments/assets/f7fd16e0-b393-4147-95ee-783341c19136" />
##ภาพแสดงสถานะระบบตอนปกติ (Online)
![alt text](image-1.png)
##ภาพแสดงสถานะระบบตอนจำลองการล่ม (Offline)
![alt text](image-4.png)
### หน้าจอแสดงสถานะเซิร์ฟเวอร์ (Frontend)
![หน้าจอแสดงผลการทำงานของระบบ](images/result.png)
![alt text](image.png)
### การทำงานของ Container ใน Docker
![alt text](image-2.png)
![alt text](image-3.png)
