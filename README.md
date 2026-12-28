# Finance Tracker v2

A small web app for tracking income and expenses. Add an entry, and the balance, total income and total cost update right away.

This is the second version of [accounting_of_finances](https://github.com/ai-n01se/accounting_of_finances), which I first wrote in TypeScript without any framework. Here I rebuilt it with React.

## Features

- Add income and expense entries
- Automatic balance, total income and total cost
- Entry history with a "Clear History" button
- Form validation with clear error messages
- Data stays in the browser after a page reload (localStorage)

## Tech stack

- React 19, TypeScript, Vite
- Zustand for state, with the `persist` middleware for localStorage
- React Hook Form for the form, Zod for validation
- Tailwind CSS 4

## Run it locally

```bash
git clone https://github.com/ai-n01se/Finance-Tracker-v2.git
cd Finance-Tracker-v2
npm install
npm run dev
```

Other commands: `npm run build` for a production build, `npm run lint` for ESLint.

## Project structure

```
src/
  components/   balance, entry form, history
  pages/        start screen and main page
  store/        Zustand stores
  types/        Zod schemas and the types made from them
  hook/         entry validation
  utils/        balance calculation
```

## Current limits

- There is no backend: all data is stored only in your browser.
- The start screen logs you in as a demo user. Real sign-up is not built yet.
