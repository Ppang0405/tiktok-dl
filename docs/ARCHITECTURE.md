# Architecture Documentation

## 🏗️ System Architecture

### Monorepo Structure

```
tiktok-dl/
├── apps/
│   └── web/                    # Next.js Web Application
│       ├── src/
│       │   ├── app/           # Next.js App Router
│       │   ├── components/    # React Components
│       │   ├── lib/          # Utilities & Redis Client
│       │   ├── services/     # Business Logic
│       │   └── validators/   # Input Validation
│       ├── package.json
│       └── next.config.ts
├── packages/
│   ├── core/                  # Core Download Logic
│   │   ├── src/
│   │   │   ├── base.ts       # Base Provider Interface
│   │   │   ├── providers/    # Individual Providers
│   │   │   ├── utils/        # Extraction Utilities
│   │   │   └── fetch.ts      # HTTP Client Setup
│   │   └── package.json
│   └── config/               # Shared Configuration
│       ├── eslint.js
│       ├── prettier.js
│       └── useragents.js
├── docs/                     # Documentation
├── experiments/              # Test Outputs
└── turbo.json               # Build Configuration
```

## 🔄 Data Flow Architecture

### 1. User Request Flow

```
User Input → Web App → API Route → Core Provider → External Service → Response
```

### 2. Provider Rotation System

```
Request → Provider 1 → Success?
    ├── Yes → Return Result
    └── No → Provider 2 → Success?
        ├── Yes → Return Result
        └── No → Provider 3 → ... (up to maxRotateCount)
```

### 3. Caching Architecture

```
Request → Check Redis Cache → Cache Hit?
    ├── Yes → Return Cached Result
    └── No → Process Request → Store in Redis → Return Result
```

## 📦 Package Architecture

### Core Package Structure

#### Base Provider Interface (`base.ts`)
```typescript
interface BaseProvider {
    client?: Got;                    // HTTP Client
    resourceName(): string;         // Provider identifier
    maintenance?: MaintenanceProvider; // Maintenance status
    fetch(url: string, params?: Record<string, string>): Promise<ExtractedInfo>;
    extract(html: string): ExtractedInfo;
    getParams(): ZodObject | undefined; // Parameter validation
}
```

#### Provider Implementation Pattern
```typescript
class ExampleProvider extends BaseProvider {
    public client = getFetch('https://example.com');

    public resourceName(): string {
        return 'example';
    }

    async fetch(url: string): Promise<ExtractedInfo> {
        // 1. Get tokens/session
        // 2. Submit video URL
        // 3. Extract and return data
    }

    extract(html: string): ExtractedInfo {
        // Parse HTML/JSON response
    }
}
```

### Web Application Architecture

#### API Route Structure (`app/api/download/route.ts`)
```typescript
export async function POST(request: NextRequest) {
    // 1. Validate input
    // 2. Select provider
    // 3. Execute download
    // 4. Return response
}
```

#### Component Architecture
```
Page (page.tsx)
├── Form (Input validation)
├── VideoPlayer (Preview component)
├── DownloadOptions (Download buttons)
└── Error Handling
```

## 🔧 Core Systems

### 1. Provider Management System

#### Provider Registry
```typescript
export const Providers: BaseProvider[] = [
    new SnaptikProvider(),
    new TikmateProvider(),
    new SaveFromProvider(),
    // ... more providers
];
```

#### Provider Selection Logic
```typescript
export const getProvider = (name: string) =>
    name.toLowerCase() !== 'random'
        ? Providers.find((p) => p.resourceName() === name.toLowerCase())
        : getRandomProvider();
```

### 2. HTTP Client System

#### Got Configuration (`fetch.ts`)
```typescript
export const getFetch = (baseUrl: string, options?: ExtendOptions) =>
    got.extend({
        prefixUrl: baseUrl,
        dnsCache: true,
        ...options,
    });
```

### 3. Sandboxing System (VM2)

#### Safe Code Execution
```typescript
const vm = new NodeVM({
    compiler: 'javascript',
    console: 'inherit',
    require: {
        external: true,
        root: './',
    },
});
```

### 4. Caching System (Redis)

#### Cache Configuration
```typescript
export const providerCache = 3600; // 1 hour
export const maxRotateCount = 3;   // Max retry attempts
```

## 🛡️ Security Architecture

### Input Validation Layers

1. **API Route Validation**: Zod schemas for request validation
2. **Provider Parameter Validation**: Provider-specific parameter checking
3. **URL Validation**: TikTok URL format verification
4. **Response Sanitization**: Clean extracted data

### Sandboxing Security

- **VM2 Isolation**: Complete process isolation
- **Limited Permissions**: No file system access
- **Timeout Protection**: Execution time limits
- **Error Containment**: Sandbox failures don't crash main app

## 📊 Performance Architecture

### Optimization Strategies

1. **Connection Pooling**: HTTP client reuse
2. **DNS Caching**: Faster subsequent requests
3. **Response Caching**: Redis-based result caching
4. **Lazy Loading**: Component and route splitting
5. **Parallel Processing**: Multiple provider attempts

### Caching Strategy

```typescript
// Cache key: URL
// Cache TTL: 1 hour
// Cache format: JSON with provider metadata
redisClient.set(url, JSON.stringify(result), 'EX', providerCache);
```

## 🔄 Error Handling Architecture

### Error Propagation
```
Provider Error → Retry Logic → Provider Rotation → User Response
```

### Error Types
- **Network Errors**: Connection timeouts, DNS failures
- **Provider Errors**: Service unavailable, rate limiting
- **Parsing Errors**: Invalid response format
- **Sandbox Errors**: VM2 execution failures

## 🚀 Deployment Architecture

### Docker Configuration
```yaml
services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - REDIS_URL=redis://redis_db:6379
    depends_on:
      - redis_db
```

### Environment Configuration
```bash
# Production Environment Variables
REDIS_URL=redis://production-redis:6379
NODE_ENV=production
NEXT_PUBLIC_API_URL=https://api.example.com
```

## 📈 Monitoring & Observability

### Health Checks
- Provider availability monitoring
- Redis connection status
- Memory usage tracking
- Error rate monitoring

### Logging Strategy
- Request/response logging
- Provider performance metrics
- Error tracking and alerting
- Cache hit/miss ratios

---

*This architecture ensures high availability, security, and performance through provider rotation, caching, and sandboxing.*
