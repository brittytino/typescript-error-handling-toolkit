# Rescuee 🚨  

**Universal Database Toolkit & Type-Safe Error Handling for Modern Web Apps.**

[![npm version](https://img.shields.io/npm/v/rescuee?style=flat-square)](https://www.npmjs.com/package/rescuee)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](https://opensource.org/licenses/MIT)
[![CI](https://github.com/brittytino/typescript-error-handling-toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/brittytino/typescript-error-handling-toolkit/actions/workflows/ci.yml)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](http://makeapullrequest.com)

`rescuee` is a TypeScript-first library designed to simplify database operations and error management across different environments. Whether you're building a React frontend, a Next.js API, or a Node.js backend, Rescuee provides a unified API to handle the "rescue" operations your code needs.

## ✨ Key Features

- **🚑 Rescue Operations**: Powerful async error handling with built-in retry and timeout logic.
- **🔗 Universal Database**: Single interface for PostgreSQL, MySQL, and SQLite (powered by Knex).
- **🛡️ Runtime Validation**: Schema-based validation for your data inputs and outputs.
- **⚛️ Framework Ready**: First-class support for **React hooks**, **Next.js middleware**, and **Vue composables**.
- **📦 Zero-Configuration**: Works out of the box with standard defaults.

## 📦 Installation

```bash
npm install @brittytino/typescript-error-handling-toolkit
```

> [!NOTE]
> Make sure to install your database driver (e.g., `pg`, `mysql2`, or `sqlite3`) separately based on your project needs.

---

## 🚀 Quick Start

### 1. Robust Error Handling

Use `RescueTask` to wrap sensitive async operations.

```ts
import { RescueTask } from 'rescuee';

const fetchUser = new RescueTask(async () => {
  const response = await fetch('/api/user');
  if (!response.ok) throw new Error('Failed to fetch');
  return response.json();
});

const user = await fetchUser
  .retry(3)
  .timeout(5000)
  .rescue((error) => {
    console.error('Recovered from error:', error);
    return { name: 'Guest' }; // Fallback
  });
```

### 2. Universal Database Queries

Connect to your database without worrying about dialect-specific syntax.

```ts
import { connect } from 'rescuee/db';

const db = connect({
  client: 'pg',
  connection: process.env.DATABASE_URL,
});

const users = await db.table('users')
  .where({ status: 'active' })
  .select('id', 'username');
```

### 3. Next.js API Validation

Secure your API routes with ease.

```ts
import { withValidation, createSchema } from 'rescuee/next';

const userSchema = createSchema().string('email').string('password');

export default withValidation(userSchema)(async (req, res) => {
  // Data is automatically validated and typed here
  const { email } = req.body;
  res.status(200).json({ success: true });
});
```

---

## 🤝 Contributing

We love contributions! Please see our [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on how to get started.

1. **Fork** the repo
2. **Clone** your fork
3. **Commit** changes
4. **Push** and **Pull Request**

---

## 📜 License

Distributed under the MIT License. See `LICENSE` for more information.

---

Built with ❤️ by [BrittyTino](https://github.com/brittytino)

