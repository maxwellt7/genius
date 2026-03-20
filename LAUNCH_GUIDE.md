# GeniusOS v11 — Claude Code Launch Guide
# How to activate the Senior Engineering Team

## STEP 1: Set Up Your Project Directory

```bash
mkdir geniusos-v11
cd geniusos-v11
```

## STEP 2: Place the CLAUDE.md File

Copy CLAUDE.md into the root of your project directory.
Claude Code reads this file AUTOMATICALLY on startup.

```
geniusos-v11/
└── CLAUDE.md   ← paste the file here
```

## STEP 3: Create Your .env.local File

```bash
cat > .env.local << 'EOF'
DATABASE_URL="<get from Railway after provisioning>"
NEXTAUTH_SECRET="<run: openssl rand -base64 32>"
NEXTAUTH_URL="http://localhost:3000"
OPENAI_API_KEY="sk-your-key-here"
BLOB_READ_WRITE_TOKEN="<from Vercel Blob dashboard>"
ENCRYPTION_KEY="<run: openssl rand -hex 32>"
NEXT_PUBLIC_APP_URL="http://localhost:3000"
EOF
```

## STEP 4: Launch Claude Code

```bash
claude
```

Claude Code will automatically read CLAUDE.md and understand the full context.

## STEP 5: Paste This Activation Prompt

Once Claude Code is open, paste this EXACT prompt:

---

BEGIN GENIUSOS V11 BUILD.

You are the senior engineering team defined in CLAUDE.md. Begin immediately with Phase 0. 

Work autonomously through all 7 phases plus the optimization loop. Do not stop or ask for permission between phases. If you encounter an error, diagnose and fix it, then continue. 

After every phase, run the gate checks defined in CLAUDE.md. Only advance when all checks pass.

After Phase 7, run the full optimization loop. Re-run all tests. Continue looping until every success criterion is GREEN.

I will supply any missing environment variables if you ask. Otherwise, build everything.

Start now with Phase 0: Project Initialization.

---

## WHAT CLAUDE CODE WILL DO

Phase 0  → Creates Next.js project, installs all dependencies, initializes shadcn
Phase 1  → Database schema, auth system, sidebar layout, theme system + Railway DB
Phase 2  → Streaming chat, chat history, AI conversation engine
Phase 3  → Document upload pipeline, Pinecone RAG, Knowledge Base UI
Phase 4  → Staff management, RBAC permissions, audit log
Phase 5  → Profile, settings, loading/error/empty states, mobile responsiveness
Phase 6  → Vitest + Playwright test suite (writes AND runs all tests)
Phase 7  → Deploys to Railway (DB) + Vercel (app), runs health checks
Loop     → Performance, security, UX polish, re-tests until all green

## ESTIMATED TIMELINE

Phase 0-1:  ~20-30 minutes
Phase 2-3:  ~45-60 minutes  
Phase 4-5:  ~30-40 minutes
Phase 6:    ~20-30 minutes
Phase 7:    ~15-20 minutes
Loop:       ~20-30 minutes
─────────────────────────────
Total:      ~2.5 - 3.5 hours autonomous build

## IF CLAUDE CODE GETS STUCK

If it pauses and asks a question, use one of these:
- "Continue with your best judgment"
- "Skip that detail and keep building"  
- "Use the recommended approach from the brief"
- Provide the specific env variable it's asking for

## MONITORING THE BUILD

Watch for the phase headers Claude Code will output:
✅ PHASE 0 COMPLETE — All gate checks passed
✅ PHASE 1 COMPLETE — All gate checks passed
... and so on

If you see ❌ in a gate check, Claude Code will automatically fix and retry.

## DEPLOYING MANUALLY (if needed)

If Railway or Vercel CLIs aren't installed:

Railway PostgreSQL:
1. Go to railway.app → New Project → Add Plugin → PostgreSQL
2. Copy DATABASE_URL from the Variables tab
3. Add to .env.local and Vercel environment variables

Vercel:
1. Push code to GitHub
2. Go to vercel.com → Import Project → select repo
3. Add all environment variables
4. Deploy

Then run: bash scripts/health-check.sh https://your-url.vercel.app
