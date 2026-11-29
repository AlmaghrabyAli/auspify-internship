# Auspify Technologies Internship - Final Submission

Final submission repository for the **Full Stack Development Internship** at Auspify Technologies.
It links everything in one place: four deployed full-stack projects, their source code, screenshots and demo videos.

| | |
|---|---|
| **Intern** | Almaghraby Ali Abdalshafy Almaghraby |
| **Intern ID** | AT/INT/2045996 |
| **Program** | Full Stack Development Internship (remote) |
| **Period** | 29 Oct 2026 - 29 Nov 2026 |
| **Tasks completed** | 4 of 6 (Task 1, Task 3, Task 4, Task 6) |
| **Contact** | [GitHub](https://github.com/AlmaghrabyAli) / [LinkedIn](https://linkedin.com/in/almaghraby) / almaghrapyali6@gmail.com |

## Submitted tasks at a glance

| Task | Project | Stack | Live app | Live API | Source code |
|---|---|---|---|---|---|
| Task 1 (Easy) | Personal Portfolio | HTML5, CSS3, vanilla JavaScript | [Open](https://almaghraby-ali.vercel.app/) | - | [Repo](https://github.com/AlmaghrabyAli/Portfolio) |
| Task 3 (Medium) | Expense Tracker | React 19, ASP.NET Core (.NET 10), SQL Server | [Open](https://expense-tracker-almaghrabyali.vercel.app) | [API](https://expensetracker.tryasp.net) | [Repo](https://github.com/AlmaghrabyAli/expense-tracker) |
| Task 4 (Medium) | Bazaaro - E-Commerce | React 19, ASP.NET Core (.NET 10), SQL Server | [Open](https://ecommerce-platform-almaghrabyali.vercel.app) | [API](https://bazaaro.tryasp.net) | [Repo](https://github.com/AlmaghrabyAli/ecommerce-platform) |
| Task 6 (Advanced) | Darsly - Learning Management System | React 19, ASP.NET Core (.NET 10), SQL Server | [Open](https://lms-almaghrabyali.vercel.app) | [API](https://lms-platform.tryasp.net) | [Repo](https://github.com/AlmaghrabyAli/lms) |

## Review in 5 minutes

1. Open each live app from the table above and sign in with a demo account below.
2. Browse the screenshots (section "Screenshots") and the demo videos (section "Demo videos").
3. Read each project README: architecture, API documentation, tests and run instructions.

**Demo accounts (public sandbox data, may be reset):**

| Project | Role | Email | Password |
|---|---|---|---|
| Expense Tracker | User | demo@example.com | Demo12345 |
| Bazaaro | Customer | customer@shop.test | Customer@12345 |
| Darsly | Student | demo@example.com | Darsly@Demo2026 |
| Darsly | Instructor | demo-instructor@example.com | Darsly@Demo2026 |

Admin accounts (Bazaaro and Darsly) are intentionally not published in this public repository. Their credentials are provided to the reviewers with the submission (form notes and the submitted ZIP file).

---

## Task 1 - Personal Portfolio

A fast, bilingual portfolio website built with plain HTML5, CSS3 and vanilla JavaScript (no frameworks).

- Responsive from 360 px phones to 1440 px+ screens, with dark and light themes.
- English / Arabic switcher with full RTL layout.
- SEO ready: Open Graph and Twitter cards, JSON-LD structured data, sitemap and robots files.
- Working contact form (Web3Forms) with client-side validation and an anti-spam honeypot.
- Project showcase with live links, tags and optimized WebP images.

**Links:** [Live site](https://almaghraby-ali.vercel.app/) / [Source code](https://github.com/AlmaghrabyAli/Portfolio)

## Task 3 - Expense Tracker

A full-stack personal finance app for tracking income and expenses.

- **Backend:** ASP.NET Core Web API (.NET 10), EF Core, SQL Server, JWT (HS256) with BCrypt, strict per-user data isolation.
- **Frontend:** React 19, Vite, Tailwind CSS 4, TanStack Query, React Hook Form, Recharts.
- Dashboard with period presets, donut chart and 12-month cash-flow chart.
- Transactions with server-side paging, sorting, filtering and search.
- 12 default categories plus custom ones (deleting a category in use is blocked with 409 Conflict).
- Bilingual EN / AR with RTL and EGP formatting. Automated tests included.

**Links:** [Live app](https://expense-tracker-almaghrabyali.vercel.app) / [API](https://expensetracker.tryasp.net) / [API health](https://expensetracker.tryasp.net/health) / [Source code](https://github.com/AlmaghrabyAli/expense-tracker)

![Expense Tracker dashboard](https://raw.githubusercontent.com/AlmaghrabyAli/expense-tracker/main/docs/screenshots/02-dashboard-en.png)

## Task 4 - Bazaaro (E-Commerce)

A full-stack e-commerce platform with a storefront, customer accounts and an admin panel.

- **Backend:** ASP.NET Core Web API (.NET 10), EF Core, SQL Server, role-based JWT authorization (Customer / Admin).
- **Frontend:** React 19, Vite, Tailwind CSS 4, TanStack Query.
- All prices, shipping and totals are calculated on the server. Checkout is an atomic database transaction with product snapshots and stock decrement.
- Server-synced cart, faceted catalog search and filters, order history with cancellation.
- Admin panel: sales dashboard, product CRUD with optimistic concurrency, order status workflow (Pending, Confirmed, Shipped, Delivered).
- Image upload with magic-byte validation. Automated backend and frontend tests included.

**Links:** [Live app](https://ecommerce-platform-almaghrabyali.vercel.app) / [API](https://bazaaro.tryasp.net) / [API health](https://bazaaro.tryasp.net/api/health) / [Source code](https://github.com/AlmaghrabyAli/ecommerce-platform)

![Bazaaro home](https://raw.githubusercontent.com/AlmaghrabyAli/ecommerce-platform/main/docs/screenshots/01-home-desktop.png)

## Task 6 - Darsly (Learning Management System)

A full-stack LMS with three roles: Student, Instructor and Admin.

- **Backend:** ASP.NET Core Web API (.NET 10), EF Core, SQL Server, JWT with role policies and resource-based checks.
- **Frontend:** React 19, Vite, Tailwind CSS 4, TanStack Query.
- Course authoring with modules and lessons (YouTube video, markdown text, external links), draft and publish control.
- Searchable catalog, one-click enrollment, server-computed progress tracking.
- Server-graded quizzes (single choice, multiple choice, true/false) with answers revealed only after submission.
- Assignments with text or link submissions, instructor grading and feedback. Admin user management.
- Automated backend and frontend tests included.

**Links:** [Live app](https://lms-almaghrabyali.vercel.app) / [API](https://lms-platform.tryasp.net) / [API health](https://lms-platform.tryasp.net/api/health) / [Source code](https://github.com/AlmaghrabyAli/lms)

![Darsly course player](https://raw.githubusercontent.com/AlmaghrabyAli/lms/main/docs/screenshots/04-course-player.png)

---

## Screenshots

| Task | Screenshots |
|---|---|
| Task 1 - Portfolio | [screenshots/task-1-portfolio](screenshots/task-1-portfolio) |
| Task 3 - Expense Tracker | [docs/screenshots](https://github.com/AlmaghrabyAli/expense-tracker/tree/main/docs/screenshots) (8 images, desktop and mobile) |
| Task 4 - Bazaaro | [docs/screenshots](https://github.com/AlmaghrabyAli/ecommerce-platform/tree/main/docs/screenshots) (13 images, storefront, admin and mobile) |
| Task 6 - Darsly | [docs/screenshots](https://github.com/AlmaghrabyAli/lms/tree/main/docs/screenshots) (14 images, student, instructor, admin and mobile) |

## Demo videos

Short walkthrough videos for each project are stored in the [videos](videos) folder.

| Task | Video | Status |
|---|---|---|
| Task 1 - Portfolio | [Watch](https://github.com/AlmaghrabyAli/auspify-internship/raw/main/videos/task-1-portfolio.mp4) | Available |
| Task 3 - Expense Tracker | [Watch](https://github.com/AlmaghrabyAli/auspify-internship/raw/main/videos/task-3-expense-tracker.mp4) | Available |
| Task 4 - Bazaaro | [Watch](https://github.com/AlmaghrabyAli/auspify-internship/raw/main/videos/task-4-bazaaro.mp4) | Available |
| Task 6 - Darsly | [Watch](https://github.com/AlmaghrabyAli/auspify-internship/raw/main/videos/task-6-darsly.mp4) | Available |

## How the work maps to the evaluation criteria

| Criterion | Evidence |
|---|---|
| Task Completion | 4 of 6 tasks finished (1, 3, 4, 6), all deployed with live demos |
| Code Quality | Layered backends (Controllers, Services, DbContext), DTOs, RFC 7807 error responses, automated tests (see each README) |
| Website Responsiveness | Mobile layouts in every project, with mobile screenshots in the galleries |
| User Interface Design | Tailwind CSS interfaces; bilingual EN / AR with RTL in the Portfolio and Expense Tracker |
| Creativity and Implementation | Server-calculated totals and atomic checkout (Bazaaro), server-graded quizzes (Darsly), per-user data isolation (Expense Tracker) |
| Professional Presentation | Per-project READMEs with architecture, API docs and screenshots, plus this index repository |
| Project Functionality | Live apps with ready demo accounts and a health endpoint for every API |

## Repository structure

```text
auspify-internship/
|-- README.md                    # this file (index of all tasks)
|-- screenshots/
|   `-- task-1-portfolio/        # Portfolio screenshots (other tasks link to their own repos)
`-- videos/                      # demo walkthrough videos
```

Source code lives in the four project repositories linked above. This repository only indexes them.

_Submitted on 29 Nov 2026._