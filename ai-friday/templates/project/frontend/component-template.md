# React Component Template

**Purpose:** Standard template for all React components  
**Pattern:** Composition over inheritance, clean separation of concerns
**Compatibility Note:** Generated frontend components should be derived from approved artifacts and versioned when the workflow requires it.

---

## 1. Base Component Pattern

```typescript
// components/ui/button.tsx
import * as React from 'react';
import { Slot } from '@radix-ui/react-slot';
import { cva, type VariantProps } from 'class-variance-authority';
import { cn } from '@/lib/utils';

const buttonVariants = cva(
  'inline-flex items-center justify-center whitespace-nowrap rounded-md text-sm font-medium transition-colors focus-visible:outline-none focus-visible:ring-1 focus-visible:ring-ring disabled:pointer-events-none disabled:opacity-50',
  {
    variants: {
      variant: {
        default: 'bg-primary text-primary-foreground shadow hover:bg-primary/90',
        destructive: 'bg-destructive text-destructive-foreground shadow-sm hover:bg-destructive/90',
        outline: 'border border-input bg-background shadow-sm hover:bg-accent hover:text-accent-foreground',
        secondary: 'bg-secondary text-secondary-foreground shadow-sm hover:bg-secondary/80',
        ghost: 'hover:bg-accent hover:text-accent-foreground',
        link: 'text-primary underline-offset-4 hover:underline',
      },
      size: {
        default: 'h-9 px-4 py-2',
        sm: 'h-8 rounded-md px-3 text-xs',
        lg: 'h-10 rounded-md px-8',
        icon: 'h-9 w-9',
      },
    },
    defaultVariants: { variant: 'default', size: 'default' },
  }
);

export interface ButtonProps
  extends React.ButtonHTMLAttributes<HTMLButtonElement>,
    VariantProps<typeof buttonVariants> {
  asChild?: boolean;
}

const Button = React.forwardRef<HTMLButtonElement, ButtonProps>(
  ({ className, variant, size, asChild = false, ...props }, ref) => {
    const Comp = asChild ? Slot : 'button';
    return (
      <Comp
        className={cn(buttonVariants({ variant, size, className }))}
        ref={ref}
        {...props}
      />
    );
  }
);
Button.displayName = 'Button';

export { Button, buttonVariants };
```

---

## 2. Page Component Pattern

```typescript
// features/dashboard/pages/dashboard-page.tsx
import { useQuery } from '@tanstack/react-query';
import { PageHeader } from '@/components/layout/page-header';
import { StatsCard } from '@/components/shared/stats-card';
import { dashboardApi } from '@/features/dashboard/api/dashboard-api';
import type { DashboardStats } from '@/types/domain';

export function DashboardPage() {
  const { data: stats, isLoading, error } = useQuery<DashboardStats>({
    queryKey: ['dashboard', 'stats'],
    queryFn: () => dashboardApi.getStats(),
  });

  if (isLoading) return <DashboardSkeleton />;
  if (error) return <ErrorState message="Failed to load dashboard" />;
  if (!stats) return <EmptyState message="No dashboard data available" />;

  return (
    <div className="space-y-6">
      <PageHeader title="Dashboard" description="Welcome back!" />
      <div className="grid gap-4 md:grid-cols-2 lg:grid-cols-4">
        <StatsCard title="Total Users" value={stats.totalUsers} trend={stats.userGrowth} />
        <StatsCard title="Active Projects" value={stats.activeProjects} trend={stats.projectGrowth} />
        <StatsCard title="Revenue" value={stats.revenue} trend={stats.revenueGrowth} format="currency" />
        <StatsCard title="Tasks Completed" value={stats.tasksCompleted} trend={stats.taskGrowth} />
      </div>
    </div>
  );
}

function DashboardSkeleton() {
  return (
    <div className="space-y-6 animate-pulse">
      <div className="h-8 w-48 bg-muted rounded" />
      <div className="grid gap-4 md:grid-cols-2 lg:grid-cols-4">
        {Array.from({ length: 4 }).map((_, i) => (
          <div key={i} className="h-32 bg-muted rounded-lg" />
        ))}
      </div>
    </div>
  );
}

function ErrorState({ message }: { message: string }) {
  return (
    <div className="flex flex-col items-center justify-center py-12">
      <p className="text-destructive mb-4">{message}</p>
      <Button variant="outline" onClick={() => window.location.reload()}>Try Again</Button>
    </div>
  );
}

function EmptyState({ message }: { message: string }) {
  return (
    <div className="flex flex-col items-center justify-center py-12">
      <p className="text-muted-foreground">{message}</p>
    </div>
  );
}
```

---

## 3. API Client Pattern

```typescript
// lib/api-client.ts
import axios, { AxiosInstance, AxiosError } from 'axios';
import type { ApiError } from '@/types/api';

const API_BASE_URL = import.meta.env.VITE_API_BASE_URL || 'http://localhost:8000/api/v1';

class ApiClient {
  private client: AxiosInstance;

  constructor() {
    this.client = axios.create({
      baseURL: API_BASE_URL,
      timeout: 30000,
      headers: { 'Content-Type': 'application/json' },
    });

    this.client.interceptors.request.use((config) => {
      const token = localStorage.getItem('auth_token');
      if (token) config.headers.Authorization = `Bearer ${token}`;
      return config;
    });

    this.client.interceptors.response.use(
      (response) => response,
      (error: AxiosError<ApiError>) => {
        if (error.response?.status === 401) {
          localStorage.removeItem('auth_token');
          window.location.href = '/login';
        }
        return Promise.reject(this.normalizeError(error));
      }
    );
  }

  private normalizeError(error: AxiosError<ApiError>): ApiError {
    return {
      message: error.response?.data?.message || error.message,
      status: error.response?.status || 500,
      code: error.response?.data?.code || 'UNKNOWN_ERROR',
    };
  }

  async get<T>(url: string, params?: Record<string, unknown>): Promise<T> {
    const response = await this.client.get<T>(url, { params });
    return response.data;
  }

  async post<T>(url: string, data?: unknown): Promise<T> {
    const response = await this.client.post<T>(url, data);
    return response.data;
  }

  async put<T>(url: string, data?: unknown): Promise<T> {
    const response = await this.client.put<T>(url, data);
    return response.data;
  }

  async delete<T>(url: string): Promise<T> {
    const response = await this.client.delete<T>(url);
    return response.data;
  }
}

export const apiClient = new ApiClient();
```

---

## 4. Custom Hook Pattern

```typescript
// hooks/use-auth.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { authApi } from '@/features/auth/api/auth-api';
import type { User, LoginRequest } from '@/types/domain';

export function useAuth() {
  const queryClient = useQueryClient();

  const { data: user, isLoading } = useQuery<User | null>({
    queryKey: ['auth', 'user'],
    queryFn: () => authApi.getCurrentUser(),
    retry: false,
    staleTime: Infinity,
  });

  const loginMutation = useMutation({
    mutationFn: (credentials: LoginRequest) => authApi.login(credentials),
    onSuccess: (user) => { queryClient.setQueryData(['auth', 'user'], user); },
  });

  const logoutMutation = useMutation({
    mutationFn: () => authApi.logout(),
    onSuccess: () => {
      queryClient.setQueryData(['auth', 'user'], null);
      queryClient.clear();
    },
  });

  return {
    user: user ?? null,
    isLoading,
    isAuthenticated: !!user,
    login: loginMutation.mutateAsync,
    logout: logoutMutation.mutateAsync,
    isLoggingIn: loginMutation.isPending,
    loginError: loginMutation.error,
  };
}
```

---

## 5. Layout Component Pattern

```typescript
// components/layout/app-layout.tsx
import { Outlet } from 'react-router-dom';
import { Sidebar } from './sidebar';
import { Header } from './header';

interface AppLayoutProps {
  sidebarItems: Array<{ label: string; href: string; icon: React.ReactNode }>;
}

export function AppLayout({ sidebarItems }: AppLayoutProps) {
  return (
    <div className="min-h-screen flex">
      <Sidebar items={sidebarItems} />
      <div className="flex-1 flex flex-col">
        <Header />
        <main className="flex-1 p-6"><Outlet /></main>
      </div>
    </div>
  );
}
```

---

## 6. Form Component Pattern

```typescript
// components/shared/form.tsx
import { useForm, type FieldValues } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { Label } from '@/components/ui/label';

interface FormField {
  name: string;
  label: string;
  type?: 'text' | 'email' | 'password' | 'number';
  placeholder?: string;
  required?: boolean;
}

interface FormProps<T extends FieldValues> {
  fields: FormField[];
  schema: z.ZodSchema<T>;
  onSubmit: (data: T) => Promise<void>;
  submitLabel?: string;
}

export function Form<T extends FieldValues>({
  fields, schema, onSubmit, submitLabel = 'Submit',
}: FormProps<T>) {
  const { register, handleSubmit, formState: { errors, isSubmitting } } = useForm<T>({
    resolver: zodResolver(schema),
  });

  return (
    <form onSubmit={handleSubmit(onSubmit)} className="space-y-4">
      {fields.map((field) => (
        <div key={field.name}>
          <Label htmlFor={field.name}>
            {field.label}
            {field.required && <span className="text-destructive ml-1">*</span>}
          </Label>
          <Input id={field.name} type={field.type || 'text'} placeholder={field.placeholder} {...register(field.name as any)} />
          {errors[field.name] && <p className="text-sm text-destructive mt-1">{errors[field.name]?.message as string}</p>}
        </div>
      ))}
      <Button type="submit" disabled={isSubmitting}>{isSubmitting ? 'Submitting...' : submitLabel}</Button>
    </form>
  );
}
```

---

## Component Rules

| Rule | Description |
|------|-------------|
| Single Responsibility | One component = one concern |
| Props Interface | Always typed, never `any` |
| Error States | Handle loading, error, empty, and success |
| Composition | Compose small components into larger ones |
| Accessibility | ARIA labels, keyboard nav, focus management |
| Performance | Memoize when re-renders are expensive |
| Imports | External first, internal second, styles last |
| Exports | Named exports only (no default exports) |
| Artifact alignment | Component behavior should match the latest approved UI artifact |

