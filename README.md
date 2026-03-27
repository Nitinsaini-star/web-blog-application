# YayBlog - Modern Blog Application

A full-stack blog application built with React, Node.js, Express, and MongoDB, featuring user authentication, CRUD operations, and a modern responsive UI.

## Features

### 🎨 Modern UI/UX
- Clean, responsive design using TailwindCSS
- Smooth animations and transitions
- Mobile-friendly interface
- Component-based architecture

### 🔐 Authentication & Authorization
- User registration and login
- JWT-based authentication
- Protected routes
- Profile management

### 📝 Blog Management
- Create, read, update, delete blog posts
- Draft and published status
- Categories and tags
- Search functionality
- Like and comment system
- View tracking

### 🛠 Tech Stack

#### Frontend
- React 18 with TypeScript
- TailwindCSS for styling
- React Router for navigation
- Axios for API calls
- Heroicons for icons

#### Backend
- Node.js with Express.js
- MongoDB with Mongoose
- JWT for authentication
- bcryptjs for password hashing
- CORS and security middleware

## Getting Started

### Prerequisites
- Node.js (v16 or higher)
- MongoDB (local or cloud instance)
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Nitinsaini-star/web-blog-application.git
   cd web-blog-application
   ```

2. **Install backend dependencies**
   ```bash
   cd backend
   npm install
   ```

3. **Install frontend dependencies**
   ```bash
   cd ../frontend
   npm install
   ```

4. **Environment Setup**

   **Backend (.env)**
   ```env
   PORT=5000
   MONGODB_URI=mongodb://localhost:27017/yayblog
   JWT_SECRET=your_jwt_secret_key_here_change_in_production
   NODE_ENV=development
   ```

   **Frontend (.env)**
   ```env
   REACT_APP_API_URL=http://localhost:5000/api
   ```

5. **Start MongoDB**
   - Make sure MongoDB is running on your system
   - Or update the MONGODB_URI with your MongoDB connection string

6. **Run the application**

   **Start Backend**
   ```bash
   cd backend
   npm run dev
   ```

   **Start Frontend**
   ```bash
   cd frontend
   npm start
   ```

7. **Access the application**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:5000

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user
- `PUT /api/auth/profile` - Update user profile

### Blog Posts
- `GET /api/blog` - Get all published posts
- `GET /api/blog/:slug` - Get single post by slug
- `POST /api/blog` - Create new post (protected)
- `PUT /api/blog/:id` - Update post (protected)
- `DELETE /api/blog/:id` - Delete post (protected)
- `GET /api/blog/my/posts` - Get current user's posts (protected)
- `POST /api/blog/:id/like` - Like/unlike post (protected)
- `POST /api/blog/:id/comments` - Add comment (protected)

## Project Structure

```
web-blog-application/
├── backend/
│   ├── models/          # MongoDB models
│   ├── routes/          # API routes
│   ├── middleware/      # Custom middleware
│   ├── server.js        # Express server
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/  # Reusable components
│   │   ├── pages/       # Page components
│   │   ├── context/     # React context
│   │   ├── services/    # API services
│   │   ├── types/       # TypeScript types
│   │   └── utils/       # Utility functions
│   └── package.json
└── README.md
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Future Enhancements

- [ ] Rich text editor for blog posts
- [ ] Image upload functionality
- [ ] Email notifications
- [ ] Social sharing features
- [ ] Admin dashboard
- [ ] SEO optimization
- [ ] Dark mode support
- [ ] Real-time comments
- [ ] Post scheduling
- [ ] Analytics dashboard

## Support

If you have any questions or face any issues, feel free to open an issue on the GitHub repository.
