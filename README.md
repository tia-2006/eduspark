🚀 EduSpark – Discover Your Spark

An Extracurricular Skill Development Platform for Schools

EduSpark is a full-stack EdTech platform designed to help schools deliver structured extracurricular skill-development programs. It enables students to explore skills, learn through interactive lessons, demonstrate their abilities through practical challenges, and receive feedback from verified mentors.

Unlike traditional learning platforms that focus primarily on academic subjects, EduSpark emphasizes practical skill development and measurable student growth.

💡 Problem Statement

Students often have limited opportunities to develop and demonstrate skills beyond traditional academics.

Schools also need structured ways to introduce extracurricular programs, monitor student participation, and evaluate skill development.

EduSpark addresses these challenges through a school-first B2B model that brings skill-development programs directly into educational institutions.

🌟 Our Approach

Try → Learn → Build → Get Feedback → Prove Your Skills

Students can:

1. Discover extracurricular skills.
2. Watch sample lessons.
3. Take interactive quizzes.
4. Receive instant feedback.
5. Complete practical SkillQuests.
6. Submit their work for mentor evaluation.
7. Build a digital Skill Passport.

🎯 Skill Programs

The MVP focuses on two beginner-friendly skill programs.

🎤 Public Speaking

Category: Communication

Learn how to communicate ideas clearly and confidently.

Key learning areas:

- Speech structure
- Storytelling
- Body language
- Effective communication

SkillQuest: 60-Second Story

Describe one problem you would solve in your school and explain your solution.

♟️ Strategic Chess

Category: Strategy & Problem Solving

Learn to think ahead, recognize patterns, and make strategic decisions.

Key learning areas:

- Basic chess strategies
- Recognizing threats
- Strategic planning
- Problem-solving techniques

SkillQuest: Think Ahead

Analyze a given chess position, suggest your next move, and explain your reasoning.

✨ Key Features

👨‍🎓 Student Module

- Personalized student dashboard.
- Explore available skill programs.
- Sample video lessons.
- Interactive quizzes with instant feedback.
- Practical SkillQuest challenges.
- Submission tracking.
- Digital Skill Passport.

👨‍🏫 Mentor Module

- Mentor profile and application.
- Verified mentor network.
- Assigned class management.
- View student submissions.
- Evaluate submissions with scores and feedback.

🏫 School Admin Module

- School-level dashboard.
- Monitor student participation.
- Track program performance.
- View completion and engagement statistics.

🛡️ Admin Module

- Manage mentor applications.
- Review mentor credentials.
- Approve or reject applications.
- Maintain a verified mentor network.

🔐 User Roles & Authentication

EduSpark supports four role-based user types:

- Student
- Mentor
- School Admin
- Admin

The application uses JWT-based authentication and role-based route protection to ensure users access only their authorized dashboards.

🛠️ Technology Stack

Frontend

- React.js
- Vite
- JavaScript
- React Router
- Axios
- CSS

Backend

- Node.js
- Express.js
- REST APIs

Database

- MongoDB
- Mongoose

Authentication & Security

- JSON Web Tokens (JWT)
- bcryptjs
- Role-based access control

Development Tools

- Git
- GitHub
- VS Code

🏗️ System Architecture

EduSpark follows a client-server architecture.

- React frontend handles the user interface and navigation.
- Axios communicates with backend REST APIs.
- Express.js handles application logic and authentication.
- MongoDB stores user, school, class, quiz, quest, and submission data.
- JWT middleware protects authorized routes.

📂 Project Structure

eduspark/
│
├── client/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   │   ├── student/
│   │   │   ├── mentor/
│   │   │   ├── school/
│   │   │   └── admin/
│   │   ├── services/
│   │   ├── App.jsx
│   │   └── main.jsx
│   └── package.json
│
├── server/
│   ├── config/
│   ├── models/
│   ├── controllers/
│   ├── routes/
│   ├── middleware/
│   ├── server.js
│   └── package.json
│
└── README.md

⚙️ Getting Started

Prerequisites

- Node.js
- MongoDB
- npm

1. Clone the repository

git clone YOUR_REPOSITORY_URL
cd eduspark

2. Set up the backend

cd server
npm install

Create a ".env" file:

PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key

Start the backend:

npm run dev

3. Set up the frontend

Open another terminal:

cd client
npm install
npm run dev

Open the local URL provided by Vite in your browser.

💼 Business Model

EduSpark follows a B2B school-first approach.

Instead of acquiring individual parents and students, EduSpark offers bundled extracurricular skill-development programs directly to schools.

Schools can introduce structured programs, provide students with access to learning resources, and monitor participation and progress through dedicated dashboards.

This approach supports institutional adoption and makes skill development more accessible to students.

🔮 Future Scope

- AI-powered personalized learning recommendations.
- More extracurricular skill categories.
- Advanced student performance analytics.
- Real-time mentor-student interaction.
- School-level program customization.
- Expanded digital Skill Passport capabilities.

🌍 Vision

To make practical skill development an essential part of education by helping students discover their strengths, build real-world abilities, and demonstrate what they can do beyond academics.

---

EduSpark – Discover Your Potential. Build Your Skills. Shape Your Future.
