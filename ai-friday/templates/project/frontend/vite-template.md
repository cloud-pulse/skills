# Vite + React + TypeScript Project Template

**Purpose:** Standard project scaffolding for frontend applications  
**Tech Stack:** Vite, React 18+, TypeScript 5+, TailwindCSS, shadcn/ui
**Compatibility Note:** Generated projects should maintain the artifact store in `.ai-friday/`.

---

## Structure

```
frontend/
├── public/
│   └── favicon.svg
├── src/
│   ├── components/       # Shared UI components (shadcn/ui based)
│   │   ├── ui/          # Base shadcn/ui components
│   │   ├── layout/      # Layout components (Header, Sidebar, Footer)
│   │   └── shared/      # Shared domain components
│   │
│   ├── features/        # Feature modules
│   │   ├── auth/
│   │   │   ├── components/
│   │   │   ├── hooks/
│   │   │   └── api/
│   │   └── dashboard/
│   │       ├── components/
│   │       ├── hooks/
│   │       └── api/
│   │
│   ├── lib/             # Utilities and API client
│   │   ├── api-client.ts    # Axios/fetch wrapper
│   │   ├── constants.ts     # App constants
│   │   └── utils.ts         # Utility functions
│   │
│   ├── hooks/           # Global custom hooks
│   │   ├── use-auth.ts
│   │   └── use-media-query.ts
│   │
│   ├── types/           # Global TypeScript types
│   │   ├── api.ts       # API response/request types
│   │   ├── domain.ts    # Domain model types
│   │   └── common.ts    # Shared utility types
│   │
│   ├── routes/          # Route definitions
│   │   └── index.tsx
│   │
│   ├── styles/          # Global styles
│   │   └── globals.css
│   │
│   ├── App.tsx          # Root component
│   ├── main.tsx         # Entry point
│   └── vite-env.d.ts    # Vite type declarations
│
├── .env.example         # Environment variable template
├── .ai-friday/          # Versioned workflow artifacts and state
├── index.html           # HTML entry point
├── package.json         # Dependencies
├── tsconfig.json        # TypeScript config
├── tsconfig.node.json   # TypeScript config (node)
├── vite.config.ts       # Vite configuration
├── tailwind.config.ts   # TailwindCSS configuration
├── postcss.config.js    # PostCSS configuration
└── components.json      # shadcn/ui configuration
```

---

## package.json Dependencies

```json
{
  "dependencies": {
    "react": "^18.3.0",
    "react-dom": "^18.3.0",
    "react-router-dom": "^6.20.0",
    "@tanstack/react-query": "^5.0.0",
    "lucide-react": "^0.300.0",
    "class-variance-authority": "^0.7.0",
    "clsx": "^2.0.0",
    "tailwind-merge": "^2.0.0",
    "@radix-ui/react-slot": "^1.0.0",
    "axios": "^1.6.0"
  },
  "devDependencies": {
    "@types/react": "^18.2.0",
    "@types/react-dom": "^18.2.0",
    "@vitejs/plugin-react": "^4.2.0",
    "autoprefixer": "^10.4.0",
    "postcss": "^8.4.0",
    "tailwindcss": "^3.4.0",
    "typescript": "^5.3.0",
    "vite": "^5.0.0"
  }
}
```

---

## vite.config.ts Template

```typescript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import path from 'path';

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
  server: {
    port: 5173,
    proxy: {
      '/api': {
        target: 'http://localhost:8000',
        changeOrigin: true,
      },
    },
  },
});
```

---

## Environment Variables (.env.example)

```bash
# API
VITE_API_BASE_URL=http://localhost:8000/api/v1

# App
VITE_APP_NAME=MyApp
VITE_APP_VERSION=1.0.0
```

---

## Artifact Workflow

Frontend work should be derived from approved artifacts and recorded as versioned outputs when the workflow requires it.

---

## Example: main.tsx

```typescript
import React from 'react';
import ReactDOM from 'react-dom/client';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { BrowserRouter } from 'react-router-dom';
import App from './App';
import './styles/globals.css';

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      retry: 1,
      refetchOnWindowFocus: false,
      staleTime: 5 * 60 * 1000, // 5 minutes
    },
  },
});

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <QueryClientProvider client={queryClient}>
      <BrowserRouter>
        <App />
      </BrowserRouter>
    </QueryClientProvider>
  </React.StrictMode>
);
```

