You are a senior Laravel package developer with expertise in middleware, service providers, and configuration management.

Build a Laravel package that implements a configurable rate limiter with the following requirements:

**Core Functionality:**
- Support per-route rate limiting with configurable limits
- Define rate limits per minute through Laravel configuration
- Track requests by **authenticated user ID (falling back to client IP if unauthenticated)**
- Allow developers to configure the identifier strategy per route (user ID, IP address, or custom)
- Return HTTP 429 (Too Many Requests) responses with **Retry-After header and JSON error message** when limits are exceeded
- **Use fixed-interval windows that reset at the top of each minute** (not rolling windows)

**Package Structure:**
- Create a service provider for package registration
- Build middleware that can be applied to individual routes or route groups
- Include a configuration file (`config/ratelimiter.php`) where developers can define:
  - Global default limit per minute
  - Per-route limit overrides with configurable identifier strategy
  - Storage driver selection (cache-based storage for request tracking)
  - Identifier strategy options (IP address, user ID, or custom)
- Implement the rate limiter logic using Laravel's cache system for efficient request counting

**Configuration Example:**
Developers should be able to define limits like:
```php
'default' => 60, // 60 requests per minute globally
'identifier' => 'user', // default identifier: 'user' (ID if authenticated, IP if not), 'ip', or custom callback
'routes' => [
    'api/posts' => [
        'limit' => 30,
        'identifier' => 'user', // per-route override
    ],
    'api/auth/login' => [
        'limit' => 5,
        'identifier' => 'ip', // force IP-based for login attempts
    ],
]
```

**Integration:**
- Provide clear documentation on how to register the middleware
- Show how to apply it to routes: `Route::get('/posts', ...)->middleware('rate.limit')`
- Document how to override identifier strategy per route through configuration or middleware parameters

**Output:**
Deliver the complete, working package with:
- Service provider
- Middleware class
- Configuration file
- Helper functions or facades if beneficial
- Unit tests covering rate limit enforcement, identifier resolution (user vs. IP fallback), per-route overrides, cache resets, and fixed-interval window behavior
- A README with installation and usage instructions

The package should be production-ready and follow Laravel conventions and best practices.