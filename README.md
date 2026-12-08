# Project CRP — Civil Engineering Conference Website

---

## Tech Stack

- **Framework:** Next.js (App Router) + React + TypeScript
- **Styling:** Tailwind CSS + `shadcn/ui` + `lucide-react`
- **Code Quality:** ESLint, Prettier (`prettier-plugin-tailwindcss`), Husky, `lint-staged`, Commitlint
- **Package Manager:** `npm` (Node.js >= 20)

---

## First-Time Setup

1. **Check your Node version** (must match `.nvmrc`, Node 20+):

   ```bash
   node -v
   ```

2. **Clone the repository:**

   ```bash
   git clone <repository-url>
   cd project-crp
   ```

3. **Install dependencies using `npm ci`** (do **not** use `yarn`, `pnpm`, or `npm install` on initial setup—this keeps `package-lock.json` clean):

   ```bash
   npm ci
   ```

4. **Install recommended VS Code extensions:**
   When you open the project in VS Code, click **Install All** on the workspace extensions prompt (ESLint, Prettier, Tailwind CSS IntelliSense). Format-on-save is preconfigured in `.vscode/settings.json`.

5. **Start the development server:**
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000).

---

## Folder Structure

Stay inside your assigned route, section, and data files to avoid merge conflicts.

```text
├── public/
│   ├── docs/                 # Downloadable PDFs (brochures, CFP templates)
│   └── images/               # Optimized images grouped by section
│       ├── committee/
│       ├── gallery/
│       ├── hero/
│       ├── logos/
│       ├── speakers/
│       ├── sponsors/
│       └── venue/
├── src/
│   ├── app/                  # Page routes (App Router)
│   │   ├── about/
│   │   ├── call-for-papers/
│   │   ├── committee/
│   │   ├── contact/
│   │   ├── dates/
│   │   ├── publications/
│   │   ├── register/
│   │   ├── schedule/
│   │   ├── speakers/
│   │   ├── sponsorship/
│   │   ├── submission/
│   │   └── venue/
│   ├── components/
│   │   ├── layout/           # Navbar, Footer, MobileDrawer
│   │   ├── sections/         # Page-specific sections (hero, speakers, tracks, etc.)
│   │   ├── shared/           # Reusable composite blocks (SectionHeader, PageBanner)
│   │   └── ui/               # shadcn/ui primitives (do not edit without approval)
│   ├── config/               # Site metadata, nav links, conference constants
│   ├── data/                 # Static content arrays (speakers.ts, committee.ts, etc.)
│   ├── lib/                  # Utility functions (cn, formatters)
│   └── types/                # Shared TypeScript interfaces
```

---

## Available Scripts

| Command                | Description                                          |
| :--------------------- | :--------------------------------------------------- |
| `npm run dev`          | Start local development server                       |
| `npm run build`        | Create a production build (run before opening a PR)  |
| `npm run lint`         | Run ESLint across the codebase                       |
| `npm run typecheck`    | Run TypeScript compiler check (`tsc --noEmit`)       |
| `npm run format`       | Auto-format all files with Prettier                  |
| `npm run format:check` | Verify formatting without modifying files            |
| `npm run check`        | Run `typecheck`, `lint`, and `format:check` together |

---

## Git Workflow & Team Rules

### 1. Branching

- **Never commit or push directly to `main`.**
- Always pull the latest `main` before starting new work:
  ```bash
  git checkout main
  git pull origin main
  git checkout -b feat/<your-section-name>
  ```
- **Branch naming convention:**
  - `feat/<section-or-page>` — new feature or page (e.g., `feat/speakers-page`)
  - `fix/<issue-name>` — bug fix (e.g., `fix/navbar-mobile-overflow`)
  - `chore/<task>` — assets, config, or docs (e.g., `chore/add-sponsor-logos`)

### 2. Commit Message Format (Enforced by Commitlint)

Every commit **must** follow [Conventional Commits](https://www.conventionalcommits.org/). Non-compliant messages will be rejected automatically.

```text
<type>: <short lowercase summary>
```

| Type       | When to use                             | Example                                      |
| :--------- | :-------------------------------------- | :------------------------------------------- |
| `feat`     | New page, section, or UI component      | `feat: add keynote speakers grid`            |
| `fix`      | Bug fix or responsive layout fix        | `fix: resolve mobile hero text overflow`     |
| `style`    | Styling/CSS tweaks with no logic change | `style: refine footer link spacing`          |
| `refactor` | Code cleanup with no behavior change    | `refactor: extract committee card component` |
| `chore`    | Assets, images, dependencies, config    | `chore: add venue images to public`          |
| `docs`     | Documentation updates                   | `docs: update local setup instructions`      |

### 3. Automated Checks (Husky)

Git hooks run automatically when you commit and push:

- **`pre-commit`**: Runs ESLint (`--max-warnings=0`) and Prettier on staged files.
- **`commit-msg`**: Validates your commit message format with Commitlint.
- **`pre-push`**: Runs `npm run typecheck` to catch TypeScript errors before pushing.

> Do **not** bypass hooks with `--no-verify`. GitHub Actions CI runs `npm run check` and `npm run build` on every Pull Request and will block merging if checks fail.

### 4. Opening a Pull Request

1. Run `npm run check && npm run build` locally to confirm zero errors.
2. Push your branch: `git push -u origin feat/<your-section-name>`.
3. Open a PR targeting `main`, fill out the PR template, and request a review.
4. Keep PRs focused on a single section or task.

---

## Development & Asset Guidelines

- **Separate data from UI:** Put speaker lists, dates, tracks, and committee info in `src/data/` with types defined in `src/types/`. Avoid hardcoding large data arrays inside component files.
- **Use `shadcn/ui` primitives:** Reuse components from `src/components/ui/` before writing custom buttons, cards, tabs, or accordions. Ask the project lead before installing new npm packages.
- **Optimize images before committing:**
  - Compress all images (prefer `.webp` or compressed `.jpg`, keep under **300–500 KB**).
  - Never commit raw multi-MB photos into `public/images/`.
  - Use `next/image` with explicit dimensions or `fill` + proper `sizes`.
- **Test responsiveness:** Verify your page/section at mobile (`375px`), tablet (`768px`), and desktop (`1280px+`) widths before requesting review.

---

## Troubleshooting

- **Commit rejected by Commitlint:** Check your message starts with a valid prefix followed by a colon and space (e.g., `feat: add dates timeline`).
- **Prettier / line-ending errors on Windows:** Run `git config core.autocrlf false`, re-checkout your files, and run `npm run format`.
- **Husky hooks not running:** Re-run `npm ci` or `npx husky` from the project root.
