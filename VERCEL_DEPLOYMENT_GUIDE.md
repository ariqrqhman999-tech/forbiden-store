# Vercel Deployment Guide - Implementation Steps

This guide provides step-by-step instructions to make FORBIDEN App Store Vercel-compatible.

## Quick Start

```bash
# 1. Install dependencies
npm install

# 2. Run locally
npm run dev

# 3. Build for Vercel
npm run build

# 4. Test build output
npm run preview

# 5. Deploy to Vercel
vercel deploy --prod
```

## Configuration Files

### `vercel.json`

**Current (Minimal):**
```json
{
  "version": 2,
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "functions": {
    "api/index.ts": {
      "memory": 1024,
      "maxDuration": 10
    }
  },
  "rewrites": [
    { "source": "/api/:path*", "destination": "/api/index" },
    { "source": "/:path*",     "destination": "/index.html" }
  ]
}
```

**Recommended (Production-Ready):**
```json
{
  "version": 2,
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "installCommand": "npm ci",
  "env": {
    "NODE_ENV": "production"
  },
  "functions": {
    "api/index.ts": {
      "memory": 1024,
      "maxDuration": 60,
      "runtime": "nodejs18.x"
    }
  },
  "rewrites": [
    { "source": "/api/:path*", "destination": "/api/index" },
    { "source": "/:path*", "destination": "/index.html" }
  ],
  "headers": [
    {
      "source": "/src/assets/(.*)",
      "headers": [
        { "key": "Cache-Control", "value": "public, max-age=31536000, immutable" }
      ]
    }
  ],
  "redirects": [
    {
      "source": "/discord",
      "destination": "https://discord.gg/forbiden",
      "permanent": false
    }
  ]
}
```

### Environment Variables

**Create `.env.production`** (add to .gitignore if not already):
```env
# Database (choose one)
DATABASE_URL=postgresql://user:pass@host/dbname
VERCEL_KV_REST_API_URL=https://....vercel.sh
VERCEL_KV_REST_API_TOKEN=...

# Admin Authentication
ADMIN_EMAIL=yanfortej@gmail.com
ADMIN_PASSWORD_HASH=$2b$10$... # Use bcrypt, not plaintext

# Application
APP_URL=https://forbiden-store.vercel.app
DISCORD_INVITE_URL=https://discord.gg/forbiden
SUPPORT_EMAIL=support@forbiden.com
```

**In `vercel.json`, add:**
```json
{
  "env": {
    "DATABASE_URL": "@database_url",
    "ADMIN_PASSWORD_HASH": "@admin_password_hash"
  }
}
```

### package.json

**Add scripts:**
```json
{
  "scripts": {
    "dev": "tsx server.ts",
    "build": "vite build",
    "preview": "npm run build && vite preview",
    "start": "node dist/server.cjs",
    "lint": "tsc --noEmit",
    "type-check": "tsc --noEmit"
  }
}
```

## Step-by-Step Implementation

### Step 1: Set Up Vercel KV (For MVP/Quick Start)

```bash
# 1. Create Vercel account at vercel.com
# 2. Create new project connected to GitHub
# 3. Add Vercel KV storage:
#    - Dashboard → Storage → Create Database → KV
#    - Copy REST API URL and token
# 4. Add environment variables to Vercel:
#    - Settings → Environment Variables
#    - Add VERCEL_KV_REST_API_URL and VERCEL_KV_REST_API_TOKEN
```

### Step 2: Replace Local File Storage

**Remove from code:**
- Delete `store_data.json` from git (already in .gitignore)
- Remove `server/db.ts` file I/O

**Replace with KV storage:**
```typescript
// server/db-kv.ts (new file)
import { createClient } from '@vercel/kv';

const kv = createClient({
  url: process.env.VERCEL_KV_REST_API_URL,
  token: process.env.VERCEL_KV_REST_API_TOKEN,
});

export async function getApps() {
  const apps = await kv.get('apps') || [];
  return apps;
}

export async function saveApp(app) {
  const apps = await getApps();
  const index = apps.findIndex(a => a.id === app.id);
  if (index >= 0) {
    apps[index] = app;
  } else {
    apps.push(app);
  }
  await kv.set('apps', apps);
  return app;
}
```

### Step 3: Fix Frontend Routing

**Replace hash routing with React Router:**

```bash
npm install react-router-dom
```

**Update `src/App.tsx`:**
```tsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<HomePage />} />
        <Route path="/apps" element={<AppsPage />} />
        <Route path="/apps/:slug" element={<AppDetails />} />
        <Route path="/features" element={<FeaturesPage />} />
        <Route path="/about" element={<AboutPage />} />
        <Route path="/contact" element={<ContactPage />} />
        <Route path="/support" element={<SupportPage />} />
        <Route path="/admin" element={<AdminPanel />} />
      </Routes>
    </BrowserRouter>
  );
}
```

**Update navigation:**
```tsx
import { useNavigate } from 'react-router-dom';

function Navbar() {
  const navigate = useNavigate();
  
  return (
    <button onClick={() => navigate(`/apps/${app.slug}`)}>
      View Details
    </button>
  );
}
```

### Step 4: Add Server-Side Authentication

**Create auth middleware:**

```typescript
// server/auth.ts
import bcrypt from 'bcrypt';
import jwt from 'jsonwebtoken';

const JWT_SECRET = process.env.JWT_SECRET || 'dev-secret';

export async function generateToken(email: string) {
  return jwt.sign({ email }, JWT_SECRET, { expiresIn: '24h' });
}

export function verifyToken(token: string) {
  try {
    return jwt.verify(token, JWT_SECRET);
  } catch {
    return null;
  }
}

export async function authenticate(email: string, password: string) {
  const hash = process.env.ADMIN_PASSWORD_HASH;
  if (!hash) {
    console.error('ADMIN_PASSWORD_HASH not set');
    return null;
  }
  
  const valid = await bcrypt.compare(password, hash);
  if (!valid) return null;
  
  return generateToken(email);
}
```

**Add auth middleware to Express:**

```typescript
// server/auth-middleware.ts
import { verifyToken } from './auth';

export function requireAuth(req, res, next) {
  const token = req.headers.authorization?.split(' ')[1];
  if (!token) {
    return res.status(401).json({ success: false, message: 'Unauthorized' });
  }
  
  const decoded = verifyToken(token);
  if (!decoded) {
    return res.status(401).json({ success: false, message: 'Invalid token' });
  }
  
  req.user = decoded;
  next();
}
```

**Protect admin routes:**

```typescript
// server/api.ts
import { requireAuth } from './auth-middleware';

apiRouter.use('/admin', requireAuth);

apiRouter.post('/admin/apps/save', (req, res) => {
  // Now protected - req.user is available
  const result = storeDb.saveApp(req.body);
  res.json(result);
});
```

### Step 5: Fix Download Endpoint

**Change from streaming to redirect:**

```typescript
// server/api.ts
apiRouter.post('/download/:slug', async (req, res) => {
  const app = storeDb.getAppBySlug(req.params.slug);
  
  if (!app) {
    return res.status(404).json({ success: false });
  }
  
  // Return download URL, don't stream
  res.json({
    success: true,
    app: {
      id: app.id,
      name: app.name,
      downloadUrl: app.googleDriveFileId 
        ? `https://drive.google.com/file/d/${app.googleDriveFileId}/export?format=zip`
        : null,
    },
  });
});
```

**Update frontend to handle redirect:**

```tsx
// src/App.tsx
async function handleDownload(app) {
  const res = await fetch(`/api/download/${app.slug}`, {
    method: 'POST',
  });
  
  const data = await res.json();
  if (data.app.downloadUrl) {
    window.open(data.app.downloadUrl, '_blank');
  }
}
```

### Step 6: Remove Hardcoded Credentials

**Before:**
```tsx
// ❌ Bad
if (email === 'yanfortej@gmail.com' && password === 'ARIQrahman_17-11_2010') {
```

**After:**
```tsx
// ✅ Good
async function handleLogin(email, password) {
  const res = await fetch('/api/auth/login', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ email, password }),
  });
  
  const data = await res.json();
  if (data.success) {
    localStorage.setItem('adminToken', data.token);
  }
}
```

---

## Testing on Vercel

### 1. Test Build Locally

```bash
npm run build
npm run preview
```

Visit `http://localhost:4173` and test:
- [ ] All pages load
- [ ] Navigation works
- [ ] Page refresh maintains URL
- [ ] Deep links work (`/apps/drone-portal`)

### 2. Deploy to Preview

```bash
vercel deploy
```

Test at preview URL provided.

### 3. Deploy to Production

```bash
vercel deploy --prod
```

### 4. Run Integration Tests

```bash
# Test all critical endpoints
curl https://forbiden-store.vercel.app/api/health
curl https://forbiden-store.vercel.app/api/apps
curl https://forbiden-store.vercel.app/api/admin/apps \
  -H "Authorization: Bearer YOUR_TOKEN"
```

---

## Troubleshooting

### 404 on API Endpoints
- Check `vercel.json` rewrites are correct
- Ensure `api/index.ts` exists and exports handler
- Check function logs: `vercel logs`

### Data Not Persisting
- Verify KV credentials in environment variables
- Check KV store is initialized in Vercel dashboard
- Test locally with mock data

### Routes Returning 404
- Verify React Router paths match URLs
- Ensure `/:path*` rewrite points to `/index.html`
- Check static file paths in build output

### Download Fails
- Verify Google Drive share link is public
- Check function timeout isn't exceeded (increase to 60s)
- Review function logs for errors

### Authentication Failed
- Verify `JWT_SECRET` env var is set
- Check admin email matches `ADMIN_EMAIL`
- Ensure password hash is correct

---

## Performance Optimization

### 1. Enable Caching

```json
{
  "headers": [
    {
      "source": "/src/assets/(.*)",
      "headers": [
        { "key": "Cache-Control", "value": "public, max-age=31536000, immutable" }
      ]
    },
    {
      "source": "/:path*",
      "headers": [
        { "key": "Cache-Control", "value": "public, max-age=0, must-revalidate" }
      ]
    }
  ]
}
```

### 2. Lazy Load Routes

```tsx
import { lazy, Suspense } from 'react';

const AppsPage = lazy(() => import('./pages/AppsPage'));

<Suspense fallback={<Loading />}>
  <Route path="/apps" element={<AppsPage />} />
</Suspense>
```

### 3. Image Optimization

```tsx
<img src="/src/assets/images/hero.jpg" loading="lazy" />
```

---

## Monitoring

### 1. Set Up Error Tracking

```tsx
import * as Sentry from "@sentry/react";

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
});
```

### 2. Monitor API Performance

Check Vercel dashboard:
- Analytics → Functions
- Execution time
- Error rate
- Memory usage

### 3. Monitor Database Performance

For KV (Redis):
- Check response times
- Monitor storage size
- Set up alerts for quota

---

## Checklist for Production

- [ ] All 8 issues addressed
- [ ] Data persistence implemented
- [ ] Routing converted to standard URLs
- [ ] Downloads return URLs (no streaming)
- [ ] Authentication working server-side
- [ ] All credentials removed from source
- [ ] Environment variables configured
- [ ] Build passes without warnings
- [ ] All routes tested on preview
- [ ] Performance acceptable (< 2s load time)
- [ ] Error tracking enabled
- [ ] Monitoring configured
- [ ] Backup strategy in place
- [ ] Disaster recovery plan documented

---

## Support

For issues:
1. Check Vercel logs: `vercel logs --tail`
2. Review this guide again
3. Check VERCEL_COMPATIBILITY_REPORT.md for detailed explanations
4. Contact Vercel support: vercel.com/support

---

**Last Updated:** August 26, 2026  
**Next Review:** After Phase 1 implementation
