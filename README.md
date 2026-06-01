# 🔗 URL Shortener System

A production-grade URL shortener built with **ASP.NET Core** following **Clean Architecture**, designed for scalability, performance, and real-world production use cases.

This project is inspired by systems like **Bitly** and **TinyURL**, but structured as an engineering-focused implementation with caching, analytics, authentication, and async processing.

---

## 🚀 Features

### Core Features
- Shorten long URLs into compact short codes
- Custom aliases (e.g. `/summer-sale`)
- URL expiration support
- Enable / disable links anytime
- Fast redirects (< 50ms p95 target)

### Analytics
- Total clicks & unique clicks
- Clicks grouped by day
- Top countries & referrers
- Device tracking (mobile / desktop / bot)

### Authentication
- JWT-based authentication (Access + Refresh tokens)
- User-owned URLs
- Role-based access (Admin support)

### Performance
- Redis caching (cache-aside pattern)
- Async click tracking (non-blocking redirects)
- Background workers for batch processing
- Read-replica ready database design


### Design Principles
- Domain-driven business logic
- Strict separation of concerns
- CQRS-based application layer
- Async-first design for heavy operations

---

## 🗄️ Data Model

### Entities

**ShortenedUrl**
- ShortCode → LongUrl mapping
- Owner (UserId)
- Expiry & activation control
- Denormalized ClickCount for fast reads

**Click**
- Immutable event log
- Stores analytics data (IP, referrer, device, country)

**User**
- Authentication entity
- JWT-based identity system

---

## ⚡ System Design Highlights

### Redirect Flow (Critical Path)
1. Check Redis cache
2. If miss → query SQL Server
3. Store result in cache
4. Return HTTP 302 redirect
5. Log click asynchronously (non-blocking)

### Optimizations
- Redis cache-aside strategy
- Async click processing pipeline
- Denormalized counters for fast analytics
- Read replicas for scaling reads
- Optional CDN caching for 301 redirects

---

## 🔐 Security

- JWT authentication (RS256)
- BCrypt password hashing
- Rate limiting (IP + user-based)
- Input validation via FluentValidation
- IP hashing for privacy (GDPR-friendly)
- Resource-based authorization (ownership checks)

---

## 📊 Observability

### Logging
- Structured logging (Serilog)
- Request tracing (TraceId)
- Redirect lifecycle tracking

### Metrics
- Redirect latency (p50 / p95 / p99)
- Cache hit ratio
- Click queue depth
- DB performance metrics
- Rate limit violations

### Tracing
- OpenTelemetry support for distributed tracing

---

## 🧰 Tech Stack

- ASP.NET Core Web API
- EF Core (SQL Server)
- Redis (Caching)
- MediatR (CQRS)
- JWT Authentication
- Serilog (Logging)
- OpenTelemetry (Tracing)
