# 🎓 QuizMaster - Online Quiz Platform

A comprehensive online quiz application built with Next.js 15, featuring role-based authentication, quiz creation, and performance analytics.

## ✨ Features

### 🔐 Authentication System
- **Role-based access** (Student/Teacher)
- **Secure JWT authentication**
- **Separate dashboards** for each role
- **Password protection** with bcrypt hashing

### 📝 Quiz Management
- **Create quizzes** with multiple-choice questions
- **Categories & difficulty levels**
- **Time limits** and scoring
- **Question banks** with rich formatting

### 📊 Analytics & Tracking
- **Teacher dashboard** with comprehensive analytics
- **Student performance** tracking
- **Quiz statistics** and insights
- **Attempt history** and progress monitoring

### 🎯 Student Experience
- **Interactive quiz taking** interface
- **Real-time scoring** and feedback
- **Progress tracking** and history
- **Responsive design** for all devices

## 🛠️ Technology Stack

- **Frontend**: Next.js 15 with App Router
- **Language**: TypeScript 5
- **Styling**: Tailwind CSS 4
- **UI Components**: shadcn/ui
- **Database**: Prisma ORM with SQLite
- **Authentication**: JWT (JSON Web Tokens)
- **State Management**: React Context API

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ 
- npm or yarn

### Installation

1. **Clone or download** the project
2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Set up database**:
   ```bash
   npm run db:push
   ```

4. **Start development server**:
   ```bash
   npm run dev
   ```

5. **Open your browser**:
   Navigate to `http://localhost:3000`

## 📁 Project Structure

```
quizmaster-app/
├── src/
│   ├── app/                    # Next.js 15 App Router pages
│   │   ├── api/               # API routes
│   │   ├── auth/              # Authentication pages
│   │   ├── create/            # Quiz creation page
│   │   ├── quiz/              # Quiz taking interface
│   │   ├── teacher-dashboard/  # Teacher analytics
│   │   └── student-dashboard/  # Student dashboard
│   ├── components/ui/         # Reusable UI components
│   ├── hooks/                # Custom React hooks
│   └── lib/                 # Utilities and database config
├── prisma/
│   ├── schema.prisma          # Database schema
│   └── seed.ts               # Sample data
├── public/                   # Static assets
└── db/                      # SQLite database files
```

## 🔑 Default Test Accounts

### Student Account
- **Email**: `student@test.com`
- **Password**: `student123`

### Teacher Account
- **Email**: `teacher@test.com`
- **Password**: `teacher123`

## 📚 Available Scripts

```bash
# Development
npm run dev          # Start development server
npm run build        # Build for production
npm run start        # Start production server

# Database
npm run db:push     # Push schema to database
npm run db:studio   # Open Prisma Studio (GUI)
npm run db:seed     # Seed database with sample data

# Code Quality
npm run lint         # Run ESLint
npm run type-check   # TypeScript type checking
```

## 🎯 How to Use

### For Teachers
1. **Login** as teacher
2. **Create quizzes** with multiple questions
3. **Set categories**, difficulty, and time limits
4. **Monitor student performance** through analytics
5. **Track quiz statistics** and student progress

### For Students
1. **Login** as student
2. **Browse available quizzes**
3. **Take quizzes** with interactive interface
4. **View results** and detailed feedback
5. **Track progress** over time

## 🌐 Deployment

### Vercel (Recommended)
1. Push code to GitHub
2. Connect repository to Vercel
3. Deploy automatically

### Other Platforms
- Netlify
- Heroku
- AWS Amplify
- DigitalOcean
- Any Node.js hosting service

### Environment Variables
Create `.env.local` file:
```env
DATABASE_URL="file:./db/dev.db"
JWT_SECRET="your-secret-key-here"
NEXTAUTH_SECRET="your-nextauth-secret"
```

## 🔧 Customization

### Database
- **SQLite** (default) - Great for development
- **PostgreSQL** - For production scaling
- **MySQL** - Alternative production option

### Styling
- **Tailwind CSS** for utility-first styling
- **shadcn/ui** components for consistent design
- **Custom themes** and color schemes

### Features
- Add **question types** (true/false, short answer)
- Implement **file uploads** for questions
- Add **timer functionality** improvements
- Create **quiz templates** and categories

## 📱 Responsive Design

- **Mobile-first** approach
- **Tablet and desktop** optimization
- **Touch-friendly** interface
- **Accessible** design patterns

## 🔒 Security Features

- **JWT authentication** with expiration
- **Password hashing** with bcrypt
- **Role-based access** control
- **Input validation** and sanitization
- **SQL injection** prevention with Prisma

## 📈 Performance

- **Next.js 15** optimizations
- **Code splitting** and lazy loading
- **Image optimization** 
- **Database indexing** for fast queries

## 🤝 Contributing

1. Fork the repository
2. Create feature branch
3. Make your changes
4. Add tests if applicable
5. Submit pull request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🆘 Support

For issues and questions:
- Check existing [GitHub Issues](https://github.com/your-username/quizmaster/issues)
- Create new issue with detailed description
- Join our community discussions

---

**Built with ❤️ using Next.js 15 and modern web technologies**