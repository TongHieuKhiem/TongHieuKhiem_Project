### EProject – Microservices System

### Giới thiệu

### EProject là hệ thống được xây dựng theo kiến trúc Microservices, bao gồm các dịch vụ chính:

### Auth Service – Xác thực và quản lý người dùng

### Product Service – Quản lý sản phẩm

### Order Service – Xử lý đơn hàng

### API Gateway – Cổng giao tiếp tập trung giữa client và các service

### RabbitMQ – Message broker hỗ trợ giao tiếp giữa các service

### MongoDB – Cơ sở dữ liệu NoSQL lưu trữ thông tin người dùng, sản phẩm và đơn hàng

---

### Cài đặt

### 1. Tải source code
git clone https://github.com/TongHieuKhiem/22700671_TongHieuKhiem_EProject.git 
cd EProject

### 2. Cài đặt dependencies
Trong từng service (ví dụ: auth, product, order), chạy lệnh:  
npm install

### 3. Cấu hình hệ thống microservices
File docker-compose.yml đã được cấu hình sẵn, bao gồm các service:

### mongo – Cơ sở dữ liệu  
### rabbitmq – Message broker  
### auth – Dịch vụ xác thực  
### product – Dịch vụ quản lý sản phẩm  
### order – Dịch vụ xử lý đơn hàng  
### gateway – API Gateway trung gian  

---

### 4. Tạo file .env cho từng service

auth/.env  
MONGODB_AUTH_URI=mongodb://<mongo_host>:27017/authdb  
JWT_SECRET=<your_jwt_secret_key>

product/.env  
MONGODB_AUTH_URI=mongodb://<mongo_host>:27017/authdb  
MONGODB_PRODUCT_URI=mongodb://<mongo_host>:27017/productdb  
JWT_SECRET=<your_jwt_secret_key>

order/.env  
MONGODB_ORDER_URI=mongodb://<mongo_host>:27017/orderdb  
MONGODB_AUTH_URI=mongodb://<mongo_host>:27017/authdb  
MONGODB_PRODUCT_URI=mongodb://<mongo_host>:27017/productdb  
JWT_SECRET=<your_jwt_secret_key>


### 5. Khởi chạy hệ thống bằng Docker
docker-compose up --build
![builddocker](public/results/image-1.png)
![builddocker1](public/results/image-2.png)
![builddocker2](public/results/image-3.png)
### Sau khi khởi động thành công, các service hoạt động tại:

### Auth Service: http://localhost:3000  
### Product Service: http://localhost:3001  
### Order Service: http://localhost:3002  
### API Gateway: http://localhost:3003  
### RabbitMQ Dashboard: http://localhost:15672 (user: myname, pass: mypass)  
### MongoDB: mongodb://localhost:27017 (database: authdb, productdb, orderdb)

### Kiểm thử với Postman

### Tất cả các request được gửi qua API Gateway (port 3003) để đảm bảo tính bảo mật và thống nhất endpoint.

### Auth Service (port 3000)
POST /auth/register → Đăng ký tài khoản  
![register](public/results/register.png)
POST /auth/login → Đăng nhập, nhận JWT token  
![login](public/results/login.png)
Khi đăng ký thành công, dữ liệu được lưu trong cơ sở dữ liệu authdb.
### Product Service (port 3001)
POST /products/api/products → Tạo sản phẩm (cần JWT token)  
![product](public/results/Products.png)
check database
![checkdbproduct](public/results/checkdb.png)
POST /products/api/products/buy/ → Đặt hàng sản phẩm  
![buy](public/results/Buy.png)
check dborder
![checkdborder](public/results/checkorder.png)
Khi có yêu cầu mua hàng, Product Service sẽ gửi dữ liệu đơn hàng đến Order Service thông qua RabbitMQ.
### get id
![getid](public/results/getid.png)
### CI/CD
![githunact](public/results/githubaction.png)
![check](public/results/checkpath.png)
![check1](public/results/check1.png) 
![heck2](public/results/check2.png) 
![heck3](public/results/check3.png) !
[check4](public/results/check4.png)
![myhub](public/results/myhub.png)