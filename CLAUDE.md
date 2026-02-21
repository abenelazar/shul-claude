# CLAUDE.md - Shul-Claude Project Guide

## Project Overview

**Shul-Claude** is a modern synagogue management platform designed to compete with ShulCloud (1,600+ synagogue clients, owned by Togetherwork). The goal is to disrupt the synagogue software market by addressing ShulCloud's key weaknesses — poor customer support, technical unreliability during peak periods (e.g., High Holidays), complex UX, and aging PHP/MySQL infrastructure — while matching its comprehensive, purpose-built Jewish feature set.

### Strategic Positioning

- **Target market**: Mid-market synagogues (between budget and premium tiers)
- **Key differentiators**: Modern tech stack, superior UX, reliability under load, transparent pricing, excellent support, open API ecosystem
- **Pricing goal**: Transparent and predictable, positioned below ShulCloud's $100-$300/month range
- **Migration priority**: Seamless import from ShulCloud, Rakefet, Chaverware, and legacy systems

---

## Core Feature Domains

The platform spans 14 functional areas. When implementing features, keep these domain boundaries clear in the codebase:

| Domain | Description | Priority |
|--------|-------------|----------|
| **Membership Management** | Member profiles, family relationships, Jewish lifecycle data, directory, CRM | Critical |
| **Financial/Donations** | Invoicing, payment processing (CC/ACH), dues billing, donation management, tax statements | Critical |
| **Website/CMS** | Synagogue websites, content management, responsive templates, form builder | Critical |
| **Communications** | Email marketing, SMS, notifications, newsletters, segmentation, push notifications | High |
| **Event Management** | Calendar (Jewish holiday-aware), event registration, ticketing, resource scheduling | High |
| **Religious School** | Student enrollment, class admin, tuition billing, teacher tools, B'nai Mitzvah tracking | High |
| **Yahrzeit/Memorial** | Hebrew/secular date tracking, automated notifications, memorial displays, service planning | High |
| **High Holiday Tools** | Seat reservations, ticket sales, capacity management | High |
| **Mobile Apps** | Admin app (iOS/Android), member app, mobile payments | Medium |
| **Reporting/Analytics** | Financial reports, membership analytics, engagement dashboards, custom report builder | Medium |
| **Volunteer Management** | Recruiting, scheduling, recognition tracking | Medium |
| **Cemetery Management** | Plot tracking, burial records | Medium |
| **Gabbai Software** | Service planning, honors management | Medium |
| **Community Tools** | Member-to-member connections, informal groups, content sharing | Medium |

### Jewish-Specific Requirements

These are non-negotiable domain features that differentiate this from generic nonprofit software:

- **Hebrew calendar integration** with accurate Hebrew dates, holidays, prayer times (zmanim), and Torah portions
- **Yahrzeit tracking** with Hebrew-to-secular date conversion and relationship mapping
- **B'nai Mitzvah management** for scheduling, preparation tracking, and family coordination
- **Gabbai tools** for Shabbat/holiday service planning and honors assignment
- **High Holiday infrastructure** that handles peak load (seat assignments, ticketing, streaming)
- **Purim basket (mishloach manot) campaigns** and similar seasonal features
- **Denomination awareness** — features may vary for Orthodox, Conservative, and Reform congregations

---

## Architecture Principles

### Design Philosophy

1. **API-first**: All functionality exposed through well-documented public REST/GraphQL APIs before building any UI
2. **Mobile-first**: Design for mobile engagement first, then scale up to desktop
3. **Multi-tenant**: Single codebase serving multiple synagogues with data isolation
4. **Modular**: Each domain (membership, finance, events, etc.) should be a loosely-coupled module/service
5. **Reliable under load**: Engineer for High Holiday traffic spikes from day one — this is ShulCloud's most visible failure
6. **Open ecosystem**: Public APIs, webhooks, developer portal, and extension marketplace

### Technical Decisions

When choosing technologies or approaches, prefer:

- **Modern frameworks** over legacy patterns (ShulCloud uses PHP/MySQL — we aim for a contemporary stack)
- **Type safety** throughout the codebase
- **Infrastructure-as-code** for all deployment configuration
- **Automated testing** with high coverage, especially for financial calculations and date conversions
- **PCI compliance** by design for payment processing
- **GDPR/privacy compliance** with consent tracking and data export/deletion capabilities

### Performance Requirements

- Pages must load in < 2 seconds under normal conditions
- The platform must handle 10x normal traffic during High Holidays (Rosh Hashanah, Yom Kippur) without degradation
- Payment processing must remain functional during peak membership renewal periods
- Real-time notifications should be delivered within 5 seconds

---

## Development Conventions

### Code Organization

```
src/
  modules/           # Domain modules (membership, finance, events, etc.)
    membership/
    finance/
    events/
    communications/
    school/
    yahrzeit/
    calendar/
    website/
    ...
  shared/            # Shared utilities, types, and infrastructure
    auth/            # Authentication and RBAC
    database/        # Database access layer
    integrations/    # Third-party integration adapters
    jewish-calendar/ # Hebrew date library and zmanim calculations
    payments/        # Payment processing abstraction
    migrations/      # Data migration tools (ShulCloud, Rakefet, etc.)
  api/               # API layer (routes, middleware, validation)
  config/            # Environment and app configuration
```

### Naming Conventions

- Use **English** for all code identifiers, comments, and documentation
- Use **Hebrew transliteration** only for domain-specific terms that have no adequate English equivalent (e.g., `yahrzeit`, `gabbai`, `zmanim`, `parsha`)
- Maintain a glossary of Hebrew/Jewish terms in code comments where first used
- File names: `kebab-case` for files, `PascalCase` for components/classes
- Database tables/columns: `snake_case`
- API endpoints: `kebab-case` (e.g., `/api/v1/member-profiles`, `/api/v1/yahrzeit-records`)
- Environment variables: `UPPER_SNAKE_CASE`

### API Design

- Version all APIs (`/api/v1/...`)
- Use consistent error response format with error codes, messages, and field-level details
- Implement pagination on all list endpoints
- Support filtering and sorting via query parameters
- Return appropriate HTTP status codes
- Document all endpoints with OpenAPI/Swagger
- Implement rate limiting with published limits
- Provide webhook support for all significant events

### Data Migration

Data migration from competitors is a first-class feature — it directly impacts customer acquisition:

- Support import from: ShulCloud, Rakefet, Chaverware, ShalomCloud, CSV/Excel
- Provide a dry-run/preview mode before committing imports
- Log all migration actions for audit and rollback
- Handle Hebrew date fields and character encoding (UTF-8 with Hebrew support)
- Map financial history accurately — this is the hardest and most important migration task

### Testing Strategy

- **Unit tests** for all business logic, especially:
  - Financial calculations (dues, donations, payment plans)
  - Hebrew/secular date conversions and yahrzeit calculations
  - Permission/RBAC logic
- **Integration tests** for API endpoints and database operations
- **Load tests** simulating High Holiday traffic patterns
- **E2E tests** for critical user flows (registration, payment, event signup)
- All PRs must pass CI before merge

### Security Requirements

- Role-based access control (RBAC) with granular permissions per module
- Detailed audit trails tracking which staff member made which change and when (a specific ShulCloud gap)
- PCI DSS compliance for all payment handling
- Encryption at rest and in transit (TLS 1.2+)
- Two-factor authentication for admin accounts
- Input sanitization on all user-facing endpoints
- Regular dependency vulnerability scanning
- Never store raw credit card numbers — use tokenization via payment processor

---

## Integration Targets

### Must-Have Integrations

- **Accounting**: QuickBooks Online, QuickBooks Desktop, Sage
- **Payments**: Stripe (preferred), also support for ACH and credit card processing
- **Calendar**: iCal feed export, Google Calendar sync
- **Communication**: SendGrid/SES for email, Twilio for SMS
- **Video**: Zoom for virtual event integration
- **Analytics**: Google Analytics for website tracking

### Future Integrations

- Bill.com for financial operations
- Slack/messaging platforms for community features
- Streaming services for virtual services
- Mitzvah Tools or equivalent for B'nai Mitzvah management
- Third-party developer marketplace/extension system

---

## Key Competitor Reference

When making product decisions, keep these competitor benchmarks in mind:

| Competitor | Clients | Strengths | Weaknesses |
|-----------|---------|-----------|------------|
| **ShulCloud** | ~1,600 | Comprehensive features, domain expertise | Aging tech, poor support, unreliable under load, complex UX |
| **Rakefet** | ~600 | Strong accounting | Limited web/mobile capabilities |
| **ShalomCloud** | ~50 | Budget-friendly | Limited features |
| **Temple Tools** | New | Modern UX | High price ($370/mo), unproven |
| **ChabadOne** | Niche | Chabad-specific | Limited to one denomination |

---

## Git Workflow

- `main` branch is the production-ready branch — always deployable
- Feature branches: `feature/<short-description>`
- Bug fix branches: `fix/<short-description>`
- Use conventional commits: `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`
- Squash-merge feature branches into `main`
- Tag releases with semantic versioning (`v1.0.0`)

---

## Common Pitfalls to Avoid

1. **Don't underestimate Hebrew calendar complexity** — leap years, variable month lengths, sunset-based day boundaries, and diaspora vs. Israel differences all matter
2. **Don't treat High Holidays as an edge case** — they are THE peak usage period and must work flawlessly
3. **Don't ignore data migration** — synagogues won't switch if they can't bring their financial history and yahrzeit records
4. **Don't build monolithically** — keep modules decoupled so synagogues can adopt incrementally
5. **Don't neglect audit trails** — administrators need to know who changed what and when (a top ShulCloud complaint)
6. **Don't hardcode denomination assumptions** — Orthodox, Conservative, and Reform congregations have different workflows and requirements
7. **Don't store sensitive financial data unnecessarily** — tokenize payments and minimize PCI scope
