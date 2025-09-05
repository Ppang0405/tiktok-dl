# API Documentation

## 📡 API Endpoints

### Download Endpoint

**POST** `/api/download`

Download a TikTok video using the specified provider.

#### Request Body

```json
{
  "url": "https://vt.tiktok.com/XXXXXX/",
  "type": "random",  // Optional: provider name or "random"
  "rotateOnError": true,  // Optional: enable provider rotation
  "params": {}  // Optional: provider-specific parameters
}
```

#### Response Format

**Success Response (200)**
```json
{
  "data": {
    "video": {
      "id": "1234567890123456789",
      "thumb": "https://example.com/thumbnail.jpg",
      "urls": [
        "https://example.com/video_hd.mp4",
        "https://example.com/video_sd.mp4"
      ],
      "title": "Video Title",
      "duration": "00:15"
    },
    "music": {
      "url": "https://example.com/audio.mp3",
      "title": "Music Title",
      "author": "Artist Name",
      "id": "music_123",
      "cover": "https://example.com/cover.jpg",
      "album": "Album Name",
      "duration": 15000
    },
    "author": {
      "username": "@username",
      "thumb": "https://example.com/avatar.jpg",
      "id": "user_123",
      "nick": "Display Name"
    },
    "caption": "Video caption text",
    "playsCount": 1000000,
    "sharesCount": 50000,
    "commentsCount": 10000,
    "likesCount": 500000,
    "uploadedAt": "2024-01-01T00:00:00Z",
    "provider": "snaptik"
  }
}
```

**Error Response (400/500)**
```json
{
  "message": "Error description",
  "errors": [
    {
      "code": "VALIDATION_ERROR",
      "message": "Invalid URL format"
    }
  ]
}
```

## 🔧 Request Parameters

### Required Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `url` | string | TikTok video URL (vt.tiktok.com format supported) |

### Optional Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `type` | string | `"random"` | Provider to use or "random" for auto-selection |
| `rotateOnError` | boolean | `true` | Enable automatic provider rotation on failure |
| `params` | object | `{}` | Provider-specific parameters |

## 🎯 Available Providers

### Core Providers

| Provider | Status | Description |
|----------|--------|-------------|
| `snaptik` | ✅ Active | Snaptik.app - Fast and reliable |
| `tikmate` | ✅ Active | Tikmate.online - High quality downloads |
| `savefrom` | ⚠️ Maintenance | Savefrom.net - Multiple format support |
| `ttdownloader` | ✅ Active | TTDownloader.com - Quick downloads |
| `musicalydown` | ✅ Active | Musicaldown.com - Music-focused |
| `savetik` | ✅ Active | Savetik.co - Alternative provider |
| `tikdown` | ✅ Active | Tikdown.org - Reliable service |
| `downtik` | ✅ Active | Downtik.io - Fast processing |
| `native` | ✅ Active | Direct TikTok scraping |

### Provider-Specific Parameters

#### Native Provider
```json
{
  "user-agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36"
}
```

## 📋 Validation Rules

### URL Validation
- Must be a valid TikTok URL
- Supports multiple formats:
  - `https://vt.tiktok.com/XXXXXX/`
  - `https://www.tiktok.com/@user/video/123456789`
  - `https://m.tiktok.com/v/123456789.html`

### Rate Limiting
- **Max requests**: 60 per 120 seconds
- **Per IP address**
- Configurable via environment variables

## 🔄 Provider Rotation Logic

### Automatic Rotation
1. Try primary provider
2. On failure, attempt next provider
3. Continue until success or max attempts reached
4. Max rotation attempts: 3 (configurable)

### Manual Provider Selection
```json
{
  "url": "https://vt.tiktok.com/XXXXXX/",
  "type": "snaptik"
}
```

## 🛡️ Error Handling

### Common Error Codes

| Error Code | Description | Solution |
|------------|-------------|----------|
| `VALIDATION_ERROR` | Invalid input parameters | Check URL format and required fields |
| `PROVIDER_NOT_FOUND` | Specified provider doesn't exist | Use "random" or check provider list |
| `MAX_ROTATE_ALLOWED` | All providers failed | Try again later or use different URL |
| `NETWORK_ERROR` | Connection issues | Check internet connection |
| `SANDBOX_ERROR` | VM2 execution failed | Provider may be broken |

### Error Response Format
```json
{
  "message": "Human-readable error message",
  "errors": [
    {
      "field": "url",
      "message": "Invalid TikTok URL format"
    }
  ]
}
```

## 📊 Response Metadata

### Video Object
```typescript
interface VideoData {
  id?: string;           // Video ID
  thumb?: string;        // Thumbnail URL
  urls: string[];        // Download URLs (multiple qualities)
  title?: string;        // Video title
  duration?: string;     // Duration string
}
```

### Music Object
```typescript
interface MusicData {
  url: string;           // Audio download URL
  title?: string;        // Music title
  author?: string;       // Artist name
  id?: string;           // Music ID
  cover?: string;        // Album art URL
  album?: string;        // Album name
  duration?: number;     // Duration in milliseconds
}
```

### Author Object
```typescript
interface AuthorData {
  username?: string;     // @username
  thumb?: string;        // Profile picture URL
  id?: string;           // User ID
  nick?: string;         // Display name
}
```

## 🚀 Usage Examples

### Basic Download
```javascript
const response = await fetch('/api/download', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    url: 'https://vt.tiktok.com/XXXXXX/'
  })
});

const data = await response.json();
console.log(data.data.video.urls[0]); // HD video URL
```

### Specific Provider
```javascript
const response = await fetch('/api/download', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    url: 'https://vt.tiktok.com/XXXXXX/',
    type: 'snaptik'
  })
});
```

### With Custom Parameters
```javascript
const response = await fetch('/api/download', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    url: 'https://vt.tiktok.com/XXXXXX/',
    type: 'native',
    params: {
      'user-agent': 'Custom User Agent'
    }
  })
});
```

## ⚡ Performance Considerations

### Caching
- Results cached for 1 hour in Redis
- Same URL requests served from cache
- Reduces load on external providers

### Rate Limiting
- Prevents abuse and IP blocking
- Configurable limits per time window
- Automatic request throttling

### Connection Pooling
- HTTP connections reused across requests
- DNS caching for faster lookups
- Optimized for high-throughput scenarios

## 🔍 Monitoring & Debugging

### Request Logging
- All requests logged with timestamps
- Provider performance metrics
- Error rates and success rates
- Cache hit/miss statistics

### Health Checks
- Provider availability monitoring
- Redis connection status
- Memory usage tracking
- Response time monitoring

---

*API Version: 2.0.0 | Last Updated: September 2025*
