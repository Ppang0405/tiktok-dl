# Development Guide

## 🚀 Getting Started

### Prerequisites

- **Node.js**: >= 14.x
- **Yarn**: Berry version (4.x)
- **Redis**: For caching (optional for development)
- **Git**: For version control

### Installation

```bash
# Clone the repository
git clone https://github.com/Ppang0405/tiktok-dl.git
cd tiktok-dl

# Install dependencies
yarn install

# Copy environment file
cp .env.example .env

# Configure Redis (optional)
echo "REDIS_URL=redis://localhost:6379" >> .env
```

### Development Server

```bash
# Start development server
yarn dev

# Server will be available at http://localhost:3000
```

## 🏗️ Project Structure

### Monorepo Architecture

```
tiktok-dl/
├── apps/web/                 # Next.js Application
├── packages/core/            # Core Download Logic
├── packages/config/          # Shared Configuration
├── docs/                     # Documentation
└── turbo.json               # Build Configuration
```

### Key Directories

#### `apps/web/`
```
src/
├── app/                     # Next.js App Router
│   ├── api/download/       # Download API endpoint
│   ├── globals.css         # Global styles
│   ├── layout.tsx          # Root layout
│   └── page.tsx            # Main page
├── components/              # React components
├── lib/                     # Utilities
├── services/                # Business logic
└── validators/              # Input validation
```

#### `packages/core/`
```
src/
├── base.ts                 # Base provider interface
├── fetch.ts                # HTTP client setup
├── index.ts                # Main exports
├── providers/              # Individual providers
└── utils/                  # Extraction utilities
```

## 🔧 Development Workflow

### 1. Creating a New Provider

```typescript
// packages/core/src/providers/newProvider.ts
import { BaseProvider, ExtractedInfo } from '../base';
import { getFetch } from '../fetch';

export class NewProvider extends BaseProvider {
    public client = getFetch('https://new-provider.com');

    public resourceName(): string {
        return 'newprovider';
    }

    async fetch(url: string): Promise<ExtractedInfo> {
        // Implementation
    }

    extract(html: string): ExtractedInfo {
        // Implementation
    }
}
```

### 2. Adding Provider to Registry

```typescript
// packages/core/src/index.ts
import { NewProvider } from './providers/newProvider';

export const Providers: BaseProvider[] = [
    // ... existing providers
    new NewProvider(),
];
```

### 3. Testing the Provider

```bash
# Run the application
yarn dev

# Test with a TikTok URL
curl -X POST http://localhost:3000/api/download \
  -H "Content-Type: application/json" \
  -d '{"url": "https://vt.tiktok.com/XXXXXX/", "type": "newprovider"}'
```

## 🧪 Testing

### Manual Testing

1. **Start the development server**
   ```bash
   yarn dev
   ```

2. **Test different providers**
   ```bash
   # Test with specific provider
   curl -X POST http://localhost:3000/api/download \
     -H "Content-Type: application/json" \
     -d '{"url": "https://vt.tiktok.com/XXXXXX/", "type": "snaptik"}'

   # Test with random provider
   curl -X POST http://localhost:3000/api/download \
     -H "Content-Type: application/json" \
     -d '{"url": "https://vt.tiktok.com/XXXXXX/", "type": "random"}'
   ```

### Provider Testing Checklist

- [ ] Provider returns valid video URLs
- [ ] Thumbnail URL is accessible
- [ ] Multiple quality options available
- [ ] Error handling works correctly
- [ ] Rate limiting is respected
- [ ] Response time is reasonable (< 10 seconds)

## 🔧 Configuration

### Environment Variables

```bash
# .env
REDIS_URL=redis://localhost:6379
NODE_ENV=development
NEXT_PUBLIC_API_URL=http://localhost:3000
```

### Build Configuration

#### `turbo.json`
```json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**", ".next/**"]
    },
    "dev": {
      "cache": false,
      "persistent": true
    },
    "lint": {},
    "format": {}
  }
}
```

## 🐛 Debugging

### Common Issues

#### Provider Not Working
```typescript
// Add debug logging
console.log('Provider response:', response.body);

// Check if provider is in maintenance
if (provider.maintenance) {
    console.log('Provider under maintenance:', provider.maintenance.reason);
}
```

#### VM2 Sandbox Errors
```typescript
// Enable VM2 debug mode
const vm = new NodeVM({
    compiler: 'javascript',
    console: 'inherit',  // Enable console output
    require: {
        external: true,
        root: './',
    },
});
```

#### Redis Connection Issues
```bash
# Check Redis status
redis-cli ping

# View Redis logs
docker logs redis_db
```

### Debug Mode

```typescript
// Enable debug logging in development
if (process.env.NODE_ENV === 'development') {
    console.log('Debug info:', debugData);
}
```

## 🚀 Deployment

### Local Deployment

```bash
# Build the application
yarn build

# Start production server
yarn start
```

### Docker Deployment

```bash
# Build Docker image
docker build -t tiktok-dl .

# Run with Docker Compose
docker-compose up -d
```

### Environment Setup

```bash
# Production environment
NODE_ENV=production
REDIS_URL=redis://production-redis:6379
NEXT_PUBLIC_API_URL=https://your-domain.com
```

## 📊 Performance Optimization

### Caching Strategy

```typescript
// Cache configuration
export const providerCache = 3600; // 1 hour
export const maxRotateCount = 3;   // Max retries
```

### Monitoring

```typescript
// Add performance monitoring
const startTime = Date.now();

const result = await provider.fetch(url, params);

console.log(`Provider ${provider.resourceName()} took ${Date.now() - startTime}ms`);
```

## 🔒 Security Best Practices

### Input Validation

```typescript
// Use Zod for validation
import { z } from 'zod';

const downloadSchema = z.object({
    url: z.string().url(),
    type: z.string().optional(),
    params: z.record(z.string()).optional(),
});
```

### Error Handling

```typescript
try {
    const result = await provider.fetch(url, params);
    return result;
} catch (error) {
    console.error('Provider error:', error);
    // Don't expose internal errors to users
    return { error: 'Download failed' };
}
```

## 🤝 Contributing

### Code Style

```bash
# Lint code
yarn lint

# Format code
yarn format

# Type check
yarn type-check
```

### Commit Guidelines

```bash
# Use conventional commits
git commit -m "feat: add new provider support"
git commit -m "fix: handle edge case in URL parsing"
git commit -m "docs: update API documentation"
```

### Pull Request Process

1. Create a feature branch
2. Make your changes
3. Add tests if applicable
4. Update documentation
5. Submit a pull request
6. Wait for review and approval

## 📚 Additional Resources

### Useful Commands

```bash
# Clean install
yarn install --force

# Clear cache
yarn cache clean

# View dependency tree
yarn why <package-name>

# Run specific package scripts
yarn workspace @tiktok-dl/core run lint
```

### Development Tools

- **VS Code**: Recommended IDE
- **ESLint**: Code linting
- **Prettier**: Code formatting
- **TypeScript**: Type checking
- **Turbo**: Build orchestration

---

*Development Guide Version: 2.0.0 | Last Updated: September 2025*
