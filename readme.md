# 🚀 QuickBlog – AI-Powered Blog App

**QuickBlog** is a full-stack **AI-powered blogging platform** built using the **MERN Stack (MongoDB, Express.js, React, Node.js)**.  
It integrates the **Google Gemini API** to generate blog content intelligently, helping users create high-quality articles faster.

---

## 🧠 Key Features

- ✅ **AI-Powered Blog Generation** — Automatically generate blog content using Google Gemini API.  
- ✅ **Admin Dashboard** — Create, edit, publish, and manage blogs and comments.  
- ✅ **Dynamic Frontend** — Responsive UI built with React for smooth user experience.  
- ✅ **RESTful APIs** — Designed and implemented APIs for blogs and comments.  
- ✅ **Content Management System** — Manage all content seamlessly with AI-assisted writing tools.  
- ✅ **Secure Backend** — Uses JWT for authentication and environment-based configurations.  
- ✅ **Image Uploads** — Integrated with ImageKit for media handling.  

---

## 🛠️ Tech Stack

| Layer | Technology |
|:------|:------------|
| **Frontend** | React.js, Vite, Axios, Tailwind CSS / CSS Modules |
| **Backend** | Node.js, Express.js |
| **Database** | MongoDB (Mongoose ODM) |
| **AI Integration** | Google Gemini API |
| **File Uploads** | ImageKit, Multer |
| **Authentication** | JSON Web Token (JWT) |
| **Deployment** | Vercel (Frontend & Backend) |

---

## 📁 Folder Structure

```text
QuickBlog/
├── client/ # React Frontend
│ ├── public/ # Static assets (favicon, images, etc.)
│ ├── src/ # Main source folder
│ │ ├── assets/ # Images, icons, and reusable static files
│ │ ├── components/ # Reusable UI components
│ │ │ ├── admin/ # Admin dashboard components
│ │ │ │ ├── BlogTableItem.jsx
│ │ │ │ ├── CommentTableItem.jsx
│ │ │ │ ├── Login.jsx
│ │ │ │ └── Sidebar.jsx
│ │ │ ├── BlogCard.jsx
│ │ │ ├── BlogList.jsx
│ │ │ ├── Footer.jsx
│ │ │ ├── Header.jsx
│ │ │ ├── Loader.jsx
│ │ │ ├── Navbar.jsx
│ │ │ └── NewsLetter.jsx
│ │ ├── context/ # React Context API files
│ │ │ └── AppContext.jsx
│ │ ├── pages/ # Application pages
│ │ │ ├── admin/ # Admin dashboard pages
│ │ │ │ ├── AddBlog.jsx
│ │ │ │ ├── Comments.jsx
│ │ │ │ ├── Dashboard.jsx
│ │ │ │ ├── Layout.jsx
│ │ │ │ └── ListBlog.jsx
│ │ │ ├── Blog.jsx
│ │ │ ├── Home.jsx
│ │ │ └── App.jsx
│ │ ├── index.css
│ │ ├── main.jsx
│ │ └── vite.config.js
│ ├── .env
│ ├── package.json
│ └── package-lock.json
│
├── server/ # Express + Node Backend
│ ├── configs/ # Configuration files
│ │ ├── db.js # MongoDB connection
│ │ ├── gemini.js # Gemini AI config
│ │ └── imageKit.js # ImageKit setup
│ ├── controllers/ # Controllers for API logic
│ │ ├── adminControllers.js
│ │ └── blogController.js
│ ├── middleware/ # Auth & file handling middleware
│ │ ├── auth.js
│ │ └── multer.js
│ ├── models/ # Mongoose models
│ │ ├── Blog.js
│ │ └── Comment.js
│ ├── routes/ # API route definitions
│ │ ├── adminRoutes.js
│ │ └── blogRoutes.js
│ ├── .env
│ ├── package.json
│ ├── package-lock.json
│ ├── server.js # Entry point for backend
│ └── .gitignore
│
├── .gitignore
└── README.md
```




## ⚙️ Installation and Setup

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/iabhishekthakur3/QuickBlogs.git
cd QuickBlog

VITE_BASE_URL = http://localhost:3000

# .env file setup for (client folder)
VITE_BASE_URL = http://localhost:3000

# .env file setup of (server folder)
PORT=3000
JWT_SECRET=your_jwt_secret
ADMIN_EMAIL=your_admin_email
ADMIN_PASSWORD=your_admin_password
MONGODB_URI=your_mongodb_uri
IMAGEKIT_PUBLIC_KEY=your_imagekit_public_key
IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key
IMAGEKIT_URL_ENDPOINT=your_imagekit_url_endpoint
GEMINI_API_KEY=your_gemini_api_key
```

### 2️⃣ Install Dependencies

# Backend
cd server
npm install

# Frontend
cd ../client
npm install


# Start backend
cd server
npm start

# Start frontend
cd ../client
npm run dev


## 🧩 REST API Endpoints

| Method | Endpoint | Description |
|--------|---------|-------------|
| POST   | `/api/blog/create`       | Create a new blog |
| GET    | `/api/blog/all`          | Get all blogs |
| GET    | `/api/blog/:id`          | Get a single blog by ID |
| PUT    | `/api/blog/:id`          | Update an existing blog |
| DELETE | `/api/blog/:id`          | Delete a blog |
| POST   | `/api/comment/:blogId`   | Add a comment |
| GET    | `/api/comment/:blogId`   | Get all comments |


## 🎨 Frontend Pages

- **Home Page:** Lists all blogs with categories and previews.
- **Blog Page:** Displays full blog content and comments.
- **Admin Dashboard:** Create, edit, and delete blogs, manage comments.
- **Add Blog:** Admin page with AI-assisted blog generation.
- **Comments Page:** Admin view to manage comments.


## 🤖 AI Blog Generation

- The Gemini API generates blog content for admins.
- Click "Generate with AI" in the admin dashboard to auto-fill titles, subtitles, or paragraphs.
- Requests are handled securely by the backend using your Gemini API key.
-

## 🧑‍💻 Author

**Abhishek Thakur**  
💼 MERN Stack Developer  
📧 Email: [abhishek.thakur.6345@gmail.com](mailto:abhishek.thakur.6345@gmail.com)  
🔗 GitHub: [abhishekthakur](https://github.com/iabhishekthakur3)  
🔗 LinkedIn: [AbhishekThakur](https://www.linkedin.com/in/abhishekthakurr3)

