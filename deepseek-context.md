# DeepSeek Context: Artist Portfolio Website - Laravel Project

## 🎯 Project Overview
**Artist Portfolio Website** - A multilingual, responsive gallery website for a professional painter with CMS, virtual gallery integration, NFT display, and social media automation.

## 🛠️ Technology Stack
- **Framework:** Laravel 12
- **PHP Version:** 8.3+
- **Database:** MySQL 8.0+
- **Frontend:** Tailwind CSS + Blade Components
- **CSS Framework:** Tailwind CSS (with custom configuration)
- **JavaScript:** Alpine.js for interactive components
- **Caching:** Redis (recommended for production)
- **Queue:** Laravel Queues (for background jobs)
- **File Storage:** Local + Cloud (S3 compatible for production)

## 📁 Project Structure (Laravel Specific)

### Core Application Structure
```
app/
├── Console/
│   └── Commands/
│       ├── PublishToTelegram.php       # Auto-publish to Telegram
│       ├── SyncSocialMedia.php         # Social media synchronization
│       └── GenerateSitemap.php         # SEO sitemap generation
│
├── Http/
│   ├── Controllers/
│   │   ├── Admin/                      # Admin panel controllers
│   │   │   ├── ArtworkController.php
│   │   │   ├── GalleryController.php
│   │   │   ├── BlogController.php
│   │   │   └── SettingsController.php
│   │   │
│   │   ├── Frontend/                   # Public site controllers
│   │   │   ├── GalleryController.php
│   │   │   ├── ArtworkController.php
│   │   │   ├── BlogController.php
│   │   │   └── ContactController.php
│   │   │
│   │   └── Api/                        # API controllers for future mobile app
│   │       ├── v1/
│   │       │   ├── ArtworkApiController.php
│   │       │   └── BlogApiController.php
│   │
│   ├── Middleware/
│   │   ├── SetLocale.php              # Multilingual middleware
│   │   ├── SpamProtection.php         # Contact form spam protection
│   │   └── AdminAuth.php              # Admin area protection
│   │
│   └── Requests/
│       ├── ArtworkRequest.php         # Validation for artworks
│       ├── ContactRequest.php         # Contact form validation
│       └── BlogPostRequest.php        # Blog validation
│
├── Models/
│   ├── Artwork.php                    # Main artwork model
│   ├── ArtworkCategory.php            # Categories/series
│   ├── ArtworkImage.php               # Multiple images per artwork
│   ├── BlogPost.php                   # Blog articles
│   ├── ContactMessage.php             # Contact form submissions
│   ├── User.php                       # Extended for admin/users
│   └── Settings.php                   # Site settings
│
├── Services/
│   ├── SocialMediaService.php         # Social media integration
│   ├── TelegramService.php            # Telegram bot integration
│   ├── ImageProcessingService.php     # Image optimization
│   ├── NftService.php                 # NFT integration
│   └── SpamProtectionService.php      # Advanced spam protection
│
├── Jobs/
│   ├── PublishToTelegramJob.php       # Queue job for Telegram
│   ├── ProcessImageJob.php            # Image optimization job
│   └── SendNotificationJob.php        # Email/notification job
│
├── ViewModels/                        # (Optional) View models for complex views
│   └── GalleryViewModel.php
│
└── Traits/
    ├── HasImages.php                  # Image handling trait
    ├── Translatable.php               # Multilingual content trait
    └── Filterable.php                 # Filtering trait for models
```

### Database Schema (Key Tables)
```sql
-- Main artwork table
artworks: id, slug, title_en, title_ru, title_zh, description_en, description_ru, description_zh,
           year, dimensions, materials, status (available/sold), price, nft_address,
           featured (boolean), order (int), created_at, updated_at

-- Artwork images (1 artwork -> many images)
artwork_images: id, artwork_id, image_path, thumbnail_path, is_primary, order, alt_text

-- Categories/Series for filtering
categories: id, slug, name_en, name_ru, name_zh, description, color, order

-- Many-to-many artwork categories
artwork_category: artwork_id, category_id

-- Blog posts
blog_posts: id, slug, title_en, title_ru, title_zh, content_en, content_ru, content_zh,
            excerpt, featured_image, published_at, author_id, meta_description

-- Contact messages (with spam protection)
contact_messages: id, name, email, phone, message, ip_address, user_agent, is_spam, read, responded

-- Multilingual system
languages: id, code, name, locale, is_default, is_active

-- Site settings (key-value store)
settings: id, key, value, type (string, boolean, array)
```

## 🎨 Frontend Architecture

### Blade Components Structure
```
resources/views/
├── components/                      # Reusable components
│   ├── layout/
│   │   ├── app-layout.blade.php
│   │   ├── admin-layout.blade.php
│   │   └── guest-layout.blade.php
│   │
│   ├── gallery/
│   │   ├── artwork-card.blade.php
│   │   ├── filter-sidebar.blade.php
│   │   └── masonry-grid.blade.php
│   │
│   ├── forms/
│   │   ├── contact-form.blade.php
│   │   ├── artwork-form.blade.php
│   │   └── image-uploader.blade.php
│   │
│   └── ui/
│       ├── language-switcher.blade.php
│       ├── responsive-image.blade.php
│       └── modal.blade.php
│
├── layouts/                         # Main layouts
│   ├── app.blade.php
│   ├── admin.blade.php
│   └── blank.blade.php
│
├── frontend/                        # Public pages
│   ├── home.blade.php
│   ├── gallery/
│   │   ├── index.blade.php
│   │   └── show.blade.php
│   ├── blog/
│   │   ├── index.blade.php
│   │   └── show.blade.php
│   ├── about.blade.php
│   └── contact.blade.php
│
└── admin/                           # Admin panel
    ├── dashboard.blade.php
    ├── artworks/
    │   ├── index.blade.php
    │   ├── create.blade.php
    │   ├── edit.blade.php
    │   └── _form.blade.php
    └── settings.blade.php
```

### Tailwind Configuration
```javascript
// tailwind.config.js
module.exports = {
  content: [
    './resources/**/*.blade.php',
    './resources/**/*.js',
    './resources/**/*.vue',
  ],
  theme: {
    extend: {
      colors: {
        'primary': '#1a1a1a',       // Main brand color
        'secondary': '#8b4513',     // Accent color (e.g., wood/brown tone)
        'accent': '#d4af37',        // Gold accent for highlights
      },
      fontFamily: {
        'serif': ['Playfair Display', 'serif'],
        'sans': ['Inter', 'sans-serif'],
      },
      spacing: {
        'gallery-gap': '1.5rem',    // Consistent gallery spacing
      }
    },
  },
  plugins: [],
}
```

## 🔧 Key Features Implementation Details

### 1. Multilingual System
- **Approach:** Database-based translations (not JSON files)
- **Middleware:** `SetLocale` detects browser language or user preference
- **Helper:** `__('key')` function with fallback to default language
- **Admin:** Translation interface for all content types

### 2. Responsive Gallery with Filters
- **Frontend:** Alpine.js for dynamic filtering without page reload
- **Backend:** Laravel Scout with Meilisearch/Algolia for advanced search
- **Images:** Responsive images with srcset for different screen sizes
- **Loading:** Lazy loading with blur-up technique

### 3. Spam-Protected Contact Form
```php
// Spam protection layers:
1. Honeypot field (hidden from users, visible to bots)
2. Time-based validation (minimum submission time)
3. IP-based rate limiting
4. Content analysis (common spam patterns)
5. reCAPTCHA v3 (invisible verification)
```

### 4. Social Media Automation
- **Telegram:** Bot with webhook for automatic posting
- **Schedule:** Laravel Scheduler for timed publications
- **Queue:** Jobs for reliable background processing
- **Fallback:** Manual posting option in admin panel

### 5. Image Processing Pipeline
```php
Image upload → Validation → Create multiple sizes → Optimize → Store → Generate thumbnails
Sizes: original, large (1920px), medium (1280px), small (640px), thumbnail (320px)
Formats: WebP with JPEG fallback
```

### 6. Virtual Gallery Integration
- **Approach:** Iframe embed from Spatial.io
- **Alternative:** Three.js based custom viewer (if needed)
- **Data Sync:** Artwork metadata synchronization

## 🚀 Deployment & Production Considerations

### Environment Configuration
```bash
# .env.production
APP_ENV=production
APP_DEBUG=false
APP_URL=https://artist-portfolio.com

# Cache & Performance
CACHE_DRIVER=redis
QUEUE_CONNECTION=redis
SESSION_DRIVER=redis

# Image Optimization
IMAGE_DRIVER=imagick
ENABLE_WEBP=true

# Security
SESSION_SECURE_COOKIE=true
FORCE_HTTPS=true
```

### Performance Optimizations
1. **Caching:** Redis for database queries, views, routes
2. **Images:** CDN (Cloudflare/Cloudinary) with responsive delivery
3. **Assets:** Laravel Mix with versioning and compression
4. **Database:** Indexes on frequently queried columns
5. **Lazy Loading:** Deferred loading for non-critical resources

## 📱 API for Future Mobile App
```php
// routes/api.php
Route::prefix('v1')->middleware('api')->group(function () {
    Route::get('/artworks', [ArtworkApiController::class, 'index']);
    Route::get('/artworks/{id}', [ArtworkApiController::class, 'show']);
    Route::get('/blog', [BlogApiController::class, 'index']);
    // ... other API endpoints
});
```

## 🔐 Security Measures
- **CSRF Protection:** Laravel built-in
- **XSS Protection:** Blade template escaping
- **SQL Injection:** Eloquent ORM protection
- **File Upload:** Validation and scanning
- **Admin Area:** Two-factor authentication (optional)
- **API:** Rate limiting and token authentication

## 📈 SEO & Analytics
- **Sitemap:** Dynamic sitemap generation
- **Meta Tags:** Dynamic per page
- **Open Graph:** Social media optimization
- **Structured Data:** JSON-LD for artworks
- **Analytics:** Integration with Google Analytics/Plausible

## 🧪 Testing Strategy
- **Unit Tests:** Models, services, helpers
- **Feature Tests:** Critical user flows
- **Browser Tests:** Dusk for complex interactions
- **Performance Tests:** Lighthouse CI integration

---

## 💡 Development Notes for DeepSeek

When assisting with this project:
1. **Always follow Laravel conventions** (naming, structure, patterns)
2. **Prioritize performance** - suggest caching strategies
3. **Consider scalability** - solutions should work with 10 or 10,000 artworks
4. **Maintain clean separation** - business logic in services/models, presentation in views
5. **Security first** - always validate and sanitize user input
6. **Mobile-first approach** - responsive design is critical

