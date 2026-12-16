# Wrestling Heritage Registry

**Wrestling Heritage Registry** is a public, community-reviewed archive of important moments from professional
wrestling. It records events, people, promotions, and eras, and explains why they matter, so wrestling history
is preserved in an organized catalogue for future readers.

This is a history and research website, not a live results page or a streaming service. Its catalogue is called
"The Crabtree Catalogue", and the project behind it is the International Professional Wrestling Heritage
Registry (IPWHR).

Please refer to the following documents for more details:

- [Registry Charter](charter.md)
- [Editorial Handbook](wrestling_handbook.md)
- [Platform Architecture](platform_architecture.md)

[Visit the Wrestling Heritage Registry](https://allseeingowl.github.io/world-wrestling-web/).

## 📖 Features

- **Built with Astro & React:** Fast, static-first site generation with interactive React components.
- **Tailwind CSS:** Neutral, generic styling ready to be customized.
- **Content Collections:** Uses Astro Content Collections with a strict Zod schema for easy markdown management.
- **Contribute Form:** Contributors propose entries from the site; each one arrives as a GitHub pull request for review.
- **Quick Nominations:** A GitHub issue form (`.github/ISSUE_TEMPLATE/nomination.yml`) asks only for the four details the charter requires. Nominations are labelled `nomination` once that label exists in the repository.
- **Sharing & Search:** Each entry uses its own summary as its page description and link preview, and `/sitemap.xml` lists every page.
- **Promotion & Era Filtering:** Features to filter and organize content based on wrestling promotion and era.

## 🚀 Setup & Installation

Requires **Node.js v22 or higher** and **pnpm**.

1. **Install dependencies:**

   ```bash
   pnpm install
   ```

2. **Start the development server:**

   ```bash
   npx astro dev
   ```

3. **Testing & Verification:**

   ```bash
   pnpm run typecheck          # TypeScript validation
   pnpm run lint               # Run ESLint
   pnpm run format             # Run Prettier
   ```

4. **Build for Production:**
   ```bash
   pnpm run build:astro
   ```

## 📊 Data Export

[`data/registry-entries.csv`](data/registry-entries.csv) lists every registry entry, one row per entry, for spreadsheets, backups and analysis. It is generated from the Markdown files in `src/content/archive/`, which remain the source of truth, so don't edit the CSV by hand.

The **Sync Registry CSV** workflow regenerates it automatically whenever entry changes reach `main`. To regenerate it locally:

```bash
pnpm run sync:csv           # update the CSV
pnpm run sync:csv --check   # only report whether it is out of date
```

The script validates every entry against the site's schema and stops with a list of problems if any entry is invalid.
