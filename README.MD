# Scenario Analysis and Planning

## Business or organisational background

FinanceFlow is a household finance application designed to help individuals and families manage their money in one place. It supports tracking income, expenses, budgets, financial goals, and household members.

## Problem statement

Households may rely on separate tools or manual records to track spending and plan budgets. This can make it difficult to understand cash flow, monitor progress toward financial goals, and coordinate finances across household members.

## Project objectives

- Build a web application for recording income and expenses.
- Organise financial transactions by category.
- Allow users to create and monitor budgets and financial goals.
- Display financial summaries through a dashboard.
- Support household access and role management.

## Proposed solution

Develop a responsive web application with a Next.js frontend, a Node.js backend API, and a PostgreSQL database. The backend provides API endpoints for authentication and finance management. PostgreSQL stores users, households, roles, transactions, budgets, and goals.

## Infrastructure requirements

For development, the project requires a computer with Node.js and npm installed, PostgreSQL access, and internet access to install dependencies and connect to a hosted database. For deployment, the frontend and backend require hosting, and the backend needs a secure connection to a PostgreSQL database.

## Technology selection and justification

- **Next.js and React:** Provide a component-based framework for building the responsive user interface.
- **Node.js:** Runs the backend API and fits the JavaScript and TypeScript ecosystem used by the frontend.
- **PostgreSQL:** Provides relational tables, constraints, and relationships suited to linked financial records and household permissions.
- **`pg` Node.js package:** Connects the backend to PostgreSQL and supports database queries.
