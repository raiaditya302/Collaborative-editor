# 🚀 Collaborative Document Editor

A real-time collaborative document editor built with React, Node.js, Socket.IO, and MongoDB. Multiple users can edit the same document simultaneously with live cursor tracking, typing indicators, and auto-save functionality.

## ✨ Features

### 🔐 Authentication & User Management
- **JWT-based authentication** with secure token management
- **User registration and login** with email/password
- **User profiles** with customizable avatars and cursor colors
- **Online status tracking** for all users

### 📝 Real-time Collaboration
- **Live document editing** with instant synchronization
- **Cursor position tracking** showing where other users are typing
- **Typing indicators** to show when someone is actively editing
- **User presence** with real-time online/offline status
- **Conflict resolution** for simultaneous edits

### 📄 Document Management
- **Create, edit, and delete** documents
- **Document sharing** with different permission levels (read, write, admin)
- **Document history** with version tracking and rollback
- **Auto-save** functionality every few seconds
- **Document search** and filtering
- **Tags and categorization** for better organization

### 🎨 Rich Text Editor
- **TipTap-based editor** with rich formatting options
- **Real-time collaboration** with operational transformation
- **Formatting tools** (bold, italic, headings, lists, etc.)
- **Code blocks** with syntax highlighting
- **Comments and suggestions** (planned)

### 🔧 Advanced Features
- **Document versioning** with complete history
- **Export functionality** (PDF, DOCX, Markdown)
- **Offline support** with sync when reconnected
- **Mobile responsive** design
- **Dark/Light theme** support

## 🛠️ Tech Stack

### Frontend
- **React 18** with TypeScript
- **TipTap** for rich text editing
- **Socket.IO Client** for real-time communication
- **React Router** for navigation
- **Tailwind CSS** for styling
- **Axios** for HTTP requests
- **Lucide React** for icons

### Backend
- **Node.js** with Express.js
- **Socket.IO** for WebSocket communication
- **MongoDB** with Mongoose ODM
- **JWT** for authentication
- **bcryptjs** for password hashing
- **Express Validator** for input validation

### Database
- **MongoDB** for document storage
- **Mongoose** for data modeling and validation

## 📁 Project Structure

```
collaborative-editor/
├── frontend/                 # React frontend application
│   ├── src/
│   │   ├── components/       # Reusable UI components
│   │   ├── pages/           # Page components
│   │   ├── contexts/        # React contexts
│   │   ├── hooks/           # Custom React hooks
│   │   ├── services/        # API and Socket services
│   │   ├── types/           # TypeScript type definitions
│   │   └── utils/           # Utility functions
│   ├── public/              # Static assets
│   └── package.json
├── backend/                  # Node.js backend application
│   ├── models/              # MongoDB models
│   ├── routes/              # API routes
│   ├── middleware/          # Express middleware
│   ├── socket/              # Socket.IO handlers
│   ├── utils/               # Utility functions
│   └── server.js            # Main server file
├── shared/                   # Shared utilities and types
└── README.md
```

## 🚀 Quick Start

### Prerequisites
- Node.js (v16 or higher)
- MongoDB (v4.4 or higher)
- npm or yarn

### 1. Clone the Repository
```bash
git clone <repository-url>
cd collaborative-editor
```

### 2. Install Dependencies
```bash
# Install root dependencies
npm install

# Install backend dependencies
cd backend
npm install

# Install frontend dependencies
cd ../frontend
npm install
```

### 3. Environment Setup

#### Backend Environment
Create `backend/.env` file:
```env
# Server Configuration
PORT=5000
NODE_ENV=development

# MongoDB Configuration
MONGODB_URI=mongodb://localhost:27017/collaborative-editor

# JWT Configuration
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
JWT_EXPIRES_IN=7d

# CORS Configuration
CORS_ORIGIN=http://localhost:3000

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100

# Auto-save Configuration
AUTO_SAVE_INTERVAL=5000

# WebSocket Configuration
WS_HEARTBEAT_INTERVAL=25000
WS_HEARTBEAT_TIMEOUT=5000
```

#### Frontend Environment
Create `frontend/.env` file:
```env
REACT_APP_API_URL=http://localhost:5000/api
REACT_APP_SOCKET_URL=http://localhost:5000
```

### 4. Start MongoDB
```bash
# Start MongoDB service
mongod
```

### 5. Run the Application

#### Development Mode
```bash
# From the root directory
npm run dev
```

This will start both backend (port 5000) and frontend (port 3000) in development mode.

#### Production Mode
```bash
# Build frontend
cd frontend
npm run build

# Start backend
cd ../backend
npm start
```

### 6. Access the Application
- Frontend: http://localhost:3000
- Backend API: http://localhost:5000/api
- Health Check: http://localhost:5000/api/health

## 📖 API Documentation

### Authentication Endpoints
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `POST /api/auth/logout` - Logout user
- `GET /api/auth/profile` - Get user profile
- `PUT /api/auth/profile` - Update user profile
- `POST /api/auth/refresh` - Refresh JWT token

### Document Endpoints
- `GET /api/documents` - Get user's documents
- `POST /api/documents` - Create new document
- `GET /api/documents/:id` - Get document by ID
- `PUT /api/documents/:id` - Update document
- `DELETE /api/documents/:id` - Delete document
- `POST /api/documents/:id/collaborators` - Add collaborator
- `DELETE /api/documents/:id/collaborators/:userId` - Remove collaborator
- `GET /api/documents/:id/history` - Get document history
- `GET /api/documents/:id/history/:version` - Get specific version

## 🔌 WebSocket Events

### Client to Server
- `join-document` - Join document room
- `document-change` - Send document changes
- `cursor-update` - Update cursor position
- `typing-start` - Start typing indicator
- `typing-stop` - Stop typing indicator
- `auto-save` - Auto-save document
- `sync-request` - Request document sync

### Server to Client
- `document-joined` - Document joined successfully
- `user-joined` - User joined document
- `user-left` - User left document
- `document-updated` - Document updated by another user
- `document-change-confirmed` - Document change confirmed
- `cursor-updated` - Cursor position updated
- `user-typing` - User started typing
- `user-stopped-typing` - User stopped typing
- `sync-response` - Document sync response

## 🚀 Deployment

### Backend Deployment (Railway/Render)
1. Connect your GitHub repository
2. Set environment variables
3. Deploy the backend directory
4. Update frontend API URL

### Frontend Deployment (Vercel/Netlify)
1. Connect your GitHub repository
2. Set environment variables
3. Deploy the frontend directory
4. Configure build settings

### Environment Variables for Production
```env
# Backend
NODE_ENV=production
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/collaborative-editor
JWT_SECRET=your-production-jwt-secret
CORS_ORIGIN=https://your-frontend-domain.com

# Frontend
REACT_APP_API_URL=https://your-backend-domain.com/api
REACT_APP_SOCKET_URL=https://your-backend-domain.com
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

If you encounter any issues or have questions:

1. Check the [Issues](https://github.com/your-repo/issues) page
2. Create a new issue with detailed information
3. Contact the development team

## 🎯 Roadmap

- [ ] **Comments and suggestions** system
- [ ] **Document templates** and themes
- [ ] **Advanced formatting** options
- [ ] **File attachments** support
- [ ] **Real-time notifications**
- [ ] **Mobile app** development
- [ ] **Offline-first** architecture
- [ ] **Advanced analytics** and insights
- [ ] **Multi-language** support
- [ ] **Advanced permissions** system

## 🙏 Acknowledgments

- [TipTap](https://tiptap.dev/) for the excellent rich text editor
- [Socket.IO](https://socket.io/) for real-time communication
- [Tailwind CSS](https://tailwindcss.com/) for the utility-first CSS framework
- [React](https://reactjs.org/) for the amazing frontend library
- [Node.js](https://nodejs.org/) for the powerful backend runtime 