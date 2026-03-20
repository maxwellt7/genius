# GeniusOS v11 — Full Rebuild Project Brief
**Author:** Senior Developer (Architecture & Implementation Spec)
**Date:** March 20, 2026
**Source Reference:** geniusoswebv10.vercel.app (existing production app)
**Target:** Complete ground-up rebuild suitable for Claude Code / Cursor implementation

---

## 1. Executive Summary

GeniusOS is a **multi-tenant AI business operating system** that gives business owners a personalized AI assistant backed by their own knowledge base (Pinecone vector DB), uploaded documents, and customizable AI personality. It includes team/staff management with role-based permissions, a full audit log, and chat history management.

The app is currently deployed on Vercel as a Next.js application with Pinecone as the vector store backend. This brief documents every feature, page, component, and interaction for a complete rebuild.

---

## 2. Tech Stack (Observed / Recommended)

### Current Stack (v10)
- **Frontend:** Next.js (React), client-side rendered SPA with route-based pages
- **Styling:** Tailwind CSS (dark/light theme toggle)
- **Auth:** Email/password authentication (sign in / sign up / forgot password)
- **Vector DB:** Pinecone (multiple indexes, namespace-level resource selection)
- **LLM:** OpenAI API (inferred from chat functionality)
- **Document Storage:** File upload system (PDF support confirmed, up to 7.7 MB observed)
- **Deployment:** Vercel
- **Database:** Likely MongoDB or PostgreSQL (user accounts, chat history, staff, audit logs)

### Recommended Stack (v11 Rebuild)
- **Framework:** Next.js 14+ (App Router)
- **Auth:** NextAuth.js or Clerk
- **Database:** PostgreSQL via Prisma ORM (or Supabase)
- **Vector DB:** Pinecone
- **LLM:** OpenAI API (GPT-4o / GPT-4o-mini) with streaming
- **File Storage:** Vercel Blob or S3
- **Styling:** Tailwind CSS + shadcn/ui
- **Deployment:** Vercel

---

## 3. Application Architecture

### 3.1 Route Structure
```
/                    → Redirect to /chat (if authenticated) or login
/login               → Sign in page (email + password)
/signup              → Registration page
/chat                → Main AI chat interface (Home)
/history             → Chat history browser
/documents           → Document management
/knowledge           → Knowledge Base management (4 sub-tabs)
/staff               → Staff/team management
/audit               → Audit log viewer
/profile             → User profile
/settings            → Account settings
```

### 3.2 Layout Structure
- **Persistent left sidebar** (all authenticated pages):
  - Navigation links: Home, History, Documents, Knowledge Base, Staff, Audit Log, Profile, Settings
  - Theme toggle button (Dark Mode / Light Mode)
  - Logout button
- **Main content area** (right side, scrollable)
- **Responsive design** (sidebar likely collapses on mobile)

### 3.3 Authentication Flow
- Email/password sign in
- Sign up with account creation
- Forgot password (button exists, was disabled in current state)
- Session-based auth (redirects to login if unauthenticated)
- Staff members get their own login with scoped permissions

---

## 4. Page-by-Page Feature Specification

### 4.1 Chat Page (`/chat`) — HOME
**Purpose:** Primary AI assistant interface

**UI Elements:**
- "New Chat" button (top of main area)
- Welcome message: "Welcome back, {firstName}!"
- Subtitle: "What would you like to work on?"
- Chat input: textbox with placeholder "Ask Anything"
- "Send message" button
- "+ Document" button (attach documents to chat context)
- "Auto" button (likely model/mode selector)

**Behavior:**
- User types message → sends to AI → gets streaming response
- Can attach documents to provide context for the conversation
- "Auto" likely toggles between AI models or retrieval modes
- Each conversation gets a unique session ID
- Chat uses knowledge base (Pinecone) for RAG (Retrieval Augmented Generation)
- AI personality is customizable (name, tone, response length, style — configured in KB > AI Settings)

**Data Model:**
```
Chat {
  id: string (session ID)
  userId: string (owner)
  title: string (auto-generated summary)
  messages: Message[]
  documents: Document[] (attached)
  createdAt: datetime
  updatedAt: datetime
  isKnowledgeBase: boolean (if promoted to KB)
}

Message {
  id: string
  chatId: string
  role: "user" | "assistant"
  content: string
  timestamp: datetime
}
```

### 4.2 Chat History (`/history`)
**Purpose:** Browse, search, and manage all past conversations

**UI Elements:**
- Page title: "Chat History"
- Subtitle: "View and manage all your conversations"
- Search box: "Search conversations..."
- Conversations grouped by date (headings like "March 20, 2026", "January 30, 2026")
- Count per date group: "(X conversations)"
- Each conversation card shows:
  - Auto-generated title/summary (heading)
  - Description/preview paragraph (truncated)
  - Created/Updated timestamps
  - Document count if any attached
  - "Add to Knowledge Base" button OR "Remove from Knowledge Base" button (toggle)
  - "Delete chat" button

**Behavior:**
- Conversations are auto-titled/summarized by the AI
- Can promote any conversation to Knowledge Base (makes it retrievable in future chats)
- Can delete conversations
- Search filters conversations by content
- Clicking a conversation opens it (resumes the chat)

### 4.3 Documents (`/documents`)
**Purpose:** Upload, manage, and organize files

**UI Elements:**
- Page title: "Documents"
- Subtitle: "{N} documents uploaded"
- Search box: "Search documents..."
- Documents grouped by time period (e.g., "Older")
- Each document card shows:
  - Filename (heading)
  - File size + upload date
  - Knowledge Base badge (if added to KB)
  - "Preview" button
  - "Download" button
  - "Remove from Knowledge Base" / "Add to Knowledge Base" toggle button
  - "Delete" button

**Supported Files:** PDF confirmed (up to ~8 MB observed). Likely also supports txt, docx, csv.

**Behavior:**
- Upload via "Add Document" button (in Knowledge Base) or "+ Document" in chat
- Documents are parsed/chunked and can be added to Knowledge Base (vectorized into Pinecone)
- Each document added to KB creates a corresponding KB chat entry
- Preview renders the document in-browser
- Download serves the original file

**Data Model:**
```
Document {
  id: string
  userId: string
  filename: string
  fileSize: number (bytes)
  mimeType: string
  storagePath: string
  isInKnowledgeBase: boolean
  knowledgeBaseChatId: string? (linked KB chat)
  uploadedAt: datetime
}
```

### 4.4 Knowledge Base (`/knowledge`)
**Purpose:** Central hub for managing all AI knowledge sources — documents, integrations, chat history, and AI personality

**Has 4 sub-tabs:**

#### 4.4.1 Documents Tab
- Header stats: "{N} documents {X} MB"
- Search box: "Search documents..."
- Filter dropdown: "All Chats" + individual KB chat options
- "Add Document" button
- Document cards (same as /documents but scoped to KB items):
  - Filename, size, KB chat badge, date
  - Download, Remove from KB, Delete buttons

#### 4.4.2 Integrations Tab
- Header stats: "{N} integrations {N} connected"
- Search box: "Search integrations..."
- Status filter dropdown: All Status, Connected, Pending, Error, Disconnected
- "Add Integration" button
- Integration cards:
  - Name (e.g., "Pinecone 3")
  - Type badge (e.g., "pinecone")
  - Connection status: Connected / Pending / Error / Disconnected
  - "Selected Resources:" list (namespace names displayed as tags)
  - "Configure" button → opens modal
  - "Disconnect integration" button

**Integration Configure Modal:**
- Title: "Select Resources"
- Close button (X)
- Description: "Select which resources you want to use with this integration"
- Limit notice: "Up to 15 namespaces per index. Max 5 integrations total."
- **Pinecone Index Selector** (dropdown with all available indexes):
  - Observed indexes: n8n-templates-v2, n8n-templates, media, fitness-programming, ghl-content-hub, comprehensive-knowledge-base-v2, ghl-content-hub-v2, meta, maxs-stacks, personal-life, chat-embeddings, chat-embeddings-v2, founders-brain, easy-yes-offer, comprehensive-knowledge-base, personal-life-v2
- **Namespace list** (for selected index):
  - Each namespace shows: name, item count, vector count
  - Checkbox selection per namespace
  - "Select All" / "Deselect All" toggle
  - Counter: "X of Y selected"
- "Skip" button
- "Save Selection (N)" button

**Data Model:**
```
Integration {
  id: string
  userId: string
  name: string (user-assigned, e.g., "Pinecone 3")
  type: "pinecone" (extensible to other vector DBs)
  status: "connected" | "pending" | "error" | "disconnected"
  config: {
    apiKey: string (encrypted)
    environment: string
    indexName: string
    selectedNamespaces: string[]
  }
  createdAt: datetime
  updatedAt: datetime
}
```

#### 4.4.3 Chats Tab
- Header stats: "{N} chats"
- Search box: "Search chats..."
- Lists conversations that have been promoted to Knowledge Base
- Each entry shows:
  - Chat title (prefixed with "KB: " for document-based chats)
  - Created/Updated dates
  - Document count
  - "Remove from Knowledge Base" button
  - "Delete chat" button

#### 4.4.4 AI Settings Tab
- Header: "Personalize your AI assistant"

**AI Name:**
- Input field: "Enter AI name..."
- Helper text: "This name will be used when the AI introduces itself"

**Personality Section:**

*Tone:*
- Slider/toggle: Casual ←→ Formal

*Response Length:*
- Slider/toggle: Concise ←→ Detailed

*Style:*
- Slider/toggle: Friendly ←→ Professional

**Preview:**
- Live preview of how the AI would greet based on current settings
- Example: `"Hey! I'm Max. What do you need?"` (casual/concise/friendly)

**Data Model:**
```
AISettings {
  userId: string
  aiName: string
  tone: number (0-100, casual to formal)
  responseLength: number (0-100, concise to detailed)
  style: number (0-100, friendly to professional)
}
```

### 4.5 Staff Management (`/staff`)
**Purpose:** Add and manage team members who can access the AI system with scoped permissions

**UI Elements:**
- Page title: "Staff Management"
- Subtitle: "Manage your team members and their roles"
- "Add Staff" button
- Search box: "Search staff by name, email, or role..."
- Department filter dropdown: "All Departments" + department options (e.g., Technology)
- Section heading: "Active Staff (N)"
- Staff cards:
  - Name (heading)
  - Account status: "Active" badge
  - "View as {Name}" button (impersonation for testing)
  - "Edit staff member" button
  - "Delete staff member" button
  - Details: email, role (e.g., CTO), department (e.g., Technology), permissions count

**Behavior:**
- Owner can add staff members who get their own login
- Staff have department assignments and role titles
- Granular permissions system (observed: "11 permissions granted")
- "View as" feature lets owner see the app from staff member's perspective
- Staff actions are tracked in the Audit Log

**Data Model:**
```
StaffMember {
  id: string
  organizationId: string (owner's account)
  firstName: string
  lastName: string
  email: string
  role: string (e.g., "CTO")
  department: string (e.g., "Technology")
  status: "active" | "inactive" | "invited"
  permissions: Permission[]
  createdAt: datetime
  lastLoginAt: datetime
}

Permission {
  resource: string (e.g., "knowledge_base", "documents", "chat", "staff", "audit", "settings")
  actions: ("read" | "write" | "delete" | "admin")[]
}
```

### 4.6 Audit Log (`/audit`)
**Purpose:** Monitor all user and staff activity for security and compliance

**UI Elements:**
- Page title: "Audit Log"
- Subtitle: "Monitor staff activity and data access"
- Stats: "{N} total records"
- Filters:
  - Staff member dropdown: "All Staff" + individual staff names
  - Action type dropdown: "All Actions", Queries, Views, Exports
  - Date range: Start Date / End Date pickers
- Log entries showing:
  - User name + role (e.g., "Max Mayes CEO")
  - Action type: "Message:" with content
  - Query metadata: character count
  - Session ID (truncated with "Click to view full conversation" link)
  - Timestamp
  - IP address

**Data Model:**
```
AuditEntry {
  id: string
  organizationId: string
  userId: string
  userName: string
  userRole: string
  action: "query" | "view" | "export" | "login" | "settings_change"
  details: {
    message?: string
    queryLength?: number
    sessionId?: string
    resourceAccessed?: string
  }
  ipAddress: string
  timestamp: datetime
}
```

### 4.7 Profile (`/profile`)
**Purpose:** View and edit personal/company information

**UI Elements:**
- Page title: "Profile"
- Subtitle: "Manage your personal information and account details"
- Display fields:
  - First Name
  - Last Name
  - Company Name
  - Helper: "This is displayed to your staff members"
  - Email
  - Website (clickable link)
- "Edit Profile" button (toggles fields to editable)

**Data Model:**
```
UserProfile {
  id: string
  firstName: string
  lastName: string
  companyName: string
  email: string
  website: string
  avatarUrl?: string
}
```

### 4.8 Settings (`/settings`)
**Purpose:** Account preferences, security, and danger zone actions

**Sections:**

**Account Settings:**
- Email Notifications toggle (checkbox, currently checked)

**Preferences:**
- Theme: Dark Mode / Light Mode toggle button
- Language: Dropdown (English, Spanish, French, German)

**Security:**
- Change Password button

**Danger Zone:**
- Logout button
- Delete Account button (permanent, destructive)

---

## 5. Core System Architecture

### 5.1 RAG Pipeline (Critical Path)
```
User Message → 
  1. Embed query (OpenAI embeddings API)
  2. Query Pinecone (selected namespaces from user's integrations)
  3. Retrieve top-K relevant chunks
  4. Build context prompt:
     - System prompt (based on AI Settings: name, tone, length, style)
     - Retrieved context chunks
     - Chat history (conversation memory)
     - Attached document content (if any)
  5. Send to LLM (OpenAI GPT-4o)
  6. Stream response back to UI
  7. Log to audit trail
  8. Save to chat history
```

### 5.2 Document Processing Pipeline
```
Upload PDF/Doc →
  1. Store original file (S3/Vercel Blob)
  2. Extract text (PDF parser)
  3. Chunk text (semantic chunking, ~500-1000 tokens per chunk)
  4. Generate embeddings (OpenAI embeddings API)
  5. Upsert to Pinecone (user's selected index/namespace)
  6. Create DB record linking document → KB
  7. Create KB chat entry for the document
```

### 5.3 Multi-Tenancy Model
- Each user (business owner) is an "organization"
- Owner creates staff members under their org
- All data (chats, documents, integrations, settings) is scoped to the org
- Staff permissions control access per resource
- Audit log tracks all staff activity
- "View as" impersonation for owner to test staff views

### 5.4 Integration Architecture
- Pinecone is the primary (and currently only) integration type
- Users can connect up to 5 integrations total
- Each integration connects to one Pinecone index
- Up to 15 namespaces selectable per index
- The system dynamically lists available indexes and namespaces from the user's Pinecone account
- Resources (namespaces) appear as selectable tags with vector counts

---

## 6. API Routes Specification

### Auth
```
POST /api/auth/login        { email, password } → { token, user }
POST /api/auth/signup       { email, password, firstName, lastName, companyName } → { token, user }
POST /api/auth/forgot       { email } → { success }
POST /api/auth/reset        { token, newPassword } → { success }
POST /api/auth/logout       → { success }
```

### Chat
```
POST /api/chat/send         { message, chatId?, documentIds?, integrationIds? } → SSE stream
GET  /api/chat/history      → { chats[] }
GET  /api/chat/:id          → { chat, messages[] }
POST /api/chat/new          → { chatId }
DELETE /api/chat/:id        → { success }
POST /api/chat/:id/kb       → { success } (add to knowledge base)
DELETE /api/chat/:id/kb     → { success } (remove from KB)
```

### Documents
```
POST /api/documents/upload  multipart/form-data → { document }
GET  /api/documents         → { documents[] }
GET  /api/documents/:id     → { document, preview? }
DELETE /api/documents/:id   → { success }
POST /api/documents/:id/kb  → { success } (add to KB)
DELETE /api/documents/:id/kb → { success } (remove from KB)
GET  /api/documents/:id/download → file stream
```

### Knowledge Base
```
GET  /api/knowledge/documents     → { documents[] }
GET  /api/knowledge/integrations  → { integrations[] }
GET  /api/knowledge/chats         → { chats[] }
GET  /api/knowledge/ai-settings   → { settings }
PUT  /api/knowledge/ai-settings   { aiName, tone, responseLength, style } → { settings }
```

### Integrations
```
POST /api/integrations            { type, name, config } → { integration }
GET  /api/integrations/:id        → { integration }
PUT  /api/integrations/:id        { selectedNamespaces, indexName } → { integration }
DELETE /api/integrations/:id      → { success }
GET  /api/integrations/:id/indexes    → { indexes[] } (list Pinecone indexes)
GET  /api/integrations/:id/namespaces?index=X → { namespaces[] } (list namespaces + vector counts)
```

### Staff
```
POST /api/staff              { email, firstName, lastName, role, department, permissions } → { staff }
GET  /api/staff              → { staff[] }
GET  /api/staff/:id          → { staff }
PUT  /api/staff/:id          { ...updates } → { staff }
DELETE /api/staff/:id        → { success }
POST /api/staff/:id/impersonate → { impersonationToken }
```

### Audit
```
GET  /api/audit              ?staffId&action&startDate&endDate → { entries[], total }
GET  /api/audit/:sessionId   → { fullConversation }
```

### Profile & Settings
```
GET  /api/profile            → { profile }
PUT  /api/profile            { firstName, lastName, companyName, website } → { profile }
PUT  /api/settings           { emailNotifications, theme, language } → { settings }
PUT  /api/settings/password  { currentPassword, newPassword } → { success }
DELETE /api/account           → { success } (permanent delete)
```

---

## 7. Database Schema (Prisma)

```prisma
model User {
  id                String         @id @default(cuid())
  email             String         @unique
  passwordHash      String
  firstName         String
  lastName          String
  companyName       String?
  website           String?
  avatarUrl         String?
  role              UserRole       @default(OWNER)
  organizationId    String?
  organization      Organization?  @relation(fields: [organizationId], references: [id])
  aiSettings        AISettings?
  settings          UserSettings?
  chats             Chat[]
  documents         Document[]
  auditEntries      AuditEntry[]
  createdAt         DateTime       @default(now())
  updatedAt         DateTime       @updatedAt
}

model Organization {
  id              String          @id @default(cuid())
  ownerId         String          @unique
  members         User[]
  integrations    Integration[]
  createdAt       DateTime        @default(now())
}

model AISettings {
  id              String    @id @default(cuid())
  userId          String    @unique
  user            User      @relation(fields: [userId], references: [id])
  aiName          String    @default("Assistant")
  tone            Int       @default(50)  // 0=casual, 100=formal
  responseLength  Int       @default(50)  // 0=concise, 100=detailed
  style           Int       @default(50)  // 0=friendly, 100=professional
}

model Chat {
  id              String    @id @default(cuid())
  userId          String
  user            User      @relation(fields: [userId], references: [id])
  title           String?
  summary         String?
  isKnowledgeBase Boolean   @default(false)
  messages        Message[]
  documents       Document[] @relation("ChatDocuments")
  createdAt       DateTime  @default(now())
  updatedAt       DateTime  @updatedAt
}

model Message {
  id        String   @id @default(cuid())
  chatId    String
  chat      Chat     @relation(fields: [chatId], references: [id], onDelete: Cascade)
  role      String   // "user" | "assistant" | "system"
  content   String   @db.Text
  createdAt DateTime @default(now())
}

model Document {
  id                String   @id @default(cuid())
  userId            String
  user              User     @relation(fields: [userId], references: [id])
  filename          String
  fileSize          Int
  mimeType          String
  storagePath       String
  isInKnowledgeBase Boolean  @default(false)
  knowledgeBaseChatId String?
  chats             Chat[]   @relation("ChatDocuments")
  uploadedAt        DateTime @default(now())
}

model Integration {
  id              String    @id @default(cuid())
  organizationId  String
  organization    Organization @relation(fields: [organizationId], references: [id])
  name            String
  type            String    @default("pinecone")
  status          String    @default("pending") // connected|pending|error|disconnected
  apiKey          String    // encrypted
  environment     String?
  indexName       String?
  selectedNamespaces String[] // array of namespace names
  createdAt       DateTime  @default(now())
  updatedAt       DateTime  @updatedAt
}

model AuditEntry {
  id              String    @id @default(cuid())
  organizationId  String
  userId          String
  user            User      @relation(fields: [userId], references: [id])
  userName        String
  userRole        String
  action          String    // query|view|export|login|settings_change
  message         String?   @db.Text
  queryLength     Int?
  sessionId       String?
  ipAddress       String?
  createdAt       DateTime  @default(now())
}

model UserSettings {
  id                  String  @id @default(cuid())
  userId              String  @unique
  user                User    @relation(fields: [userId], references: [id])
  emailNotifications  Boolean @default(true)
  theme               String  @default("dark")
  language            String  @default("en")
}

enum UserRole {
  OWNER
  STAFF
}
```

---

## 8. Key Implementation Notes

### 8.1 Chat Streaming
- Use Server-Sent Events (SSE) or Vercel AI SDK's `useChat` hook
- Stream tokens from OpenAI API directly to the client
- Save complete message to DB after stream finishes

### 8.2 Pinecone Integration Flow
1. User provides Pinecone API key
2. System lists all available indexes via Pinecone API
3. User selects an index
4. System lists all namespaces within that index (with vector counts)
5. User selects up to 15 namespaces
6. On chat query, system queries selected namespaces for relevant context

### 8.3 Document → KB Pipeline
1. Upload file → store in blob storage
2. Parse text content (use `pdf-parse` for PDFs)
3. Chunk into segments (use LangChain text splitter or similar)
4. Generate embeddings via OpenAI `text-embedding-3-small`
5. Upsert chunks to Pinecone under user's namespace
6. Mark document as KB-enabled in DB

### 8.4 AI Personality System
The AI Settings (name, tone, response length, style) should be injected into the system prompt:
```
You are {aiName}, an AI assistant for {companyName}.
Tone: {casual/formal based on slider}
Response style: {concise/detailed based on slider}
Demeanor: {friendly/professional based on slider}
```

### 8.5 Staff Permissions
- 11 observed permissions (likely granular per-resource CRUD)
- Staff see the same UI but with restricted access based on permissions
- "View as" creates a temporary session with staff member's permission scope
- All staff queries are logged to audit trail with IP address

### 8.6 Theme System
- Dark/Light mode toggle persisted to user settings
- Applied via Tailwind's `dark:` classes or CSS variables
- Toggle available in sidebar (all pages) and Settings page

### 8.7 Auto-Generated Chat Titles
- After first exchange in a conversation, send a background request to generate a title/summary
- Store as `chat.title` and `chat.summary`
- Display in History page grouped by date

---

## 9. File/Folder Structure (Recommended)

```
src/
├── app/
│   ├── (auth)/
│   │   ├── login/page.tsx
│   │   ├── signup/page.tsx
│   │   └── layout.tsx
│   ├── (dashboard)/
│   │   ├── chat/page.tsx
│   │   ├── history/page.tsx
│   │   ├── documents/page.tsx
│   │   ├── knowledge/page.tsx
│   │   ├── staff/page.tsx
│   │   ├── audit/page.tsx
│   │   ├── profile/page.tsx
│   │   ├── settings/page.tsx
│   │   └── layout.tsx (sidebar + auth guard)
│   ├── api/
│   │   ├── auth/[...]/route.ts
│   │   ├── chat/route.ts
│   │   ├── documents/route.ts
│   │   ├── knowledge/route.ts
│   │   ├── integrations/route.ts
│   │   ├── staff/route.ts
│   │   ├── audit/route.ts
│   │   ├── profile/route.ts
│   │   └── settings/route.ts
│   └── layout.tsx
├── components/
│   ├── ui/ (shadcn components)
│   ├── sidebar.tsx
│   ├── chat-input.tsx
│   ├── chat-message.tsx
│   ├── document-card.tsx
│   ├── integration-card.tsx
│   ├── integration-config-modal.tsx
│   ├── staff-card.tsx
│   ├── audit-entry.tsx
│   ├── ai-settings-form.tsx
│   └── theme-toggle.tsx
├── lib/
│   ├── db.ts (Prisma client)
│   ├── auth.ts
│   ├── pinecone.ts
│   ├── openai.ts
│   ├── embeddings.ts
│   ├── document-parser.ts
│   ├── chunker.ts
│   └── audit.ts
├── hooks/
│   ├── useChat.ts
│   ├── useDocuments.ts
│   ├── useIntegrations.ts
│   └── useAudit.ts
└── types/
    └── index.ts
```

---

## 10. Build Priority Order

### Phase 1: Foundation
1. Next.js project setup with Tailwind + shadcn/ui
2. Auth system (login/signup/session management)
3. Database schema + Prisma setup
4. Sidebar layout + routing
5. Theme toggle (dark/light)

### Phase 2: Core Chat
6. Chat page UI (input, messages, streaming)
7. OpenAI integration (chat completions with streaming)
8. Chat history page
9. Auto-generated chat titles/summaries

### Phase 3: Knowledge Base
10. Document upload + storage
11. PDF parsing + text extraction
12. Pinecone integration setup (connect, list indexes/namespaces)
13. Document → embeddings → Pinecone pipeline
14. RAG: query Pinecone on chat, inject context
15. Knowledge Base page (all 4 tabs)
16. AI Settings (personality customization)

### Phase 4: Team & Security
17. Staff management (CRUD + permissions)
18. Role-based access control
19. "View as" impersonation
20. Audit log (logging + viewer)

### Phase 5: Polish
21. Profile page
22. Settings page
23. Search across all pages
24. Error handling + loading states
25. Mobile responsive design
26. Performance optimization

---

## 11. Environment Variables Required

```env
# Database
DATABASE_URL=

# Auth
NEXTAUTH_SECRET=
NEXTAUTH_URL=

# OpenAI
OPENAI_API_KEY=

# Pinecone (system-level, users provide their own keys)
# No system-level Pinecone key needed — users connect their own

# File Storage
BLOB_READ_WRITE_TOKEN= (Vercel Blob)
# or
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_S3_BUCKET=

# Encryption (for storing user API keys)
ENCRYPTION_KEY=
```

---

*This brief captures the complete GeniusOS v10 application as observed on March 20, 2026. Every page, feature, interaction, data model, and architectural pattern has been documented for a faithful rebuild.*
