# Coding Style & Naming Conventions

This guide documents the patterns we follow across the Squad Events codebase (React + TypeScript + Supabase). Adhering to these conventions ensures readable diffs, predictable architecture, and consistent onboarding for new contributors.

---

## 1. General Principles

- Prefer **function components + hooks** over class components.
- Keep files focused: one primary export per file.
- Enforce TypeScript strictness; avoid `any` unless wrapped with TODO and issue link.
- Favor immutable data structures; use spread syntax or helper utils rather than mutating inputs.
- Run `npm run lint` before every commit; fix warnings or document why they exist.

---

## 2. Formatting Standards

| Topic | Rule |
| --- | --- |
| Indentation | 2 spaces (configured via ESLint + Prettier defaults) |
| Quotes | Double quotes in JSON, single quotes in TS/JS except when escaping is easier |
| Imports | Absolute paths via Vite alias (e.g., `@/components/...`) preferred over deep relatives |
| Ordering | React imports → third-party libs → local modules; separate groups with blank line |
| CSS | Tailwind utility classes for layout; custom CSS only in `App.css` or component-specific files |

---

## 3. TypeScript & React Patterns

- Type props and context values explicitly; export `type ComponentProps = ...` when reused.
- Derive state instead of duplicating props; memoize expensive selectors with `useMemo`.
- Wrap Supabase calls inside `src/services/database.ts`; UI should consume typed helpers rather than raw client instances.
- Use `React.FC` typing **only** when leveraging `children`; otherwise type props manually.
- Handle async effects with `useEffect(() => { ... }, [deps])` + AbortController where possible to avoid race conditions.

Example component skeleton:

```tsx
import { useMemo } from "react";
import { Button } from "@/components/ui/button";
import { useTickets } from "@/hooks/use-tickets";

type TicketBadgeProps = {
  eventId: string;
};

export function TicketBadge({ eventId }: TicketBadgeProps) {
  const { tickets } = useTickets();
  const total = useMemo(
    () => tickets.filter((ticket) => ticket.eventId === eventId).length,
    [tickets, eventId]
  );

  return <Button variant="secondary">Tickets: {total}</Button>;
}
```

---

## 4. Naming Conventions

| Artifact | Convention | Example |
| --- | --- | --- |
| Components | `PascalCase`, descriptive | `EventCard`, `OrganizerDashboard` |
| Hooks | `useCamelCase` | `useSavedEvent`, `useMobile` |
| Context providers | `PascalCaseContext` + `useX` hook | `AuthContext`, `useAuth` |
| Files | Match default export; `kebab-case` only for non-TS assets | `EventDetails.tsx`, `ticket-lifecycle.png` |
| Supabase tables | `snake_case` | `event_registrations`, `organization_applications` |
| Env vars | `UPPER_SNAKE_CASE` prefixed with runtime | `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` |

---

## 5. Commit & Branch Naming

- Branches: `feature/<short-description>`, `bugfix/<issue-id>`, `docs/<topic>`.
- Commits: `[scope] description`, e.g., `[student] add RSVP flow validations`.
- Reference GitHub issues in commit body when available.

---

## 6. Documentation Style

- Markdown headings follow sentence case (`## Payment flow`).
- Use tables for configuration summaries and checklists for deliverables.
- Embed Mermaid diagrams for workflows (see `docs/ticket_lifecycle.md` for reference).
- Place screenshots in `Sprint4/docs/images` with `{role}-{topic}.png` naming.

---

Sticking to these conventions keeps reviews lightweight, decreases merge conflicts, and helps every contributor quickly understand new code.

