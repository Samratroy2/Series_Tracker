# 🎬 Series Tracker

A full-stack web application that allows users to track, organize, and manage their favorite anime, TV series, and movies in one place. Keep track of your watching progress, manage personal watchlists, discover content, and connect with other users through clubs.

## ✨ Features

### 🔐 Authentication & Security
- User registration and login
- JWT-based authentication
- Protected routes for authenticated users
- Forgot password and password reset functionality
- OTP verification

### 📺 Content Management
- Add and manage anime, TV series, and movies
- Upload custom cover images and posters
- Track episode-wise watching progress
- View detailed information about individual titles
- Search content by title and other available filters

### 📊 Watchlist Management

Organize your content into different categories:

- Currently Watching
- Completed
- On Hold
- Dropped
- Plan to Watch

### 🔍 Search & Discovery
- Search for anime and series
- Filter content based on available criteria
- Explore detailed content pages
- Browse featured content through slideshows

### 👥 Community & Clubs
- Create and manage clubs
- Explore club pages
- Connect with other users
- Participate in polls and community activities

### 👤 User Dashboard & Profile
- Personalized dashboard
- User profile management
- Track personal watching activity
- Manage your watchlist

### 🎨 User Interface
- Responsive design
- Sidebar navigation
- Interactive components
- Theme customization
- User-friendly interface

### 🛡️ Administration
- Admin dashboard
- Protected admin routes
- Administrative content management

---

## 🛠️ Tech Stack

### Frontend
- React.js
- JavaScript
- CSS / Tailwind CSS (where applicable)
- Axios
- React Router

### Backend
- Node.js
- Express.js
- RESTful APIs
- JWT Authentication
- Multer (File Uploads)

### Database
- MongoDB
- Mongoose

### Additional Technologies
- Firebase (where configured)
- Git & GitHub
- npm

---

## 📂 Project Structure

```bash
ANIME-TRACKER/
│
├── frontend/
│   ├── public/
│   │   └── index.html
│   │
│   ├── src/
│   │   ├── assets/
│   │   │
│   │   ├── components/
│   │   │   ├── AdminRoute.js
│   │   │   ├── Filter.js
│   │   │   ├── FilterSection.js
│   │   │   ├── Poll.js
│   │   │   ├── PrivateRoute.js
│   │   │   ├── Sidebar.js
│   │   │   └── Slideshow.js
│   │   │
│   │   ├── constants/
│   │   │   ├── ClubContext.js
│   │   │   └── AuthContext.js
│   │   │
│   │   ├── pages/
│   │   │   ├── Admin.js
│   │   │   ├── AnimeDetails.js
│   │   │   ├── ClubPage.js
│   │   │   ├── Completed.js
│   │   │   ├── CreateClub.js
│   │   │   ├── Dashboard.js
│   │   │   ├── Dropped.js
│   │   │   ├── FilterPage.js
│   │   │   ├── ForgotPassword.js
│   │   │   ├── Home.js
│   │   │   ├── Login.js
│   │   │   ├── OnHold.js
│   │   │   ├── PlanToWatch.js
│   │   │   ├── ProfilePage.js
│   │   │   ├── Register.js
│   │   │   ├── ResetPassword.js
│   │   │   ├── Search.js
│   │   │   ├── VerifyOtp.js
│   │   │   ├── Watching.js
│   │   │   └── Watchlist.js
│   │   │
│   │   ├── firebase.js
│   │   ├── App.js
│   │   ├── index.js
│   │   └── ThemeContext.js
│   │
│   ├── .gitignore
│   ├── package-lock.json
│   └── package.json
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── uploads/
│   ├── .env
│   ├── package.json
│   └── server.js
│
├── screenshots/
│   ├── register.png
│   ├── login.png
│   ├── home.png
│   ├── admin panel.png
│   ├── add series.png
│   ├── clubs.png
│   ├── complete.png
│   ├── watching.png
│   ├── dropped.png
│   ├── on hold.png
│   ├── plan to watch.png
│   ├── search.png
│   └── sort.png
│
└── README.md
```

*Note: The backend structure above is a suggested representation. Adjust it to match the actual repository.*

---

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Samratroy2/Series_Tracker.git
cd Series_Tracker
```

### 2. Install Frontend Dependencies

```bash
cd frontend
npm install
```

### 3. Install Backend Dependencies

Open another terminal from the project root:

```bash
cd backend
npm install
```

### 4. Configure Environment Variables

Create a `.env` file inside the `backend/` directory.

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secure_jwt_secret
PORT=5000
```

Replace the placeholder values with your actual configuration.

**Important:** Never commit your `.env` file or expose your database credentials and JWT secret.

### 5. Run the Backend

```bash
cd backend
npm run dev
```

The backend will start on:

```text
http://localhost:5000
```

### 6. Run the Frontend

Open another terminal:

```bash
cd frontend
npm start
```

The frontend will generally be available at:

```text
http://localhost:3000
```

---

## 🔑 Environment Configuration

| Variable | Description |
|---|---|
| `MONGO_URI` | MongoDB connection string |
| `JWT_SECRET` | Secret key for JWT authentication |
| `PORT` | Backend server port |

Additional environment variables may be required depending on your Firebase, email, OTP, and file-upload configuration.

---

## 📸 Screenshots

### 🔐 Authentication

![Register Page](screenshots/register.png)

![Login Page](screenshots/login.png)

### 🏠 Main Interface

![Home Page](screenshots/home.png)

### 🛡️ Admin Panel

![Admin Panel Page](screenshots/admin%20panel.png)

### 📺 Series Management

![Add Series Page](screenshots/add%20series.png)

### 👥 Community

![Clubs Page](screenshots/clubs.png)

### 📊 Watchlist Categories

**Completed**

![Completed Page](screenshots/complete.png)

**Currently Watching**

![Watching Page](screenshots/watching.png)

**Dropped**

![Dropped Page](screenshots/dropped.png)

**On Hold**

![On Hold Page](screenshots/on%20hold.png)

**Plan to Watch**

![Plan to Watch Page](screenshots/plan%20to%20watch.png)

### 🔍 Search & Filtering

**Search**

![Search Page](screenshots/search.png)

**Sort**

![Sort Page](screenshots/sort.png)

---

## 🚀 Future Improvements

- Advanced recommendation system
- Personalized anime and series recommendations
- Enhanced user profiles
- Improved content discovery
- More community interaction features
- Additional analytics for watching activity

---

## 🤝 Contributing

Contributions are welcome!

If you would like to improve this project:

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Commit your changes.
5. Submit a pull request.

---

## 📄 License

This project is developed for learning and personal development purposes.

---

## 👨‍💻 Author

**Samrat Roy**

- GitHub: [@Samratroy2](https://github.com/Samratroy2)
- Project Repository: [Series Tracker](https://github.com/Samratroy2/Series_Tracker)

---

⭐ If you find this project interesting, consider giving the repository a star!