# CLAUDE.md - AI Assistant Guide

**Last Updated:** 2026-01-23
**Project:** Slovenian Mortgage Calculator
**Version:** 0.1.0

This document provides a comprehensive guide for AI assistants working on this codebase. It explains the architecture, conventions, and workflows to follow when making changes.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Tech Stack](#tech-stack)
3. [Architecture & Directory Structure](#architecture--directory-structure)
4. [Key Conventions](#key-conventions)
5. [Development Workflows](#development-workflows)
6. [Internationalization (i18n)](#internationalization-i18n)
7. [Styling & Theming](#styling--theming)
8. [State Management](#state-management)
9. [Form Validation](#form-validation)
10. [Financial Calculations](#financial-calculations)
11. [Common Tasks](#common-tasks)
12. [Testing & Quality](#testing--quality)
13. [Deployment](#deployment)
14. [Important Files Reference](#important-files-reference)

---

## Project Overview

This is a **sophisticated mortgage calculator** designed specifically for the Slovenian real estate market. It provides:

- **Advanced mortgage calculations** with annuity-style payment schedules
- **Slovenian-specific rules**: DTI validation (40% limit), collateral logic (80% LTV rule), and localized child costs
- **Financial stress testing**: Simulates interest rate hikes, job loss, and unexpected expenses
- **Investment planning**: Emergency fund targets and ETF vs. Savings allocation
- **Modern glassmorphic UI** with dark/light mode support
- **Privacy-first**: All calculations are client-side only

### Key Features

- Multi-step calculator with 6 sections (Income, Expenses, Mortgage, Children, Debts, Investment)
- Real-time DTI (Debt-to-Income) validation against banking rules
- Amortization schedule generation
- Stress test scenarios
- Interactive charts and visualizations
- Responsive design with smooth animations
- Bilingual support (Slovenian & English)

---

## Tech Stack

### Core Framework
- **Next.js 16** (App Router with React Server Components)
- **React 19.2.0** with hooks
- **TypeScript 5** (strict mode enabled)

### Styling
- **Tailwind CSS v4** with CSS Variables for theming
- **Framer Motion** for animations
- Custom glassmorphic design system

### Forms & Validation
- **React Hook Form** for form state management
- **Zod** for schema validation

### Utilities
- **decimal.js** for precise financial calculations (avoids floating-point errors)
- **date-fns** for date manipulation
- **recharts** for data visualization

### Internationalization
- **next-intl** for i18n routing and translations
- Supports: `en` (English), `sl` (Slovenian - default)

### Monitoring
- **Vercel Analytics** for usage tracking
- **Vercel Speed Insights** for performance monitoring

---

## Architecture & Directory Structure

```
mortgage-calculator/
├── src/
│   ├── app/                          # Next.js App Router
│   │   ├── [locale]/                 # Locale-based routing
│   │   │   ├── (dashboard)/          # Route group for calculator pages
│   │   │   │   ├── calculator/       # Multi-step form page
│   │   │   │   └── results/          # Results display page
│   │   │   ├── layout.tsx            # Root layout with theme provider
│   │   │   ├── page.tsx              # Home/landing page
│   │   │   └── template.tsx          # Page transition template
│   │   └── globals.css               # Global styles & CSS variables
│   │
│   ├── components/
│   │   ├── charts/                   # Recharts visualizations
│   │   │   ├── AmortizationChart.tsx
│   │   │   ├── CashFlowChart.tsx
│   │   │   ├── DTIGauge.tsx
│   │   │   ├── EmergencyFundTracker.tsx
│   │   │   └── StressTestChart.tsx
│   │   ├── forms/                    # Multi-step calculator forms
│   │   │   ├── sections/             # Form sub-sections
│   │   │   │   └── CollateralSection.tsx
│   │   │   ├── ChildrenForm.tsx
│   │   │   ├── DebtsForm.tsx
│   │   │   ├── ExpensesForm.tsx
│   │   │   ├── IncomeForm.tsx
│   │   │   ├── InvestmentPreferencesForm.tsx
│   │   │   └── MortgageForm.tsx
│   │   ├── results/                  # Results page components
│   │   │   ├── InvestmentAllocation.tsx
│   │   │   ├── MortgageComparison.tsx
│   │   │   ├── StressTestTable.tsx
│   │   │   └── SummaryCard.tsx
│   │   ├── ui/                       # Reusable UI components
│   │   │   ├── BackgroundOrbs.tsx
│   │   │   ├── Button.tsx
│   │   │   ├── Card.tsx
│   │   │   ├── DesktopDatePicker.tsx
│   │   │   ├── Input.tsx
│   │   │   ├── SettingsPill.tsx
│   │   │   └── Slider.tsx
│   │   └── theme-provider.tsx        # next-themes wrapper
│   │
│   ├── hooks/                        # Custom React hooks
│   │   ├── useCalculatorData.ts      # Fetches calculator data from localStorage
│   │   ├── useCalculatorPersistence.ts # Manages form state persistence
│   │   └── useCalculatorResults.ts   # Computes all financial results
│   │
│   ├── lib/
│   │   ├── calculations/             # Core financial logic
│   │   │   ├── age-calculator.ts
│   │   │   ├── collateral.ts         # 80% LTV collateral validation
│   │   │   ├── dti.ts                # Debt-to-Income ratio calculator
│   │   │   ├── emergency-fund.ts
│   │   │   ├── investment.ts
│   │   │   ├── mortgage.ts           # Annuity mortgage calculator
│   │   │   └── stress-test.ts        # Financial stress test scenarios
│   │   ├── constants/
│   │   │   ├── banking-rules.ts      # Slovenian banking regulations
│   │   │   └── child-costs-slovenia.ts # Age-based child costs
│   │   ├── schemas/                  # Zod validation schemas
│   │   │   ├── children-schema.ts
│   │   │   ├── debts-schema.ts
│   │   │   ├── expenses-schema.ts
│   │   │   ├── income-schema.ts
│   │   │   ├── investment-schema.ts
│   │   │   └── mortgage-schema.ts
│   │   ├── types/
│   │   │   └── index.ts              # TypeScript type definitions
│   │   └── utils/
│   │       └── format-date.ts
│   │
│   ├── i18n/
│   │   └── request.ts                # next-intl request configuration
│   │
│   ├── navigation.ts                 # next-intl navigation helpers
│   └── proxy.ts                      # Middleware proxy configuration
│
├── messages/                         # i18n translation files
│   ├── en.json
│   └── sl.json
│
├── .vscode/                          # VSCode workspace settings
├── next.config.ts                    # Next.js configuration
├── tailwind.config.js                # Tailwind CSS configuration
├── tsconfig.json                     # TypeScript configuration
├── eslint.config.mjs                 # ESLint configuration
└── package.json                      # Dependencies and scripts
```

---

## Key Conventions

### 1. File Naming

- **Components**: PascalCase (e.g., `MortgageForm.tsx`, `DTIGauge.tsx`)
- **Utilities/Functions**: kebab-case (e.g., `age-calculator.ts`, `format-date.ts`)
- **Hooks**: camelCase with `use` prefix (e.g., `useCalculatorData.ts`)
- **Types**: PascalCase interfaces/types in `*.ts` files

### 2. Import Aliases

Use the `@/*` alias for all imports:
```typescript
import { calculateDTI } from '@/lib/calculations/dti';
import { Button } from '@/components/ui/Button';
```

### 3. Component Structure

All React components follow this pattern:

```typescript
'use client'; // Only if client component

import React from 'react';
// External imports first
import { useForm } from 'react-hook-form';
// Internal imports second, using @ alias
import { Button } from '@/components/ui/Button';

export function ComponentName({ prop }: Props) {
  // Hooks first
  const form = useForm();

  // Event handlers
  const handleSubmit = () => { /* ... */ };

  // Render
  return (
    <div>
      {/* JSX */}
    </div>
  );
}
```

### 4. TypeScript Patterns

- **Strict mode enabled** - all types must be explicit
- Use **interfaces** for object types, **type aliases** for unions
- **Zod schemas** drive form validation and infer types
- Use **Decimal.js** for all financial calculations to avoid floating-point errors

Example:
```typescript
import { z } from 'zod';
import Decimal from 'decimal.js';

const schema = z.object({
  amount: z.number().min(0)
});

type FormData = z.infer<typeof schema>;

// Financial calculation
const total = new Decimal(principal)
  .times(rate)
  .dividedBy(100)
  .toNumber();
```

### 5. Server vs Client Components

- **Server Components** (default): Layouts, pages without interactivity
- **Client Components** (`'use client'`): Forms, interactive UI, hooks
- Always use `'use client'` directive at the top of client components

---

## Development Workflows

### Getting Started

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Start production server
npm start

# Lint code
npm run lint
```

### Environment Setup

1. **Node.js 18+** required
2. **No environment variables needed** - all calculations are client-side
3. Development server runs on `http://localhost:3000`

### Making Changes

#### Adding a New Form Field

1. **Update the Zod schema** in `src/lib/schemas/[form-name]-schema.ts`
2. **Add the field** to the corresponding form component in `src/components/forms/`
3. **Update i18n files** (`messages/en.json` and `messages/sl.json`)
4. **Update calculations** if the field affects financial logic

Example:
```typescript
// 1. Update schema
export const getIncomeSchema = (t) => z.object({
  // ... existing fields
  newField: z.number().min(0, t('validation.minNewField'))
});

// 2. Update form
<Input
  label={t('fields.newField.label')}
  {...form.register('newField', { valueAsNumber: true })}
/>

// 3. Update translations
{
  "Calculator": {
    "steps": {
      "income": {
        "fields": {
          "newField": {
            "label": "New Field"
          }
        }
      }
    }
  }
}
```

#### Adding a New Calculation

1. Create a new file in `src/lib/calculations/[name].ts`
2. Export an interface and implementation class (if complex)
3. Export a simple function for easy consumption
4. Use **Decimal.js** for all arithmetic
5. Add comprehensive JSDoc comments

Example:
```typescript
import Decimal from 'decimal.js';

export interface MyCalculationResult {
  result: number;
  isValid: boolean;
}

/**
 * Calculates something important.
 *
 * @param input The input value
 * @returns MyCalculationResult
 */
export function calculateSomething(input: number): MyCalculationResult {
  const value = new Decimal(input).times(0.4);

  return {
    result: value.toNumber(),
    isValid: value.greaterThan(0)
  };
}
```

#### Adding a New Chart

1. Create component in `src/components/charts/`
2. Use **Recharts** components (already included)
3. Apply theme colors from CSS variables
4. Make it responsive with `ResponsiveContainer`

---

## Internationalization (i18n)

### Configuration

- **Default locale**: `sl` (Slovenian)
- **Supported locales**: `en`, `sl`
- **Locale prefix**: Always in URL (e.g., `/sl/calculator`, `/en/calculator`)

### Translation Files

Location: `messages/[locale].json`

Structure:
```json
{
  "Common": {
    "loading": "Loading...",
    "error": "Error"
  },
  "Calculator": {
    "title": "Mortgage Calculator",
    "steps": {
      "income": {
        "title": "Income",
        "fields": {
          "primaryIncome": {
            "label": "Primary Income"
          }
        }
      }
    }
  }
}
```

### Using Translations

```typescript
import { useTranslations } from 'next-intl';

export function MyComponent() {
  const t = useTranslations('Calculator');

  return <h1>{t('title')}</h1>;
}
```

### Navigation with i18n

Use custom navigation helpers (not Next.js defaults):

```typescript
import { Link, useRouter, usePathname } from '@/navigation';

function MyComponent() {
  const router = useRouter();

  // This automatically includes locale prefix
  router.push('/calculator');

  return <Link href="/results">View Results</Link>;
}
```

**IMPORTANT**: Never use `next/navigation` directly - always import from `@/navigation` to ensure locale handling.

---

## Styling & Theming

### Design System

This project uses a **glassmorphic/liquid design** aesthetic:

- Semi-transparent backgrounds (`backdrop-blur`)
- Smooth animations and transitions
- Vibrant gradients
- Dark/light mode support

### Tailwind CSS v4

Uses CSS variables for theming (defined in `src/app/globals.css`):

```css
:root {
  --background: #f8fafc;
  --foreground: #0f172a;
  --primary: #4f46e5;
  --card: rgba(255, 255, 255, 0.65);
  /* ... */
}
```

### Theme Toggle

Uses `next-themes` with `<ThemeProvider>`:

```typescript
import { useTheme } from 'next-themes';

function MyComponent() {
  const { theme, setTheme } = useTheme();

  return (
    <button onClick={() => setTheme(theme === 'dark' ? 'light' : 'dark')}>
      Toggle Theme
    </button>
  );
}
```

### Custom Components

Base UI components in `src/components/ui/`:

- `Button`: Primary/secondary/ghost/destructive variants
- `Card`: Glassmorphic container with header/content/footer
- `Input`: Text input with validation states
- `Slider`: Range input for numerical values

All components support theming via CSS variables.

---

## State Management

### Local State Strategy

This app uses **localStorage** for persistence:

1. **Form data** saved on each step completion → `mortgage_calculator_data`
2. **Current step** saved on navigation → `mortgage_calculator_step`
3. **Results** computed from stored data on results page

### Custom Hooks

#### `useCalculatorPersistence`
Manages multi-step form state and localStorage sync.

#### `useCalculatorData`
Fetches calculator data from localStorage (used on results page).

#### `useCalculatorResults`
Computes all financial results (DTI, mortgage payment, stress tests, etc.) from stored data.

### Data Flow

```
Calculator Page (Multi-step forms)
  ↓ (Save to localStorage on each step)
localStorage
  ↓ (Read on mount)
Results Page
  ↓ (Compute results)
Display charts & summaries
```

---

## Form Validation

All forms use **React Hook Form** + **Zod**:

```typescript
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { getIncomeSchema } from '@/lib/schemas/income-schema';

export function IncomeForm() {
  const t = useTranslations('Calculator.steps.income');
  const schema = getIncomeSchema(t);

  const form = useForm({
    resolver: zodResolver(schema),
    defaultValues: { /* ... */ }
  });

  const onSubmit = (data) => {
    // Handle valid data
  };

  return (
    <form onSubmit={form.handleSubmit(onSubmit)}>
      {/* Fields */}
    </form>
  );
}
```

### Validation Patterns

- **Client-side only** (no server validation needed)
- **Zod schemas** are internationalized (accept `t` function)
- **Custom refinements** for complex business logic (e.g., collateral validation)
- **Real-time validation** with `mode: 'onChange'` for critical fields

---

## Financial Calculations

### Banking Rules (Slovenia)

Defined in `src/lib/constants/banking-rules.ts`:

```typescript
export const BANKING_RULES = {
  MAX_DTI_PERCENT: 40,      // Maximum Debt-to-Income ratio
  MAX_LTV_PERCENT: 80,      // Maximum Loan-to-Value ratio
  COLLATERAL_LTV_PERCENT: 80, // LTV for collateral property
  MIN_DOWN_PAYMENT_PERCENT: 20, // Minimum down payment
};
```

### Key Calculations

#### 1. Mortgage Payment (Annuity Formula)

```
M = P × [r(1 + r)^n] / [(1 + r)^n - 1]

Where:
- M = Monthly payment
- P = Principal (loan amount)
- r = Monthly interest rate (annual rate / 12 / 100)
- n = Total number of payments (years × 12)
```

Implementation: `src/lib/calculations/mortgage.ts`

#### 2. DTI (Debt-to-Income Ratio)

```
Housing DTI = Monthly Mortgage Payment / Gross Monthly Income
Total DTI = (Monthly Mortgage + Other Debts) / Gross Monthly Income
```

**Validation**: Total DTI must be < 40% per Slovenian banking rules.

Implementation: `src/lib/calculations/dti.ts`

#### 3. Collateral Validation

For 100% financing (no down payment):
- Parent property value × 80% ≥ Home price × 80%

Implementation: `src/lib/calculations/collateral.ts`

#### 4. Stress Test Scenarios

Three scenarios tested:
1. **Baseline**: Current inputs
2. **Rate Increase**: Interest rate + 2%
3. **Job Loss**: Primary income removed

Implementation: `src/lib/calculations/stress-test.ts`

### Decimal.js Usage

**ALWAYS use Decimal.js** for financial calculations:

```typescript
import Decimal from 'decimal.js';

// ❌ WRONG - floating point errors
const result = 0.1 + 0.2; // 0.30000000000000004

// ✅ CORRECT
const result = new Decimal(0.1).plus(0.2).toNumber(); // 0.3
```

---

## Common Tasks

### Add a New Stress Test Scenario

1. Create a new class extending `BaseScenario` in `src/lib/calculations/stress-test.ts`
2. Override appropriate methods (`getRate`, `getPrimaryIncome`, etc.)
3. Add to `runStressTest` function
4. Update `StressTestResult` interface
5. Update `StressTestTable` component to display new scenario

### Change Banking Rules

Edit `src/lib/constants/banking-rules.ts`:

```typescript
export const BANKING_RULES = {
  MAX_DTI_PERCENT: 45, // Changed from 40
  // ...
};
```

All calculations automatically use the updated values.

### Add a New Form Step

1. Create new schema in `src/lib/schemas/[step]-schema.ts`
2. Create new form component in `src/components/forms/[Step]Form.tsx`
3. Update `STEPS_IDS` in `src/app/[locale]/(dashboard)/calculator/page.tsx`
4. Add to `CalculatorData` type in `src/lib/types/index.ts`
5. Add step configuration to i18n files
6. Update `renderStep()` function in calculator page

### Modify Child Cost Calculations

Edit age brackets in `src/lib/constants/child-costs-slovenia.ts`:

```typescript
export const CHILD_COST_BY_AGE = {
  '0-6': 400,
  '7-12': 500,
  '13-18': 600,
  '19-26': 700,
} as const;
```

---

## Testing & Quality

### Code Quality Tools

- **ESLint**: Configured with Next.js recommended rules
- **TypeScript**: Strict mode enabled
- **Prettier**: (Not configured - can be added)

### Running Linting

```bash
npm run lint
```

### Security Headers

Configured in `next.config.ts`:
- Strict-Transport-Security (HSTS)
- X-Frame-Options (SAMEORIGIN)
- X-Content-Type-Options (nosniff)
- Referrer-Policy
- Permissions-Policy

---

## Deployment

### Build Process

```bash
npm run build
npm start
```

### Vercel Deployment

This app is optimized for Vercel:
- Automatic deployments from `main` branch
- Analytics and Speed Insights integrated
- Edge-optimized static pages

### Environment Considerations

- **No server-side processing** - all calculations are client-side
- **No API routes** - no backend needed
- **No database** - localStorage only
- **No authentication** - public tool

---

## Important Files Reference

### Configuration Files

| File | Purpose |
|------|---------|
| `next.config.ts` | Next.js configuration, security headers, i18n plugin |
| `tsconfig.json` | TypeScript compiler options, path aliases |
| `eslint.config.mjs` | Linting rules |
| `tailwind.config.js` | Tailwind CSS configuration (if customized) |
| `postcss.config.mjs` | PostCSS configuration for Tailwind |

### Core Application Files

| File | Purpose |
|------|---------|
| `src/navigation.ts` | next-intl navigation helpers (USE THIS, not next/navigation) |
| `src/i18n/request.ts` | i18n request configuration |
| `src/app/[locale]/layout.tsx` | Root layout with theme provider and analytics |
| `src/app/globals.css` | CSS variables, theme definitions, global styles |
| `src/lib/types/index.ts` | Central type definitions |

### Key Calculation Files

| File | Purpose |
|------|---------|
| `src/lib/calculations/mortgage.ts` | Annuity mortgage payment & amortization schedule |
| `src/lib/calculations/dti.ts` | Debt-to-Income ratio calculations |
| `src/lib/calculations/collateral.ts` | Collateral validation logic |
| `src/lib/calculations/stress-test.ts` | Financial stress test scenarios |
| `src/lib/calculations/emergency-fund.ts` | Emergency fund recommendations |
| `src/lib/calculations/investment.ts` | Investment allocation logic |

---

## Best Practices for AI Assistants

### When Making Changes

1. **Read before writing**: Always read existing files before modifying them
2. **Follow patterns**: Match existing code style and patterns
3. **Use Decimal.js**: Never use native JS arithmetic for financial calculations
4. **Update translations**: If adding UI text, update both `en.json` and `sl.json`
5. **Type safety**: Ensure all TypeScript types are correct and strict
6. **Import correctly**: Always use `@/` alias, never relative paths
7. **Navigation**: Use `@/navigation` imports, not `next/navigation`
8. **Validation**: Add Zod schema validation for all form fields
9. **Comments**: Add JSDoc comments for complex calculations
10. **Test calculations**: Verify financial calculations with sample data

### What NOT to Do

- ❌ Don't use `next/navigation` - use `@/navigation` instead
- ❌ Don't use floating-point arithmetic - use Decimal.js
- ❌ Don't create server-side logic - keep everything client-side
- ❌ Don't hardcode strings - use i18n translations
- ❌ Don't create new UI patterns - reuse existing components
- ❌ Don't modify `BANKING_RULES` without understanding Slovenian regulations
- ❌ Don't add dependencies without justification

### Performance Considerations

- Components are already optimized with React Server Components
- Calculations are memoized where appropriate
- Animations use CSS transforms (hardware accelerated)
- Charts are lazy-loaded on results page

### Security Considerations

- All user input is validated with Zod schemas
- No data is sent to servers (client-side only)
- Security headers configured in Next.js config
- No XSS vulnerabilities (React escapes by default)

---

## Questions or Issues?

If you encounter ambiguity or need clarification:

1. Check existing patterns in similar files
2. Review this CLAUDE.md file
3. Examine the type definitions in `src/lib/types/`
4. Look at the Zod schemas for data structure understanding
5. Check the i18n files for UI text context

This codebase follows consistent patterns - when in doubt, find a similar example and follow its structure.

---

**Document Maintenance**: Update this file when significant architectural changes are made, new patterns are introduced, or conventions change.
