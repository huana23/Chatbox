# 🏪 Chatbox247


## 📋 Mô tả dự án

Chatbox247 là một ứng dụng web full-stack được xây dựng nhằm cung cấp nền tảng trò chuyện trực tuyến theo thời gian thực, giúp người dùng giao tiếp nhanh chóng, thuận tiện và an toàn mọi lúc, mọi nơi.

Ứng dụng tập trung vào trải nghiệm người dùng mượt mà, khả năng mở rộng tốt và kiến trúc rõ ràng, phù hợp cho cả mục đích học tập lẫn triển khai thực tế.

- **Frontend**
    ReactJS
    Tailwind CSS
    Xây dựng giao diện người dùng theo mô hình component
    Thiết kế responsive, tương thích nhiều thiết bị (desktop, tablet, mobile)
    Tối ưu trải nghiệm người dùng với giao diện trực quan, dễ sử dụng
- **Backend**
    Node.js
    Express.js để xây dựng RESTful API
    Socket.IO hỗ trợ giao tiếp realtime
    JWT cho xác thực và phân quyền người dùng
    MongoDB để lưu trữ dữ liệu người dùng và tin nhắn



## 📁 Cấu trúc dự án

```
Chatbox247/
├── fe/                     # Frontend - ReactJS
│   ├── public/             # Static files
│   ├── src/
│   │   ├── components/     # Reusable UI components
│   │   ├── pages/          # Page components (Login, Chat, Profile...)
│   │   ├── services/       # API services (axios)
│   │   ├── hooks/          # Custom React hooks
│   │   ├── utils/          # Constants & helper functions
│   │   ├── styles/         # Tailwind / global styles
│   │   ├── App.jsx         # Root component
│   │   └── main.jsx        # Entry point
│   ├── tailwind.config.js  # Tailwind CSS configuration
│   └── package.json
│
└── be/                     # Backend - Node.js
    ├── src/
    │   ├── controllers/    # Handle request & response
    │   ├── routes/         # API routes
    │   ├── services/       # Business logic
    │   ├── models/         # Database models
    │   ├── middlewares/    # Auth, error handling
    │   ├── sockets/        # Socket.IO realtime logic
    │   ├── utils/          # Helper functions
    │   └── index.js        # Server entry point
    ├── .env                # Environment variables
    ├── package.json
    └── README.md


## 🛠️ Yêu cầu hệ thống

- **Node.js**: >= 16.x
- **npm**: >= 8.x hoặc **yarn**: >= 1.22.x

## 🚀 Hướng dẫn cài đặt và chạy dự án

### 1. Clone repository

```bash
git clone <repository-url>
cd Chatbox247
```

### 2. Cài đặt và chạy Backend

| **npm**         | **yarn**       |
| --------------- | -------------- |
| `cd be`         | `cd be`        |
| `npm install`   | `yarn install` |
| `npm run dev`   | `yarn dev`     |
| `npm run build` | `yarn build`   |
| `npm start`     | `yarn start`   |

**Backend chạy trên:** `http://localhost:4301`

### 3. Cài đặt và chạy Frontend

| **npm**         | **yarn**       |
| --------------- | -------------- |
| `cd fe`         | `cd fe`        |
| `npm install`   | `yarn install` |
| `npm run dev`   | `yarn dev`     |
| `npm run build` | `yarn build`   |
| `npm start`     | `yarn start`   |


**Frontend chạy trên:** `http://localhost:4300`

## 🔧 Scripts chính

### Frontend

| **npm**         | **yarn**     | **Mô tả**                              |
| --------------- | ------------ | -------------------------------------- |
| `npm run dev`   | `yarn dev`   | Chạy frontend ở môi trường development |
| `npm run build` | `yarn build` | Build frontend cho production          |
| `npm start`     | `yarn start` | Chạy bản build production              |
| `npm run lint`  | `yarn lint`  | Kiểm tra và format code với ESLint     |


### Backend

| **npm**         | **yarn**     | **Mô tả**                                |
| --------------- | ------------ | ---------------------------------------- |
| `npm run dev`   | `yarn dev`   | Chạy backend development với nodemon     |
| `npm start`     | `yarn start` | Chạy backend ở môi trường production     |
| `npm run build` | `yarn build` | Build source (nếu dùng Babel/TypeScript) |
| `npm run lint`  | `yarn lint`  | Kiểm tra chất lượng code                 |


## 📱 Truy cập ứng dụng

- **Frontend**: http://localhost:4300 (Giao diện người dùng) (ReactJS)
- **Backend API**: http://localhost:4301 (API endpoints)
- **API Documentation**: http://localhost:4301/api-docs Tài liệu API (Swagger UI cho Express)

## 🛣️ Routes

- `/` → Trang chủ user
- `/admin` → Admin dashboard
- API endpoints: `/user/home`, `/admin/dashboard`, `/common/share`

## 📝 Ghi chú

- **Ports**: Frontend (4300), Backend (4301)
- **Package Manager**: Có thể dùng npm hoặc yarn (không trộn lẫn)
- **Development**: Yarn thường nhanh hơn và cache tốt hơn
