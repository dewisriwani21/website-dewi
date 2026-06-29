# Web Pembelajaran SMP Islam Nurul Fikri Berbasis AI

Platform pembelajaran online untuk siswa SMP dengan fitur AI chatbot berbasis Retrieval-Augmented Generation (RAG).

## 🎯 Fitur Utama

- ✅ **Sistem Autentikasi**: Login dan register dengan role-based access control
- ✅ **Manajemen Kursus**: Browse, search, dan enroll kursus pembelajaran
- ✅ **AI Chatbot Cerdas**: Asisten pembelajaran berbasis RAG untuk menjawab pertanyaan
- ✅ **Dashboard Siswa**: Tracking progress dan statistik pembelajaran
- ✅ **Responsive Design**: Optimal di desktop dan mobile
- ✅ **Database MongoDB**: Storage terstruktur untuk data users dan courses

## 🚀 Tech Stack

### Backend
- **Framework**: Node.js + Express.js
- **Database**: MongoDB dengan Mongoose
- **Authentication**: JWT (JSON Web Tokens)
- **Security**: Bcryptjs untuk password hashing

### Frontend
- **Framework**: React 18.2
- **Routing**: React Router DOM v6
- **HTTP Client**: Axios
- **Styling**: Custom CSS dengan responsive design
- **Icons**: React Icons

## 📋 Prasyarat

- Node.js (v14 atau lebih tinggi)
- MongoDB (local atau MongoDB Atlas)
- npm atau yarn

## 🔧 Instalasi

### 1. Clone Repository
```bash
git clone https://github.com/yourusername/web-pembelajaran-ai
cd web-pembelajaran-ai
```

### 2. Setup Backend

```bash
cd server

# Install dependencies
npm install

# Buat file .env
cp .env.example .env

# Edit .env dengan konfigurasi Anda
# PORT=5000
# MONGODB_URI=mongodb://localhost:27017/web-pembelajaran-ai
# JWT_SECRET=your_super_secret_key_here

# Jalankan server
npm run dev
```

### 3. Setup Frontend

```bash
cd client

# Install dependencies
npm install

# Jalankan development server
npm start
```

Aplikasi akan terbuka di `http://localhost:3000`

## 📂 Struktur Project

```
web-pembelajaran-ai/
├── server/
│   ├── models/              # Database schemas
│   ├── controllers/         # Business logic
│   ├── middleware/          # Authentication & authorization
│   ├── routes/              # API endpoints
│   ├── .env.example         # Environment variables template
│   └── server.js            # Entry point
├── client/
│   ├── src/
│   │   ├── components/      # Reusable components
│   │   ├── pages/           # Page components
│   │   ├── services/        # API service layer
│   │   ├── styles/          # CSS files
│   │   └── App.js           # Main component
│   └── public/
└── README.md
```

## 🔌 API Endpoints

### Authentication
- `POST /api/auth/register` - Register user baru
- `POST /api/auth/login` - Login user
- `GET /api/auth/profile` - Get profile user (protected)

### Courses
- `GET /api/courses` - Get semua kursus
- `GET /api/courses/:id` - Get detail kursus
- `POST /api/courses` - Create kursus (teacher/admin)
- `POST /api/courses/enroll` - Enroll ke kursus
- `PUT /api/courses/:id` - Update kursus (owner)
- `DELETE /api/courses/:id` - Delete kursus (owner)

### Chatbot
- `POST /api/chatbot/message` - Send message ke AI
- `GET /api/chatbot/conversation/:id` - Get conversation history
- `GET /api/chatbot/my-chats` - Get user's conversations

### Contact
- `POST /api/contact` - Send contact message
- `GET /api/contact` - Get all messages (admin)
- `PUT /api/contact/:id` - Update message status (admin)

## 🔐 Environment Variables

### Server (.env)
```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/web-pembelajaran-ai
JWT_SECRET=your_super_secret_jwt_key
JWT_EXPIRE=7d
```

### Client (.env.local)
```
REACT_APP_API_URL=http://localhost:5000/api
```

## 👥 Default User Roles

- **Student**: Akses courses, chatbot, contact
- **Teacher**: Akses create/edit courses mereka sendiri
- **Admin**: Full access ke semua fitur

## 🎓 Mata Pelajaran yang Tersedia

- Matematika
- Bahasa Indonesia
- Bahasa Inggris
- IPA (Ilmu Pengetahuan Alam)
- IPS (Ilmu Pengetahuan Sosial)
- Agama Islam

## 📊 Database Models

### User
 - username, email, password, fullName, role, grade, avatar
- enrolledCourses, progress tracking, timestamps

### Course
- title, description, subject, grade, instructor
- lessons (array), materials (array), quiz (array), ratings

### ChatHistory
- userId, conversationId, messages, topic, subject, grade
- status, helpful flag, feedback, timestamps

### Contact
- name, email, phone, subject, message, status, reply, timestamp

## 🤖 AI Chatbot (RAG Framework)

Sistem chatbot menggunakan Retrieval-Augmented Generation untuk memberikan jawaban yang lebih akurat:
- Siap untuk integrasi dengan vector database (Pinecone, Weaviate, dll)
- Retrieval dari knowledge base kursus relevan
- Generasi jawaban dengan context dari RAG

## 🧪 Testing

Untuk test API, gunakan Postman atau curl:

```bash
# Register
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "siswa1",
    "email": "siswa@example.com",
    "password": "password123",
    "fullName": "Siswa Test",
    "grade": "7"
  }'

# Login
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "siswa@example.com",
    "password": "password123"
  }'
```

## 📱 Fitur Responsive

Aplikasi fully responsive dengan breakpoint:
- Desktop: 1024px+
- Tablet: 768px - 1023px
- Mobile: < 768px

## 🚀 Deployment

### Heroku (Backend)
```bash
heroku create app-name
git push heroku main
```

### Netlify (Frontend)
```bash
npm run build
# Deploy folder 'build'
```

## 📝 License

MIT License - lihat LICENSE file untuk detail

## 👨‍💻 Kontribusi

Pull requests diizinkan. Untuk perubahan besar, buka issue terlebih dahulu untuk diskusi.

## 📧 Support

Untuk pertanyaan atau support:
- Email: info@webpembelajaran.com
- Telepon: +62 812-3456-7890

---

**Dibuat dengan ❤️ untuk siswa SMP Islam Nurul Fikri Peduli**
