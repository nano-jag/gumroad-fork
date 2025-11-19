# Gumroad Onboarding Guide

Welcome to Gumroad! This comprehensive guide will help you quickly understand and contribute to the codebase.

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Setup Instructions](#2-setup-instructions)
3. [Development Workflow](#3-development-workflow)
4. [Codebase Navigation](#4-codebase-navigation)
5. [Contribution Guidelines](#5-contribution-guidelines)
6. [Learning Resources](#6-learning-resources)

---

## 1. Project Overview

### What is Gumroad?

Gumroad is a sophisticated digital content distribution and creator commerce platform. Creators can sell digital products, physical goods, memberships, and courses directly to their audience.

**Key Features:**
- Digital product sales
- Subscription management
- Affiliate programs
- Payment processing (Stripe, PayPal, Braintree)
- Custom domains for creators
- Analytics and reporting
- Community features
- Email marketing

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         USER REQUEST                            │
└────────────────────────────┬────────────────────────────────────┘
                             ↓
              ┌──────────────────────────────┐
              │  Nginx (Local Development)   │
              │  SSL Termination             │
              └──────────────┬───────────────┘
                             ↓
              ┌──────────────────────────────┐
              │  Rails Router (routes.rb)    │
              │  - Domain Constraints        │
              │  - API routing               │
              └──────────────┬───────────────┘
                             ↓
              ┌──────────────────────────────┐
              │  Controller Layer            │
              │  - Authentication (Devise)   │
              │  - Authorization (Pundit)    │
              │  - Inertia rendering         │
              └──────────────┬───────────────┘
                             ↓
              ┌──────────────────────────────┐
              │  Service Object Layer        │
              │  - Business logic            │
              │  - External API calls        │
              │  - Complex workflows         │
              └──────────────┬───────────────┘
                             ↓
              ┌──────────────────────────────┐
              │  Model Layer                 │
              │  - ActiveRecord (MySQL)      │
              │  - Mongoid (MongoDB)         │
              │  - Elasticsearch indexing    │
              └──────────────┬───────────────┘
                             ↓
              ┌──────────────────────────────┐
              │  Presenter Layer             │
              │  - Format data for views     │
              │  - Serialize for JSON        │
              └──────────────┬───────────────┘
                             ↓
              ┌──────────────────────────────┐
              │  Inertia Rails               │
              │  - Server-side rendering     │
              │  - Props serialization       │
              └──────────────┬───────────────┘
                             ↓
              ┌──────────────────────────────┐
              │  React Frontend              │
              │  - Webpack bundling          │
              │  - Component rendering       │
              │  - Client-side hydration     │
              └──────────────────────────────┘

         Background Processing (Sidekiq)
         ┌──────────────────────────────┐
         │  176 Sidekiq Workers         │
         │  - Email sending             │
         │  - Payment processing        │
         │  - Report generation         │
         │  - Webhook handling          │
         └──────────────────────────────┘
```

### Technology Stack

#### Backend
| Technology | Version | Purpose |
|------------|---------|---------|
| Ruby | 3.4.3 | Core language |
| Rails | 7.1.6 | Web framework |
| MySQL | 8.0+ | Primary database |
| MongoDB | 9.0 | Analytics/events |
| Elasticsearch | 7.11.2 | Search engine |
| Redis | 5.0 | Cache & sessions |
| Sidekiq | 7.2 | Background jobs |
| Puma | 6.4.2 | Web server |

#### Frontend
| Technology | Version | Purpose |
|------------|---------|---------|
| Node.js | 20.17.0 | JavaScript runtime |
| React | 18.1.0 | UI framework |
| TypeScript | 5.5.0 | Type safety |
| Shakapacker | 8.0 | Webpack wrapper |
| Inertia Rails | 3.10 | Server-driven SPA |
| Tailwind CSS | 4.1.14 | Styling |
| TipTap | 2.6.5 | Rich text editor |

#### Key Libraries
- **Authentication**: Devise 4.8 + OmniAuth
- **Authorization**: Pundit 2.3
- **Payments**: Stripe, Braintree, PayPal SDKs
- **Testing**: RSpec 3.12, Capybara 3.38, Factory Bot 6.4
- **File Storage**: ActiveStorage + AWS S3
- **Media Processing**: FFmpeg, ImageMagick, libvips

### Key Components and Interactions

```
┌─────────────────────────────────────────────────────────────┐
│                    CORE COMPONENTS                           │
└─────────────────────────────────────────────────────────────┘

User Model                         Link (Product) Model
├─ Authentication                  ├─ Product details
├─ Payment methods                 ├─ Pricing & variants
├─ Creator settings                ├─ Digital content
├─ Seller dashboard                └─ Custom domain support
└─ Customer purchases

Purchase Model                     Subscription Model
├─ Order processing                ├─ Recurring billing
├─ Payment gateway integration     ├─ Membership tiers
├─ Receipt generation              ├─ Cancellation handling
└─ Refund handling                 └─ Payment retries

Affiliate System                   Analytics System
├─ Commission tracking             ├─ MongoDB events
├─ Referral links                  ├─ Sales reporting
├─ Payout calculations             ├─ Traffic analytics
└─ Performance metrics             └─ Creator dashboards

Payment Processing                 Email System
├─ Stripe integration              ├─ SendGrid/Resend
├─ PayPal/Braintree                ├─ 21 mailer types
├─ Tax calculations                ├─ Receipt emails
├─ Multi-currency                  └─ Marketing campaigns
└─ Fraud detection
```

### Data Flow: Product Purchase Example

```
1. Buyer visits product page
   ↓
2. ProductsController#show
   - Authorizes access with Pundit
   - Loads product via Link model
   - Renders Inertia component with props
   ↓
3. React component renders checkout UI
   - Initialize Stripe.js
   - Display pricing & product details
   - Collect payment information
   ↓
4. Buyer submits payment
   ↓
5. CheckoutController#process_payment
   - Validates input
   - Calls ProcessPaymentService
   ↓
6. ProcessPaymentService
   - Charges via Stripe API
   - Creates Purchase record
   - Handles tax calculations
   - Enqueues SendPurchaseReceiptJob
   ↓
7. Sidekiq worker sends receipt email
   ↓
8. Background: Elasticsearch indexes purchase
   ↓
9. Background: MongoDB records analytics event
   ↓
10. Buyer receives email & product access
```

---

## 2. Setup Instructions

### Prerequisites

Before you begin, ensure you have these installed:

#### Required Software
- **Ruby** 3.4.3 - [Installation Guide](https://www.ruby-lang.org/en/documentation/installation/)
- **Node.js** 20.17.0 - [Download](https://nodejs.org/)
- **Docker** - [Download](https://www.docker.com/products/docker-desktop)
- **MySQL** 8.0.x (local install for gem compilation)
- **Percona Toolkit** - Database utilities

#### Image & Media Processing
- **ImageMagick** - Image processing
- **libvips** - Modern image processing
- **FFmpeg** - Video metadata extraction
- **PDFtk** - PDF watermarking
- **wkhtmltopdf** 0.12.6 - HTML to PDF conversion

### Installation

Refer to the main [README.md](../README.md) for detailed platform-specific installation instructions.

#### Quick Start (macOS)

```bash
# Install prerequisites
brew install ruby@3.4 node@20 mysql@8.0 percona-toolkit
brew install imagemagick libvips ffmpeg
brew install mkcert

# Clone repository
git clone https://github.com/antiwork/gumroad.git
cd gumroad

# Install dependencies
gem install bundler dotenv
bundle install
corepack enable
npm install

# Generate SSL certificates
bin/generate_ssl_certificates

# Start Docker services
make local

# Setup database (in another terminal)
bin/rails db:prepare

# Start application
bin/dev
```

Visit `https://gumroad.dev` to access the application.

### Environment Configuration

#### Essential Configuration

1. **Copy example environment file** (optional):
   ```bash
   cp .env.example .env
   ```

2. **Configure services** (if needed):
   - AWS credentials for S3 file uploads
   - Stripe API keys for payment testing
   - SendGrid/Resend for email delivery

#### S3 Bucket Setup

If using AWS S3, create these buckets:

```bash
aws s3 mb s3://gumroad_dev
aws s3 mb s3://gumroad-dev-public-storage
```

See [README.md](../README.md#s3-bucket-setup) for details.

### Default Login Credentials

- **Email**: `seller@gumroad.com`
- **Password**: `password`
- **2FA Code**: `000000`

See [docs/users.md](users.md) for other test accounts.

### Post-Setup Tasks

#### Reindex Elasticsearch

After initial setup, reindex Elasticsearch to avoid errors:

```ruby
# In Rails console (bin/rails c):
DevTools.delete_all_indices_and_reindex_all
```

---

## 3. Development Workflow

### Branching Strategy

This project follows a feature branch workflow:

1. **Main branch**: `main` - Production-ready code
2. **Feature branches**: `feature/your-feature-name` or `fix/bug-description`
3. **Branch naming**: Use descriptive names with prefixes:
   - `feat/` - New features
   - `fix/` - Bug fixes
   - `refactor/` - Code improvements
   - `docs/` - Documentation
   - `test/` - Test additions

### Commit Message Conventions

We use [Conventional Commits](https://www.conventionalcommits.org/):

```
type(scope): brief description

Detailed description of changes
```

**Types:**
- `feat` - New feature or enhancement
- `fix` - Bug fixes
- `docs` - Documentation changes
- `test` - Test additions/changes
- `refactor` - Code improvements without behavior changes
- `chore` - Maintenance tasks

**Examples:**
```
feat(checkout): add Apple Pay support

fix(subscriptions): resolve double-charging issue

docs(api): update authentication guide
```

### Code Review Process

1. **Create a pull request** with:
   - Clear title and description
   - Screenshots/videos for UI changes (light/dark mode, mobile/desktop)
   - Test results showing all tests pass
   - AI disclosure if AI tools were used

2. **Self-review**:
   - Comment on your own code to explain complex logic
   - Break large PRs (1000+ lines) into smaller ones (~100 lines)

3. **Address feedback**:
   - Respond to review comments
   - Avoid force-pushing after reviews begin
   - Don't worry about messy commits (we squash on merge)

4. **Get approval** from at least one maintainer

5. **Merge** - Maintainers will squash and merge

### Testing Requirements

All contributions must include tests:

#### Test Types
- **Model tests** - Validations, associations, methods
- **Controller tests** - Authorization, rendering
- **Service tests** - Business logic
- **Request specs** - End-to-end integration tests (required for new features)

#### Running Tests

```bash
# All tests
bin/rspec

# Specific file
bin/rspec spec/requests/checkout_spec.rb

# Specific test (by line number)
bin/rspec spec/requests/checkout_spec.rb:75

# Run test multiple times to check for flakiness
for i in {1..10}; do
  echo "Run $i"
  bin/rspec spec/requests/checkout_spec.rb:28
done
```

#### Test Database Setup

```bash
RAILS_ENV=test bin/rails db:setup
```

See [docs/testing.md](testing.md) for comprehensive testing guide.

### Linting

Code quality is enforced via:

- **ESLint** - JavaScript/TypeScript
- **Rubocop** - Ruby
- **Prettier** - Code formatting

#### Setup Git Hooks (Optional)

```bash
git config --local core.hooksPath .githooks
```

This runs linters before commits.

### Common Development Tasks

```bash
# Rails console
bin/rails c

# Run Rake tasks
bin/rake task_name

# Database migrations
bin/rails db:migrate

# Rollback migration
bin/rails db:rollback

# Preview emails
# Visit: https://gumroad.dev/rails/mailers

# Start background jobs
bundle exec sidekiq

# Reset Elasticsearch
DevTools.delete_all_indices_and_reindex_all  # In Rails console
```

---

## 4. Codebase Navigation

### Directory Structure Overview

```
gumroad-fork/
├── app/                    # Application code
│   ├── assets/            # Images, fonts
│   ├── business/          # Domain business logic
│   ├── channels/          # WebSocket channels
│   ├── controllers/       # Request handling
│   ├── helpers/           # View helpers
│   ├── javascript/        # React frontend
│   ├── jobs/              # Active Job definitions
│   ├── mailers/           # Email senders
│   ├── models/            # Database models
│   ├── modules/           # Shared concerns
│   ├── policies/          # Authorization policies
│   ├── presenters/        # View data formatting
│   ├── services/          # Business logic services
│   ├── sidekiq/           # Background workers
│   ├── validators/        # Custom validators
│   └── views/             # Rails templates
├── bin/                   # Executable scripts
├── config/                # Configuration files
├── db/                    # Database migrations
├── docs/                  # Documentation
├── lib/                   # Custom libraries
├── public/                # Static assets
├── spec/                  # Test suite
└── vendor/                # Third-party code
```

### Key Directories Explained

#### `app/controllers/` - Request Handling

**Structure:**
```
controllers/
├── admin/              # Admin panel (8 controllers)
├── api/
│   ├── internal/      # Internal APIs
│   ├── mobile/        # Mobile app APIs
│   └── v2/            # Public API v2
├── checkout/          # Payment checkout flow
├── custom_domain/     # Custom domain handling
├── concerns/          # Shared controller logic
└── application_controller.rb
```

**Key Files:**
- `application_controller.rb:1` - Base controller with authentication
- `checkout_controller.rb:1` - Payment processing
- `api/v2/` - Public API endpoints

#### `app/models/` - Data Layer

**300+ models** organized flat (not nested).

**Critical Models:**
- `user.rb:1` - Core user model (1,215 lines)
- `link.rb:1` - Product model
- `purchase.rb:1` - Order/transaction
- `subscription.rb:1` - Recurring payments
- `affiliate*.rb` - Affiliate program models

**Patterns:**
- Models use concerns for shared behavior
- FlagShihTzu for bitfield flags
- PaperTrail for audit logs
- Elasticsearch integration via concerns

#### `app/services/` - Business Logic

**99 service objects** organized by domain:

```
services/
├── ai/                  # AI features
├── charge/              # Payment processing
├── collaborator/        # Team collaboration
├── creator_analytics/   # Analytics calculations
├── exports/             # Data export services
├── iffy/                # Content moderation
├── integrations/        # Third-party integrations
└── ...
```

**Common Pattern:**
```ruby
class ProcessPaymentService
  def initialize(user, purchase_params)
    @user = user
    @params = purchase_params
  end

  def call
    # Business logic here
  end
end
```

#### `app/javascript/` - Frontend Code

**526+ React components** in TypeScript:

```
javascript/
├── components/          # React components
│   ├── Admin/          # Admin UI (29 files)
│   ├── Checkout/       # Payment checkout
│   ├── Products/       # Product management
│   ├── Dashboard/      # Creator dashboard
│   └── ...             # 36 directories total
├── pages/              # Inertia page components
│   ├── Admin/
│   ├── Checkout/
│   └── ...
├── packs/              # Webpack entry points (43 bundles)
│   ├── inertia.js     # Main app
│   ├── admin_inertia.ts
│   └── checkout.ts
├── hooks/              # Custom React hooks
├── utils/              # Helper functions
├── types/              # TypeScript definitions
└── stylesheets/        # SCSS & Tailwind
```

**Entry Point:** `packs/inertia.js:1` - Main application bundle

#### `app/sidekiq/` - Background Jobs

**176 worker classes** for async processing:

```
sidekiq/
├── exports/            # Data export jobs
├── iffy/              # Content moderation
├── onetime/           # One-time migration tasks
├── reports/           # Report generation
└── ...
```

**Common Jobs:**
- `SendPurchaseReceiptJob` - Email receipts
- `ProcessPaymentWorker` - Async payment processing
- `HandleStripeEventWorker` - Stripe webhooks

See `config/sidekiq_schedule.yml:1` for 50+ scheduled jobs.

#### `app/policies/` - Authorization

Pundit policies control access:

```
policies/
├── application_policy.rb  # Base policy
├── link_policy.rb         # Product access
├── purchase_policy.rb     # Purchase access
├── admin/                 # Admin policies
└── ...
```

**Usage in Controllers:**
```ruby
authorize_pundit!(product, :update?)  # Checks LinkPolicy#update?
```

#### `app/presenters/` - View Data

**40+ presenter classes** format data for views:

- `checkout_presenter.rb:1` - Checkout data (15,000 lines!)
- `customer_presenter.rb:1` - Customer dashboard data
- `creator_home_presenter.rb:1` - Creator homepage

**Pattern:**
```ruby
class CheckoutPresenter
  def initialize(user, product)
    @user = user
    @product = product
  end

  def to_props
    # Return hash for Inertia/JSON
  end
end
```

#### `spec/` - Test Suite

**1,751 test files:**

```
spec/
├── controllers/        # Controller tests
├── models/            # Model tests
├── services/          # Service tests
├── requests/          # Integration tests
├── factories/         # Test data factories
└── support/           # Test helpers
```

### Common Patterns and Conventions

#### MVC + Service Object Pattern

```
Controller → Service Object → Model → Database
                ↓
           Presenter → View/JSON
```

**Example Flow:**
1. `CheckoutController#create` receives request
2. Calls `ProcessPaymentService.new(user, params).call`
3. Service interacts with `Purchase` model
4. Service returns result to controller
5. Controller uses `CheckoutPresenter` to format response
6. Renders via Inertia Rails to React component

#### Authorization Pattern

Every controller action uses Pundit:

```ruby
class ProductsController < ApplicationController
  def update
    product = Link.find(params[:id])
    authorize_pundit!(product, :update?)  # Checks LinkPolicy#update?
    # ... update logic
  end
end
```

#### Concerns for Shared Behavior

Models use concerns extensively:

```ruby
class User < ApplicationRecord
  include Deletable              # Soft deletes
  include Mongoable              # MongoDB integration
  include PaymentStats           # Payment calculations
  include Stats                  # Analytics
  # ... 15+ more concerns
end
```

**Concern Locations:**
- `app/models/concerns/` - Model concerns
- `app/controllers/concerns/` - Controller mixins
- `app/modules/` - Legacy concerns (avoid creating new files here)

#### Naming Conventions

| Type | Pattern | Example |
|------|---------|---------|
| Model | Singular | `User`, `Link`, `Purchase` |
| Controller | Plural + Controller | `ProductsController` |
| Service | Noun + Service | `ProcessPaymentService` |
| Job | Action + Job | `SendPurchaseReceiptJob` |
| Policy | Model + Policy | `LinkPolicy` |
| Presenter | Context + Presenter | `CheckoutPresenter` |

#### Code Style Guidelines

From [CONTRIBUTING.md](../CONTRIBUTING.md):

- Use `product` instead of `link` in new code
- Use `buyer`/`seller` instead of `customer`/`creator`
- Avoid `unless` statements
- No comments in code (code should be self-documenting)
- Use sentence case for UI text, not title case
- Import Lodash functions individually: `import debounce from "lodash/debounce"`

---

## 5. Contribution Guidelines

### Finding Good First Issues

1. **Browse issues** with `help wanted` label:
   - [View open issues](https://github.com/antiwork/gumroad/issues?q=state%3Aopen%20label%3A%22help%20wanted%22)

2. **Look for** these labels:
   - `good first issue` - Beginner-friendly
   - `bug` - Bug fixes
   - `enhancement` - Feature improvements
   - `documentation` - Docs improvements

3. **Start small**:
   - Fix typos or improve documentation
   - Add missing tests
   - Refactor small code sections

### Feature Implementation Process

#### 1. Plan Your Feature

- Check if similar feature exists
- Review related code
- Design data model changes (if needed)
- Consider backward compatibility

#### 2. Use Feature Flags

For new features, use Flipper feature flags:

```ruby
# Enable feature for specific users
if user.feature_enabled?(:new_checkout_flow)
  # New feature code
else
  # Existing behavior
end
```

This allows gradual rollout.

#### 3. Implementation Checklist

- [ ] Create feature branch
- [ ] Write failing tests first (TDD)
- [ ] Implement feature
- [ ] Add authorization policies (if needed)
- [ ] Update presenters/serializers
- [ ] Add frontend components (if UI change)
- [ ] Test manually in browser
- [ ] Write comprehensive tests
- [ ] Update documentation
- [ ] Self-review code
- [ ] Create PR with screenshots/videos

#### 4. Testing Standards

From [CONTRIBUTING.md](../CONTRIBUTING.md):

- Don't use "should" in test descriptions
- Write descriptive test names
- Use factories (`create(:user)`) instead of creating objects directly
- Test happy path + error cases + edge cases
- Add end-to-end request specs for new features

**Example Test:**

```ruby
describe "POST /checkout" do
  let(:user) { create(:user) }
  let(:product) { create(:link, price: 10_00) }

  it "processes payment and creates purchase" do
    post checkout_path, params: {
      product_id: product.id,
      stripe_token: "tok_visa"
    }

    expect(response).to have_http_status(:success)
    expect(Purchase.count).to eq(1)
  end

  it "returns error for invalid payment method" do
    post checkout_path, params: {
      product_id: product.id,
      stripe_token: "invalid"
    }

    expect(response).to have_http_status(:unprocessable_entity)
  end
end
```

### Bug Reporting Workflow

#### Writing a Good Bug Report

Include:

1. **Summary** - Brief description
2. **Steps to Reproduce**:
   ```
   1. Go to checkout page
   2. Enter invalid credit card
   3. Click "Pay"
   4. Observe error message
   ```
3. **Expected Behavior** - What should happen
4. **Actual Behavior** - What actually happens
5. **Screenshots/Videos** - Visual evidence
6. **Environment**:
   - Browser & version
   - Operating system
   - Account type (buyer/seller)
7. **Additional Context** - Error messages, console logs

#### Fixing a Bug

1. **Reproduce the bug** locally
2. **Write a failing test** that demonstrates the bug
3. **Fix the bug** - Make the test pass
4. **Verify fix** - Test manually in browser
5. **Submit PR** with test + fix

### Pull Request Best Practices

From [CONTRIBUTING.md](../CONTRIBUTING.md):

✅ **Do:**
- Include AI disclosure if using AI tools
- Self-review and comment on complex code
- Break large PRs into smaller ones (~100 LOC)
- Include before/after videos for UI changes
- Show light/dark mode + mobile/desktop
- Include passing test screenshots
- Use native-sounding English

❌ **Don't:**
- Force-push after reviews begin (breaks review threads)
- Leave TODOs or commented-out code
- Add comments explaining obvious code
- Use excessive punctuation ("How is this going???")

### Sidekiq Job Guidelines

When creating background jobs:

**Queue Priority** (highest to lowest):
1. `critical` - Only for purchase receipts
2. `default` - Time-sensitive jobs
3. `low` - Most background jobs (default choice)
4. `mongo` - Legacy/one-time scripts

**Job Naming:** End with "Job" - `ProcessBacklogJob`

**Deduplication:** Use `lock: :until_executed` for 99% of cases

**Example:**
```ruby
class CalculateProfitJob
  include Sidekiq::Job
  sidekiq_options queue: :low, lock: :until_executed

  def perform(user_id)
    # Job logic
  end
end
```

See [CONTRIBUTING.md](../CONTRIBUTING.md#sidekiq-job-guidelines) for details.

---

## 6. Learning Resources

### Official Documentation

#### Getting Started
- [README.md](../README.md) - Setup instructions
- [CONTRIBUTING.md](../CONTRIBUTING.md) - Development guidelines
- [CODE_OF_CONDUCT.md](../CODE_OF_CONDUCT.md) - Community standards

#### Technical Documentation
- [docs/testing.md](testing.md) - Testing guide
- [docs/deploying.md](deploying.md) - Deployment process
- [docs/sidekiq.md](sidekiq.md) - Background jobs
- [docs/production_environment.md](production_environment.md) - Production setup
- [docs/users.md](users.md) - User authentication
- [docs/debugging.md](debugging.md) - Debugging tips
- [docs/memory_profiling.md](memory_profiling.md) - Performance profiling

#### Domain-Specific Docs
- [docs/taxes.md](taxes.md) - Tax calculation system
- [docs/paypal.md](paypal.md) - PayPal integration
- [docs/apple_pay.md](apple_pay.md) - Apple Pay setup
- [docs/compliance.md](compliance.md) - Legal compliance
- [docs/accounting.md](accounting.md) - Accounting features
- [docs/shipping.md](shipping.md) - Physical product shipping

### External Resources

#### Ruby on Rails
- [Rails Guides](https://guides.rubyonrails.org/) - Official Rails documentation
- [Rails API Docs](https://api.rubyonrails.org/) - API reference
- [ActiveRecord Guides](https://guides.rubyonrails.org/active_record_basics.html) - Database ORM

#### React & Frontend
- [React Documentation](https://react.dev/) - Official React docs
- [Inertia.js Docs](https://inertiajs.com/) - Server-driven SPA framework
- [Tailwind CSS Docs](https://tailwindcss.com/docs) - Utility-first CSS
- [TypeScript Handbook](https://www.typescriptlang.org/docs/) - TypeScript guide

#### Testing
- [RSpec Documentation](https://rspec.info/documentation/) - Testing framework
- [Capybara Docs](https://rubydoc.info/github/teamcapybara/capybara) - Integration testing
- [Factory Bot Guide](https://github.com/thoughtbot/factory_bot/blob/master/GETTING_STARTED.md) - Test data factories

#### Tools & Libraries
- [Pundit Documentation](https://github.com/varvet/pundit) - Authorization
- [Devise Documentation](https://github.com/heartcombo/devise) - Authentication
- [Sidekiq Documentation](https://github.com/sidekiq/sidekiq/wiki) - Background jobs
- [Elasticsearch Guide](https://www.elastic.co/guide/en/elasticsearch/reference/7.11/index.html) - Search engine

### Important Architectural Decisions

#### Why Inertia Rails?

Inertia Rails provides a hybrid approach:
- Server-driven routing (Rails handles routes)
- React components for UI
- No API layer needed (props passed from controllers)
- Server-side rendering for SEO

**Benefits:**
- Simpler than separate backend/frontend
- Faster development than traditional Rails views
- Better UX than full-page reloads

#### Why Service Objects?

Service objects extract complex business logic from models and controllers:

**Before (Fat Model):**
```ruby
class Purchase < ApplicationRecord
  def process_payment
    # 100 lines of payment logic
  end
end
```

**After (Service Object):**
```ruby
class ProcessPaymentService
  def call
    # 100 lines of payment logic
  end
end
```

**Benefits:**
- Single Responsibility Principle
- Easier to test
- Reusable across controllers
- Clear separation of concerns

#### Why Pundit for Authorization?

Pundit provides policy-based authorization:

```ruby
class LinkPolicy < ApplicationPolicy
  def update?
    record.user == user || user.admin?
  end
end
```

**Benefits:**
- Explicit authorization rules
- Easy to test policies in isolation
- Keeps controllers clean
- Consistent authorization across app

#### Why Multiple Databases (MySQL + MongoDB)?

- **MySQL**: Transactional data (products, purchases, users)
- **MongoDB**: Analytics events (time-series data)

**Rationale:**
- Analytics events don't need ACID guarantees
- MongoDB scales better for high-volume writes
- Reduces load on primary MySQL database

### Team Knowledge Sharing

#### Communication Channels

1. **GitHub Issues** - Bug reports and feature discussions
2. **GitHub Discussions** - General questions and ideas
3. **Pull Requests** - Code review and collaboration

#### Getting Help

1. **Check existing docs** - This guide and [docs/](../docs/) folder
2. **Search issues** - Your question may already be answered
3. **Ask in discussions** - Start a new discussion
4. **Comment on PRs** - Ask reviewers for clarification

#### Contributing to Documentation

Documentation improvements are always welcome!

1. Fix typos or unclear explanations
2. Add examples from your experience
3. Document undocumented features
4. Update outdated information

Submit docs changes via pull request.

---

## Quick Reference

### Common Commands

```bash
# Development
bin/dev                                    # Start Rails + Webpack + Sidekiq
bin/rails c                               # Rails console
bin/rails db:migrate                      # Run migrations
bin/rails db:rollback                     # Rollback migration

# Testing
bin/rspec                                 # All tests
bin/rspec spec/path/to/file_spec.rb      # Single file
bin/rspec spec/path/to/file_spec.rb:75   # Specific test

# Database
bin/rails db:prepare                      # Setup database
bin/rails db:reset                        # Drop, create, migrate, seed

# Elasticsearch
DevTools.delete_all_indices_and_reindex_all  # In console

# Linting
npm run lint                              # ESLint
bundle exec rubocop                       # Rubocop
bundle exec rubocop -a                    # Auto-fix
```

### Important Files

| File | Purpose |
|------|---------|
| `app/models/user.rb:1` | Core user model |
| `app/models/link.rb:1` | Product model |
| `app/models/purchase.rb:1` | Purchase/order model |
| `config/routes.rb:1` | Application routes |
| `app/controllers/application_controller.rb:1` | Base controller |
| `app/javascript/packs/inertia.js:1` | Frontend entry point |
| `config/database.yml:1` | Database configuration |
| `Gemfile:1` | Ruby dependencies |
| `package.json:1` | Node dependencies |

### Testing Checklist

Before submitting a PR:

- [ ] All new code has tests
- [ ] Tests pass locally (`bin/rspec`)
- [ ] Linters pass (ESLint, Rubocop)
- [ ] Manual testing in browser
- [ ] UI changes tested in light/dark mode
- [ ] UI changes tested on mobile/desktop
- [ ] No console errors or warnings
- [ ] Database migrations are reversible

### Getting Unstuck

**Common Issues:**

1. **Elasticsearch errors** → Run `DevTools.delete_all_indices_and_reindex_all`
2. **Test failures** → Check `docs/testing.md` troubleshooting section
3. **Docker issues** → Restart with `make local`
4. **Gem installation fails** → Check Ruby version matches `.ruby-version`
5. **Node errors** → Run `corepack enable && npm install`

**Still stuck?** Open a GitHub discussion with:
- What you're trying to do
- What you've tried
- Error messages and logs

---

## Next Steps

1. ✅ **Complete setup** - Follow [Section 2](#2-setup-instructions)
2. ✅ **Explore the codebase** - Browse key files in [Section 4](#4-codebase-navigation)
3. ✅ **Find an issue** - Check [good first issues](https://github.com/antiwork/gumroad/issues?q=state%3Aopen%20label%3A%22help%20wanted%22)
4. ✅ **Make your first contribution** - Follow [Section 5](#5-contribution-guidelines)
5. ✅ **Join the community** - Participate in GitHub discussions

Welcome to the Gumroad community! We're excited to have you contribute. 🚀
