# Bulk Certificate Generator

A full-featured, Figma-inspired certificate design and bulk-generation platform built with Next.js. Design templates visually on an interactive canvas, map data via CSV, and generate high-quality PDFs at scale.

## Features

### Visual Canvas Editor

- **Drag, resize, rotate** elements with real-time preview (Shift to constrain aspect ratio, Alt to resize from center)
- **Multi-select** — Ctrl/Cmd+click to toggle, Shift+click for range, Ctrl+A for all, marquee drag to select
- **Alignment guides** — red snap lines appear when elements align during drag
- **Rulers** — toggleable Figma-style rulers with coordinate display
- **Pan & zoom** — Space+drag to pan, Ctrl+scroll to zoom, zoom controls in floating toolbar
- **Undo/Redo** — full history stack with keyboard shortcuts (⌘Z / ⌘⇧Z)
- **Keyboard shortcuts** — V (select), T (text), R (rectangle), O (circle), I (image), arrow keys to nudge, Delete to remove

### Element Types

| Element | Properties |
|---------|-----------|
| **Text** | Font family (Google Fonts), weight, size, color, line height, letter spacing, horizontal/vertical alignment, auto-width / auto-height / fixed resizing modes |
| **Shape** | 9 shapes (rectangle, circle, triangle, diamond, pentagon, hexagon, star, arrows), fill color, stroke, border radius |
| **Image** | Upload with preview, fit modes (contain / cover / fill) |

### Canvas Properties

- Configurable dimensions with presets (HD, A4 portrait/landscape, A3, Letter, custom)
- Background color or image
- Template name & description

### CSV Mapping & Placeholders

- Insert `{{placeholder}}` variables in text elements
- Upload a CSV or enter data manually
- Map CSV columns to placeholders in a 3-step wizard
- Preview rows before generating

### Bulk Generation

- Single, batch, or all-in-one PDF generation
- Real-time progress tracking per job
- Download as individual PDFs or a single ZIP
- Powered by **Playwright** for pixel-perfect server-side rendering

### Export

- Export design as PNG, JPEG, or PDF directly from the editor

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | [Next.js](https://nextjs.org) 16 (App Router) |
| UI Library | [React](https://react.dev) 19 |
| Styling | [Tailwind CSS](https://tailwindcss.com) v4 + Radix UI / shadcn |
| State | [Zustand](https://github.com/pmndrs/zustand) v5 |
| Database | PostgreSQL + [Drizzle ORM](https://orm.drizzle.team) |
| PDF Rendering | [Playwright](https://playwright.dev) |
| CSV Parsing | [PapaParse](https://www.papaparse.com) |
| Validation | [Zod](https://zod.dev) v4 |
| Icons | [Lucide React](https://lucide.dev) |
| Font API | Google Fonts |

## Getting Started

### Prerequisites

- **Node.js** 20+
- **PostgreSQL** database
- **Playwright** browsers (for PDF generation)

### Installation

```bash
# Clone the repository
git clone <repo-url>
cd bulk-certificate-generator

# Install dependencies
npm install

# Install Playwright browsers (required for PDF export & generation)
npx playwright install chromium

# Set up environment variables
cp .env.example .env   # (create one if it doesn't exist)
```

### Environment Variables

Create a `.env` file in the project root:

```env
DATABASE_URL=postgresql://user:password@localhost:5432/bulk-certificate-generator
```

### Database Setup

The project uses Drizzle ORM. Run migrations to set up the database schema:

```bash
npx drizzle-kit push
```

### Development

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) — you'll be redirected to the dashboard.

### Production Build

```bash
npm run build
npm start
```

## Project Structure

```
app/
├── api/                          # API routes
│   ├── templates/                # Template CRUD
│   ├── generate/                 # PDF generation (single, batch, all-in-one, progress)
│   ├── upload/                   # File upload (images, CSV)
│   ├── export/                   # Design export (PNG, JPG, PDF)
│   └── fonts/                    # Google Fonts proxy
├── dashboard/                    # Template list
├── editor/[templateId]/          # Visual canvas editor
├── csv-mapper/[templateId]/      # CSV column mapping wizard
└── generation/[templateId]/      # Bulk generation UI

components/
├── canvas/                       # Canvas workspace, elements, ruler, toolbar, handles
├── sidebar/                      # Layers panel, properties panel, background panel
└── ui/                           # shadcn UI primitives (button, dialog, select, etc.)

lib/
├── renderer/                     # template-to-html, pdf-generator
├── db/                           # Drizzle schema & connection
├── constants.ts                  # Canvas presets, font config
└── validators.ts                 # Zod schemas for elements

store/
├── canvas-store.ts               # Editor state (elements, selection, undo/redo, zoom/pan)
├── template-store.ts             # Template list state
└── generation-store.ts           # Generation job state

types/
└── certificate.ts                # TypeScript type definitions
```

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `V` | Select tool |
| `T` | Text tool |
| `R` | Rectangle shape |
| `O` | Circle shape |
| `I` | Image tool |
| `Delete / Backspace` | Remove selected element(s) |
| `⌘Z` | Undo |
| `⌘⇧Z` | Redo |
| `⌘A` | Select all |
| `⌘S` | Save template |
| `Arrow keys` | Nudge 1px |
| `Shift + Arrow keys` | Nudge 10px |
| `Space + drag` | Pan canvas |
| `Ctrl + scroll` | Zoom in/out |
| `Ctrl / ⌘ + click` | Toggle selection |
| `Shift + click` | Range select layers |
| `Shift + drag (resize)` | Constrain aspect ratio |
| `Alt + drag (resize)` | Resize from center |
| `Double-click text` | Edit text content |

## License

[MIT](LICENSE)
# bulk-certificate-generator
