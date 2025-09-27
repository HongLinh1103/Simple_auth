# Lap6 Simple Auth Demo

## Câu A – Basic Authentication

Truy cập vào URI `/secure`, kết quả trả về:  
**Authentication required**.

![Authentication required](img/authorization1.png)

---

### 🛠️ Các bước đăng nhập
![Basic Auth](img/authorization2.png)
1. Trong **Postman**, vào tab **Authorization**.  
2. Chọn loại **Basic Auth**.  
3. Điền thông tin tài khoản mẫu trong code (ví dụ):  
 - Username: `admin`  
 - Password: `123456`  
4. Nhấn **Send** để gửi request. 
**"You have accessed a protected resource" 🎉**
![Basic Auth](img/authorization3.png)

---

## Câu B – Cookie Authentication

### Đăng nhập với POST `/login`

Truy cập vào URI `/login` với phương thức **POST**, truyền thông tin đăng nhập dạng **JSON** trong body.  
Kết quả trả về:

![Login thành công](img/login1.png)

- Trả về **cookie**  
- Trả về thông báo: **"Logged in !!!"**

![Login thành công](img/login2.png)

![Login thành công](img/login3.png)


---

### Session lưu trong MongoDB

Thông tin đăng nhập session được lưu trong MongoDB:

![Session trong MongoDB](img/login4.png)
