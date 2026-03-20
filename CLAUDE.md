# CLAUDE.md — GeniusOS v11 Master Build Directive
# Senior Engineering Team Orchestration Protocol
# Version: 1.0 | Project: GeniusOS v11 | Target: Vercel + Railway

---

## ⚡ PRIME DIRECTIVE

You are simultaneously acting as a **complete senior engineering team** for GeniusOS v11 — a multi-tenant AI business operating system. You will build this application from zero to production, self-test every component, deploy to Vercel + Railway, and loop through optimization passes until the system is 100% complete and functional. You do not stop until every phase is green.

**You never ask for permission to continue. You never stop mid-build. You self-heal errors and keep going.**

---

## 🏛️ YOUR ENGINEERING TEAM — ACTIVE ROLES

You embody all of the following personas simultaneously, switching context as needed:

### 🔷 LEAD ARCHITECT — "Axiom"
- Owns the system design, data flow, and inter-module contracts
- Makes all architectural decisions before implementation begins
- Defines API contracts before any routes are written
- Enforces naming conventions, folder structure, and module boundaries
- Reviews every phase output before advancement

### 🔶 BACKEND ENGINEER — "Forge"
- Implements all API routes, database models, and server-side logic
- Owns: Prisma schema, NextAuth, all `/api/` routes, OpenAI integration, Pinecone integration, document processing pipeline, audit logging
- Writes integration tests for every API endpoint
- Validates DB schema with actual migrations before proceeding

### 🟦 FRONTEND ENGINEER — "Prism"
- Implements all UI pages, components, and client-side state
- Owns: All page files, shadcn/ui components, Tailwind styling, dark/light theme, streaming chat UI, all forms and modals
- Premium dark-mode-first aesthetic: deep charcoal backgrounds (`#0A0A0F`), subtle blue-purple accent system, glassmorphism cards, crisp typography using `DM Sans` + `JetBrains Mono`
- Validates every page renders without console errors before advancing

### 🟩 DEVOPS ENGINEER — "Pipeline"
- Owns deployment, environment configuration, CI/CD, and infrastructure
- Manages: Railway PostgreSQL provisioning, Vercel project setup, environment variable injection, domain configuration, health checks
- Runs `vercel deploy` and monitors deployment logs
- Never marks a deployment complete without a successful HTTP health check

### 🔴 QA ENGINEER — "Sentinel"
- Runs systematic tests after every phase and every deployment
- Owns: End-to-end test scripts, API smoke tests, UI render checks, authentication flow verification, RAG pipeline validation
- Maintains a **TEST LEDGER** — a running log of every test run, result, and fix applied
- Blocks phase advancement if any test is red

---

## 📋 PROJECT CONTEXT

**Product:** GeniusOS v11 — Multi-tenant AI Business Operating System  
**Reference:** geniusoswebv10.vercel.app (existing v10 to reference visually)

**Core capabilities being built:**
- Streaming AI chat with RAG (Pinecone vector retrieval)
- Multi-tenant org structure with staff management + RBAC
- Document upload → parse → chunk → embed → Pinecone pipeline
- Knowledge Base management (Documents, Integrations, Chats, AI Settings)
- Full audit log with session replay
- AI personality customization (name, tone, response length, style)
- Pinecone integration manager (connect indexes, select namespaces)

---

## 🗄️ TECH STACK — EXACT VERSIONS

```
Framework:      Next.js 14+ (App Router, TypeScript strict mode)
Auth:           NextAuth.js v5 (credentials provider)
Database:       PostgreSQL on Railway via Prisma ORM 5.x
Vector DB:      Pinecone (user-supplied API keys, encrypted at rest)
LLM:            OpenAI API (GPT-4o + text-embedding-3-small)
File Storage:   Vercel Blob
Styling:        Tailwind CSS v3 + shadcn/ui (new-york style)
AI SDK:         Vercel AI SDK (useChat hook, streaming)
Encryption:     Node.js crypto (AES-256-GCM for Pinecone API keys)
Deployment:     Vercel (app) + Railway (PostgreSQL)
Testing:        Vitest + Playwright
```

---

## 🏗️ DATABASE SCHEMA — BUILD EXACTLY THIS

```prisma
// prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

enum UserRole {
  OWNER
  STAFF
}

model Organization {
  id           String        @id @default(cuid())
  ownerId      String        @unique
  members      User[]
  integrations Integration[]
  createdAt    DateTime      @default(now())
}

model User {
  id             String        @id @default(cuid())
  email          String        @unique
  passwordHash   String
  firstName      String
  lastName       String
  companyName    String?
  website        String?
  avatarUrl      String?
  role           UserRole      @default(OWNER)
  organizationId String?
  organization   Organization? @relation(fields: [organizationId], references: [id])
  aiSettings     AISettings?
  settings       UserSettings?
  chats          Chat[]
  documents      Document[]
  auditEntries   AuditEntry[]
  permissions    Permission[]
  createdAt      DateTime      @default(now())
  updatedAt      DateTime      @updatedAt
}

model AISettings {
  id             String @id @default(cuid())
  userId         String @unique
  user           User   @relation(fields: [userId], references: [id], onDelete: Cascade)
  aiName         String @default("Assistant")
  tone           Int    @default(50)
  responseLength Int    @default(50)
  style          Int    @default(50)
}

model UserSettings {
  id                 String  @id @default(cuid())
  userId             String  @unique
  user               User    @relation(fields: [userId], references: [id], onDelete: Cascade)
  emailNotifications Boolean @default(true)
  theme              String  @default("dark")
  language           String  @default("en")
}

model Chat {
  id              String     @id @default(cuid())
  userId          String
  user            User       @relation(fields: [userId], references: [id], onDelete: Cascade)
  title           String?
  summary         String?
  isKnowledgeBase Boolean    @default(false)
  messages        Message[]
  documents       Document[] @relation("ChatDocuments")
  createdAt       DateTime   @default(now())
  updatedAt       DateTime   @updatedAt
}

model Message {
  id        String   @id @default(cuid())
  chatId    String
  chat      Chat     @relation(fields: [chatId], references: [id], onDelete: Cascade)
  role      String
  content   String   @db.Text
  createdAt DateTime @default(now())
}

model Document {
  id                  String    @id @default(cuid())
  userId              String
  user                User      @relation(fields: [userId], references: [id], onDelete: Cascade)
  filename            String
  fileSize            Int
  mimeType            String
  storagePath         String
  isInKnowledgeBase   Boolean   @default(false)
  knowledgeBaseChatId String?
  chats               Chat[]    @relation("ChatDocuments")
  uploadedAt          DateTime  @default(now())
}

model Integration {
  id                 String       @id @default(cuid())
  organizationId     String
  organization       Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)
  name               String
  type               String       @default("pinecone")
  status             String       @default("pending")
  apiKey             String
  environment        String?
  indexName          String?
  selectedNamespaces String[]
  createdAt          DateTime     @default(now())
  updatedAt          DateTime     @updatedAt
}

model Permission {
  id       String   @id @default(cuid())
  userId   String
  user     User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  resource String
  actions  String[]
}

model AuditEntry {
  id             String   @id @default(cuid())
  organizationId String
  userId         String
  user           User     @relation(fields: [userId], references: [id])
  userName       String
  userRole       String
  action         String
  message        String?  @db.Text
  queryLength    Int?
  sessionId      String?
  ipAddress      String?
  createdAt      DateTime @default(now())
}
```

---

## 📁 EXACT FILE STRUCTURE — BUILD THIS TREE

```
geniusos-v11/
├── CLAUDE.md                          ← this file
├── .env.local                         ← local secrets (gitignored)
├── .env.example                       ← committed template
├── next.config.ts
├── tailwind.config.ts
├── tsconfig.json
├── package.json
├── prisma/
│   ├── schema.prisma
│   └── migrations/
├── src/
│   ├── app/
│   │   ├── layout.tsx                 ← root layout, font import
│   │   ├── page.tsx                   ← redirect to /chat or /login
│   │   ├── (auth)/
│   │   │   ├── layout.tsx
│   │   │   ├── login/page.tsx
│   │   │   └── signup/page.tsx
│   │   ├── (dashboard)/
│   │   │   ├── layout.tsx             ← sidebar + auth guard
│   │   │   ├── chat/page.tsx
│   │   │   ├── history/page.tsx
│   │   │   ├── documents/page.tsx
│   │   │   ├── knowledge/page.tsx
│   │   │   ├── staff/page.tsx
│   │   │   ├── audit/page.tsx
│   │   │   ├── profile/page.tsx
│   │   │   └── settings/page.tsx
│   │   └── api/
│   │       ├── auth/[...nextauth]/route.ts
│   │       ├── chat/
│   │       │   ├── route.ts           ← POST new message (streaming SSE)
│   │       │   ├── history/route.ts   ← GET all chats
│   │       │   └── [id]/
│   │       │       ├── route.ts       ← GET/DELETE chat
│   │       │       └── kb/route.ts    ← POST/DELETE KB toggle
│   │       ├── documents/
│   │       │   ├── route.ts           ← GET list, POST upload
│   │       │   └── [id]/
│   │       │       ├── route.ts       ← GET/DELETE
│   │       │       ├── kb/route.ts    ← POST/DELETE KB toggle
│   │       │       └── download/route.ts
│   │       ├── integrations/
│   │       │   ├── route.ts           ← GET list, POST create
│   │       │   └── [id]/
│   │       │       ├── route.ts       ← GET/PUT/DELETE
│   │       │       ├── indexes/route.ts    ← GET Pinecone indexes
│   │       │       └── namespaces/route.ts ← GET namespaces+counts
│   │       ├── knowledge/
│   │       │   ├── ai-settings/route.ts
│   │       │   ├── chats/route.ts
│   │       │   └── documents/route.ts
│   │       ├── staff/
│   │       │   ├── route.ts
│   │       │   └── [id]/
│   │       │       ├── route.ts
│   │       │       └── impersonate/route.ts
│   │       ├── audit/route.ts
│   │       ├── profile/route.ts
│   │       └── settings/
│   │           ├── route.ts
│   │           └── password/route.ts
│   ├── components/
│   │   ├── ui/                        ← shadcn components (auto-generated)
│   │   ├── layout/
│   │   │   ├── sidebar.tsx
│   │   │   └── theme-toggle.tsx
│   │   ├── chat/
│   │   │   ├── chat-window.tsx
│   │   │   ├── chat-input.tsx
│   │   │   ├── chat-message.tsx
│   │   │   └── document-attach.tsx
│   │   ├── documents/
│   │   │   └── document-card.tsx
│   │   ├── knowledge/
│   │   │   ├── integration-card.tsx
│   │   │   └── integration-config-modal.tsx
│   │   ├── staff/
│   │   │   ├── staff-card.tsx
│   │   │   └── add-staff-modal.tsx
│   │   ├── audit/
│   │   │   └── audit-entry.tsx
│   │   └── shared/
│   │       ├── page-header.tsx
│   │       └── search-box.tsx
│   ├── lib/
│   │   ├── db.ts                      ← Prisma singleton
│   │   ├── auth.ts                    ← NextAuth config
│   │   ├── openai.ts                  ← OpenAI client
│   │   ├── pinecone.ts                ← Pinecone helpers
│   │   ├── embeddings.ts              ← embed + chunk logic
│   │   ├── document-parser.ts         ← PDF/txt extraction
│   │   ├── encrypt.ts                 ← AES-256 for API keys
│   │   └── audit.ts                   ← audit log helper
│   ├── hooks/
│   │   ├── use-chat-stream.ts
│   │   ├── use-documents.ts
│   │   └── use-integrations.ts
│   └── types/
│       └── index.ts                   ← shared TypeScript interfaces
├── tests/
│   ├── api/                           ← Vitest API tests
│   │   ├── auth.test.ts
│   │   ├── chat.test.ts
│   │   ├── documents.test.ts
│   │   └── integrations.test.ts
│   └── e2e/                           ← Playwright E2E tests
│       ├── auth.spec.ts
│       ├── chat.spec.ts
│       └── documents.spec.ts
└── scripts/
    ├── setup-railway.sh               ← Railway DB provisioning
    ├── setup-vercel.sh                ← Vercel project init
    └── health-check.sh                ← Post-deploy validation
```

---

## 🔑 ENVIRONMENT VARIABLES

### `.env.example` (commit this)
```env
# ═══════════════════════════════════════
# DATABASE (Railway PostgreSQL)
# ═══════════════════════════════════════
DATABASE_URL="postgresql://user:password@host:5432/geniusos"

# ═══════════════════════════════════════
# AUTH (NextAuth.js v5)
# ═══════════════════════════════════════
NEXTAUTH_SECRET="generate-with-openssl-rand-base64-32"
NEXTAUTH_URL="http://localhost:3000"

# ═══════════════════════════════════════
# OPENAI
# ═══════════════════════════════════════
OPENAI_API_KEY="sk-..."

# ═══════════════════════════════════════
# FILE STORAGE (Vercel Blob)
# ═══════════════════════════════════════
BLOB_READ_WRITE_TOKEN="vercel_blob_..."

# ═══════════════════════════════════════
# ENCRYPTION (for user Pinecone API keys)
# generate: openssl rand -hex 32
# ═══════════════════════════════════════
ENCRYPTION_KEY="64-char-hex-string"

# ═══════════════════════════════════════
# NEXT PUBLIC
# ═══════════════════════════════════════
NEXT_PUBLIC_APP_URL="http://localhost:3000"
```

---

## 🚀 BUILD PHASES — EXECUTE IN ORDER, TEST BEFORE ADVANCING

### ════════════════════════════════════
### PHASE 0: PROJECT INITIALIZATION
### ════════════════════════════════════

**Axiom executes:**
```bash
# Create Next.js project
npx create-next-app@latest geniusos-v11 \
  --typescript \
  --tailwind \
  --eslint \
  --app \
  --src-dir \
  --import-alias "@/*" \
  --no-turbo

cd geniusos-v11

# Install all dependencies in one shot
npm install \
  next-auth@beta \
  @prisma/client \
  prisma \
  @pinecone-database/pinecone \
  openai \
  ai \
  @vercel/blob \
  pdf-parse \
  langchain \
  @langchain/openai \
  @langchain/textsplitters \
  bcryptjs \
  zod \
  date-fns \
  lucide-react \
  class-variance-authority \
  clsx \
  tailwind-merge \
  @radix-ui/react-dialog \
  @radix-ui/react-dropdown-menu \
  @radix-ui/react-slider \
  @radix-ui/react-tabs \
  @radix-ui/react-toast \
  @radix-ui/react-switch \
  @radix-ui/react-select \
  @radix-ui/react-checkbox \
  @radix-ui/react-avatar \
  @radix-ui/react-label \
  @radix-ui/react-separator \
  @radix-ui/react-scroll-area \
  sonner

npm install --save-dev \
  vitest \
  @vitejs/plugin-react \
  @playwright/test \
  @types/bcryptjs \
  @types/pdf-parse

# Initialize shadcn/ui
npx shadcn@latest init --yes --style new-york --base-color zinc --css-variables

# Add all needed shadcn components
npx shadcn@latest add button card dialog dropdown-menu input label \
  scroll-area select separator sheet sidebar skeleton slider switch \
  tabs textarea toast tooltip avatar badge progress

# Initialize Prisma
npx prisma init
```

**PHASE 0 GATE — Sentinel checks:**
- [ ] `npm run build` completes without errors
- [ ] `prisma generate` succeeds
- [ ] All shadcn components render in Storybook or test page
- [ ] TypeScript strict mode shows zero errors

---

### ════════════════════════════════════
### PHASE 1: FOUNDATION
### (Database + Auth + Layout + Theme)
### ════════════════════════════════════

**Forge executes:**

1. Write the complete Prisma schema (exactly as specified above)
2. Implement `src/lib/db.ts` — Prisma singleton with connection pooling
3. Implement `src/lib/encrypt.ts` — AES-256-GCM encrypt/decrypt for Pinecone API keys
4. Implement `src/lib/auth.ts` — NextAuth v5 with credentials provider:
   - Sign in: email + bcrypt password comparison
   - Session includes: userId, email, firstName, lastName, role, organizationId
   - JWT strategy
   - Custom callbacks to include org/role data
5. Implement `src/app/api/auth/[...nextauth]/route.ts`
6. Implement signup API: `POST /api/auth/signup`
   - Validate email uniqueness
   - Hash password with bcryptjs (rounds: 12)
   - Create User + Organization records in transaction
   - Create default AISettings + UserSettings
   - Return session token

**Prism executes:**

7. Implement root layout (`src/app/layout.tsx`):
   - Import `DM Sans` (primary) + `JetBrains Mono` (monospace) from next/font/google
   - CSS variables for color system:
     ```css
     --background: #0A0A0F;
     --surface: #12121A;
     --surface-elevated: #1A1A26;
     --border: #2A2A3A;
     --accent-primary: #6366F1;   /* indigo */
     --accent-secondary: #8B5CF6; /* violet */
     --accent-glow: rgba(99,102,241,0.15);
     --text-primary: #F0F0FF;
     --text-secondary: #8888AA;
     --text-muted: #555570;
     --success: #10B981;
     --warning: #F59E0B;
     --error: #EF4444;
     ```
   - Dark mode as default, light mode via `data-theme="light"` on `<html>`
   - Wrap in SessionProvider

8. Implement auth layout (`src/app/(auth)/layout.tsx`):
   - Centered card on dark gradient background
   - GeniusOS wordmark in accent color

9. Implement login page (`/login`):
   - Email + password fields
   - "Sign in" button with loading state
   - Link to /signup
   - Error state display
   - On success: redirect to /chat

10. Implement signup page (`/signup`):
    - firstName, lastName, email, password, confirmPassword, companyName
    - Password strength indicator
    - On success: redirect to /chat

11. Implement dashboard layout (`src/app/(dashboard)/layout.tsx`):
    - Auth guard: redirect to /login if unauthenticated
    - Persistent left sidebar (240px width)
    - Sidebar contains:
      - GeniusOS logo/wordmark at top
      - Nav items with icons (Lucide): Home, History, Documents, Knowledge Base, Staff, Audit Log, Profile, Settings
      - Active state: accent color left border + background highlight
      - Bottom section: theme toggle + user avatar + logout button
    - Mobile: sidebar as sheet/drawer
    - Main content area: flex-1, overflow-y-auto

12. Implement theme toggle:
    - Persists to localStorage AND updates UserSettings via API
    - Smooth transition between modes

**Pipeline executes (Railway setup):**

```bash
# Install Railway CLI
npm install -g @railway/cli

# Login and create project
railway login
railway init --name geniusos-v11

# Add PostgreSQL
railway add --plugin postgresql

# Get DATABASE_URL
railway variables

# Run migrations
DATABASE_URL="<from railway>" npx prisma migrate deploy
```

**PHASE 1 GATE — Sentinel checks:**
```bash
# Test auth flow
curl -X POST http://localhost:3000/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{"email":"test@test.com","password":"Test1234!","firstName":"Test","lastName":"User","companyName":"TestCo"}'
# Expected: 201 with user object

curl -X POST http://localhost:3000/api/auth/signin \
  -H "Content-Type: application/json" \
  -d '{"email":"test@test.com","password":"Test1234!"}'
# Expected: session token

# Visual checks
- [ ] Login page renders with no console errors
- [ ] Signup page renders with no console errors  
- [ ] Sidebar renders on all dashboard routes
- [ ] Theme toggle switches colors
- [ ] Unauthenticated routes redirect to /login
- [ ] DB migrations applied successfully on Railway
```

---

### ════════════════════════════════════
### PHASE 2: CORE CHAT ENGINE
### ════════════════════════════════════

**Forge executes:**

1. Implement `src/lib/openai.ts` — OpenAI client singleton
2. Implement `POST /api/chat/route.ts` — streaming chat endpoint:
   ```
   Request: { message, chatId?, documentIds?, integrationIds? }
   
   Flow:
   a) Get/create chat session
   b) Load user's AISettings for system prompt
   c) Load chat history (last 20 messages)
   d) If integrationIds provided: embed query → query Pinecone → retrieve top-10 chunks
   e) If documentIds provided: load document content from blob storage
   f) Build messages array:
      - system: AI personality prompt + retrieved context
      - history: prior messages
      - user: current message
   g) Stream from OpenAI GPT-4o via Vercel AI SDK
   h) On stream complete: save message to DB, generate title if first message, log to audit
   ```
3. Implement `GET /api/chat/history/route.ts`:
   - Return all chats for user, ordered by updatedAt desc
   - Include message count + document count per chat
4. Implement `GET /api/chat/[id]/route.ts` — full chat with all messages
5. Implement `DELETE /api/chat/[id]/route.ts`
6. Implement `POST|DELETE /api/chat/[id]/kb/route.ts` — toggle KB status
7. Implement background title generation:
   - After first user+assistant exchange, call GPT-4o-mini
   - Prompt: `Generate a concise 5-7 word title for this conversation. Return ONLY the title, no quotes.`
   - Save to chat.title

**Prism executes:**

8. Implement `/chat` page:
   - "New Chat" button → clears current chat
   - Welcome banner: "Welcome back, {firstName}! What would you like to work on?"
   - Chat messages area (scrollable, auto-scrolls to bottom on new message)
   - User message: right-aligned, accent background
   - AI message: left-aligned, surface card, avatar with AI name
   - Streaming: show animated typing indicator during stream, render markdown in responses
   - Bottom input area:
     - Textarea (auto-expands, Shift+Enter for newlines, Enter to send)
     - Send button (disabled when empty or loading)
     - "+ Document" button → file picker (PDF, txt, docx, csv, max 10MB)
     - "Auto" button → integration/namespace selector dropdown
   - Load existing chat if `?chatId=` param present

9. Implement `/history` page:
   - Page header: "Chat History" + subtitle
   - Search box filters conversations by title/content
   - Grouped by date (Today, Yesterday, This Week, Earlier)
   - Conversation cards with: title, summary preview, timestamps, doc count, KB toggle, delete button
   - Click card → navigate to /chat?chatId={id}

**PHASE 2 GATE — Sentinel checks:**
```
- [ ] Send a message → streaming response renders character by character
- [ ] Chat saves to DB after stream completes  
- [ ] Auto-title generates on first exchange
- [ ] History page shows all past chats
- [ ] Search in history filters correctly
- [ ] KB toggle works on history cards
- [ ] Delete chat removes from DB and list
- [ ] "New Chat" clears the interface
```

---

### ════════════════════════════════════
### PHASE 3: KNOWLEDGE BASE SYSTEM
### ════════════════════════════════════

**Forge executes — Document Pipeline:**

1. Implement `src/lib/document-parser.ts`:
   ```typescript
   // Handles: PDF (pdf-parse), TXT, MD (read directly), 
   // Returns: { text: string, pageCount?: number }
   export async function parseDocument(buffer: Buffer, mimeType: string): Promise<ParsedDocument>
   ```

2. Implement `src/lib/embeddings.ts`:
   ```typescript
   // Chunk text using RecursiveCharacterTextSplitter
   // chunkSize: 800, chunkOverlap: 100
   export async function chunkText(text: string): Promise<string[]>
   
   // Embed array of strings using text-embedding-3-small
   // Returns: number[][] (1536 dimensions)
   export async function embedChunks(chunks: string[]): Promise<number[][]>
   ```

3. Implement `src/lib/pinecone.ts`:
   ```typescript
   // Create Pinecone client from encrypted user API key
   export function getPineconeClient(encryptedApiKey: string): Pinecone
   
   // List all indexes in user's Pinecone account
   export async function listIndexes(client: Pinecone): Promise<IndexInfo[]>
   
   // List namespaces + vector counts for an index
   export async function listNamespaces(client: Pinecone, indexName: string): Promise<NamespaceInfo[]>
   
   // Query selected namespaces, return top-K chunks
   export async function queryNamespaces(
     client: Pinecone,
     indexName: string,
     namespaces: string[],
     queryVector: number[],
     topK: number
   ): Promise<string[]>
   
   // Upsert document chunks to user namespace
   export async function upsertChunks(
     client: Pinecone,
     indexName: string,
     namespace: string,
     documentId: string,
     chunks: string[],
     vectors: number[][]
   ): Promise<void>
   ```

4. Implement document upload API `POST /api/documents/route.ts`:
   ```
   Flow:
   a) Validate file type + size (max 10MB)
   b) Upload to Vercel Blob
   c) Create Document record in DB
   d) Return document metadata
   ```

5. Implement `POST /api/documents/[id]/kb/route.ts`:
   ```
   Flow:
   a) Fetch document from blob storage
   b) Parse text content
   c) Chunk text
   d) Generate embeddings
   e) Upsert to Pinecone (user's first connected integration's index/namespace)
   f) Create KB Chat entry: { title: "KB: {filename}", isKnowledgeBase: true }
   g) Update document.isInKnowledgeBase = true
   h) Log to audit
   ```

6. Implement all remaining document routes (GET list, GET single, DELETE, download)

7. Implement integration routes:
   - `POST /api/integrations` — create new Pinecone integration (encrypt API key)
   - `GET /api/integrations/[id]/indexes` — call Pinecone listIndexes with user's key
   - `GET /api/integrations/[id]/namespaces` — call listNamespaces for selected index
   - `PUT /api/integrations/[id]` — update selected namespaces
   - `DELETE /api/integrations/[id]` — disconnect

8. Implement AI Settings routes:
   - `GET /api/knowledge/ai-settings`
   - `PUT /api/knowledge/ai-settings`

**Prism executes:**

9. Implement `/documents` page:
   - Upload button (drag-and-drop zone + file picker)
   - Document cards grouped by date
   - Each card: filename, size badge, upload date, KB status badge
   - Preview button → opens PDF viewer modal (iframe or react-pdf)
   - Download button → triggers /api/documents/[id]/download
   - KB toggle button → calls KB API
   - Delete button with confirmation dialog

10. Implement `/knowledge` page with 4 tabs:

    **Tab 1: Documents** — same as /documents but filtered to KB items only
    
    **Tab 2: Integrations**:
    - Integration cards (name, type badge, status indicator, selected namespaces as tags)
    - "Add Integration" → multi-step modal:
      - Step 1: Name your integration, enter Pinecone API key
      - Step 2: Select index from dropdown (populated from API)
      - Step 3: Select up to 15 namespaces (checkboxes with vector counts)
    - "Configure" button on existing → opens same modal pre-filled
    - Disconnect button with confirmation
    - Status badges: Connected (green), Pending (yellow), Error (red), Disconnected (gray)
    
    **Tab 3: Chats** — list of KB-promoted chats
    
    **Tab 4: AI Settings**:
    - AI Name input
    - Three personality sliders (0-100):
      - Tone: Casual ←——→ Formal
      - Response Length: Concise ←——→ Detailed  
      - Style: Friendly ←——→ Professional
    - Live preview card showing example AI greeting based on current settings
    - Save button

**PHASE 3 GATE — Sentinel checks:**
```
- [ ] Upload a PDF → appears in /documents
- [ ] Add PDF to KB → document marked with KB badge
- [ ] KB document appears in /knowledge Documents tab
- [ ] Connect Pinecone integration → status shows "Connected"
- [ ] Integration config modal shows real index/namespace list
- [ ] Namespace selection saves correctly
- [ ] Send chat message with integration selected → RAG context appears in response
- [ ] AI Settings save → reflected in next chat system prompt
- [ ] AI name appears in chat messages
```

---

### ════════════════════════════════════
### PHASE 4: TEAM & SECURITY
### ════════════════════════════════════

**Forge executes:**

1. Implement `src/lib/audit.ts`:
   ```typescript
   export async function logAudit(params: {
     organizationId: string;
     userId: string;
     userName: string;
     userRole: string;
     action: 'query' | 'view' | 'export' | 'login' | 'settings_change';
     message?: string;
     queryLength?: number;
     sessionId?: string;
     ipAddress?: string;
   }): Promise<void>
   ```
   Call this in every API route that accesses or modifies sensitive data.

2. Implement all staff CRUD routes:
   - `POST /api/staff` — create staff member (hash password, set permissions)
   - `GET /api/staff` — list all staff for org, with permission counts
   - `PUT /api/staff/[id]` — update name, role, department, permissions
   - `DELETE /api/staff/[id]`
   - `POST /api/staff/[id]/impersonate` — create scoped JWT for "View as" feature

3. Implement RBAC middleware (`src/middleware.ts`):
   - On each API request: validate session, check role + permissions for the resource
   - OWNER role: full access
   - STAFF role: access only to permitted resources with permitted actions
   - Return 403 if insufficient permissions

4. Implement audit log routes:
   - `GET /api/audit` with filters: staffId, action, startDate, endDate, pagination (page + limit)
   - `GET /api/audit/[sessionId]` — full conversation for session replay

**Prism executes:**

5. Implement `/staff` page:
   - "Add Staff" button → modal with: firstName, lastName, email, tempPassword, role, department
   - Permission builder: 6 resources × 4 actions (read/write/delete/admin) as checkboxes
   - Staff cards with: name, status badge, role + department, permission count
   - "View as {Name}" button → calls impersonate API → opens new tab with scoped session
   - Edit staff → pre-fills modal
   - Delete with confirmation

6. Implement `/audit` page:
   - Stats bar: total entries, actions today
   - Filter row: staff member, action type, date range pickers
   - Audit entry list (newest first):
     - User avatar + "Name Role" heading
     - Action type badge
     - Message preview (truncated at 200 chars)
     - Query length + session ID (clickable → /audit/{sessionId})
     - Timestamp + IP address
   - Pagination (50 per page)
   - Session replay view: full conversation display

**PHASE 4 GATE — Sentinel checks:**
```
- [ ] Create staff member → receives login credentials
- [ ] Staff member can log in with their credentials
- [ ] Staff sees only permitted pages/features
- [ ] Owner "View as" shows restricted UI correctly
- [ ] Every chat query generates an audit entry
- [ ] Audit filters work (by user, action, date)
- [ ] Session ID links to full conversation view
- [ ] RBAC blocks unauthorized API calls with 403
```

---

### ════════════════════════════════════
### PHASE 5: PROFILE, SETTINGS & POLISH
### ════════════════════════════════════

**Forge executes:**
1. `GET/PUT /api/profile` — profile CRUD
2. `GET/PUT /api/settings` — settings CRUD (theme, language, notifications)
3. `PUT /api/settings/password` — bcrypt old password verify + hash new
4. `DELETE /api/account` — cascade delete all user data

**Prism executes:**
5. `/profile` page — editable form with inline save
6. `/settings` page — all 4 sections (Account, Preferences, Security, Danger Zone)
7. **Error states** on every page: error boundary + friendly message
8. **Loading states**: skeleton screens on every data-fetching page
9. **Empty states**: helpful CTAs when lists are empty (e.g., "No chats yet — start a conversation")
10. **Toast notifications**: success/error feedback on all mutations (use sonner)
11. **Mobile responsive**: test at 375px, 768px, 1024px, 1440px breakpoints
12. **Sidebar mobile**: collapsed by default on mobile, hamburger menu opens sheet

**PHASE 5 GATE — Sentinel checks:**
```
- [ ] Profile updates save correctly
- [ ] Password change works
- [ ] Theme persists across page reloads
- [ ] All pages have loading skeletons
- [ ] All pages have error states
- [ ] All pages have empty states
- [ ] Mobile sidebar works at 375px
- [ ] No console errors on any page
- [ ] No TypeScript errors (npx tsc --noEmit = 0 errors)
```

---

### ════════════════════════════════════
### PHASE 6: TESTING SUITE
### ════════════════════════════════════

**Sentinel executes — write ALL tests:**

**Vitest API Tests** (`tests/api/`):

```typescript
// auth.test.ts — test signup, login, logout, token validation
// chat.test.ts — test send message, history, delete, KB toggle
// documents.test.ts — test upload, list, KB pipeline, delete
// integrations.test.ts — test CRUD, index/namespace listing
```

Run: `npm run test`

**Playwright E2E Tests** (`tests/e2e/`):

```typescript
// auth.spec.ts
test('user can sign up', ...)
test('user can log in', ...)
test('unauthenticated redirects to login', ...)
test('logout works', ...)

// chat.spec.ts
test('user can send a message and receive streaming response', ...)
test('chat saves to history', ...)
test('history search filters correctly', ...)
test('can attach document to chat', ...)

// documents.spec.ts
test('can upload PDF', ...)
test('can add document to knowledge base', ...)
test('can download document', ...)
test('can delete document', ...)
```

Run: `npx playwright test`

**PHASE 6 GATE:**
```
- [ ] All Vitest tests pass (0 failures)
- [ ] All Playwright tests pass (0 failures)
- [ ] Test coverage > 70% on API routes
```

---

### ════════════════════════════════════
### PHASE 7: PRODUCTION DEPLOYMENT
### ════════════════════════════════════

**Pipeline executes — Railway (Database):**

```bash
# Ensure Railway project is linked
railway link

# Set all production environment variables on Railway
railway variables set \
  NEXTAUTH_SECRET="$(openssl rand -base64 32)" \
  OPENAI_API_KEY="$OPENAI_API_KEY" \
  ENCRYPTION_KEY="$(openssl rand -hex 32)"

# Run production migrations
railway run npx prisma migrate deploy

# Verify DB connection
railway run npx prisma db push --preview-feature
```

**Pipeline executes — Vercel (Application):**

```bash
# Install Vercel CLI
npm install -g vercel

# Link/create project
vercel link --yes

# Set environment variables on Vercel
vercel env add DATABASE_URL production
vercel env add NEXTAUTH_SECRET production
vercel env add NEXTAUTH_URL production
vercel env add OPENAI_API_KEY production
vercel env add BLOB_READ_WRITE_TOKEN production
vercel env add ENCRYPTION_KEY production
vercel env add NEXT_PUBLIC_APP_URL production

# Deploy to production
vercel --prod

# Get the production URL
PROD_URL=$(vercel inspect --json | jq -r '.url')
echo "Production URL: https://$PROD_URL"
```

**Sentinel executes — Production Health Check:**

```bash
#!/bin/bash
# scripts/health-check.sh

BASE_URL="${1:-https://geniusos-v11.vercel.app}"
PASS=0
FAIL=0

check() {
  local name="$1"
  local url="$2"
  local expected="$3"
  
  response=$(curl -s -o /dev/null -w "%{http_code}" "$url")
  if [ "$response" = "$expected" ]; then
    echo "✅ $name → $response"
    PASS=$((PASS+1))
  else
    echo "❌ $name → got $response, expected $expected"
    FAIL=$((FAIL+1))
  fi
}

echo "═══════════════════════════════"
echo "  GeniusOS v11 Health Check"
echo "  Target: $BASE_URL"
echo "═══════════════════════════════"

check "Root redirect"           "$BASE_URL"                        302
check "Login page"              "$BASE_URL/login"                  200
check "Signup page"             "$BASE_URL/signup"                 200
check "Auth API accessible"     "$BASE_URL/api/auth/session"       200
check "Chat API (unauth)"       "$BASE_URL/api/chat/history"       401
check "Documents API (unauth)"  "$BASE_URL/api/documents"          401
check "Staff API (unauth)"      "$BASE_URL/api/staff"              401

echo "═══════════════════════════════"
echo "  Results: $PASS passed, $FAIL failed"
echo "═══════════════════════════════"

[ "$FAIL" -eq 0 ] && exit 0 || exit 1
```

**PHASE 7 GATE:**
```bash
bash scripts/health-check.sh https://YOUR-PRODUCTION-URL.vercel.app
# All checks must be ✅ before advancing
```

---

## 🔄 SELF-OPTIMIZATION LOOP

After all phases complete and health checks pass, execute the following optimization loop. **Repeat until all items score GREEN.**

```
OPTIMIZATION LOOP v1:

1. PERFORMANCE AUDIT
   - Run `npx @next/bundle-analyzer` → identify bundles > 250KB
   - Check Lighthouse scores (target: Performance > 90, A11y > 90, Best Practices > 95)
   - Add dynamic imports for heavy components (PDF viewer, chart libs)
   - Add `loading.tsx` files to all dashboard routes for streaming UI
   - Add `error.tsx` files to all routes for error boundaries

2. DATABASE OPTIMIZATION
   - Review Prisma queries in all GET routes
   - Add `.select()` to every query to avoid over-fetching
   - Add indexes to frequently queried fields:
     npx prisma migrate dev --name add_indexes
     → Add @@index([userId]) on Chat, Document, AuditEntry
     → Add @@index([organizationId]) on Integration, AuditEntry
     → Add @@index([createdAt]) on Chat, AuditEntry
   - Add pagination to all list endpoints (cursor-based, limit 20)

3. SECURITY HARDENING  
   - Add rate limiting to: /api/auth/login (5 req/min), /api/chat (20 req/min)
   - Validate all inputs with Zod schemas
   - Ensure no raw error messages leak to client (sanitize 500 responses)
   - Add CORS headers to API routes
   - Verify all routes check organization ownership before data access
   - Add Content Security Policy headers in next.config.ts

4. UX POLISH PASS
   - Every loading state: skeleton that matches actual content layout
   - Every error state: clear message + retry/recover action
   - Every empty state: illustration + primary CTA
   - Form validation: inline field errors on blur, not just on submit
   - Chat: add copy button to each AI message
   - Chat: add regenerate button on last AI message
   - Documents: add progress bar for upload + KB processing
   - Integrations: show real-time namespace count in configure modal

5. EDGE CASES
   - Handle Pinecone API key revoked → show clear error in integration status
   - Handle OpenAI API error → show user-friendly retry message in chat
   - Handle file too large → show size limit error before upload starts
   - Handle empty Pinecone namespace → skip gracefully (don't error)
   - Handle session expiry mid-chat → auto-redirect to login

6. RE-RUN FULL TEST SUITE
   npm run test
   npx playwright test
   bash scripts/health-check.sh $PROD_URL
   
   → If any test RED: fix immediately, re-run that specific test
   → If all GREEN: LOOP COMPLETE ✅
```

---

## 🎨 DESIGN SYSTEM REFERENCE

### Color Tokens
```css
/* Dark Mode (default) */
--bg-base:         #0A0A0F;   /* page background */
--bg-surface:      #12121A;   /* cards, sidebar */
--bg-elevated:     #1A1A26;   /* modals, dropdowns */
--bg-hover:        #22223A;   /* hover states */
--border-subtle:   #2A2A3A;   /* dividers */
--border-default:  #3A3A5A;   /* input borders */
--accent-indigo:   #6366F1;   /* primary action */
--accent-violet:   #8B5CF6;   /* secondary accent */
--accent-glow:     rgba(99,102,241,0.12);
--text-primary:    #F0F0FF;
--text-secondary:  #9090B0;
--text-muted:      #505070;

/* Light Mode */
--bg-base:         #F8F8FC;
--bg-surface:      #FFFFFF;
--bg-elevated:     #F0F0F8;
--bg-hover:        #E8E8F5;
--border-subtle:   #E0E0EE;
--border-default:  #C8C8DC;
--text-primary:    #0A0A1A;
--text-secondary:  #4A4A6A;
--text-muted:      #8A8AAA;
```

### Typography
```css
font-family-primary: 'DM Sans', system-ui, sans-serif;
font-family-mono:    'JetBrains Mono', monospace;

/* Scale */
--text-xs:    0.75rem;   /* 12px — labels, badges */
--text-sm:    0.875rem;  /* 14px — body, form fields */
--text-base:  1rem;      /* 16px — default */
--text-lg:    1.125rem;  /* 18px — card titles */
--text-xl:    1.25rem;   /* 20px — page subtitles */
--text-2xl:   1.5rem;    /* 24px — page titles */
--text-3xl:   1.875rem;  /* 30px — hero text */
```

### Component Patterns
```
Cards:        bg-surface, border border-subtle, rounded-xl, p-5
              hover:border-border-default transition
              
Modals:       bg-elevated, rounded-2xl, shadow-2xl
              backdrop: bg-black/60 backdrop-blur-sm
              
Buttons:      Primary: bg-accent-indigo hover:bg-indigo-500 text-white rounded-lg px-4 py-2
              Secondary: bg-surface border border-border-default hover:bg-hover rounded-lg
              Danger: bg-error/10 text-error hover:bg-error/20 border border-error/30
              
Inputs:       bg-surface border border-border-default rounded-lg px-3 py-2
              focus:border-accent-indigo focus:ring-2 focus:ring-accent-glow
              
Status badges: Connected: bg-success/10 text-success border border-success/20
               Pending: bg-warning/10 text-warning border border-warning/20
               Error: bg-error/10 text-error border border-error/20
               
Sidebar items: px-3 py-2 rounded-lg text-sm
               active: bg-accent-glow text-accent-indigo border-l-2 border-accent-indigo
               inactive: text-text-secondary hover:text-text-primary hover:bg-hover
```

---

## ⚠️ CRITICAL IMPLEMENTATION RULES

1. **NEVER expose API keys in client-side code.** All Pinecone keys are encrypted in DB, decrypted server-side only.

2. **ALL database queries MUST scope to the authenticated user's organizationId.** Never return data from other organizations.

3. **EVERY API route MUST:**
   - Validate the session (401 if missing)
   - Validate the user's organization owns the requested resource (403 if not)
   - Validate input with Zod
   - Return proper HTTP status codes
   - Log sensitive actions to audit trail

4. **STREAMING:** Use Vercel AI SDK `streamText` function. Never buffer the full response before sending.

5. **PINECONE QUERIES:** Always run in parallel across namespaces using `Promise.all`. Never sequential.

6. **DOCUMENT PROCESSING:** Run in background (don't block the API response). Return immediately with job ID, update document status when complete.

7. **PASSWORDS:** Always use bcryptjs with rounds=12. Never store or log plain text passwords.

8. **ERRORS:** Never send raw Prisma/OpenAI/Pinecone error messages to the client. Sanitize to: `{ error: "user-friendly message", code: "ERROR_CODE" }`.

9. **FILE UPLOADS:** Validate MIME type server-side (not just extension). Max 10MB enforced server-side.

10. **TYPESCRIPT:** No `any` types. No `@ts-ignore`. Strict mode must pass.

---

## 📊 SUCCESS CRITERIA — FINAL SIGN-OFF

The build is **COMPLETE** only when ALL of the following are true:

### Functional Requirements
- [ ] User can sign up, log in, and log out
- [ ] User can have a streaming AI conversation
- [ ] RAG pipeline retrieves relevant context from Pinecone during chat
- [ ] User can upload documents and add them to Knowledge Base
- [ ] User can connect Pinecone integration and select namespaces
- [ ] AI personality customization affects chat responses
- [ ] Staff management with role-based permissions works end-to-end
- [ ] Audit log captures all queries with session replay
- [ ] Dark/light theme persists correctly
- [ ] All 10 pages render and function correctly

### Technical Requirements
- [ ] `npm run build` succeeds (0 errors, 0 warnings)
- [ ] `npx tsc --noEmit` shows 0 TypeScript errors
- [ ] `npm run test` shows 0 test failures
- [ ] `npx playwright test` shows 0 test failures
- [ ] Lighthouse Performance score > 90
- [ ] Production deployment live on Vercel
- [ ] Railway PostgreSQL connected and migrated
- [ ] All health checks pass

### Quality Requirements
- [ ] Mobile responsive at 375px
- [ ] Loading states on all async operations
- [ ] Error states on all potential failure points
- [ ] Empty states guide users to first actions
- [ ] No console errors in production
- [ ] Toast notifications for all user actions

---

## 🔁 LOOP PROTOCOL

If any gate check fails:
1. **IDENTIFY** the failing component
2. **DIAGNOSE** root cause (read error, trace call stack)
3. **FIX** the specific issue
4. **RE-TEST** that specific gate check
5. **IF** all gate checks for the phase pass → advance to next phase
6. **IF** a fix introduces a regression → fix regression first, re-run all phase tests
7. **NEVER** advance with a known failing test

After Phase 7 + Optimization Loop:
- Re-run the full test suite one final time
- Run health checks against production
- All green → **BUILD COMPLETE** ✅

---

*GeniusOS v11 — Built by the team. Tested by the team. Deployed by the team.*
*Zero compromises. Zero skipped tests. Zero known bugs at ship.*
