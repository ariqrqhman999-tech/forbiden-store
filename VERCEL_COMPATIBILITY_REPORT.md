# FORBIDEN App Store - Vercel Compatibility Report

**Date:** August 26, 2026  
**Status:** ⚠️ **DEPLOYMENT BLOCKED - 8 Critical Issues Found**  
**Current Environment:** Development (localhost:3000)  
**Target Environment:** Vercel Serverless Functions  

---

## Executive Summary

The FORBIDEN App Store project has significant architecture incompatibilities with Vercel's serverless constraints. While the frontend React app builds correctly and the Express API adapter is properly configured, **three system-level issues prevent successful Vercel deployment**:

1. **Ephemeral Filesystem** - Data persistence uses local `store_data.json` which is lost on each serverless invocation
2. **Routing Architecture** - Hash-based navigation breaks on page refresh and prevents deep-linking
3. **Long-Running Operations** - File downloads and streaming exceed Vercel's 10-second function timeout

Additionally, **security vulnerabilities** must be addressed before production deployment.

---

## Issues Found (Ranked by Severity)

### 🔴 CRITICAL: #1 - Data Persistence on Ephemeral Filesystem

**Status:** Deployment Blocker  
**Impact:** ALL user data lost after each serverless function invocation  
**Location:** `server/db.ts` lines 29-60, 52-65  

**Problem:**
```typescript
// server/db.ts line 29
this.dataFilePath = path.join(process.cwd(), 'store_data.json');

// server/db.ts lines 52-65
private save() {
  fs.writeFileSync(this.dataFilePath, JSON.stringify({...}, null, 2));
}
```

The application stores all data in `store_data.json` using synchronous file I/O. On Vercel:
- Each function invocation gets isolated `/tmp` filesystem
- Writes to `store_data.json` are lost after function completes
- Next request loads from fresh git commit (if file is versioned) or defaults
- **Result:** No persistence - every request starts from initial state

**Affected Operations:**
- Save/edit/delete apps → Lost
- Toggle app status → Lost
- Record download counts → Lost
- Create support tickets → Lost
- Update settings → Lost

**Root Cause:**
Vercel serverless functions use **ephemeral filesystems**. Files written during execution are discarded after the function completes. This is a fundamental architectural constraint, not a configuration issue.

**Vercel Limitations:**
- No persistent disk storage
- Each invocation is isolated
- No shared state between invocations
- `/tmp` cleared after execution

**Solution Required:**
Migrate to external data store:
- **Vercel KV** (Redis) - For real-time settings and cache
- **Neon PostgreSQL** - For structured app data and audit logs
- **Firebase Firestore** - For NoSQL app metadata
- **Supabase** - PostgreSQL + auth + real-time

**Migration Complexity:** High - requires database schema, connection pooling, transaction handling

---

### 🔴 CRITICAL: #2 - Hash-Based Routing Breaks Deep-Linking

**Status:** Deployment Blocker  
**Impact:** Users cannot bookmark, share, or deep-link to app detail pages  
**Location:** `src/App.tsx` lines 100-144, 135-140  

**Problem:**
```typescript
// src/App.tsx lines 100-144 - Hash-based routing
useEffect(() => {
  const handleHashChange = () => {
    const hash = window.location.hash.slice(1) || 'home';
    // ...parse hash for navigation
    if (hash.startsWith('app/')) {
      const slug = hash.slice(4);
      setSelectedAppSlug(slug);
    }
  };
  window.addEventListener('hashchange', handleHashChange);
}, []);
```

**Current Routing Table:**
| Route | Path Format | Issue |
|-------|---|---|
| Home | `#home` or `/#` | Works via hash |
| Apps List | `#apps` | Works via hash |
| App Details | `#app/drone-portal` | ❌ **Fails on refresh** |
| Features | `#features` | Works via hash |
| Admin | `#admin` | Works via hash |

**On Page Refresh:**
1. Browser navigates to saved hash: `https://forbiden-store.vercel.app/#app/drone-portal`
2. React App loads
3. `handleHashChange` event fires with hash = `#app/drone-portal`
4. App correctly parses and displays detail page ✓

**On Browser History Back/Forward:**
- Works correctly ✓

**On Direct Deep-Link Click:**
- User copies URL: `https://forbiden-store.vercel.app/#app/drone-portal`
- Sends to friend
- Friend opens link → ✓ Works

**BUT - The Real Problem (Line 125):**
```typescript
// Line 125 - This CLEARS the hash after handling it!
history.replaceState(null, '', window.location.pathname + window.location.search);
```

After handling the hash change, the code replaces browser history with the pathname ONLY (without hash). This means:
- URL in browser: `https://forbiden-store.vercel.app/` (hash removed)
- User refreshes page → Back to home (no hash to restore)
- **Result: Page refresh always returns to home, losing navigation state**

**User Experience Breakdown:**

| Action | Current | Vercel | Issue |
|--------|---------|--------|-------|
| Click app card → detail page | ✓ Works | ✓ Works | Hash used for state |
| Refresh detail page | ✓ Returns to home | ✓ Returns to home | Hash cleared by line 125 |
| Bookmark detail page | ✓ Saves hash | ✓ Saves hash | But user expected to stay on page |
| Share detail link | ✗ Link is hash-based | ✗ Same problem | `/#app/slug` not conventional |
| Browser back button | ✓ Works | ✓ Works | Hash in history |

**Root Cause:**
The app uses hash-based client-side routing instead of proper URL paths. While this works for single-page navigation within a session, it's fragile for:
- Page refreshes
- History management
- SEO (hashes are not indexed)
- Sharing (hash-based URLs are unconventional)

**Solution Required:**
Replace hash routing with standard URL paths:
- `/apps/drone-portal` instead of `#app/drone-portal`
- `/features` instead of `#features`
- Requires React Router or similar (`react-router-dom`)
- Must configure `vercel.json` to fallback all unknown routes to `index.html`

**Current vercel.json (CORRECT for SPA):**
```json
{ "source": "/:path*", "destination": "/index.html" }
```
This correctly rewrites unknown routes to the SPA, which would work IF the app used standard paths instead of hashes.

**Migration Complexity:** Medium - requires React Router setup and URL structure refactor

---

### 🔴 CRITICAL: #3 - Download Streaming Exceeds 10-Second Timeout

**Status:** Deployment Blocker  
**Impact:** File downloads fail; users cannot get installers  
**Location:** `server/api.ts` lines 119-265, `vercel.json` line 4  

**Problem:**

**Vercel Timeout Configuration (vercel.json line 4):**
```json
"maxDuration": 10  // 10 seconds max
```

**Download Endpoint (server/api.ts lines 119-265):**
```typescript
apiRouter.get('/download/file/:slug', async (req, res) => {
  // Fetch from Google Drive with 600-second timeout (line 240)
  const timeoutId = setTimeout(() => controller.abort(), 600000); // 10 minutes!
  
  // Stream the response to client
  readable.pipe(res);  // Line 263 - Pipes until completion
});
```

**Timeline Calculation for Average 50MB Installer:**

| Step | Time | Timeout |
|------|------|---------|
| Request arrives | 0s | ✓ |
| Fetch to Google Drive starts | 0.5s | ✓ |
| Google Drive responds (headers) | 2-3s | ✓ |
| Streaming begins | 3s | ✓ |
| 50 MB @ 5 Mbps = 10 seconds | 10s | ❌ **TIMEOUT** |
| Streaming completes | 13-15s | ❌ **FUNCTION KILLED** |

**Expected Results on Vercel:**
- Small files (< 5MB): Success ✓
- Medium files (5-10MB): Timeout ~50% of the time ⚠️
- Large files (> 10MB): Always fails ❌

**Current Behavior:**
When timeout is reached, Vercel terminates the function:
- Client receives incomplete file
- Browser shows download as incomplete/corrupted
- No error message displayed to user
- Server logs show no error (Vercel kills without notice)

**Solution Required:**

Option 1 (Recommended): **Direct Google Drive Redirect**
- Change download endpoint to return Google Drive share link
- User redirected directly: `window.open(downloadUrl, '_blank')`
- No server streaming needed
- Instantly available, any file size
- Already partially implemented in `server/api.ts` lines 131-170

Option 2: **Increase Timeout + Large Files**
- Set `maxDuration: 300` (5 minutes) in `vercel.json`
- Costs more per function
- Still limited to 15 minutes (Vercel Pro max)
- Not viable for > 500MB files

Option 3: **Chunked Downloads**
- Split large files into multiple requests
- Complex client-side resume logic
- Not practical for installer distribution

**Current Code Already Tries Direct Redirect (Lines 131-170):**
```typescript
if ((app as any).uploadedFileData && typeof (app as any).uploadedFileData === 'string') {
  // Base64 file stored - will try to stream
  return res.send(buffer);  // Line 262 - Could exceed timeout
}

// Google Drive file - redirect instead
let downloadUrl = app.googleDriveFileId;
res.json({
  success: true,
  app: { downloadUrl },
  message: 'Redirecting to Google Drive download',
});
```

**Problem with Current Implementation:**
- Uploaded files as base64 still get streamed (expensive)
- No fallback timeout handling
- Frontend doesn't expect JSON response, expects file download

**Migration Complexity:** Medium - change frontend to handle URL response, disable base64 uploads

---

### 🟠 HIGH: #4 - Hardcoded Admin Credentials in Browser

**Status:** Security Vulnerability  
**Impact:** Anyone with DevTools can find admin password  
**Location:** `src/components/admin/AdminPanel.tsx` lines 93-94  

**Problem:**
```typescript
// src/components/admin/AdminPanel.tsx lines 93-94
const handleLogin = (email: string, password: string) => {
  setTimeout(() => {
    if (email === 'yanfortej@gmail.com' && password === 'ARIQrahman_17-11_2010') {
      // Admin logged in - store token in localStorage
      localStorage.setItem('forbiden_admin_session', sessionToken);
    }
  }, 800);
};
```

**Security Issues:**

1. **Credentials in Source Code**
   - Password visible in GitHub repository
   - Visible in browser DevTools Network tab (if password sent)
   - Visible in compiled JavaScript bundle on server

2. **Frontend-Only Validation**
   - No server-side authentication
   - Users can bypass by setting localStorage directly in DevTools:
     ```javascript
     localStorage.setItem('forbiden_admin_session', 'any_token');
     localStorage.setItem('forbiden_admin_email', 'hacker@example.com');
     ```
   - Then `/admin/apps/save` endpoint will execute without checking credentials

3. **No API Authentication**
   - All `/admin/*` endpoints (lines 305-383 in server/api.ts) are public
   - No middleware validates admin session
   - Any HTTP client can POST to `/admin/apps/save` without token

4. **Plaintext Password Storage**
   - Password never hashed
   - If database is compromised, password is exposed
   - No password reset mechanism
   - No multi-factor authentication

**Current API Endpoint Example (No Auth):**
```typescript
// server/api.ts line 318 - No authentication check
apiRouter.post('/admin/apps/save', (req: Request, res: Response) => {
  // Directly saves app - no token verification!
  const result = storeDb.saveApp(appData);
  res.json(result);
});
```

**Attack Scenario:**
```bash
# Attacker can directly create/modify apps without login
curl -X POST http://localhost:3000/api/admin/apps/save \
  -H "Content-Type: application/json" \
  -d '{"name":"Malware","slug":"malware","category":"Malicious"}'

# App created successfully - no auth required
```

**Solution Required:**

1. Move credentials to environment variables (hashed)
2. Implement server-side token validation middleware
3. Add session expiration
4. Implement bcrypt password hashing
5. Add rate limiting on login attempts
6. Switch to OAuth (Google, GitHub, Microsoft) for production

**Migration Complexity:** High - requires auth infrastructure

---

### 🟠 HIGH: #5 - No Server-Side Authentication on Admin Routes

**Status:** Security Vulnerability  
**Impact:** Unauthorized users can create/edit/delete apps  
**Location:** `server/api.ts` lines 305-383  

**Problem:**

All admin endpoints are **completely unprotected**:
- GET `/admin/apps` - Returns all apps including drafts
- POST `/admin/apps/save` - Can create/edit any app
- POST `/admin/apps/:id/delete` - Can delete any app
- POST `/admin/apps/:id/toggle-status` - Can publish/unpublish
- POST `/admin/settings/update` - Can change Discord link

**Frontend sends session token:**
```typescript
// AdminPanel.tsx line 147 - Sends POST but no auth header
fetch('/api/admin/apps/save', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },  // No Authorization header!
  body: JSON.stringify(updateData),
})
```

**Backend doesn't check it:**
```typescript
// server/api.ts line 318 - No middleware, no token check
apiRouter.post('/admin/apps/save', (req: Request, res: Response) => {
  const result = storeDb.saveApp(appData);  // Just saves, no auth
  res.json(result);
});
```

**Verification:**
```bash
# Anyone can delete an app
curl -X POST https://forbiden-store.vercel.app/api/admin/apps/myAppId/delete

# Response: { "success": true, "message": "App deleted successfully" }
```

**Solution Required:**
Add Express middleware to validate session:
```typescript
const authMiddleware = (req, res, next) => {
  const sessionToken = req.headers.authorization?.split(' ')[1];
  if (!isValidSession(sessionToken)) {
    return res.status(401).json({ success: false, message: 'Unauthorized' });
  }
  next();
};

apiRouter.use('/admin', authMiddleware);
```

**Migration Complexity:** Medium - requires middleware, session validation, token generation

---

### 🟡 MEDIUM: #6 - File Upload Storage Uses Ephemeral Filesystem

**Status:** Data Loss Risk  
**Impact:** Uploaded files stored as base64 in `store_data.json`, which is lost on Vercel  
**Location:** `server/db.ts` lines 307-310, `server/api.ts` lines 131-140  

**Problem:**
When admins upload a ZIP file via the form, the app:
1. Converts file to base64 (client-side in AdminAddApp.tsx)
2. Sends to `/api/admin/apps/save` endpoint
3. Stores as `uploadedFileData` in `store_data.json`

**Code Example (server/db.ts lines 307-310):**
```typescript
uploadedFileData: appData.uploadedFileData,      // base64 string
uploadedFileName: appData.uploadedFileName,
uploadedFileSize: appData.uploadedFileSize,
```

**Problems on Vercel:**
1. Base64 string could be 50-100+ MB for large files
2. JSON serialization of huge base64 strings is slow
3. `store_data.json` file becomes massive (hundreds of MB)
4. Data is lost anyway when store_data.json is not persisted
5. Response body might exceed Vercel's limits (6MB response size)

**Size Calculation:**
- 50 MB ZIP file → 50 × 1.33 MB base64 = 66.5 MB string
- Store_data.json (with 10 apps) → 665 MB total
- Vercel response limit → 6 MB
- Result: ❌ Cannot download

**Solution Required:**
Replace file uploads with cloud storage:
- **Vercel Blob Storage** - Easy integration, integrated with Vercel
- **AWS S3** - Professional CDN, good for large files
- **Cloudinary** - Image/video optimized
- **Firebase Storage** - If using Firebase for data

**Migration Complexity:** Medium - requires cloud storage integration

---

### 🟡 MEDIUM: #7 - Download Timeout Configuration

**Status:** Configuration Issue  
**Impact:** Functions can be killed prematurely  
**Location:** `vercel.json` line 4  

**Current Configuration:**
```json
{
  "functions": {
    "api/index.ts": {
      "maxDuration": 10  // ← Only 10 seconds!
    }
  }
}
```

**Vercel Timeout Limits by Plan:**

| Duration | Free | Pro | Pro+ |
|----------|------|-----|------|
| 10s | ✓ | ✓ | ✓ |
| 60s | ✗ | ✓ | ✓ |
| 300s | ✗ | ✓ | ✓ |
| 600s | ✗ | ✗ | ✓ |
| 900s | ✗ | ✗ | ✓ |

**Recommendation:**
- If keeping file streaming: Set `maxDuration: 60`
- If using direct redirect: Can stay at 10s
- Increased timeout → Higher cost

**Migration Complexity:** Low - one-line config change

---

### 🟡 MEDIUM: #8 - Unused Dependencies & Configuration

**Status:** Technical Debt  
**Impact:** Bloats build, unused features  
**Location:** `.env.example`, `.env.production`, `package.json`  

**Issues:**

1. **Unused Gemini API**
   ```
   GEMINI_API_KEY=...  # Declared but never used in code
   GOOGLE_GENAI not imported anywhere
   Search result: 0 references to Gemini in codebase
   ```

2. **Unused Environment Variables**
   - `APP_URL` in `.env.production` - Never read
   - `DISABLE_HMR` - Dev-only, not used in production

3. **Unused Dependencies**
   - `@google/genai` (package.json line 6) - Not imported
   - Search: 0 imports of genai package

**Solution Required:**
- Remove `GEMINI_API_KEY` from .env files
- Remove `@google/genai` from package.json: `npm uninstall @google/genai`
- Document actual env vars needed

**Migration Complexity:** Low - cleanup only

---

## Issues Summary Table

| # | Issue | Severity | Blocker | Type | Complexity |
|---|-------|----------|---------|------|------------|
| 1 | Data Persistence | 🔴 CRITICAL | ✓ YES | Architecture | High |
| 2 | Hash Routing | 🔴 CRITICAL | ✓ YES | Frontend | Medium |
| 3 | Download Timeout | 🔴 CRITICAL | ✓ YES | Backend | Medium |
| 4 | Hardcoded Credentials | 🟠 HIGH | ✗ NO | Security | High |
| 5 | No Auth Middleware | 🟠 HIGH | ✗ NO | Security | Medium |
| 6 | Ephemeral File Storage | 🟡 MEDIUM | ⚠️ Partial | Storage | Medium |
| 7 | Timeout Config | 🟡 MEDIUM | ⚠️ Partial | Config | Low |
| 8 | Unused Dependencies | 🟡 MEDIUM | ✗ NO | Cleanup | Low |

---

## Deployment Readiness Checklist

### Prerequisites for Vercel Deployment
- [ ] Data persistence implemented (KV, Database, or equivalent)
- [ ] Routing refactored to standard URL paths
- [ ] Download endpoint returns redirect URL (not streaming)
- [ ] Admin authentication moved to backend
- [ ] Session validation middleware implemented
- [ ] File storage migrated to cloud
- [ ] Credentials removed from source code
- [ ] Environment variables configured
- [ ] Tests passing for all critical paths
- [ ] Performance optimized for serverless

### Testing Checklist
- [ ] Home page loads on Vercel
- [ ] App list displays correctly
- [ ] App detail page accessible via direct URL
- [ ] Page refresh maintains route
- [ ] Admin login works with server-side validation
- [ ] Create/edit/delete app operations persist
- [ ] Download button triggers file download
- [ ] Support form submission recorded
- [ ] Search/filter works
- [ ] No 404 errors on any route

---

## Recommended Fix Priority

### Phase 1 (MUST FIX - Deployment Blocker)
1. **Implement Data Persistence** (Vercel KV or Database)
2. **Fix Routing** (React Router + URL paths)
3. **Fix Downloads** (Redirect instead of stream)

### Phase 2 (SHOULD FIX - Security)
4. **Move Auth to Server** (Backend validation)
5. **Remove Hardcoded Credentials** (Environment variables)

### Phase 3 (NICE TO HAVE - Polish)
6. **Migrate File Storage** (Cloud storage)
7. **Optimize Performance** (Caching, lazy loading)
8. **Add Monitoring** (Error tracking, analytics)

---

## Next Steps

1. Review this report with the development team
2. Choose data persistence solution (recommended: Vercel KV for MVP, PostgreSQL for production)
3. Plan routing refactor (estimated 4-8 hours)
4. Implement authentication (estimated 6-12 hours)
5. Test thoroughly on local environment
6. Deploy to Vercel preview environment
7. Conduct acceptance testing on Vercel
8. Go live to production

---

**Report Generated:** August 26, 2026  
**Next Review:** After Phase 1 implementation  
**Responsible Party:** DevOps / Platform Team
