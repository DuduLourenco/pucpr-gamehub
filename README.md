# GameHub 🎮

**GameHub** is an academic project developed for the **Software Design / Software Engineering** course at **PUCPR**, focusing on the application of **best practices in software design and architecture**.

The system simulates a gaming platform where users can register games, rate them, write reviews, and interact with the community. Beyond functionality, the project serves as a study in **layered architecture, design patterns, and clean code practices**.

---

## 🎯 Project Goals
- Apply **Software Design principles** (SOLID, Clean Code, best practices).
- Explore **architecture patterns** (layered design, MVC, DTOs, repositories, etc.).
- Practice **version control and documentation** in academic projects.
- Build a functional system simulating a gaming social network.

---

## 🛠️ Tech Stack
- **Frontend:** React / Next.js (or Vite, depending on the branch).
- **Backend:** Node.js (API via Next.js or Express).
- **Database:** Prisma ORM + SQLite (dev) / Postgres or Turso (deploy).
- **Validation:** Zod.
- **Authentication:** JWT / NextAuth.
- **Styling:** TailwindCSS.

---

## 📐 Architecture
The project follows a simplified **MVC-inspired layered architecture**, with clear separation of concerns:

```
src/
  app/                 # HTTP routes (Next.js API Routes)
  core/                # Domain + Use Cases
    entities/          # Domain entities
    dtos/              # Data Transfer Objects & validations
    services/          # Business logic
    controllers/       # Orchestration between HTTP layer and domain
  infra/               # Infrastructure (DB, repositories, etc.)
  shared/              # Utilities and shared classes
```

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/DuduLourenco/pucpr-gamehub
cd pucpr-gamehub
```

### 2. Install dependencies
```bash
npm install
```

### 3. Configure the database
Create a `.env` file with:
```env
DATABASE_URL="file:./dev.db"  # SQLite for local development
```

Run migrations:
```bash
npx prisma migrate dev
```

### 4. Start the server
```bash
npm run dev
```

---

## 📚 Key Learnings / Concepts Practiced
- Layered architecture (Controllers, Services, Repositories).
- Separation of concerns and isolation of business logic.
- Best practices in version control with GitHub.
- Database abstraction with Prisma ORM.
- Data validation with Zod.

---

## 👨‍🏫 Academic Context
This project was developed for the **Software Design / Software Engineering** course at **PUCPR**.

---
