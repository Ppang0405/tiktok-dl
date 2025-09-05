# TikTok Downloader - Documentation

## 📖 Overview

This is a comprehensive TikTok video downloader application built with modern web technologies. The project uses a monorepo architecture with multiple providers to ensure high availability and reliability.

## 🏗️ Architecture

### Monorepo Structure
```
tiktok-dl/
├── apps/
│   └── web/                 # Next.js web application
├── packages/
│   ├── core/               # Core download logic and providers
│   └── config/             # Shared ESLint/Prettier configuration
├── docs/                   # Documentation (this folder)
└── experiments/            # Test outputs and experiments
```

### Key Components

#### Core Package (`packages/core/`)
- **Multiple Providers**: Snaptik, Tikmate, SaveFrom, TTDownloader, etc.
- **Provider Rotation**: Automatic failover system
- **Safe JS Execution**: VM2 sandboxing for obfuscated code
- **Caching**: Redis-based response caching

#### Web Application (`apps/web/`)
- **Next.js 15** with React 19
- **Responsive Design**: Mobile-first approach
- **Video Preview**: Built-in HTML5 video player
- **Form Validation**: Zod schema validation

## 🔄 Scraping Process

### Phase 1: Initial Request
Each provider makes an HTTP request to the download service to obtain:
- CSRF tokens
- Session cookies
- Authentication data

### Phase 2: Token Extraction
Extract security tokens from HTML responses using regex patterns:
```javascript
const token = response.body.match(/name="token" value="([^"]+)"/)[1];
```

### Phase 3: Video URL Submission
Submit the TikTok URL with extracted tokens to the download endpoint.

### Phase 4: Obfuscated JavaScript Execution
Execute heavily obfuscated JavaScript in a secure VM2 sandbox:
```typescript
const deObfuscated = new NodeVM({
    compiler: 'javascript',
    console: 'inherit',
    require: { external: true, root: './' },
}).run(transformedCode, 'deobfuscate.js');
```

### Phase 5: URL Extraction
Parse the deobfuscated output to extract video download URLs.

## 🛡️ Security Features

- **VM2 Sandboxing**: Prevents malicious code execution
- **User-Agent Rotation**: Realistic browser fingerprints
- **Rate Limiting**: Prevents IP blocking
- **Provider Failover**: Automatic switching on failures
- **Input Validation**: Comprehensive URL and parameter validation

## 🚀 Quick Start

### Development Setup
```bash
# Install dependencies
yarn install

# Start development server
yarn dev

# Build for production
yarn build
```

### Environment Setup
```bash
# Copy environment template
cp .env.example .env

# Configure Redis URL
REDIS_URL=redis://localhost:6379
```

## 📚 Documentation Sections

- [Architecture Details](./ARCHITECTURE.md)
- [API Documentation](./API.md)
- [Development Guide](./DEVELOPMENT.md)
- [Provider Documentation](./PROVIDERS.md)
- [Deployment Guide](./DEPLOYMENT.md)

## 🔧 Technologies Used

- **Framework**: Next.js 15, React 19
- **Language**: TypeScript
- **Styling**: Tailwind CSS v4
- **Validation**: Zod
- **HTTP Client**: Got
- **Sandboxing**: VM2
- **Caching**: Redis
- **Build Tool**: Turbo Repo
- **Package Manager**: Yarn Berry

## 📈 Performance Features

- **DNS Caching**: Faster subsequent requests
- **Connection Reuse**: HTTP keep-alive
- **Response Caching**: 1-hour Redis cache
- **Parallel Processing**: Multiple provider attempts
- **Lazy Loading**: Optimized bundle sizes

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](../LICENSE) file for details.

## 🙏 Credits

- Original project by [hansputera](https://github.com/hansputera)
- Various TikTok download service providers
- Open source community contributions

---

*Last updated: September 2025*
