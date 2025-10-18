# synctome
Real-time collaborative documentation platform with AI-powered suggestions, operational transform for conflict-free editing, and seamless version control
# Synctome 📝

**Real-Time Collaborative Documentation Platform**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)
[![Status](https://img.shields.io/badge/status-in%20development-yellow)](https://github.com/msnavjivan/synctome)

> A modern documentation platform featuring real-time collaboration, AI-powered content suggestions, and conflict-free editing using operational transforms.

---

## 🌟 **Why Synctome?**

Most documentation tools lack **real-time collaboration** or have clunky **version control**. Synctome combines the best of Google Docs, Notion, and GitHub to create a seamless documentation experience for development teams.

### **Key Differentiators:**
- ⚡ **Instant sync** across multiple users with operational transform
- 🤖 **AI-powered** grammar, style, and content suggestions
- 📚 **Git-style** version control without complexity
- 🔒 **Granular permissions** (view, edit, admin)
- 🎨 **Rich text editing** with code syntax highlighting

---

## ✨ **Features**

### **Core Features** (MVP)
- [x] 🔐 JWT-based authentication (email/password)
- [ ] 📝 Rich text editor powered by TipTap
- [ ] 👥 Real-time collaborative editing (operational transform)
- [ ] 👁️ Live presence indicators (see who's editing)
- [ ] 🎯 Real-time cursor tracking
- [ ] 🤖 AI content suggestions (OpenAI GPT-4)
- [ ] 📚 Document version control
- [ ] 🔗 Document sharing with permissions
- [ ] 💾 Auto-save functionality

### **Advanced Features** (Post-MVP)
- [ ] 🌙 Dark mode support
- [ ] 🔍 Full-text search across documents
- [ ] 📤 Export to PDF/Markdown
- [ ] 📋 Document templates
- [ ] 🔔 Real-time notifications
- [ ] 📊 Usage analytics dashboard

---

## 🛠️ **Tech Stack**

### **Frontend**
| Technology | Purpose |
|------------|---------|
| **React 18** | UI framework with hooks |
| **TypeScript** | Type safety and better DX |
| **Vite** | Lightning-fast build tool |
| **TailwindCSS** | Utility-first styling |
| **TipTap** | Extensible rich text editor |
| **Socket.io Client** | WebSocket communication |
| **React Query** | Server state management |
| **React Router** | Client-side routing |

### **Backend**
| Technology | Purpose |
|------------|---------|
| **Node.js + Express** | REST API server |
| **TypeScript** | Type-safe backend code |
| **PostgreSQL** | Relational database |
| **Socket.io** | Real-time WebSocket server |
| **JWT** | Stateless authentication |
| **Bcrypt** | Password hashing |
| **Y.js** | CRDT for operational transform |
| **OpenAI API** | AI-powered features |

### **DevOps & Tools**
| Technology | Purpose |
|------------|---------|
| **GitHub Actions** | CI/CD pipeline |
| **Vercel** | Frontend hosting |
| **Render** | Backend hosting |
| **Supabase** | PostgreSQL database |
| **Sentry** | Error tracking |

---

## 🏗️ **Architecture**

```
┌─────────────────────────────────────────────────────────────┐
│                        CLIENT (React)                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Auth Pages  │  │  Dashboard   │  │   Editor     │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│         │                  │                  │              │
│         └──────────────────┴──────────────────┘              │
│                          │                                   │
└──────────────────────────┼───────────────────────────────────┘
                           │
                    ┌──────┴──────┐
                    │   API/WS    │
                    └──────┬──────┘
                           │
┌──────────────────────────┼───────────────────────────────────┐
│                    SERVER (Node.js)                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Auth API    │  │  Docs API    │  │  Socket.io   │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│         │                  │                  │              │
│         └──────────────────┴──────────────────┘              │
│                          │                                   │
└──────────────────────────┼───────────────────────────────────┘
                           │
              ┌────────────┴────────────┐
              │                         │
       ┌──────▼──────┐         ┌───────▼────────┐
       │ PostgreSQL  │         │   OpenAI API   │
       └─────────────┘         └────────────────┘
```

---

## 📁 **Project Structure**

```
synctome/
│
├── client/                      # Frontend React application
│   ├── public/                  # Static assets
│   ├── src/
│   │   ├── components/          # Reusable UI components
│   │   │   ├── auth/           # Auth-related components
│   │   │   ├── editor/         # Editor components
│   │   │   ├── documents/      # Document list components
│   │   │   └── shared/         # Shared/common components
│   │   ├── pages/              # Page components
│   │   │   ├── LoginPage.tsx
│   │   │   ├── RegisterPage.tsx
│   │   │   ├── DashboardPage.tsx
│   │   │   └── EditorPage.tsx
│   │   ├── contexts/           # React contexts
│   │   │   ├── AuthContext.tsx
│   │   │   └── SocketContext.tsx
│   │   ├── hooks/              # Custom React hooks
│   │   │   ├── useAuth.ts
│   │   │   ├── useDocument.ts
│   │   │   └── useWebSocket.ts
│   │   ├── services/           # API service layer
│   │   │   ├── api.ts
│   │   │   ├── auth.service.ts
│   │   │   └── document.service.ts
│   │   ├── utils/              # Helper functions
│   │   ├── types/              # TypeScript types
│   │   ├── App.tsx             # Root component
│   │   └── main.tsx            # Entry point
│   ├── package.json
│   └── vite.config.ts
│
├── server/                      # Backend Node.js API
│   ├── src/
│   │   ├── controllers/        # Route controllers
│   │   │   ├── authController.ts
│   │   │   ├── documentController.ts
│   │   │   └── aiController.ts
│   │   ├── models/             # Database models
│   │   │   ├── User.ts
│   │   │   ├── Document.ts
│   │   │   └── DocumentVersion.ts
│   │   ├── routes/             # API routes
│   │   │   ├── auth.ts
│   │   │   ├── documents.ts
│   │   │   └── ai.ts
│   │   ├── middleware/         # Custom middleware
│   │   │   ├── auth.ts
│   │   │   ├── errorHandler.ts
│   │   │   └── validation.ts
│   │   ├── config/             # Configuration
│   │   │   ├── database.ts
│   │   │   └── environment.ts
│   │   ├── utils/              # Helper functions
│   │   ├── socket/             # WebSocket handlers
│   │   │   ├── documentSocket.ts
│   │   │   └── presenceSocket.ts
│   │   ├── migrations/         # Database migrations
│   │   │   ├── 001_create_users.sql
│   │   │   ├── 002_create_documents.sql
│   │   │   └── 003_create_versions.sql
│   │   └── server.ts           # Entry point
│   ├── package.json
│   └── tsconfig.json
│
├── docs/                        # Project documentation
│   ├── SETUP.md                # Setup instructions
│   ├── ARCHITECTURE.md         # System architecture
│   ├── API.md                  # API documentation
│   ├── TASKS.md                # Task breakdown
│   └── DEPLOYMENT.md           # Deployment guide
│
├── .github/                     # GitHub configuration
│   └── workflows/
│       └── ci.yml              # CI/CD pipeline
│
├── .gitignore
├── README.md
└── LICENSE
```

---

## 🚀 **Getting Started**

### **Prerequisites**

Ensure you have the following installed:

- **Node.js** 18+ ([Download](https://nodejs.org/))
- **PostgreSQL** 14+ ([Download](https://www.postgresql.org/download/))
- **npm** or **yarn**
- **Git** ([Download](https://git-scm.com/))

### **Installation**

#### **1. Clone the repository**

```bash
git clone https://github.com/yourusername/synctome.git
cd synctome
```

#### **2. Setup Backend**

```bash
cd server

# Install dependencies
npm install

# Create environment file
cp .env.example .env

# Edit .env with your configuration
# DATABASE_URL, JWT_SECRET, OPENAI_API_KEY, etc.

# Run database migrations
npm run migrate

# Start development server
npm run dev
```

Backend runs on `http://localhost:5000`

#### **3. Setup Frontend**

```bash
cd client

# Install dependencies
npm install

# Create environment file
cp .env.example .env

# Edit .env with your API URL
# VITE_API_URL=http://localhost:5000

# Start development server
npm run dev
```

Frontend runs on `http://localhost:5173`

#### **4. Setup Database**

```bash
# Create PostgreSQL database
createdb synctome_dev

# Or using psql
psql -U postgres
CREATE DATABASE synctome_dev;
\q

# Run migrations (from server directory)
npm run migrate
```

---

## 🧪 **Testing**

```bash
# Run backend tests
cd server
npm test

# Run frontend tests
cd client
npm test

# Run with coverage
npm run test:coverage
```

---

## 📚 **API Documentation**

### **Authentication Endpoints**

```
POST   /api/auth/register       # Register new user
POST   /api/auth/login          # Login user
GET    /api/auth/me             # Get current user
```

### **Document Endpoints**

```
GET    /api/documents           # Get all user documents
POST   /api/documents           # Create new document
GET    /api/documents/:id       # Get single document
PATCH  /api/documents/:id       # Update document
DELETE /api/documents/:id       # Delete document
```

### **AI Endpoints**

```
POST   /api/documents/:id/ai-suggest    # Get AI suggestions
POST   /api/documents/:id/grammar       # Grammar check
```

### **WebSocket Events**

```
join-document       # Join document room
leave-document      # Leave document room
document-update     # Broadcast document changes
cursor-position     # Broadcast cursor position
user-joined         # User joined document
user-left           # User left document
```

Full API documentation: [docs/API.md](docs/API.md)

---

## 🚢 **Deployment**

### **Frontend (Vercel)**

```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
cd client
vercel --prod
```

### **Backend (Render)**

1. Connect GitHub repository to Render
2. Set environment variables
3. Deploy with build command: `npm install && npm run build`
4. Start command: `npm start`

### **Database (Supabase)**

1. Create project on [Supabase](https://supabase.com)
2. Copy connection string
3. Update `DATABASE_URL` in environment variables
4. Run migrations

Full deployment guide: [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md)

---

## 🎯 **Roadmap**

### **Phase 1: Foundation** ✅
- [x] Project setup
- [ ] Authentication system
- [ ] Document CRUD
- [ ] Database schema

### **Phase 2: Core Features** (In Progress)
- [ ] Rich text editor
- [ ] Real-time collaboration
- [ ] Operational transform
- [ ] Presence system

### **Phase 3: Advanced Features**
- [ ] AI integration
- [ ] Version control
- [ ] Document sharing
- [ ] Permissions system

### **Phase 4: Production**
- [ ] Deployment
- [ ] Monitoring
- [ ] Performance optimization
- [ ] Security hardening

---

## 🤝 **Contributing**

This is a portfolio project, but contributions are welcome!

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'feat: add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### **Commit Convention**

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add new feature
fix: bug fix
docs: documentation changes
style: formatting, missing semicolons, etc.
refactor: code restructuring
test: adding tests
chore: maintenance tasks
```

---

## 📄 **License**

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👤 **Author**

**Manathan Patel**

- 🌐 Portfolio: [Manthan Patel Portfolio](https://preview--mpatelportfolio.lovable.app/)
- 💼 LinkedIn: [linkedin.com/in/manthan-patel29](www.linkedin.com/in/manthan-patel29)
- 🐙 GitHub: [@msnavjivan](https://github.com/msnavjivan)
- 📧 Email: msnavjivan@gmail.com

---

## 🙏 **Acknowledgments**

- Inspired by **Notion**, **Google Docs**, and **Confluence**
- Built with amazing open-source tools
- Special thanks to the developer community

---

## 📸 **Screenshots**

> Coming soon! Screenshots will be added as features are completed.

---

## 🔗 **Links**

- [Live Demo](https://synctome.vercel.app) (Coming soon)
- [API Documentation](docs/API.md)
- [Architecture Overview](docs/ARCHITECTURE.md)
- [Setup Guide](docs/SETUP.md)

---

**⭐ If you find this project impressive, please star the repository!**

---

<div align="center">

**Built with ❤️ and lots of ☕**

*Showcasing modern full-stack development practices*

[Report Bug](https://github.com/msnavjivan/synctome/issues)

</div>
