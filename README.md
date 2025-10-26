# Super minimal typescript template to spin up internal tools

## Features

- ts-node-dev for live-reloading during development
- ready node types

## Setup

```bash
git clone <repo-url>
cd <project-folder>
npm install
```

## Usage

- `npm run dev` — Runs the project in development mode with auto-reload.
- `npm run build` — Compiles TypeScript files from `src/` into JavaScript in `dist/`.
- `npm start` — Runs the compiled code from `dist/`.

## Project structure

```
├── src/
│ └── index.ts
├── dist/
├── package.json
└── tsconfig.json
```

## Dependencies

| Package         | Purpose                                         |
| --------------- | ----------------------------------------------- |
| **typescript**  | Compiles TypeScript to JavaScript               |
| **ts-node-dev** | Runs TypeScript directly with automatic reloads |

### Simple .gitignore

```
# Node
node_modules/
dist/
.env

# Logs
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# OS
.DS_Store

# TypeScript
*.tsbuildinfo

```
