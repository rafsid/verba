# Technical Design Document (TDD)
## ArtInt - AI Writing Assistant

**Version:** 1.0  
**Last Updated:** August 21, 2025  
**Status:** In Development  

---

## 1. System Architecture Overview

### 1.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Client Layer                              │
├─────────────────────────────────────────────────────────────────┤
│  Custom Editor       │  Desktop App      │  Browser Extension     │
│  (Verba + Glass UI) │  (Electron)       │  (Chrome/Firefox)      │
└────────────────────┴───────────────────┴────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                         API Gateway                              │
│                    (Verba FastAPI + Custom Endpoints)            │
└─────────────────────────────────────────────────────────────────┘
                                │
        ┌───────────────────────┼───────────────────────┐
        ▼                       ▼                       ▼
┌──────────────┐      ┌──────────────┐      ┌──────────────────┐
│   Core API   │      │   AI Service │      │ Publishing API   │
│   (Verba)    │      │  (Streaming)  │      │   (Custom)       │
└──────────────┘      └──────────────┘      └──────────────────┘
        │                       │                       │
        ▼                       ▼                       ▼
┌─────────────────────────────────────────────────────────────────┐
│                        Data Layer                                │
├──────────────┬────────────────┬────────────────┬────────────────┤
│   Weaviate   │     Redis      │   Weaviate     │  S3/R2 Storage │
│ (Vector DB)  │   (Caching)    │  (Embeddings)  │   (Files)      │
└──────────────┴────────────────┴────────────────┴────────────────┘
```

### 1.2 Component Architecture

```typescript
// Core components structure
src/
├── app/                    # Next.js 14 app directory
│   ├── (auth)/            # Authentication routes
│   ├── (editor)/          # Main editor interface
│   ├── (marketing)/       # Landing pages
│   └── api/               # API routes
├── components/
│   ├── editor/            # Editor components
│   │   ├── Editor.tsx     # Main editor component
│   │   ├── Toolbar.tsx    # Editor toolbar
│   │   └── Completions.tsx # AI completion UI
│   ├── ui/                # Shared UI components
│   └── layouts/           # Layout components
├── lib/
│   ├── ai/                # AI provider integrations
│   ├── auth/              # Authentication logic
│   ├── db/                # Database utilities
│   └── utils/             # Shared utilities
├── services/
│   ├── completion/        # AI completion service
│   ├── context/           # Context management
│   ├── publishing/        # Publishing integrations
│   └── style/             # Style learning service
└── types/                 # TypeScript definitions
```

---

## 2. Technology Stack

### 2.1 Frontend Stack
- **Foundation**: Weaviate Verba (React + TypeScript)
- **Language**: TypeScript 5.3+
- **Styling**: Tailwind CSS 3.4 + Custom Glass Morphism
- **UI Components**: Custom Glass UI + Verba's component library
- **Editor**: Custom editor built on Verba's foundation
- **State Management**: Verba's state management + custom extensions
- **Forms**: React Hook Form + Zod
- **Animation**: Framer Motion
- **Icons**: Lucide React

### 2.2 Backend Stack
- **Runtime**: Python 3.11+ (via Verba)
- **Framework**: FastAPI (via Verba) + Custom endpoints
- **Database**: Weaviate (vector database via Verba)
- **Cache**: Redis (via Verba)
- **Vector DB**: Weaviate (native integration)
- **File Storage**: Cloudflare R2 / AWS S3
- **Queue**: Celery (Python-based)
- **WebSockets**: FastAPI WebSockets

### 2.3 AI/ML Stack
- **Primary**: Anthropic Claude 3.5 Sonnet
- **Secondary**: OpenAI GPT-4
- **Tertiary**: Google Gemini Pro
- **Local**: Ollama, MLX (Mac), vLLM
- **Router**: OpenRouter API
- **Embeddings**: OpenAI text-embedding-3-small
- **SDK**: Vercel AI SDK

### 2.4 Infrastructure
- **Hosting**: Vercel (Frontend) + Docker (Backend)
- **Database**: Weaviate Cloud Services + Local Weaviate
- **CDN**: Cloudflare
- **Monitoring**: Sentry + Custom monitoring
- **Logging**: Custom logging + Weaviate logs
- **CI/CD**: GitHub Actions

---

## 3. Database Design

### 3.1 Core Schema

```sql
-- Organizations (for multi-tenancy)
CREATE TABLE organizations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    slug VARCHAR(255) UNIQUE NOT NULL,
    plan VARCHAR(50) DEFAULT 'free',
    settings JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Users
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    name VARCHAR(255),
    avatar_url TEXT,
    auth_provider VARCHAR(50) DEFAULT 'email',
    settings JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Organization Members
CREATE TABLE organization_members (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID REFERENCES organizations(id) ON DELETE CASCADE,
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    role VARCHAR(50) DEFAULT 'member', -- owner, admin, member
    created_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(organization_id, user_id)
);

-- Documents
CREATE TABLE documents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID REFERENCES organizations(id) ON DELETE CASCADE,
    user_id UUID REFERENCES users(id),
    title VARCHAR(500),
    content TEXT,
    content_html TEXT,
    metadata JSONB DEFAULT '{}',
    word_count INTEGER DEFAULT 0,
    status VARCHAR(50) DEFAULT 'draft',
    folder_id UUID,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    published_at TIMESTAMPTZ,
    INDEX idx_documents_org_user (organization_id, user_id),
    INDEX idx_documents_status (status),
    INDEX idx_documents_updated (updated_at DESC)
);

-- Document Versions
CREATE TABLE document_versions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    document_id UUID REFERENCES documents(id) ON DELETE CASCADE,
    version_number INTEGER NOT NULL,
    content TEXT,
    metadata JSONB DEFAULT '{}',
    created_by UUID REFERENCES users(id),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(document_id, version_number)
);

-- Style Profiles
CREATE TABLE style_profiles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID REFERENCES organizations(id) ON DELETE CASCADE,
    user_id UUID REFERENCES users(id),
    name VARCHAR(255) NOT NULL,
    description TEXT,
    embeddings VECTOR(1536), -- For similarity search
    style_data JSONB, -- Vocabulary, patterns, etc.
    sample_documents TEXT[],
    is_default BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- AI Completions (for analytics)
CREATE TABLE ai_completions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    document_id UUID REFERENCES documents(id),
    provider VARCHAR(50), -- anthropic, openai, etc.
    model VARCHAR(100),
    prompt_tokens INTEGER,
    completion_tokens INTEGER,
    accepted BOOLEAN,
    completion_type VARCHAR(50), -- word, sentence, paragraph
    latency_ms INTEGER,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    INDEX idx_completions_user_date (user_id, created_at DESC)
);

-- Sources (Research Materials)
CREATE TABLE sources (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID REFERENCES organizations(id) ON DELETE CASCADE,
    user_id UUID REFERENCES users(id),
    document_id UUID REFERENCES documents(id),
    type VARCHAR(50), -- url, file, note
    title VARCHAR(500),
    content TEXT,
    url TEXT,
    file_path TEXT,
    metadata JSONB DEFAULT '{}',
    embeddings VECTOR(1536),
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### 3.2 Indexes and Performance
```sql
-- Performance indexes
CREATE INDEX idx_documents_search ON documents USING GIN(
    to_tsvector('english', title || ' ' || content)
);

CREATE INDEX idx_sources_embeddings ON sources 
USING ivfflat (embeddings vector_cosine_ops)
WITH (lists = 100);

-- Materialized view for user statistics
CREATE MATERIALIZED VIEW user_statistics AS
SELECT 
    u.id as user_id,
    COUNT(DISTINCT d.id) as document_count,
    SUM(d.word_count) as total_words,
    COUNT(DISTINCT DATE(d.created_at)) as active_days,
    AVG(ac.latency_ms) as avg_completion_latency,
    COUNT(ac.id) FILTER (WHERE ac.accepted = true)::FLOAT / 
        NULLIF(COUNT(ac.id), 0) as acceptance_rate
FROM users u
LEFT JOIN documents d ON u.id = d.user_id
LEFT JOIN ai_completions ac ON u.id = ac.user_id
GROUP BY u.id;

-- Refresh every hour
CREATE OR REPLACE FUNCTION refresh_user_statistics()
RETURNS void AS $$
BEGIN
    REFRESH MATERIALIZED VIEW CONCURRENTLY user_statistics;
END;
$$ LANGUAGE plpgsql;
```

---

## 4. API Design

### 4.1 RESTful Endpoints

```typescript
// Authentication
POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/logout
POST   /api/auth/refresh
GET    /api/auth/me

// Documents
GET    /api/documents                 // List documents
POST   /api/documents                 // Create document
GET    /api/documents/:id            // Get document
PUT    /api/documents/:id            // Update document
DELETE /api/documents/:id            // Delete document
GET    /api/documents/:id/versions   // Get versions
POST   /api/documents/:id/publish    // Publish document

// AI Completions
POST   /api/completions/complete     // Get completion
POST   /api/completions/stream       // Stream completion
POST   /api/completions/feedback     // Report acceptance

// Style Profiles
GET    /api/styles                   // List profiles
POST   /api/styles                   // Create profile
PUT    /api/styles/:id              // Update profile
POST   /api/styles/:id/train        // Train on documents

// Publishing
POST   /api/publish/substack        // Publish to Substack
POST   /api/publish/medium          // Publish to Medium
GET    /api/publish/status/:id      // Check publish status
```

### 4.2 WebSocket Events

```typescript
// Real-time collaboration events
interface WebSocketEvents {
  // Document events
  'document:update': { documentId: string; delta: any };
  'document:cursor': { documentId: string; userId: string; position: any };
  'document:presence': { documentId: string; users: User[] };
  
  // Completion events
  'completion:start': { documentId: string; type: CompletionType };
  'completion:chunk': { documentId: string; chunk: string };
  'completion:end': { documentId: string; completion: string };
  
  // System events
  'system:notification': { message: string; type: 'info' | 'warning' | 'error' };
}
```

### 4.3 AI Completion Service

```typescript
// services/completion/CompletionService.ts
export class CompletionService {
  private providers: Map<string, AIProvider>;
  private cache: Redis;
  
  async getCompletion(params: CompletionParams): Promise<CompletionResponse> {
    // 1. Build context window
    const context = await this.buildContext(params);
    
    // 2. Check cache
    const cacheKey = this.getCacheKey(context);
    const cached = await this.cache.get(cacheKey);
    if (cached) return cached;
    
    // 3. Select provider based on user preferences
    const provider = this.selectProvider(params.user);
    
    // 4. Get completion with fallback
    try {
      const completion = await provider.complete(context);
      await this.cache.set(cacheKey, completion, { ex: 3600 });
      return completion;
    } catch (error) {
      // Fallback to secondary provider
      return this.fallbackProvider.complete(context);
    }
  }
  
  private async buildContext(params: CompletionParams): Promise<Context> {
    const { document, position, type } = params;
    
    // Get surrounding content
    const before = document.content.slice(
      Math.max(0, position - 4000),
      position
    );
    const after = document.content.slice(
      position,
      Math.min(document.content.length, position + 4000)
    );
    
    // Get document structure
    const outline = this.extractOutline(document);
    
    // Get style profile
    const style = await this.getStyleProfile(params.user);
    
    // Get relevant sources
    const sources = await this.getRelevantSources(document, position);
    
    return {
      before,
      after,
      outline,
      style,
      sources,
      completionType: type
    };
  }
}
```

---

## 5. Security Architecture

### 5.1 Authentication & Authorization

```typescript
// lib/auth/middleware.ts
export function withAuth(
  handler: NextApiHandler,
  options: AuthOptions = {}
): NextApiHandler {
  return async (req, res) => {
    try {
      // 1. Verify JWT token
      const token = getTokenFromRequest(req);
      if (!token) {
        return res.status(401).json({ error: 'Unauthorized' });
      }
      
      const payload = await verifyToken(token);
      
      // 2. Check permissions
      if (options.requireRole) {
        const hasRole = await checkUserRole(
          payload.userId,
          options.requireRole
        );
        if (!hasRole) {
          return res.status(403).json({ error: 'Forbidden' });
        }
      }
      
      // 3. Rate limiting
      const rateLimitKey = `rate_limit:${payload.userId}:${req.url}`;
      const requests = await redis.incr(rateLimitKey);
      if (requests === 1) {
        await redis.expire(rateLimitKey, 60); // 1 minute window
      }
      if (requests > options.rateLimit || 100) {
        return res.status(429).json({ error: 'Too many requests' });
      }
      
      // 4. Attach user to request
      req.user = await getUserById(payload.userId);
      
      return handler(req, res);
    } catch (error) {
      return res.status(401).json({ error: 'Invalid token' });
    }
  };
}
```

### 5.2 Data Encryption

```typescript
// lib/crypto/encryption.ts
import crypto from 'crypto';

export class EncryptionService {
  private algorithm = 'aes-256-gcm';
  private keyDerivationIterations = 100000;
  
  async encryptDocument(
    content: string,
    userKey: string
  ): Promise<EncryptedDocument> {
    // Derive encryption key from user key
    const salt = crypto.randomBytes(32);
    const key = crypto.pbkdf2Sync(
      userKey,
      salt,
      this.keyDerivationIterations,
      32,
      'sha256'
    );
    
    // Encrypt content
    const iv = crypto.randomBytes(16);
    const cipher = crypto.createCipheriv(this.algorithm, key, iv);
    
    const encrypted = Buffer.concat([
      cipher.update(content, 'utf8'),
      cipher.final()
    ]);
    
    const authTag = cipher.getAuthTag();
    
    return {
      encrypted: encrypted.toString('base64'),
      salt: salt.toString('base64'),
      iv: iv.toString('base64'),
      authTag: authTag.toString('base64')
    };
  }
  
  async decryptDocument(
    encryptedDoc: EncryptedDocument,
    userKey: string
  ): Promise<string> {
    // Derive key
    const salt = Buffer.from(encryptedDoc.salt, 'base64');
    const key = crypto.pbkdf2Sync(
      userKey,
      salt,
      this.keyDerivationIterations,
      32,
      'sha256'
    );
    
    // Decrypt
    const iv = Buffer.from(encryptedDoc.iv, 'base64');
    const authTag = Buffer.from(encryptedDoc.authTag, 'base64');
    const decipher = crypto.createDecipheriv(this.algorithm, key, iv);
    decipher.setAuthTag(authTag);
    
    const decrypted = Buffer.concat([
      decipher.update(Buffer.from(encryptedDoc.encrypted, 'base64')),
      decipher.final()
    ]);
    
    return decrypted.toString('utf8');
  }
}
```

### 5.3 API Security Headers

```typescript
// middleware.ts
export function middleware(request: NextRequest) {
  const response = NextResponse.next();
  
  // Security headers
  response.headers.set('X-Frame-Options', 'DENY');
  response.headers.set('X-Content-Type-Options', 'nosniff');
  response.headers.set('X-XSS-Protection', '1; mode=block');
  response.headers.set('Referrer-Policy', 'strict-origin-when-cross-origin');
  response.headers.set(
    'Content-Security-Policy',
    "default-src 'self'; " +
    "script-src 'self' 'unsafe-inline' 'unsafe-eval' https://vercel.live; " +
    "style-src 'self' 'unsafe-inline'; " +
    "img-src 'self' data: https:; " +
    "font-src 'self' data:; " +
    "connect-src 'self' https://api.anthropic.com https://api.openai.com wss://push.services.mozilla.com; " +
    "frame-ancestors 'none';"
  );
  
  // CORS for API routes
  if (request.nextUrl.pathname.startsWith('/api/')) {
    response.headers.set(
      'Access-Control-Allow-Origin',
      process.env.ALLOWED_ORIGINS || '*'
    );
    response.headers.set(
      'Access-Control-Allow-Methods',
      'GET, POST, PUT, DELETE, OPTIONS'
    );
    response.headers.set(
      'Access-Control-Allow-Headers',
      'Content-Type, Authorization'
    );
  }
  
  return response;
}
```

---

## 6. Performance Optimization

### 6.1 Frontend Optimization

```typescript
// Lazy loading components
const Editor = dynamic(() => import('@/components/editor/Editor'), {
  loading: () => <EditorSkeleton />,
  ssr: false
});

// Debounced AI completions
const debouncedComplete = useMemo(
  () => debounce((text: string) => {
    completeText(text);
  }, 300),
  []
);

// Virtual scrolling for large documents
<VirtualList
  height={600}
  itemCount={paragraphs.length}
  itemSize={100}
  overscan={5}
>
  {({ index, style }) => (
    <Paragraph key={index} style={style}>
      {paragraphs[index]}
    </Paragraph>
  )}
</VirtualList>

// Service Worker for offline support
// public/sw.js
self.addEventListener('fetch', (event) => {
  if (event.request.url.includes('/api/documents')) {
    event.respondWith(
      caches.match(event.request).then((response) => {
        return response || fetch(event.request).then((response) => {
          return caches.open('v1').then((cache) => {
            cache.put(event.request, response.clone());
            return response;
          });
        });
      })
    );
  }
});
```

### 6.2 Backend Optimization

```typescript
// Connection pooling
const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  max: 20,
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000,
});

// Query optimization with prepared statements
const getDocumentQuery = {
  name: 'get-document',
  text: `
    SELECT 
      d.*,
      u.name as author_name,
      u.avatar_url as author_avatar,
      array_agg(
        json_build_object(
          'id', s.id,
          'title', s.title,
          'type', s.type
        )
      ) FILTER (WHERE s.id IS NOT NULL) as sources
    FROM documents d
    LEFT JOIN users u ON d.user_id = u.id
    LEFT JOIN sources s ON d.id = s.document_id
    WHERE d.id = $1 AND d.organization_id = $2
    GROUP BY d.id, u.id
  `,
  values: [documentId, organizationId]
};

// Redis caching strategy
export async function getCachedOrFetch<T>(
  key: string,
  fetcher: () => Promise<T>,
  ttl: number = 3600
): Promise<T> {
  const cached = await redis.get(key);
  if (cached) {
    return JSON.parse(cached);
  }
  
  const fresh = await fetcher();
  await redis.setex(key, ttl, JSON.stringify(fresh));
  return fresh;
}

// Batch processing for embeddings
export async function batchProcessEmbeddings(texts: string[]) {
  const BATCH_SIZE = 100;
  const results = [];
  
  for (let i = 0; i < texts.length; i += BATCH_SIZE) {
    const batch = texts.slice(i, i + BATCH_SIZE);
    const embeddings = await Promise.all(
      batch.map(text => generateEmbedding(text))
    );
    results.push(...embeddings);
  }
  
  return results;
}
```

---

## 7. Testing Strategy

### 7.1 Unit Testing

```typescript
// __tests__/services/completion.test.ts
describe('CompletionService', () => {
  let service: CompletionService;
  let mockProvider: jest.Mocked<AIProvider>;
  
  beforeEach(() => {
    mockProvider = createMockProvider();
    service = new CompletionService([mockProvider]);
  });
  
  it('should return cached completion if available', async () => {
    const cachedCompletion = 'cached result';
    mockCache.get.mockResolvedValue(cachedCompletion);
    
    const result = await service.getCompletion({
      document: mockDocument,
      position: 100,
      type: 'sentence'
    });
    
    expect(result).toBe(cachedCompletion);
    expect(mockProvider.complete).not.toHaveBeenCalled();
  });
  
  it('should fallback to secondary provider on error', async () => {
    mockProvider.complete.mockRejectedValue(new Error('API Error'));
    mockFallbackProvider.complete.mockResolvedValue('fallback result');
    
    const result = await service.getCompletion({
      document: mockDocument,
      position: 100,
      type: 'sentence'
    });
    
    expect(result).toBe('fallback result');
  });
});
```

### 7.2 Integration Testing

```typescript
// __tests__/api/documents.test.ts
describe('/api/documents', () => {
  beforeEach(async () => {
    await resetDatabase();
    await seedTestData();
  });
  
  describe('POST /api/documents', () => {
    it('should create a new document', async () => {
      const { token } = await createTestUser();
      
      const response = await request(app)
        .post('/api/documents')
        .set('Authorization', `Bearer ${token}`)
        .send({
          title: 'Test Document',
          content: 'Test content'
        });
      
      expect(response.status).toBe(201);
      expect(response.body).toMatchObject({
        id: expect.any(String),
        title: 'Test Document',
        content: 'Test content',
        userId: expect.any(String)
      });
    });
    
    it('should enforce rate limits', async () => {
      const { token } = await createTestUser();
      
      // Make 100 requests
      const requests = Array(100).fill(null).map(() =>
        request(app)
          .post('/api/documents')
          .set('Authorization', `Bearer ${token}`)
          .send({ title: 'Test', content: 'Test' })
      );
      
      await Promise.all(requests);
      
      // 101st request should be rate limited
      const response = await request(app)
        .post('/api/documents')
        .set('Authorization', `Bearer ${token}`)
        .send({ title: 'Test', content: 'Test' });
      
      expect(response.status).toBe(429);
    });
  });
});
```

### 7.3 E2E Testing

```typescript
// e2e/editor.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Editor', () => {
  test('should show AI completions on trigger', async ({ page }) => {
    await page.goto('/editor/new');
    await page.fill('[data-testid="editor"]', 'The future of AI is');
    
    // Trigger completion
    await page.keyboard.press('Tab');
    
    // Wait for completion to appear
    await expect(page.locator('[data-testid="completion-ghost"]'))
      .toBeVisible();
    
    // Accept completion
    await page.keyboard.press('Tab');
    
    // Check if completion was inserted
    const content = await page.inputValue('[data-testid="editor"]');
    expect(content).toContain('The future of AI is');
    expect(content.length).toBeGreaterThan(20);
  });
  
  test('should publish to Substack', async ({ page }) => {
    await page.goto('/editor/test-document');
    
    // Click publish button
    await page.click('[data-testid="publish-button"]');
    
    // Select Substack
    await page.click('[data-testid="publish-substack"]');
    
    // Fill in details
    await page.fill('[name="substackEmail"]', 'test@example.com');
    await page.fill('[name="substackPassword"]', 'password');
    
    // Publish
    await page.click('[data-testid="confirm-publish"]');
    
    // Check success message
    await expect(page.locator('[data-testid="publish-success"]'))
      .toContainText('Published to Substack');
  });
});
```

---

## 8. Deployment & Infrastructure

### 8.1 CI/CD Pipeline

```yaml
# .github/workflows/deploy.yml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '20'
          cache: 'npm'
      
      - run: npm ci
      - run: npm run test:unit
      - run: npm run test:integration
      - run: npm run lint
      - run: npm run type-check
  
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run security audit
        run: npm audit --audit-level=high
      - name: Run SAST scan
        uses: github/super-linter@v4
        env:
          DEFAULT_BRANCH: main
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
  
  deploy:
    needs: [test, security]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: vercel/action@v1
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
          production: true
```

### 8.2 Infrastructure as Code

```typescript
// infrastructure/main.tf
terraform {
  required_providers {
    vercel = {
      source = "vercel/vercel"
    }
    supabase = {
      source = "supabase/supabase"
    }
  }
}

resource "vercel_project" "artint" {
  name = "artint"
  framework = "nextjs"
  
  environment_variables = {
    NEXT_PUBLIC_SUPABASE_URL = var.supabase_url
    NEXT_PUBLIC_SUPABASE_ANON_KEY = var.supabase_anon_key
  }
  
  build_command = "npm run build"
  output_directory = ".next"
}

resource "supabase_project" "artint" {
  name = "artint"
  database_password = var.database_password
  region = "us-east-1"
  
  configuration = {
    jwt_secret = var.jwt_secret
    site_url = "https://artint.ai"
    redirect_urls = ["https://artint.ai/auth/callback"]
  }
}
```

### 8.3 Monitoring & Observability

```typescript
// lib/monitoring/instrumentation.ts
import { init } from '@sentry/nextjs';
import { trace } from '@opentelemetry/api';

// Sentry configuration
init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: 0.1,
  beforeSend(event) {
    // Remove sensitive data
    if (event.request?.cookies) {
      delete event.request.cookies;
    }
    return event;
  }
});

// OpenTelemetry tracing
const tracer = trace.getTracer('artint-api');

export function traceAsync<T>(
  name: string,
  fn: () => Promise<T>
): Promise<T> {
  return tracer.startActiveSpan(name, async (span) => {
    try {
      const result = await fn();
      span.setStatus({ code: 1 });
      return result;
    } catch (error) {
      span.recordException(error as Error);
      span.setStatus({ code: 2, message: error.message });
      throw error;
    } finally {
      span.end();
    }
  });
}

// Custom metrics
export function recordMetric(
  name: string,
  value: number,
  tags: Record<string, string> = {}
) {
  // Send to monitoring service
  fetch('/api/metrics', {
    method: 'POST',
    body: JSON.stringify({ name, value, tags }),
    headers: { 'Content-Type': 'application/json' }
  });
}
```

---

## 9. Development Guidelines

### 9.1 Code Standards

```typescript
// .eslintrc.js
module.exports = {
  extends: [
    'next/core-web-vitals',
    'plugin:@typescript-eslint/recommended',
    'plugin:security/recommended',
    'prettier'
  ],
  rules: {
    '@typescript-eslint/explicit-function-return-type': 'error',
    '@typescript-eslint/no-explicit-any': 'error',
    'security/detect-object-injection': 'error',
    'no-console': ['error', { allow: ['warn', 'error'] }],
    'max-lines': ['error', { max: 500 }],
    'complexity': ['error', { max: 10 }]
  }
};
```

### 9.2 Git Workflow

```bash
# Branch naming convention
feature/JIRA-123-add-completion-caching
bugfix/JIRA-456-fix-auth-redirect
hotfix/JIRA-789-security-patch

# Commit message format
feat: add AI completion caching
fix: resolve authentication redirect issue
perf: optimize document loading performance
docs: update API documentation
test: add unit tests for completion service
refactor: extract completion logic to service
```

### 9.3 File Size Limits

All source files must be under 500 lines. Large components should be split:

```typescript
// ❌ Bad: components/Editor.tsx (1000+ lines)
export function Editor() {
  // Massive component with everything
}

// ✅ Good: Split into multiple files
// components/editor/Editor.tsx (200 lines)
export function Editor() {
  return (
    <>
      <EditorToolbar />
      <EditorContent />
      <EditorSidebar />
    </>
  );
}

// components/editor/EditorToolbar.tsx (150 lines)
// components/editor/EditorContent.tsx (200 lines)
// components/editor/EditorSidebar.tsx (100 lines)
```

---

## 10. Future Considerations

### 10.1 Scalability Path
- **Microservices Migration**: Extract AI service, publishing service
- **Multi-Region Deployment**: Edge functions in multiple regions
- **Database Sharding**: Shard by organization_id
- **CDN Strategy**: Cloudflare Workers for edge computing

### 10.2 AI Model Evolution
- **Fine-Tuning Pipeline**: Custom models per organization
- **Model Versioning**: A/B testing different models
- **Local Model Support**: WASM-based browser inference
- **Federated Learning**: Privacy-preserving model updates

### 10.3 Feature Roadmap
- **Mobile Apps**: React Native implementation
- **Voice Input**: Whisper API integration
- **Collaboration**: Real-time co-editing with CRDTs
- **Analytics API**: Public API for content analytics

---

**Document Control**
- Author: Engineering Team
- Reviewers: CTO, Security Team, DevOps
- Approval: CTO
- Next Review: Bi-weekly during development