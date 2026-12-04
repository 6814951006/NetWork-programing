<img width="1919" height="992" alt="Screenshot 2026-12-04 102352" src="https://github.com/user-attachments/assets/636b2f9b-cd2e-4dfb-a446-608d1084b0ad" /># ระบบตรวจสอบสถานะเซิร์ฟเวอร์ (Server Status Monitor)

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
<img width="1918" height="1040" alt="Screenshot 2026-12-04 100504" src="https://github.com/user-attachments/assets/7941c4f2-792a-4055-b2a1-67cda7f5814e" />
##ภาพแสดงสถานะระบบตอนจำลองการล่ม (Offline)
<img width="1919" height="992" alt="Screenshot 2026-12-04 102352" src="https://github.com/user-attachments/assets/6f61ff79-d978-4791-9888-1be0d1042bdd" />
### หน้าจอแสดงสถานะเซิร์ฟเวอร์ (Frontend)
![หน้าจอแสดงผลการทำงานของระบบ](images/result.png)
![alt text](image.png)
### การทำงานของ Container ใน Docker
<img width="1919" height="998" alt="Screenshot 2026-12-04 100636" src="https://github.com/user-attachments/assets/17fe1c6f-161d-4bd4-9a30-c5a78609cab9" />
<img width="1919" height="639" alt="Screenshot 2026-12-04 100644" src="https://github.com/user-attachments/assets/11e8eac4-2555-4463-a614-2391fdacab17" />
