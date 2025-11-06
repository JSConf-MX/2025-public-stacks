<div align="center">

# 🎉 JSConf Mexico 2025

### The Official Conference Website

<p align="center">
  <strong>A modern, bilingual conference platform built with cutting-edge web technologies</strong>
</p>

[![Next.js](https://img.shields.io/badge/Next.js-15.2.5-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.0.0-61DAFB?style=for-the-badge&logo=react)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-4-38B2AC?style=for-the-badge&logo=tailwind-css)](https://tailwindcss.com/)

</div>

---

## 📋 Overview

JSConf Mexico 2025 is a **next-generation conference website** that showcases the latest in web development practices. Built for speed, accessibility, and international reach, this platform features:

✨ **Bilingual Support** - Seamless Spanish/English experience with domain-based routing
🎨 **Custom Design System** - Pixel-perfect branding with GSAP animations
⚡ **Blazing Fast** - Powered by Next.js 15 with Turbopack
📱 **Fully Responsive** - Mobile-first design that works everywhere
🎯 **Type-Safe** - 100% TypeScript with strict mode enabled
🌐 **SEO Optimized** - Multi-domain i18n with proper hreflang tags

## 🛠️ Technology Stack

### 🚀 Core Technologies

| Technology                                                                                                       | Version | Purpose                   |
| ---------------------------------------------------------------------------------------------------------------- | ------- | ------------------------- |
| ![Next.js](https://img.shields.io/badge/-Next.js-black?style=flat-square&logo=next.js)                           | 15.2.5  | Framework with App Router |
| ![React](https://img.shields.io/badge/-React-61DAFB?style=flat-square&logo=react&logoColor=black)                | 19.0.0  | UI Library                |
| ![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) | 5       | Type Safety               |
| ![Turbopack](https://img.shields.io/badge/-Turbopack-0A0A0A?style=flat-square)                                   | Latest  | Build Tool                |
| ![PNPM](https://img.shields.io/badge/-PNPM-F69220?style=flat-square&logo=pnpm&logoColor=white)                   | Latest  | Package Manager           |

### 🎨 Styling & UI

| Technology                                                                                                             | Version | Purpose                           |
| ---------------------------------------------------------------------------------------------------------------------- | ------- | --------------------------------- |
| ![Tailwind CSS](https://img.shields.io/badge/-Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white) | 4       | CSS Framework                     |
| ![GSAP](https://img.shields.io/badge/-GSAP-88CE02?style=flat-square&logo=greensock&logoColor=black)                    | 3.13.0  | Animations                        |
| 🔤 **Custom Fonts**                                                                                                    | -       | Silkscreen, Tektur, Space Grotesk |
| 🎭 **SVG Assets**                                                                                                      | -       | Custom pixel art & icons          |

### 🌍 Internationalization

- 🗣️ **Locale Detection:** Custom middleware with @formatjs/intl-localematcher
- 🌐 **Translation Framework:** react-i18next 15.4.1
- 🇲🇽 🇺🇸 **Supported Locales:** Spanish (es-MX), English (en-US)
- 🔀 **Domain Routing:** Multi-domain setup for seamless language switching

### 🧰 Development Tools

| Tool                                                                                                       | Purpose                                        |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------- |
| ![ESLint](https://img.shields.io/badge/-ESLint-4B32C3?style=flat-square&logo=eslint&logoColor=white)       | Code linting with perfectionist plugin         |
| ![Prettier](https://img.shields.io/badge/-Prettier-F7B93E?style=flat-square&logo=prettier&logoColor=black) | Code formatting with Tailwind & import sorting |
| ![Vercel](https://img.shields.io/badge/-Vercel-black?style=flat-square&logo=vercel)                        | Analytics & Edge Config                        |

## 📁 Project Structure

```
📦 jsconf-mexico-2025
├── 📂 app/                          # Next.js App Router
│   ├── 📂 (main)/                   # 🏠 Main conference pages
│   │   ├── 📂 components/           # Page components & data
│   │   ├── 📂 speaker/[slug]/       # 🎤 Dynamic speaker profiles
│   │   └── 📄 page.tsx             # Home page
│   ├── 📂 (FAQ)/faq/               # ❓ FAQ section
│   ├── 📂 (about-us)/about-us/     # 👥 Team & organization
│   ├── 📂 (coc)/code-of-conduct/   # 📜 Code of Conduct
│   ├── 📂 (venue)/venue/           # 📍 Venue information
│   ├── 📂 (privacy-policy)/        # 🔒 Legal documents
│   ├── 📂 (news)/news/             # 📰 News & updates
│   ├── 📂 (becas)/becas/           # 🎓 Scholarship program
│   ├── 📂 (agenda)/agenda/         # 📅 Conference schedule
│   ├── 📂 (streaming)/streaming/   # 📡 Live streaming pages
│   ├── 📂 (recording)/recording/   # 🎥 Conference recordings
│   ├── 📂 design-system/           # 🎨 Design showcase
│   ├── 📄 layout.tsx               # Root layout
│   ├── 📄 globals.css              # Global styles
│   └── 📄 not-found.tsx            # 404 page
├── 📂 components/                   # ⚛️ Shared components
│   ├── 📄 header.tsx
│   ├── 📄 footer.tsx
│   └── 📄 menu.tsx
├── 📂 i18n/                        # 🌍 Internationalization
│   ├── 📄 config.json              # Domain & locale config
│   ├── 📄 en.json                  # 🇺🇸 English translations
│   └── 📄 es.json                  # 🇲🇽 Spanish translations
├── 📂 images/                      # 🖼️ Static assets
├── 📂 utils/                       # 🔧 Utility functions
├── 📄 middleware.ts                # 🔀 i18n routing logic
└── 📄 dictionaries.ts              # 📚 Translation loader
```

## 🏗️ Architecture Patterns

### 🗂️ Route Groups

The project leverages Next.js route groups for clean organization:

| Route Group        | Purpose                  | Icon |
| ------------------ | ------------------------ | ---- |
| `(main)`           | Core conference content  | 🏠   |
| `(FAQ)`            | Help and FAQ content     | ❓   |
| `(about-us)`       | Team and organization    | 👥   |
| `(coc)`            | Code of conduct          | 📜   |
| `(venue)`          | Location and logistics   | 📍   |
| `(privacy-policy)` | Legal documents          | 🔒   |
| `(news)`           | News and announcements   | 📰   |
| `(becas)`          | Scholarship program      | 🎓   |
| `(agenda)`         | Conference schedule      | 📅   |
| `(streaming)`      | Live event streaming     | 📡   |
| `(recording)`      | Event recordings archive | 🎥   |

### 📦 Component Organization

```
🎯 Shared Components (/components)
   ↳ Reusable UI components across all pages

🎨 Page Components (within route groups)
   ↳ Page-specific components

📊 Data Files (co-located with components)
   ↳ speakersData.ts, sponsorsData.ts, communitiesData.ts
```

### 🌍 Internationalization Architecture

<details>
<summary><strong>🔄 Middleware-based Locale Detection</strong></summary>

```typescript
// middleware.ts:23-96
export function middleware(request: NextRequest): NextResponse;
```

**✨ Features:**

- 🌐 Automatic language detection from browser headers
- 🔀 Domain-based redirection for different locales
- 🍪 Cookie-based redirect prevention
- ⚙️ Environment-specific configuration

**🌎 Domain Mapping:**

| Environment    | Spanish Domain      | English Domain         |
| -------------- | ------------------- | ---------------------- |
| 🚀 Production  | `www.jsconf.mx`     | `jsconfmx.org`         |
| 👀 Preview     | `preview.jsconf.mx` | `preview.jsconfmx.org` |
| 💻 Development | `localhost`         | `localhost`            |

</details>

<details>
<summary><strong>📚 Translation System</strong></summary>

```typescript
// dictionaries.ts:5-12
const dictionaries: {
  [locale: string]: () => Promise<typeof jsontype>;
};
```

**🎯 Features:**

- 📄 JSON-based translation files
- ⚡ Dynamic loading of dictionaries
- 🛡️ Type-safe translations with TypeScript
- 🔧 Server-only imports for security

</details>

### 💾 Data Management

<details>
<summary><strong>📊 Static Data Pattern</strong></summary>

Content is managed through TypeScript files with static imports:

```typescript
📄 speakersData.ts     → 🎤 Speaker profiles
📄 sponsorsData.ts     → 💼 Sponsor information
📄 communitiesData.ts  → 🤝 Community partners
```

**Benefits:**

- ✅ Type-safe data structures
- ✅ Build-time validation
- ✅ No external CMS needed
- ✅ Git-based content versioning

</details>

<details>
<summary><strong>🖼️ Image Management</strong></summary>

Images are statically imported for maximum optimization:

```typescript
import SkullSpeaker1 from "@/images/branding/Skull-Speaker-1.svg";
import Speaker1 from "@/images/Speakers/Speaker_1.jpg";
```

**Advantages:**

- ⚡ Automatic Next.js Image optimization
- 🎯 TypeScript path checking
- 📦 Tree-shaking unused images
- 🔒 Type-safe imports

</details>

### 🎨 Styling Architecture

<details>
<summary><strong>🎨 CSS Custom Properties</strong></summary>

Custom color system with CSS variables:

```css
:root {
  --primary-500: #a91a8a; /* 💜 Primary brand color */
  --secondary-500: #f29a18; /* 🧡 Secondary accent */
  --tertiary-500: #056240; /* 💚 Tertiary color */
  --gray-500: #808c99; /* ⚪ Neutral grays */
}
```

**Custom Typography Classes:**

- `.display` - Hero headings (Silkscreen)
- `.heading-h1` to `.heading-h7` - Heading hierarchy
- `.paragraph-*` - Body text variants (Space Grotesk)
- `.emphasis-*` - Emphasized text (Tektur)

</details>

### ⚡ Performance Optimizations

| Strategy                  | Implementation          | Benefit                        |
| ------------------------- | ----------------------- | ------------------------------ |
| 🏗️ **Static Generation**  | SSG for most pages      | Instant page loads             |
| 🔄 **Dynamic Routes**     | `/speaker/[slug]`       | SEO-friendly speaker pages     |
| 🖼️ **Image Optimization** | Next.js Image component | Automatic WebP/AVIF conversion |
| ⚡ **Turbopack**          | Development builds      | 700x faster than Webpack       |
| 📦 **Tree Shaking**       | ES modules              | Smaller bundle sizes           |
| 🌐 **Dynamic Imports**    | Translation files       | Reduced initial load           |

## ✨ Key Features

<table>
<tr>
<td width="50%">

### 🌍 Internationalization

- 🔍 **Auto-detection** - Browser language preferences
- 🌐 **Domain routing** - Separate domains per language
- 🔄 **Fallback system** - Defaults to Spanish (es-MX)
- 📈 **SEO optimized** - Proper hreflang tags

</td>
<td width="50%">

### 🎤 Speaker Management

- 🔗 **Dynamic routes** - `/speaker/[slug]` pages
- 🛡️ **Type-safe data** - Full TypeScript interfaces
- 🖼️ **Optimized images** - Automatic WebP conversion
- 📱 **Responsive design** - Perfect on all devices

### 📡 Live Streaming & Recordings

- 🎥 **YouTube integration** - Embedded live streams
- 📅 **Multi-stage support** - Escenario A & B
- 🔐 **Secure access** - NanoID-based authentication
- 📼 **Archive system** - Post-event recording access

</td>
</tr>
<tr>
<td width="50%">

### 📄 Content Sections

- 🧩 **Modular architecture** - Self-contained sections
- ♻️ **Reusable components** - DRY principle
- 🎯 **Type safety** - End-to-end TypeScript
- 📂 **Route groups** - Clean URL structure

</td>
<td width="50%">

### 🎨 Design System

- 🎨 **Brand consistency** - Custom color palette
- 📱 **Mobile-first** - Responsive breakpoints
- ✨ **GSAP animations** - Smooth interactions
- 🔤 **Custom typography** - Silkscreen, Tektur, Space Grotesk

</td>
</tr>
</table>

## 🚀 Getting Started

### Prerequisites

- **Node.js** 18.x or higher
- **PNPM** (recommended) or npm

### Quick Start

```bash
# Install dependencies
pnpm install

# Start development server with Turbopack
pnpm dev

# Open your browser
# http://localhost:3000
```

### 📜 Available Scripts

| Command             | Description                                | Icon |
| ------------------- | ------------------------------------------ | ---- |
| `pnpm dev`          | 🔥 Start development server with Turbopack |
| `pnpm build`        | 📦 Build for production                    |
| `pnpm start`        | 🚀 Start production server                 |
| `pnpm lint`         | 🔍 Run ESLint                              |
| `pnpm format`       | ✨ Format all files with Prettier          |
| `pnpm format:check` | ✅ Check code formatting                   |
| `pnpm imports:sort` | 🔄 Sort and organize imports               |

### 🛡️ Code Quality

<table>
<tr>
<td width="50%">

**Linting & Formatting**

- ✅ ESLint 9 with Next.js config
- 🎯 Perfectionist plugin for organization
- ✨ Prettier with Tailwind & imports sorting
- 📏 Consistent code style enforced

</td>
<td width="50%">

**Type Safety**

- 🛡️ TypeScript 5 strict mode
- 🔒 Server-only imports
- ✅ Build-time validation
- 🎯 Full type coverage

</td>
</tr>
</table>

## 🚢 Deployment

<div align="center">

### Deployed on Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/your-repo)

</div>

**Platform Features:**

- 📊 **Vercel Analytics** - Built-in performance tracking
- ⚙️ **Edge Config** - Configuration management
- 🌍 **Multi-domain** - Automated i18n domain routing
- ⚡ **Edge Network** - Global CDN distribution

**Environment Support:**

| Environment      | Purpose           | Validation            |
| ---------------- | ----------------- | --------------------- |
| 💻 `development` | Local development | ✅ No redirects       |
| 👀 `preview`     | PR previews       | ✅ Preview domains    |
| 🚀 `production`  | Live site         | ✅ Production domains |

## 🔒 Security

- 🛡️ **Server-only imports** for sensitive data
- ✅ **TypeScript** prevents runtime errors
- 🔍 **Input validation** in middleware
- ⚙️ **Environment checks** for deployment validation

## 🗺️ Roadmap

### 📈 Scalability

- [ ] 💾 CMS integration for content editors
- [ ] 🔄 Incremental Static Regeneration (ISR)
- [ ] 📊 Error tracking & performance monitoring

### 🌍 Internationalization

- [ ] 🌐 Additional language support
- [ ] ↔️ RTL language support
- [ ] 📍 Regional content variations

### ✨ Feature Enhancements

- [ ] 👥 Attendee registration system
- [ ] 📡 Real-time schedule updates
- [ ] 💬 Session feedback & networking tools

---

<div align="center">

### 🎉 Built with ❤️ for JSConf Mexico 2025

**[Website](https://jsconf.mx)** • **[Twitter](https://twitter.com/jsconfmx)** • **[GitHub](https://github.com/jsconfmx)**

</div>
