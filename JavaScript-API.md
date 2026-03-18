# JavaScript API

Complete guide to Trackion's client-side tracking script and JavaScript API.

## Overview

Trackion provides a lightweight JavaScript SDK for tracking user interactions, page views, and custom events. The script automatically handles session management, batching, and data transmission to your Trackion server.

## Quick Setup

### Basic Integration

Add the tracking script to your website's `<head>` section:

```html
<script
  src="https://your-trackion-server.com/t.js"
  data-project="your-project-api-key"
></script>
```

**Script Variants**:

- `/t.js` - Full version (~8KB, includes debugging)
- `/t.min.js` - Minified version (~4KB, production ready)

### Configuration Attributes

Configure tracking behavior via script tag attributes:

```html
<script
  src="https://your-server.com/t.js"
  data-project="your-project-key"
  data-auto-track="true"
  data-batch-size="10"
  data-flush-interval="5000"
></script>
```

**Available Attributes**:

- `data-project`: Project API key (required)
- `data-auto-track`: Enable auto page view tracking (default: true)
- `data-batch-size`: Events per batch (default: 10)
- `data-flush-interval`: Batch send interval in ms (default: 5000)

## Automatic Tracking

### Page Views

When auto-tracking is enabled, Trackion automatically captures:

```javascript
{
  event: 'page_view',
  sessionId: 'auto-generated-session-id',
  timestamp: '2024-01-20T12:00:00.000Z',
  page: {
    path: '/products',
    title: 'Products - My Store',
    referrer: 'https://google.com'
  },
  utm: {
    source: 'google',
    medium: 'cpc',
    campaign: 'winter_sale'
  },
  properties: {}
}
```

**Captured Data**:

- Current page path and title
- HTTP referrer
- UTM campaign parameters
- User session ID
- Timestamp

### Session Management

Sessions are automatically managed with:

- **Session ID**: Stored in localStorage
- **Session Duration**: No automatic expiry
- **Cross-tab**: Shared across browser tabs
- **Privacy**: No personal data stored

```javascript
// Session ID format: random string + timestamp
// Example: "abc123def456_1705752000000"
```

## Manual Tracking API

### trackion.track()

Track custom events with the global API:

```javascript
// Basic event tracking
trackion.track("button_click");

// Event with properties
trackion.track("signup_completed", {
  plan: "premium",
  user_id: "12345",
  source: "homepage",
});

// Event with custom session
trackion.track(
  "admin_action",
  {
    action: "user_delete",
    target_user: "67890",
  },
  "admin_session_123",
);
```

**Method Signature**:

```typescript
trackion.track(
  eventName: string,
  properties?: object,
  sessionId?: string
): void
```

### Event Properties

Properties can contain any JSON-serializable data:

```javascript
// E-commerce tracking
trackion.track("purchase", {
  order_id: "order_123",
  total_amount: 99.99,
  currency: "USD",
  items: [
    { product_id: "widget_1", quantity: 2, price: 29.99 },
    { product_id: "widget_2", quantity: 1, price: 39.99 },
  ],
  payment_method: "credit_card",
  shipping_method: "standard",
});

// User interaction tracking
trackion.track("video_play", {
  video_id: "intro_video_v2",
  video_duration: 180,
  user_position: 0,
  video_quality: "1080p",
  autoplay: false,
});

// Performance tracking
trackion.track("page_performance", {
  load_time: 1250,
  dom_ready: 850,
  first_paint: 400,
  largest_contentful_paint: 1100,
  cumulative_layout_shift: 0.05,
});
```

## Advanced Usage

### Conditional Tracking

Track events based on conditions:

```javascript
// Track scroll depth
let maxScroll = 0;
window.addEventListener("scroll", () => {
  const scrollPercent = Math.round(
    (window.scrollY / (document.body.scrollHeight - window.innerHeight)) * 100,
  );

  if (scrollPercent > maxScroll && scrollPercent % 25 === 0) {
    maxScroll = scrollPercent;
    trackion.track("scroll_depth", {
      depth_percent: scrollPercent,
      page_path: window.location.pathname,
    });
  }
});

// Track time spent on page
let startTime = Date.now();
window.addEventListener("beforeunload", () => {
  const timeSpent = Date.now() - startTime;
  if (timeSpent > 5000) {
    // Only track if > 5 seconds
    trackion.track("page_exit", {
      time_spent: timeSpent,
      page_path: window.location.pathname,
    });
  }
});
```

### Form Tracking

Track form interactions automatically:

```javascript
// Track form submissions
document.addEventListener("submit", (e) => {
  const form = e.target;
  const formData = new FormData(form);

  trackion.track("form_submit", {
    form_id: form.id || "unknown",
    form_action: form.action,
    field_count: formData.entries().length,
    form_method: form.method,
  });
});

// Track form field interactions
document.addEventListener("focusin", (e) => {
  if (e.target.tagName === "INPUT" || e.target.tagName === "TEXTAREA") {
    trackion.track("form_field_focus", {
      field_type: e.target.type,
      field_name: e.target.name,
      form_id: e.target.closest("form")?.id,
    });
  }
});
```

### Click Tracking

Track button and link clicks:

```javascript
// Track all button clicks
document.addEventListener("click", (e) => {
  if (e.target.tagName === "BUTTON") {
    trackion.track("button_click", {
      button_text: e.target.textContent.trim(),
      button_id: e.target.id,
      button_class: e.target.className,
      page_path: window.location.pathname,
    });
  }
});

// Track external links
document.addEventListener("click", (e) => {
  if (e.target.tagName === "A") {
    const href = e.target.href;
    const isExternal = href && !href.startsWith(window.location.origin);

    if (isExternal) {
      trackion.track("external_link_click", {
        link_url: href,
        link_text: e.target.textContent.trim(),
        page_path: window.location.pathname,
      });
    }
  }
});
```

## Single Page Applications

### React Integration

Track route changes in React Router:

```jsx
import { useEffect } from "react";
import { useLocation } from "react-router-dom";

function Analytics() {
  const location = useLocation();

  useEffect(() => {
    trackion.track("page_view", {
      page_path: location.pathname,
      page_search: location.search,
      page_hash: location.hash,
    });
  }, [location]);

  return null;
}

// Usage in App component
function App() {
  return (
    <Router>
      <Analytics />
      <Routes>{/* Your routes */}</Routes>
    </Router>
  );
}
```

### Vue.js Integration

Track route changes in Vue Router:

```javascript
// router/index.js
import { createRouter, createWebHistory } from "vue-router";

const router = createRouter({
  history: createWebHistory(),
  routes: [
    // Your routes
  ],
});

router.afterEach((to, from) => {
  if (typeof trackion !== "undefined") {
    trackion.track("page_view", {
      page_path: to.path,
      page_name: to.name,
      from_path: from.path,
    });
  }
});

export default router;
```

### Angular Integration

Track route changes in Angular:

```typescript
import { Router, NavigationEnd } from "@angular/router";
import { filter } from "rxjs/operators";

@Injectable()
export class AnalyticsService {
  constructor(private router: Router) {
    this.router.events
      .pipe(filter((event) => event instanceof NavigationEnd))
      .subscribe((event: NavigationEnd) => {
        if (typeof (window as any).trackion !== "undefined") {
          (window as any).trackion.track("page_view", {
            page_path: event.url,
            page_path_after_redirects: event.urlAfterRedirects,
          });
        }
      });
  }
}
```

## API Reference

### Global Object

The tracking script exposes a global `trackion` object:

```typescript
interface Trackion {
  track(eventName: string, properties?: object, sessionId?: string): void;
  config: TrackingConfig;
  queue: Event[];
  session: string;
}

interface TrackingConfig {
  projectKey: string;
  autoTrack: boolean;
  batchSize: number;
  flushInterval: number;
  maxPayloadSize: number;
}
```

### Event Format

All events follow this structure:

```typescript
interface Event {
  event: string; // Event name
  sessionId: string; // Session identifier
  timestamp: string; // ISO timestamp
  userAgent?: string; // Browser user agent
  page?: {
    path?: string; // Current page path
    title?: string; // Page title
    referrer?: string; // HTTP referrer
  };
  utm?: {
    source?: string; // UTM source
    medium?: string; // UTM medium
    campaign?: string; // UTM campaign
  };
  properties: object; // Custom properties
}
```

## Configuration Options

### Runtime Configuration

Access and modify configuration at runtime:

```javascript
// Check current configuration
console.log(trackion.config);

// Modify batch size
trackion.config.batchSize = 20;

// Modify flush interval
trackion.config.flushInterval = 10000;
```

### Environment Detection

The script automatically detects:

```javascript
// Development mode detection
const isDev =
  location.hostname === "localhost" ||
  location.hostname.startsWith("192.168.") ||
  location.hostname.endsWith(".local");

// Skip tracking in development
if (isDev && !trackion.config.forceTracking) {
  console.log("Trackion: Skipping tracking in development");
  return;
}
```

## Error Handling

### Network Failures

The script handles network failures gracefully:

```javascript
// Events are queued if network fails
// Automatic retry with exponential backoff
// Maximum retry attempts: 3
// Fallback: Store in localStorage for next session
```

### Console Logging

Enable debug logging:

```javascript
// Add debug attribute to script tag
<script
  src="https://your-server.com/t.js"
  data-project="your-key"
  data-debug="true"
></script>

// Console output:
// Trackion: Event queued - button_click
// Trackion: Sending batch of 5 events
// Trackion: Batch sent successfully
```

## Privacy Considerations

### Data Collection

The tracking script collects:

- ✅ Page URLs and titles
- ✅ HTTP referrer
- ✅ UTM parameters
- ✅ Custom event properties
- ✅ Session identifier (random)
- ❌ No personal information
- ❌ No cookies
- ❌ No fingerprinting

### GDPR Compliance

```javascript
// Conditional tracking based on consent
if (hasUserConsent()) {
  trackion.track("page_view");
}

// Clear session data
localStorage.removeItem("trackion_session");

// Disable tracking
trackion.config.autoTrack = false;
```

## Performance Impact

### Bundle Size

- **Full version**: ~8KB uncompressed
- **Minified**: ~4KB compressed
- **Gzipped**: ~2KB over wire

### Runtime Performance

- **Initialization**: <5ms
- **Event tracking**: <1ms per event
- **Memory usage**: <100KB
- **Network**: Batched requests every 5s

### Best Practices

```javascript
// Debounce high-frequency events
let scrollTimeout;
window.addEventListener("scroll", () => {
  clearTimeout(scrollTimeout);
  scrollTimeout = setTimeout(() => {
    trackion.track("scroll_event", {
      scroll_y: window.scrollY,
    });
  }, 250);
});

// Use web workers for heavy processing
const worker = new Worker("analytics-worker.js");
worker.postMessage({
  event: "complex_calculation",
  data: largeDataset,
});
```

## Troubleshooting

### Common Issues

**Script not loading**:

```javascript
// Check in browser console
if (typeof trackion === "undefined") {
  console.error("Trackion script failed to load");
}
```

**Events not being sent**:

```javascript
// Check project key
console.log("Project key:", trackion.config.projectKey);

// Check network requests in DevTools
// Look for POST requests to /events/batch
```

**CORS errors**:

```javascript
// Ensure your server allows your domain
// Check CORS headers in network tab
```

### Debug Mode

Enable comprehensive debugging:

```html
<script
  src="https://your-server.com/t.js"
  data-project="your-key"
  data-debug="true"
  data-verbose="true"
></script>
```

This JavaScript API provides comprehensive tracking capabilities while maintaining simplicity and performance for developers integrating Trackion into their applications.
