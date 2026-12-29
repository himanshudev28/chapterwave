<div align="center">

# 📚 ChapterWave

**AI-powered eBook writing platform — draft with AI, organize chapters, track progress, and export cleanly.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-inkwell--spark--64.lovable.app-8B5CF6?style=for-the-badge&logo=vercel&logoColor=white)](https://inkwell-spark-64.lovable.app/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-Vite-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38BDF8?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

[Live Demo](https://inkwell-spark-64.lovable.app/) · [Workflow](#workflow) · [Features](#features) · [Tech Stack](#tech-stack) · [Getting Started](#getting-started)

<br>

<img src="docs/banner.jpg" width="840" alt="ChapterWave — AI-Powered eBook Writing Platform">

</div>

---

## Workflow

```mermaid
flowchart LR
    I["Book Idea & Outline"] --> AI["AI Drafting Assistant"]
    AI --> ED["Markdown & Chapter Manager"]
    ED --> AN["Writing Analytics Dashboard"]
    AN --> EX["PDF & Multi-Format Export"]
```

## Features

### ✍️ AI-Powered Writing

- AI-assisted content generation
- Smart writing suggestions
- Chapter drafting support
- Content refinement assistance
- Idea expansion tools

### 📖 Book Management

- Create and manage multiple books
- Structured chapter organization
- Drag-and-drop chapter management
- Rich Markdown editor
- Book settings customization

### 📊 Analytics Dashboard

- Writing progress tracking
- Productivity insights
- Content statistics
- Chapter completion monitoring
- Author performance analytics

### 🔒 Authentication & Security

- Secure user authentication
- User profiles
- Password recovery
- Protected author workspace
- Role-based access control

### 📤 Publishing & Export

- Export books as PDF
- Export content as Markdown
- Ready-to-publish formatting
- One-click document generation

---

## Getting Started

```bash
git clone https://github.com/himanshudev28/chapterwave.git
cd chapterwave
npm install
npm run dev
```

Build for production:

```bash
npm run build
```

<details>
<summary><b>Tech stack details</b></summary>

### Frontend

- React.js
- TypeScript
- Vite
- Tailwind CSS
- Radix UI
- Framer Motion

### State Management

- Zustand
- TanStack React Query

### Backend & Database

- Supabase
- PostgreSQL

### Authentication

- Supabase Authentication

### Additional Libraries

- React Hook Form
- Zod Validation
- DnD Kit
- React Markdown
- jsPDF
- Recharts

### Deployment

- Vercel
- Lovable

---

</details>

<details>
<summary><b>Project structure</b></summary>

```bash
src/
├── components/
├── hooks/
├── integrations/
├── lib/
├── pages/
│   ├── Landing.tsx
│   ├── Dashboard.tsx
│   ├── Analytics.tsx
│   ├── BookNew.tsx
│   ├── BookEdit.tsx
│   ├── BookSettings.tsx
│   ├── Profile.tsx
│   ├── Admin.tsx
│   ├── Login.tsx
│   └── Signup.tsx
└── App.tsx
```

---

</details>

<details>
<summary><b>Key highlights & roadmap</b></summary>

### Key Highlights
- AI-powered eBook authoring platform
- Complete writing and publishing workflow
- Drag-and-drop chapter organization
- Real-time analytics dashboard
- Secure authentication system
- PDF and Markdown export support
- Responsive and modern UI/UX

---

### Future Enhancements
- Advanced AI writing assistant
- Collaborative writing workspaces
- AI-generated book covers
- Version history and revision tracking
- Publishing marketplace integration
- Voice-to-text writing support
- Team author management

---

</details>

---

<div align="center">

Built by **[Himanshu Singh](https://github.com/himanshudev28)** · [Live Demo](https://inkwell-spark-64.lovable.app/)

</div>
