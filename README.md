<<<<<<< HEAD
This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
=======
[README (1).md](https://github.com/user-attachments/files/26407446/README.1.md)
# 💸 MoneySplit — Smart Expense Sharing App

<div align="center">

![MoneySplit Banner](https://img.shields.io/badge/MoneySplit-Smart%20Expense%20Sharing-6366f1?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0xMiAyQzYuNDggMiAyIDYuNDggMiAxMnM0LjQ4IDEwIDEwIDEwIDEwLTQuNDggMTAtMTBTMTcuNTIgMiAxMiAyek0xMSA3aDJ2NmgtMlY3em0wIDhoMnYyaC0ydi0yeiIvPjwvc3ZnPg==)

[![Next.js](https://img.shields.io/badge/Next.js_15-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Clerk](https://img.shields.io/badge/Clerk-6C47FF?style=flat-square&logo=clerk&logoColor=white)](https://clerk.com/)
[![Convex](https://img.shields.io/badge/Convex-EE342F?style=flat-square&logo=convex&logoColor=white)](https://convex.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)

**Split bills, track expenses, and settle up — effortlessly.**

[Live Demo](https://moneysplit.vercel.app) · [Report Bug](https://github.com/yourusername/moneysplit/issues) · [Request Feature](https://github.com/yourusername/moneysplit/issues)

</div>

---

## 📖 Table of Contents

- [About the Project](#-about-the-project)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Environment Variables](#environment-variables)
- [Running the Project](#-running-the-project)
- [Folder Structure](#-folder-structure)
- [Architecture Overview](#-architecture-overview)
- [Future Improvements](#-future-improvements)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🧾 About the Project

**MoneySplit** is a production-grade expense sharing web application that helps groups of people — roommates, travel companions, teams, or friends — track shared costs and settle debts fairly. Inspired by apps like Splitwise, MoneySplit is built with a modern, real-time stack and designed to be fast, reliable, and extensible.

Whether you're splitting rent, managing a group trip, or tracking team lunches, MoneySplit handles the math so you don't have to.

---

## ✨ Features

### 🔐 Authentication
- Secure sign-up / sign-in via **Clerk** (email, Google, GitHub OAuth)
- User profile management with avatar support
- Protected routes and server-side session handling

### 👥 Groups
- Create and name expense groups (e.g., "Goa Trip 2025", "Flat 4B")
- Invite members via email or shareable link
- Manage group settings and member roles (admin / member)

### 💰 Expense Tracking
- Add expenses with title, amount, category, and date
- Assign the payer and split among selected members
- Support for equal, exact, and percentage-based splits
- Attach receipts / notes to expenses

### 📊 Balances & Settlements
- Real-time balance calculation per group and overall
- Smart debt simplification (minimize number of transactions)
- Mark debts as settled with one click
- Full transaction history log

### 🔔 Notifications (Planned)
- In-app notifications for new expenses and settlements
- Email summaries via Resend

### 📱 Responsive Design
- Mobile-first, fully responsive layout
- PWA-ready (offline support planned)

---

## 🛠 Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Framework** | Next.js 15 (App Router) | Full-stack React framework |
| **Language** | TypeScript | Type safety across the entire codebase |
| **Auth** | Clerk | Authentication & user management |
| **Backend/DB** | Convex | Real-time database, serverless functions |
| **Styling** | Tailwind CSS + shadcn/ui | Utility-first styling, accessible UI components |
| **Deployment** | Vercel | Hosting & edge functions |
| **Linting** | ESLint + Prettier | Code quality & consistency |

---

## 🚀 Getting Started

### Prerequisites

Ensure you have the following installed:

- **Node.js** >= 18.17.0
- **npm** >= 9.x or **pnpm** >= 8.x (recommended)
- A [Clerk](https://clerk.com) account (free tier works)
- A [Convex](https://convex.dev) account (free tier works)

### Installation

1. **Clone the repository**

```bash
git clone https://github.com/yourusername/moneysplit.git
cd moneysplit
```

2. **Install dependencies**

```bash
pnpm install
# or
npm install
```

3. **Initialize Convex**

```bash
npx convex dev
```

This will prompt you to log in and create a new Convex project. It will also generate your `CONVEX_DEPLOYMENT` and `NEXT_PUBLIC_CONVEX_URL` values.

4. **Set up environment variables**

```bash
cp .env.example .env.local
```

Then fill in the values as described below.

---

### Environment Variables

Create a `.env.local` file in the root directory with the following:

```env
# ─── Clerk (Authentication) ──────────────────────────────────────────
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_xxxxxxxxxxxxxxxxxxxx
CLERK_SECRET_KEY=sk_test_xxxxxxxxxxxxxxxxxxxx

# Clerk redirect URLs
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/dashboard
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/dashboard

# ─── Convex (Backend + Database) ─────────────────────────────────────
NEXT_PUBLIC_CONVEX_URL=https://your-project.convex.cloud
CONVEX_DEPLOYMENT=dev:your-project-name

# ─── App ─────────────────────────────────────────────────────────────
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

> 💡 **Where to get these keys:**
> - **Clerk**: [dashboard.clerk.com](https://dashboard.clerk.com) → Your App → API Keys
> - **Convex**: Auto-generated when you run `npx convex dev`

---

## 🏃 Running the Project

You need **two terminal windows** — one for Next.js and one for Convex.

**Terminal 1 — Convex Dev Server:**
```bash
npx convex dev
```

**Terminal 2 — Next.js Dev Server:**
```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Building for Production

```bash
pnpm build
pnpm start
```

---

## 📁 Folder Structure

```
moneysplit/
├── app/                          # Next.js App Router (pages & layouts)
│   ├── (auth)/                   # Auth route group (no sidebar)
│   │   ├── sign-in/[[...sign-in]]/
│   │   │   └── page.tsx
│   │   └── sign-up/[[...sign-up]]/
│   │       └── page.tsx
│   ├── (dashboard)/              # Protected route group (with sidebar)
│   │   ├── layout.tsx            # Dashboard shell (sidebar + topbar)
│   │   ├── dashboard/
│   │   │   └── page.tsx          # Overview: balances, recent activity
│   │   ├── groups/
│   │   │   ├── page.tsx          # All groups list
│   │   │   ├── new/
│   │   │   │   └── page.tsx      # Create group form
│   │   │   └── [groupId]/
│   │   │       ├── page.tsx      # Group detail + expenses
│   │   │       ├── expenses/
│   │   │       │   └── new/
│   │   │       │       └── page.tsx
│   │   │       └── settings/
│   │   │           └── page.tsx
│   │   ├── expenses/
│   │   │   └── page.tsx          # All personal expenses
│   │   ├── friends/
│   │   │   └── page.tsx          # Friends & 1-on-1 balances
│   │   └── settings/
│   │       └── page.tsx          # User settings
│   ├── api/
│   │   └── webhooks/
│   │       └── clerk/
│   │           └── route.ts      # Clerk webhook → sync user to Convex
│   ├── layout.tsx                # Root layout (ClerkProvider + ConvexProvider)
│   ├── page.tsx                  # Landing page
│   └── globals.css
│
├── components/                   # Reusable UI components
│   ├── ui/                       # shadcn/ui base components
│   │   ├── button.tsx
│   │   ├── card.tsx
│   │   ├── dialog.tsx
│   │   ├── input.tsx
│   │   ├── select.tsx
│   │   └── ...
│   ├── layout/                   # App layout components
│   │   ├── Sidebar.tsx
│   │   ├── Topbar.tsx
│   │   └── MobileNav.tsx
│   ├── dashboard/                # Dashboard-specific components
│   │   ├── BalanceSummary.tsx
│   │   ├── RecentActivity.tsx
│   │   └── QuickActions.tsx
│   ├── groups/                   # Group-related components
│   │   ├── GroupCard.tsx
│   │   ├── GroupMemberList.tsx
│   │   ├── CreateGroupForm.tsx
│   │   └── InviteMemberDialog.tsx
│   ├── expenses/                 # Expense-related components
│   │   ├── ExpenseCard.tsx
│   │   ├── ExpenseList.tsx
│   │   ├── AddExpenseForm.tsx
│   │   ├── SplitSelector.tsx     # Equal / exact / percentage split UI
│   │   └── ExpenseFilters.tsx
│   ├── settlements/
│   │   ├── BalanceCard.tsx
│   │   └── SettleUpDialog.tsx
│   └── shared/                   # Generic shared components
│       ├── Avatar.tsx
│       ├── EmptyState.tsx
│       ├── LoadingSpinner.tsx
│       ├── ErrorBoundary.tsx
│       └── CurrencyDisplay.tsx
│
├── convex/                       # Convex backend (DB + serverless functions)
│   ├── schema.ts                 # Database schema (tables & indexes)
│   ├── auth.config.ts            # Clerk + Convex auth config
│   ├── users.ts                  # User CRUD mutations & queries
│   ├── groups.ts                 # Group mutations & queries
│   ├── expenses.ts               # Expense mutations & queries
│   ├── settlements.ts            # Settlement logic & mutations
│   ├── balances.ts               # Balance calculation queries
│   ├── notifications.ts          # Notification mutations & queries
│   └── _generated/               # Auto-generated by Convex CLI (do not edit)
│       ├── api.d.ts
│       └── dataModel.d.ts
│
├── hooks/                        # Custom React hooks
│   ├── useStoreUser.ts           # Sync Clerk user → Convex on login
│   ├── useCurrentUser.ts         # Get authenticated Convex user
│   ├── useGroups.ts              # Group data hooks
│   ├── useExpenses.ts            # Expense data hooks
│   ├── useBalances.ts            # Balance calculation hooks
│   └── useSettlements.ts        # Settlement hooks
│
├── lib/                          # Utility functions & config
│   ├── utils.ts                  # General utilities (cn, formatters)
│   ├── currency.ts               # Currency formatting helpers
│   ├── splitCalculator.ts        # Core split math logic
│   ├── debtSimplifier.ts         # Minimize transactions algorithm
│   └── constants.ts              # App-wide constants
│
├── types/                        # TypeScript type definitions
│   ├── index.ts                  # Re-exports all types
│   ├── expense.ts
│   ├── group.ts
│   ├── user.ts
│   └── settlement.ts
│
├── public/                       # Static assets
│   ├── logo.svg
│   ├── og-image.png
│   └── icons/
│
├── .env.example                  # Environment variable template
├── .env.local                    # Local secrets (git-ignored)
├── .gitignore
├── .eslintrc.json
├── .prettierrc
├── convex.json                   # Convex project config
├── next.config.ts
├── tailwind.config.ts
├── tsconfig.json
├── package.json
└── README.md
```

---

## 🏗 Architecture Overview

### Where things live and why

#### `convex/schema.ts` — Single Source of Truth for the DB
All Convex table definitions, field types, and indexes live here. Think of it as your Prisma schema equivalent. The Convex CLI reads this to generate typed APIs in `_generated/`.

#### `convex/*.ts` — Serverless Backend Functions
Each file groups related **queries** (read) and **mutations** (write) by domain. Convex functions are TypeScript-first, run at the edge, and are directly callable from the frontend via generated hooks — no REST or GraphQL boilerplate needed.

#### `app/api/webhooks/clerk/route.ts` — Clerk → Convex User Sync
When a user signs up via Clerk, this webhook fires and creates a corresponding user record in the Convex database. This is the bridge between your auth provider and your app database.

#### `hooks/useStoreUser.ts` — Client-Side User Sync
Runs on every authenticated page load. Checks if the current Clerk user exists in Convex; if not, calls the `users.store` mutation. This ensures your app always has an up-to-date user record.

#### `lib/splitCalculator.ts` + `lib/debtSimplifier.ts` — Core Business Logic
Pure functions with no side effects. `splitCalculator` handles equal/exact/percentage math. `debtSimplifier` runs the debt minimization graph algorithm (reduces N transactions to the fewest needed).

#### `components/ui/` — shadcn/ui (Do Not Customize Directly)
These are generated by the shadcn CLI and should be left as-is. Wrap or extend them in `components/shared/` or feature-specific folders.

---

## 🔮 Future Improvements

- [ ] **Email notifications** via Resend — expense added, settlement reminder
- [ ] **Recurring expenses** — rent, subscriptions on a schedule
- [ ] **Multi-currency support** — with live exchange rates
- [ ] **Receipt scanning** — OCR via AI to auto-fill expense details
- [ ] **Mobile app** — React Native with Expo (shared Convex backend)
- [ ] **Export to CSV/PDF** — expense reports per group
- [ ] **Spending analytics** — charts and category breakdowns
- [ ] **Offline support** — PWA with local caching

---

## 🤝 Contributing

Contributions are welcome! Please follow the workflow below.

### Branch Naming Strategy

```
feature/   → New features          e.g. feature/add-expense-form
fix/       → Bug fixes             e.g. fix/balance-calculation-error
chore/     → Maintenance tasks     e.g. chore/update-dependencies
docs/      → Documentation         e.g. docs/update-readme
refactor/  → Code improvements     e.g. refactor/split-calculator
test/      → Adding/fixing tests   e.g. test/expense-mutations
```

### Commit Message Format

This project follows the **Conventional Commits** specification:

```
<type>(<scope>): <short description>

[optional body]

[optional footer]
```

**Examples:**
```bash
feat(expenses): add percentage-based split option
fix(balances): correct rounding error in debt simplifier
chore(deps): upgrade convex to v1.12.0
docs(readme): add architecture overview section
refactor(hooks): extract useCurrentUser from useStoreUser
test(convex): add unit tests for splitCalculator
```

**Types:** `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `style`, `perf`

### Pull Request Flow

1. Fork the repo & create your branch from `main`
2. Make your changes with clear, atomic commits
3. Ensure `pnpm lint` and `pnpm build` pass
4. Open a PR with a clear title and description
5. Link any related issues

---

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for more information.

---

<div align="center">

Built with ❤️ using Next.js, Convex, and Clerk

⭐ **Star this repo if you find it useful!**

</div>
>>>>>>> c8b476b991310eaf2b87e1a5231a168d64de5ff6
