# MERN Blog Application

A full-stack blog application built with the MERN stack (MongoDB, Express.js, React.js, Node.js) featuring JWT authentication and bcrypt password encryption.

## Features

- **User Authentication**: JWT-based authentication with bcrypt password hashing
- **Blog Management**: Create, read, update, and delete blog posts
- **User Roles**: Admin and regular user roles with different permissions
- **Modern UI**: Responsive design built with Tailwind CSS and React
- **Real-time Features**: Live preview when creating/editing posts
- **Search & Filtering**: Search posts by title/content and filter by tags
- **Pagination**: Efficient post loading with pagination support

## Tech Stack

### Backend
- **Node.js** - JavaScript runtime
- **Express.js** - Web application framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB object modeling
- **JWT** - JSON Web Token authentication
- **bcryptjs** - Password hashing
- **Express Validator** - Input validation

### Frontend
- **React.js** - User interface library
- **React Router** - Client-side routing
- **React Hook Form** - Form handling and validation
- **Axios** - HTTP client
- **Tailwind CSS** - Utility-first CSS framework
- **Lucide React** - Icon library
- **React Hot Toast** - Toast notifications

## Project Structure

```
blog/
├── backend/                 # Backend server
│   ├── models/             # MongoDB schemas
│   ├── routes/             # API endpoints
│   ├── middleware/         # Authentication middleware
│   ├── config.env          # Environment variables
│   ├── package.json        # Backend dependencies
│   └── server.js           # Main server file
├── frontend/               # React application
│   ├── public/             # Static files
│   ├── src/                # Source code
│   │   ├── components/     # Reusable components
│   │   ├── contexts/       # React contexts
│   │   ├── pages/          # Page components
│   │   ├── App.js          # Main app component
│   │   └── index.js        # Entry point
│   ├── package.json        # Frontend dependencies
│   └── tailwind.config.js  # Tailwind configuration
├── package.json            # Root package.json
└── README.md              # Project documentation
```

## Prerequisites

Before running this application, make sure you have the following installed:

- **Node.js** (v14 or higher)
- **MongoDB** (local installation or MongoDB Atlas)
- **npm** or **yarn** package manager

## Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd blog
   ```

2. **Install dependencies**
   ```bash
   # Install root dependencies
   npm install
   
   # Install backend dependencies
   cd backend
   npm install
   
   # Install frontend dependencies
   cd ../frontend
   npm install
   
   # Return to root directory
   cd ..
   ```

3. **Environment Setup**
   
   Create a `.env` file in the backend directory (or rename `config.env`):
   ```env
   MONGODB_URI=mongodb://localhost:27017/blog-app
   JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
   PORT=5000
   NODE_ENV=development
   ```

4. **Start MongoDB**
   
   Make sure MongoDB is running on your system:
   ```bash
   # Start MongoDB service
   sudo systemctl start mongod
   
   # Or start MongoDB manually
   mongod
   ```

## Running the Application

### Development Mode

1. **Start the backend server**
   ```bash
   cd backend
   npm run dev
   ```
   The backend will run on `http://localhost:5000`

2. **Start the frontend application**
   ```bash
   cd frontend
   npm start
   ```
   The frontend will run on `http://localhost:3000`

### Production Mode

1. **Build the frontend**
   ```bash
   cd frontend
   npm run build
   ```

2. **Start the backend**
   ```bash
   cd backend
   npm start
   ```

### Using Concurrently (Recommended)

From the root directory, you can run both frontend and backend simultaneously:

```bash
# Development mode
npm run dev

# Production mode
npm start
```

## API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `GET /api/auth/me` - Get current user profile

### Posts
- `GET /api/posts` - Get all published posts (with pagination, search, tags)
- `GET /api/posts/:id` - Get single post by ID
- `POST /api/posts` - Create new post (authenticated)
- `PUT /api/posts/:id` - Update post (author or admin)
- `DELETE /api/posts/:id` - Delete post (author or admin)

### Users
- `GET /api/users/profile` - Get user profile (authenticated)
- `PUT /api/users/profile` - Update user profile (authenticated)
- `GET /api/users` - Get all users (admin only)
- `PUT /api/users/:id/admin` - Toggle admin status (admin only)

## Database Models

### User Model
- `username` - Unique username (3-30 characters)
- `email` - Unique email address
- `password` - Hashed password (minimum 6 characters)
- `isAdmin` - Admin role flag
- `createdAt` - Account creation timestamp
- `updatedAt` - Last update timestamp

### Post Model
- `title` - Post title (maximum 200 characters)
- `content` - Post content
- `excerpt` - Auto-generated excerpt
- `author` - Reference to User model
- `tags` - Array of tags
- `isPublished` - Publication status
- `readTime` - Estimated reading time
- `createdAt` - Post creation timestamp
- `updatedAt` - Last update timestamp

## Features in Detail

### Authentication System
- Secure password hashing with bcrypt
- JWT tokens with 7-day expiration
- Protected routes with middleware
- Role-based access control

### Blog Management
- Rich text editor for post creation
- Live preview functionality
- Tag management system
- Draft and publish modes
- Author-only editing permissions

### User Experience
- Responsive design for all devices
- Intuitive navigation
- Toast notifications for user feedback
- Loading states and error handling
- Search and filtering capabilities

## Security Features

- **Password Security**: bcrypt hashing with salt rounds
- **JWT Security**: Secure token generation and validation
- **Input Validation**: Server-side validation using express-validator
- **CORS Protection**: Cross-origin resource sharing configuration
- **Environment Variables**: Secure configuration management

## Customization

### Styling
- Modify `frontend/tailwind.config.js` for custom colors and themes
- Update CSS classes in components for different visual styles
- Customize component layouts in the respective page files

### Functionality
- Add new API endpoints in the backend routes
- Extend database models with additional fields
- Implement new React components for additional features

## Troubleshooting

### Common Issues

1. **MongoDB Connection Error**
   - Ensure MongoDB is running
   - Check connection string in environment variables
   - Verify network access and firewall settings

2. **JWT Token Issues**
   - Check JWT_SECRET in environment variables
   - Ensure token expiration is reasonable
   - Verify token format in Authorization header

3. **Port Conflicts**
   - Change PORT in environment variables
   - Check if ports 3000 or 5000 are already in use
   - Use different ports for frontend and backend

### Debug Mode

Enable debug logging by setting `NODE_ENV=development` in your environment variables.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Support

For support and questions, please open an issue in the repository or contact the development team.

---

**Happy Blogging! 🚀**

