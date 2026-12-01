# TaskFlow — Task Management System
Node.js 20+, Docker Desktop шаардлагатай. VS Code дээр төслийн хавтсыг нээнэ.

1. `docker compose up -d` (MySQL бэлэн болтол хүлээнэ).
2. `cd backend` → `cp .env.example .env` → JWT_SECRET-г өөрийн санамсаргүй нууцаар солино (`openssl rand -hex 32`).
3. `npm install` → `npx prisma generate` → `npm run migrate` → `npm run seed` → `npm run dev`.
4. Шинэ terminal: `cd frontend` → `npm install` → `npm run dev`.
5. http://localhost:5173 веб, http://localhost:3000/docs Swagger.

Demo: admin@example.com, user1@example.com, user2@example.com; бүгд DemoPass123! (зөвхөн локал туршилт).

Шалгах: Swagger дээр login хийж token-ийг Authorize-д оруулах; token-гүй tasks 401; USER өөр хүний task-д 403; давхар email 409; CRUD, filter, stats, restart persistence шалгах. Бодит ажиллуулалтын үр дүн хараахан баталгаажаагүй. Production-д HTTPS, Secure HttpOnly SameSite cookie, тусдаа DB хэрэглэгч ашиглах. GitHub-д .env оруулахгүй.

GitHub: git init; git add .; git commit -m 'Initial project'; git branch -M main; git remote add origin YOUR_REPO_URL; git push -u origin main.
