# Kalidass Portfolio Website

A modern, responsive personal portfolio website showcasing skills, experience, projects, and achievements. Built with React, TypeScript, Tailwind CSS, and Vite for optimal performance.

## Overview

This is a full-stack portfolio application featuring:
- Responsive design optimized for all devices
- Smooth scroll navigation and animations
- Professional sections: Home, About, Experience, Skills, Projects, Education, Achievements, Contact
- Resume download functionality
- Social media integration
- Modern dark theme with blue accent colors
- Intersection Observer API for scroll animations

## Tech Stack

- **Frontend Framework**: React 18.3.1
- **Language**: TypeScript 5.5.3
- **Styling**: Tailwind CSS 3.4.1
- **Icons**: Lucide React 0.344.0
- **Build Tool**: Vite 5.4.2
- **Backend/Database**: Supabase (configured, optional for future features)

## Project Structure

```
├── src/
│   ├── App.tsx              # Main portfolio component with all sections
│   ├── main.tsx             # React entry point
│   ├── index.css            # Tailwind and custom styles
│   └── vite-env.d.ts        # Vite environment types
├── public/
│   ├── logo.webp            # Brand logo
│   └── _kalidass_resume.pdf # Resume file
├── dist/                    # Production build output
├── config files             # vite.config.ts, tailwind.config.js, tsconfig.json
├── package.json             # Dependencies and scripts
├── .env                     # Environment variables (Supabase)
└── README.md                # This file
```

## Installation & Setup

### Prerequisites
- Node.js 18+
- npm or yarn package manager
- Git (for version control)

### Step 1: Clone/Extract Project
```bash
# If from ZIP file, extract to desired directory
unzip Kalidass_Portfolio_complete_source.zip
cd kalidass-portfolio
```

### Step 2: Install Dependencies
```bash
npm install
```

### Step 3: Environment Variables
The `.env` file is pre-configured with Supabase credentials:
```
VITE_SUPABASE_URL=https://0ec90b57d6e95fcbda19832f.supabase.co
VITE_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

No additional setup needed for basic functionality.

## Running the Project

### Development Server
Start the local development server with hot module replacement:
```bash
npm run dev
```
Navigate to `http://localhost:5173` in your browser.

### Production Build
Create an optimized production build:
```bash
npm run build
```
Output files will be in the `dist/` directory.

### Preview Production Build
Test the production build locally:
```bash
npm run preview
```

### Type Checking
Verify TypeScript types without compiling:
```bash
npm run typecheck
```

### Linting
Check code quality and style:
```bash
npm run lint
```

## Features

### Responsive Navigation
- Fixed header with smooth scroll detection
- Mobile hamburger menu with smooth transitions
- Active section highlighting
- Scroll-to-top button on large screens

### Portfolio Sections

**Home**
- Large hero section with gradient text
- Call-to-action buttons for projects and resume

**About**
- Personal introduction and background
- Career focus and aspirations

**Experience**
- Elysium Technologies - Web Development internship
- HikeHealth GS Private Limited - Software Development internship

**Skills**
- Technical Skills: HTML5, CSS3, JavaScript, React, Git, SQL, DBMS, UI/UX
- Soft Skills: Problem Solving, Teamwork, Communication, Time Management, etc.

**Projects**
- AI Chat Bot (HTML, CSS, JavaScript)
- React Snake Game (React, JavaScript, CSS)
- Links to GitHub repositories

**Education**
- BE in Computer Science Engineering from PSN College
- Higher Secondary Education from Thiyagaraja School

**Achievements**
- Technical Symposium participation
- Sports Competition winner
- Online certifications

**Contact**
- Email contact
- GitHub profile link
- LinkedIn profile link
- Resume download button

## Customization

### Update Personal Information
Edit `/src/App.tsx` to update:
- Name and title (lines 163-167)
- Bio and descriptions (lines 169-204)
- Experience details (lines 218-236)
- Skills (lines 252, 266)
- Projects (lines 290-331)
- Education (lines 348-371)
- Achievements (lines 387-406)
- Contact information (lines 419-446)

### Modify Styling
- **Colors**: Edit Tailwind classes in components (blue-600, slate-900, etc.)
- **Fonts**: Configure in `src/index.css` (currently Inter font)
- **Layout**: Adjust max-width (max-w-5xl, max-w-6xl) and spacing values

### Replace Assets
- Update logo: Replace `/public/logo.webp`
- Update resume: Replace `/public/_kalidass_resume.pdf`

### Dark Mode Toggle (Optional Future Enhancement)
The site uses a fixed dark theme. To add dark/light mode:
1. Install `next-themes` or create custom context
2. Update Tailwind config for dark mode
3. Add toggle button to navigation

## Deployment

### Deploy to Netlify
1. Push code to GitHub repository
2. Go to [netlify.com](https://netlify.com)
3. Click "Add new site" → "Import an existing project"
4. Select your GitHub repository
5. Build command: `npm run build`
6. Publish directory: `dist`
7. Click Deploy

For custom domain, configure DNS settings in Netlify dashboard.

### Deploy to Vercel
1. Push code to GitHub
2. Go to [vercel.com](https://vercel.com)
3. Click "New Project" and import your repository
4. Vercel auto-detects Vite configuration
5. Click Deploy

### Deploy to GitHub Pages
1. Update `vite.config.ts` with base path (if needed)
2. Build: `npm run build`
3. Deploy `dist/` folder to GitHub Pages

## Performance Optimization

### Already Implemented
- Code splitting via Vite
- Lazy loading of images
- CSS purging with Tailwind
- Optimized bundle size (~52KB gzipped JS)
- Intersection Observer for scroll animations

### Further Optimization Options
- Image optimization: Replace large images with optimized WebP
- Lazy code splitting: Split large components
- Analytics: Add Google Analytics or Mixpanel
- SEO: Add meta tags and structured data

## Browser Support

- Chrome/Edge: Latest 2 versions
- Firefox: Latest 2 versions
- Safari: Latest 2 versions
- Mobile browsers: iOS Safari 12+, Chrome Android

## Troubleshooting

### Port 5173 already in use
```bash
# Use different port
npm run dev -- --port 3000
```

### Tailwind styles not appearing
1. Check `tailwind.config.js` content paths are correct
2. Restart dev server
3. Clear browser cache (Ctrl+Shift+Delete)

### Environment variables not loading
1. Ensure `.env` file exists in root directory
2. Variables must start with `VITE_` for Vite
3. Restart dev server after .env changes

### Resume PDF download not working
1. Check `/public/_kalidass_resume.pdf` exists
2. Verify file path matches in `App.tsx` line 77

## Development Workflow

### Git Workflow
```bash
git add .
git commit -m "Feature: Add portfolio section"
git push origin main
```

### Code Quality
```bash
# Type check
npm run typecheck

# Lint
npm run lint

# Format (optional - add Prettier)
npx prettier --write src/
```

## Scripts Reference

| Script | Purpose |
|--------|---------|
| `npm run dev` | Start development server |
| `npm run build` | Create production build |
| `npm run preview` | Preview production build |
| `npm run typecheck` | Check TypeScript types |
| `npm run lint` | Run ESLint |

## Supabase Integration (Ready for Future Features)

The project is pre-configured with Supabase credentials for potential future features:
- User authentication
- Contact form submissions
- Message/comment storage
- Analytics tracking

To use Supabase:
1. Credentials are in `.env`
2. Install: `npm install @supabase/supabase-js` (already installed)
3. Create client in your component:
   ```typescript
   import { createClient } from '@supabase/supabase-js';
   const supabase = createClient(url, anonKey);
   ```

## Common Customizations

### Change Brand Colors
Replace all `blue-600`, `blue-400` classes with your color:
```bash
# Find and replace in src/App.tsx
blue-600 → your-color-600
blue-400 → your-color-400
```

### Add New Section
1. Add new id section: `<section id="newsection">`
2. Add to navItems array in App.tsx
3. Style with existing Tailwind classes
4. Add fade-in-section class for animations

### Modify Animations
Edit `/src/index.css`:
- `.fade-in-section` for scroll animations
- `animate-gradient` for text effects
- `animate-bounce-slow` for button effects
- Customize keyframes duration and effects

## License

This portfolio is personal and proprietary. Feel free to customize for your own use.

## Contact

- Email: kaliganesh57@gmail.com
- GitHub: [@kaliganesan](https://github.com/kaliganesan)
- LinkedIn: [Kalidass](https://www.linkedin.com/in/kali-dass-338424280)

## Support

For issues or questions:
1. Check the Troubleshooting section above
2. Review Vite documentation: https://vitejs.dev
3. Check React documentation: https://react.dev
4. Tailwind CSS docs: https://tailwindcss.com

---

**Last Updated**: 2026
**Version**: 1.0.0
