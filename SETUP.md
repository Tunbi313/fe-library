# 📚 Hướng Dẫn Thiết Lập Hệ Thống Quản Lý Thư Viện

Hướng dẫn này sẽ giúp bạn thiết lập và chạy hệ thống quản lý thư viện từ đầu.

## 📋 Yêu Cầu Hệ Thống

### Phần Mềm Cần Thiết

1. **Node.js** (phiên bản 18 trở lên)
   - Tải về: https://nodejs.org/
   - Kiểm tra: `node --version`

2. **Python** (phiên bản 3.8 trở lên)
   - Tải về: https://www.python.org/
   - Kiểm tra: `python --version`

3. **PostgreSQL** (phiên bản 12 trở lên)
   - Tải về: https://www.postgresql.org/download/
   - Hoặc sử dụng Docker: `docker run --name postgres -e POSTGRES_PASSWORD=1 -p 5432:5432 -d postgres`

4. **npm** (đi kèm với Node.js)
   - Kiểm tra: `npm --version`

5. **pip** (đi kèm với Python)
   - Kiểm tra: `pip --version`

## 🗂️ Cấu Trúc Dự Án

```
Webmuontrasach/
├── fe/                    # Frontend (Angular)
├── be/                    # Backend (Microservices)
│   ├── api-gateway/       # API Gateway (Node.js/Express)
│   ├── user-service/      # User Service (Django)
│   └── book-service/      # Book Service (Django)
```

## 🚀 Bước 1: Thiết Lập Database

### 1.1. Tạo Database PostgreSQL

Mở PostgreSQL và tạo 2 database:

```sql
-- Kết nối PostgreSQL
psql -U postgres

-- Tạo database cho User Service
CREATE DATABASE user_db;

-- Tạo database cho Book Service
CREATE DATABASE book_db;

-- Kiểm tra
\l
```

### 1.2. Cấu Hình Database (Tùy Chọn)

Nếu bạn muốn thay đổi thông tin database, chỉnh sửa file:
- `be/user-service/user_project/settings.py`
- `be/book-service/book_project/settings.py`

Hoặc sử dụng biến môi trường:
```bash
export DATABASE_NAME=user_db
export DATABASE_USER=postgres
export DATABASE_PASSWORD=1
export DATABASE_HOST=localhost
export DATABASE_PORT=5432
```

## 🔧 Bước 2: Thiết Lập Backend

### 2.1. Cài Đặt Dependencies cho Backend

```bash
# Di chuyển vào thư mục backend
cd be

# Cài đặt dependencies cho API Gateway
cd api-gateway
npm install
cd ..

# Cài đặt dependencies cho runner script
npm install
```

### 2.2. Thiết Lập Python Virtual Environment

```bash
# Tạo virtual environment (nếu chưa có)
python -m venv venv-django

# Kích hoạt virtual environment
# Windows:
venv-django\Scripts\activate
# Linux/Mac:
source venv-django/bin/activate
```

### 2.3. Cài Đặt Python Packages

```bash
# Đảm bảo đã kích hoạt virtual environment
pip install django
pip install djangorestframework
pip install djangorestframework-simplejwt
pip install django-cors-headers
pip install psycopg2-binary
```

Hoặc cài đặt tất cả cùng lúc:
```bash
pip install django djangorestframework djangorestframework-simplejwt django-cors-headers psycopg2-binary
```

### 2.4. Chạy Migrations cho User Service

```bash
cd user-service
python manage.py makemigrations
python manage.py migrate
cd ..
```

### 2.5. Chạy Migrations cho Book Service

```bash
cd book-service
python manage.py makemigrations
python manage.py migrate
cd ..
```

### 2.6. Tạo Superuser (Tùy Chọn)

```bash
# User Service
cd user-service
python manage.py createsuperuser
cd ..

# Book Service
cd book-service
python manage.py createsuperuser
cd ..
```

## 🎨 Bước 3: Thiết Lập Frontend

### 3.1. Cài Đặt Dependencies

```bash
# Di chuyển vào thư mục frontend
cd fe

# Cài đặt dependencies
npm install
```

### 3.2. Kiểm Tra Cấu Hình

Đảm bảo file `fe/src/app/services/library.service.ts` có URL đúng:
```typescript
private apiUrl = "http://localhost:8002/api/books";
```

## ▶️ Bước 4: Chạy Ứng Dụng

### 4.1. Chạy Backend Services

Mở terminal mới và chạy:

```bash
# Di chuyển vào thư mục backend
cd be

# Chạy tất cả services cùng lúc
npm run dev
```

Hoặc chạy từng service riêng lẻ:

**Terminal 1 - User Service:**
```bash
cd be/user-service
python manage.py runserver 8000
```

**Terminal 2 - Book Service:**
```bash
cd be/book-service
python manage.py runserver 8001
```

**Terminal 3 - API Gateway:**
```bash
cd be/api-gateway
npm start
```

### 4.2. Chạy Frontend

Mở terminal mới:

```bash
# Di chuyển vào thư mục frontend
cd fe

# Chạy development server
npm start
# hoặc
ng serve
```

## ✅ Kiểm Tra Cài Đặt

Sau khi chạy tất cả services, kiểm tra:

1. **User Service**: http://localhost:8000
2. **Book Service**: http://localhost:8001
3. **API Gateway**: http://localhost:8002
4. **Frontend**: http://localhost:4200

### Kiểm Tra API Gateway

Truy cập: http://localhost:8002/health

Bạn sẽ thấy response:
```json
{
  "status": "OK",
  "service": "API Gateway",
  "port": 8002
}
```

## 🔍 Xử Lý Lỗi Thường Gặp

### Lỗi: Port đã được sử dụng

```bash
# Windows: Tìm process đang dùng port
netstat -ano | findstr :8000
netstat -ano | findstr :8001
netstat -ano | findstr :8002
netstat -ano | findstr :4200

# Kill process
taskkill /PID <PID> /F
```

### Lỗi: Database connection failed

- Kiểm tra PostgreSQL đã chạy chưa
- Kiểm tra username/password trong settings.py
- Đảm bảo database đã được tạo

### Lỗi: Module not found

```bash
# Cài đặt lại dependencies
cd be
pip install -r requirements.txt  # Nếu có file requirements.txt
# hoặc cài đặt thủ công các package cần thiết

cd fe
npm install
```

### Lỗi: CORS

Đảm bảo CORS đã được cấu hình đúng trong:
- `be/user-service/user_project/settings.py`
- `be/book-service/book_project/settings.py`

## 📝 Ghi Chú

- **Ports sử dụng:**
  - Frontend: 4200
  - User Service: 8000
  - Book Service: 8001
  - API Gateway: 8002
  - PostgreSQL: 5432

- **Default Database Credentials:**
  - Database: `user_db`, `book_db`
  - User: `postgres`
  - Password: `1`
  - Host: `localhost`
  - Port: `5432`

## 🎯 Bước Tiếp Theo

Sau khi thiết lập thành công, xem file `USAGE.md` để biết cách sử dụng hệ thống.

