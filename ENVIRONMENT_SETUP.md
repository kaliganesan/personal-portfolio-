# Environment Setup Guide

Complete guide for setting up the Kalidass Portfolio development environment.

## Prerequisites

Before you begin, ensure you have the following installed:

### Required Software
- **Node.js 18+**: Download from [nodejs.org](https://nodejs.org/)
- **npm**: Comes with Node.js
- **Git**: Download from [git-scm.com](https://git-scm.com/)
- **Code Editor**: Visual Studio Code, WebStorm, or any editor supporting TypeScript

### Verify Installation
```bash
# Check Node.js version
node --version

# Check npm version
npm --version

# Check Git version
git --version
```

All should display version numbers without errors.

## Initial Setup (First Time)

### 1. Extract Project Files
If you received this as a ZIP file:
```bash
unzip Kalidass_Portfolio_complete_source.zip
cd kalidass-portfolio
```

### 2. Install Dependencies
```bash
npm install
```

This installs all packages listed in `package.json`:
- React 18.3.1
- TypeScript 5.5.3
- Tailwind CSS 3.4.1
- Vite 5.4.2
- Lucide React 0.344.0
- ESLint and other dev tools

**Installation takes 2-5 minutes depending on internet speed.**

### 3. Verify Installation
```bash
npm run typecheck
```

Should complete without errors.

## Environment Variables

### Current Configuration
The `.env` file is already configured:

```env
VITE_SUPABASE_URL=https://0ec90b57d6e95fcbda19832f.supabase.co
VITE_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

These are **public credentials** used only for client-side authentication. They are safe to commit to version control.

### If You Need to Change Variables

1. Open `.env` file in any text editor
2. Update the values:
   ```env
   VITE_SUPABASE_URL=your-new-url
   VITE_SUPABASE_ANON_KEY=your-new-key
   ```
3. Save file
4. Restart development server: `npm run dev`

### Vite Environment Variable Rules
- Variables must start with `VITE_` to be accessible in the app
- Access them as: `import.meta.env.VITE_SUPABASE_URL`
- Changes require server restart to take effect

## Development Server

### Start Development Mode
```bash
npm run dev
```

**Output will show:**
```
VITE v5.4.8 dev server running at:

> Local:   http://localhost:5173/
> press h to show help
```

### Using the Dev Server
- Open browser to `http://localhost:5173/`
- Changes to files are instantly reflected (Hot Module Replacement)
- Error messages appear in terminal and browser console
- Press `h` in terminal for help options

### Stopping the Server
- Press `Ctrl+C` in terminal

### Using Different Port
If port 5173 is in use:
```bash
npm run dev -- --port 3000
```

## Building for Production

### Create Production Build
```bash
npm run build
```

**Output:**
- Creates `/dist` folder with optimized files
- Generates HTML, CSS, and JavaScript bundles
- Files are minified and optimized
- Takes 5-10 seconds

### Preview Production Build
```bash
npm run preview
```

Shows what users will see in production. Press `Ctrl+C` to stop.

## Git Setup

### Initialize Git (First Time Only)
```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

### Basic Git Workflow
```bash
# Check status
git status

# Stage changes
git add .

# Commit changes
git commit -m "Describe your changes"

# View history
git log

# Push to remote
git push origin main
```

## IDE/Editor Setup

### Recommended: Visual Studio Code

#### Extensions to Install
1. **ES7+ React/Redux/React-Native snippets**
   - ID: dsznajder.es7-react-js-snippets

2. **TypeScript Vue Plugin (Volar)**
   - ID: Vue.volar

3. **Tailwind CSS IntelliSense**
   - ID: bradlc.vscode-tailwindcss

4. **ESLint**
   - ID: dbaeumer.vscode-eslint

5. **Prettier**
   - ID: esbenp.prettier-vscode

#### Settings (Optional)
Create `.vscode/settings.json`:
```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "[typescript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  }
}
```

### WebStorm / IntelliJ IDEA
1. Open project folder
2. Settings → Languages & Frameworks → TypeScript → React
3. Enable TypeScript support
4. Enable ESLint

## Dependency Management

### View Installed Packages
```bash
npm list
```

### Check for Outdated Packages
```bash
npm outdated
```

### Update Packages
```bash
# Update all to latest versions (use carefully)
npm update

# Update specific package
npm install package-name@latest

# Install new package
npm install package-name

# Install as dev dependency
npm install --save-dev package-name
```

### Important: Do Not Manually Edit node_modules
The `node_modules/` folder is auto-generated. Don't edit or commit it.

## TypeScript Setup

### TypeScript Configuration
Configuration files:
- `tsconfig.json` - Root TypeScript config
- `tsconfig.app.json` - App-specific config
- `tsconfig.node.json` - Node/build config

### Type Checking
```bash
# Check for type errors
npm run typecheck

# Watch mode (auto-recheck on file changes)
npx tsc --noEmit --watch
```

### No Type Errors?
If TypeScript shows errors that shouldn't exist:
1. Restart VS Code
2. Clear TypeScript cache: `rm -rf node_modules/.vite`
3. Restart dev server

## Code Quality

### ESLint (Linting)
```bash
# Check for linting issues
npm run lint

# Fix auto-fixable issues
npx eslint . --fix
```

### Add Prettier (Optional)
```bash
npm install --save-dev prettier
echo '{}' > .prettierrc
npx prettier --write .
```

## Supabase Setup (Optional - For Future Features)

The project includes Supabase integration for potential future features.

### Current Status
- **Configured**: API credentials in `.env`
- **Ready to use**: `@supabase/supabase-js` already installed

### To Enable Authentication
1. Create Supabase account: [supabase.com](https://supabase.com)
2. Go to project → Authentication → Providers
3. Enable Email/Password
4. Create test users in Authentication tab

### Example: Add Login Page
```typescript
import { createClient } from '@supabase/supabase-js';

const supabase = createClient(
  import.meta.env.VITE_SUPABASE_URL,
  import.meta.env.VITE_SUPABASE_ANON_KEY
);

// Sign up
await supabase.auth.signUp({ email, password });

// Sign in
await supabase.auth.signInWithPassword({ email, password });

// Sign out
await supabase.auth.signOut();
```

## Troubleshooting

### Issue: Port 5173 Already in Use
```bash
# Kill process on macOS/Linux
lsof -i :5173
kill -9 <PID>

# Or use different port
npm run dev -- --port 3000
```

### Issue: Dependencies Not Installing
```bash
# Clear npm cache
npm cache clean --force

# Delete node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

### Issue: Tailwind Styles Not Appearing
1. Verify `tailwind.config.js` has correct content paths
2. Clear browser cache (Ctrl+Shift+Delete)
3. Restart dev server
4. Check browser console for CSS errors

### Issue: TypeScript Errors in IDE
- Restart IDE
- Check Node version: `node --version` (should be 18+)
- Update TypeScript: `npm install typescript@latest --save-dev`

### Issue: Changes Not Appearing
- Hard refresh browser: `Ctrl+Shift+R` (Chrome) or `Cmd+Shift+R` (Mac)
- Check dev server terminal for errors
- Look at browser console for JavaScript errors

## Performance Checks

### Check Bundle Size
```bash
npm run build
```

Look for output:
```
dist/index.html                  1.57 kB
dist/assets/index-*.css         20.15 kB (gzip: 4.15 kB)
dist/assets/index-*.js         168.70 kB (gzip: 51.72 kB)
```

### Analyze Bundle
```bash
npm install --save-dev rollup-plugin-visualizer
# Add to vite.config.ts visualizer() plugin
npm run build
# Opens visualization in browser
```

## Common Commands Quick Reference

| Command | Purpose |
|---------|---------|
| `npm install` | Install all dependencies |
| `npm run dev` | Start development server |
| `npm run build` | Create production build |
| `npm run preview` | Preview production build |
| `npm run typecheck` | Check TypeScript types |
| `npm run lint` | Run ESLint |
| `npm update` | Update all packages |
| `npm list` | Show installed packages |

## Security Best Practices

### Protect Sensitive Data
- **Public keys** (like `VITE_SUPABASE_ANON_KEY`) are safe to commit
- **Secret keys** should NEVER be in `.env` file that's committed
- For secrets, use `.env.local` (add to `.gitignore`)

### Git Security
```bash
# Don't commit node_modules
# .gitignore already includes it

# Don't commit .env.local
# Only .env with public data
```

### Before Deploying
1. Verify no secrets in code
2. Run `npm run build` successfully
3. Test production build: `npm run preview`
4. Check for console errors/warnings

## Next Steps

1. **Read the main README.md** for project overview
2. **Start dev server**: `npm run dev`
3. **Open editor** and explore `/src/App.tsx`
4. **Make a small change** and see hot reload
5. **Review sections** in App.tsx to understand structure
6. **Customize** personal information
7. **Deploy** using Netlify or Vercel

## Getting Help

### Documentation Links
- Vite: https://vitejs.dev/guide/
- React: https://react.dev
- TypeScript: https://www.typescriptlang.org/docs/
- Tailwind CSS: https://tailwindcss.com/docs
- Supabase: https://supabase.com/docs

### Common Issues
1. Check terminal output for error messages
2. Check browser console (F12 → Console tab)
3. Search error message on Google or Stack Overflow
4. Review the Troubleshooting section above

---

**Happy coding!** If you have any questions, refer to the main README.md or the documentation links above.
