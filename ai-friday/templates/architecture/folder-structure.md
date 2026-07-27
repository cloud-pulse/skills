# Folder Structure Decision Tree

**Purpose:** Determine the correct folder structure based on project size and type  
**Pattern:** Scale-based structure selection
**Compatibility Note:** Generated projects also need a `.ai-friday/` artifact store for versioned workflow state.

---

## Decision Tree

```
Is the project a monorepo?
├── YES → Use monorepo structure
└── NO  → Is it a single application?
         ├── YES → Estimate file count
         │        ├── < 20 files → Flat structure
         │        ├── 20-100 files → Layer-based structure
         │        └── > 100 files → Feature-based structure
         └── NO  → Unsupported, normalize first
```

---

## 1. Monorepo Structure (Multiple Applications)

```
project-root/
├── apps/
│   ├── web/          # Frontend application
│   ├── api/          # Backend application
│   └── admin/        # Admin panel
├── packages/
│   ├── shared-ui/    # Shared UI components
│   ├── shared-types/ # Shared TypeScript types
│   └── config/       # Shared configuration
├── tools/            # Build scripts, generators
├── docs/
├── .github/
└── package.json      # Workspace root
```

---

## 2. Single Application — Layer-Based (20-100 files)

```
project/
├── frontend/
│   ├── src/
│   │   ├── components/   # All components grouped by type
│   │   ├── hooks/        # All custom hooks
│   │   ├── lib/          # Utilities
│   │   ├── types/        # Type definitions
│   │   ├── routes/       # Route definitions
│   │   └── styles/       # Global styles
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── app/
│   │   ├── api/        # All routes
│   │   ├── core/       # Config, middleware
│   │   ├── domain/     # Entities
│   │   ├── application/# Services
│   │   └── infrastructure/ # Repositories, external
│   ├── tests/
│   └── requirements.txt
│
├── shared/
│   └── types/
│
└── docs/
```

---

## 3. Single Application — Feature-Based (> 100 files)

```
project/
├── frontend/
│   ├── src/
│   │   ├── features/
│   │   │   ├── auth/
│   │   │   │   ├── components/
│   │   │   │   ├── api/
│   │   │   │   ├── hooks/
│   │   │   │   └── pages/
│   │   │   ├── dashboard/
│   │   │   └── users/
│   │   ├── shared/        # Cross-feature components
│   │   └── lib/           # Framework-level utilities
│   └── package.json
│
├── backend/
│   ├── app/
│   │   ├── api/v1/
│   │   │   ├── auth/
│   │   │   ├── users/
│   │   │   └── dashboard/
│   │   ├── domain/
│   │   └── infrastructure/
│   └── requirements.txt
│
├── shared/
└── docs/
```

---

## 4. Flat Structure (< 20 files, simple projects)

```
project/
├── src/
│   ├── index.ts
│   ├── app.ts
│   ├── routes.ts
│   ├── models.ts
│   ├── services.ts
│   └── utils.ts
├── tests/
├── package.json
└── README.md
```

---

## 5. AI-Friday Standard (Default)

For all new projects, default to this structure unless size dictates otherwise:

```
project-root/
├── frontend/          # React + TypeScript application
├── backend/           # FastAPI + Python application
├── shared/            # Shared types, constants
├── docs/              # Documentation
├── .ai-friday/        # Versioned project artifacts and state
├── generated/         # AI-generated artifacts
├── prompts/           # Project-specific prompts
├── templates/         # Project-specific templates
└── config/            # Project configuration
```

---

## Rules

| Rule | Description |
|------|-------------|
| Consistency | Choose one pattern and stick with it |
| Co-location | Keep related files together (feature-based for large projects) |
| Separation | Never mix frontend and backend code |
| Imports | Limit relative import depth (max `../../`) |
| Re-export | Use barrel files (`index.ts`) for public APIs |
