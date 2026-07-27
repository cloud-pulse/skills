# Page / Route Component Template

**Purpose:** Standard template for page-level components  
**Pattern:** Feature-first organization with React Router
**Compatibility Note:** Generated pages should be aligned to approved artifacts and versioned project state.

---

## 1. Page Component Structure

```
features/{feature-name}/
├── pages/
│   ├── {FeatureName}Page.tsx
│   └── {FeatureName}DetailPage.tsx
├── components/
│   └── {feature-name}-specific components
├── api/
│   └── {feature-name}-api.ts
├── hooks/
│   └── use-{feature-name}.ts
└── types/
    └── index.ts
```

---

## 2. Page Component Template

```typescript
// features/users/pages/users-page.tsx
import { useState } from 'react';
import { useQuery } from '@tanstack/react-query';
import { PageHeader } from '@/components/layout/page-header';
import { DataTable } from '@/components/shared/data-table';
import { Button } from '@/components/ui/button';
import { usersApi } from '@/features/users/api/users-api';
import type { User } from '@/types/domain';

export function UsersPage() {
  const [page, setPage] = useState(1);
  const pageSize = 20;

  const { data, isLoading, error } = useQuery({
    queryKey: ['users', { page, pageSize }],
    queryFn: () => usersApi.list({ page, pageSize }),
  });

  if (isLoading) return <UsersPageSkeleton />;
  if (error) return <UsersPageError error={error} />;
  if (!data?.items.length) return <UsersPageEmpty />;

  return (
    <div className="space-y-6">
      <PageHeader
        title="Users"
        description="Manage system users"
        actions={<Button onClick={() => {}}>Add User</Button>}
      />
      <DataTable
        data={data.items}
        columns={[
          { key: 'name', header: 'Name' },
          { key: 'email', header: 'Email' },
          { key: 'role', header: 'Role' },
          { key: 'status', header: 'Status' },
        ]}
        pagination={{
          page,
          pageSize,
          total: data.total,
          onPageChange: setPage,
        }}
      />
    </div>
  );
}
```

---

## 3. Route Definition Pattern

```typescript
// routes/index.tsx
import { createBrowserRouter, Navigate } from 'react-router-dom';
import { AppLayout } from '@/components/layout/app-layout';
import { DashboardPage } from '@/features/dashboard/pages/dashboard-page';
import { UsersPage } from '@/features/users/pages/users-page';
import { SettingsPage } from '@/features/settings/pages/settings-page';

export const router = createBrowserRouter([
  {
    path: '/',
    element: <AppLayout />,
    children: [
      { index: true, element: <Navigate to="/dashboard" replace /> },
      { path: 'dashboard', element: <DashboardPage /> },
      { path: 'users', element: <UsersPage /> },
      { path: 'settings', element: <SettingsPage /> },
    ],
  },
  {
    path: '/login',
    element: <LoginPage />,
  },
]);
```

---

## 4. Page States

Every page must handle all four states:

| State | Component | Behavior |
|-------|-----------|----------|
| Loading | `{Name}PageSkeleton` | Skeleton placeholders |
| Error | `{Name}PageError` | Error message + retry |
| Empty | `{Name}PageEmpty` | Empty state message + CTA |
| Success | `{Name}Page` | Render data |

---

## 5. Naming Convention

```
{Feature}Page.tsx          → List/overview page
{Feature}DetailPage.tsx    → Single item detail page
{Feature}NewPage.tsx       → Create new item page
{Feature}EditPage.tsx      → Edit existing item page

---

## Artifact Alignment

Page structure should mirror the latest approved requirements, architecture, and implementation-plan artifacts.
