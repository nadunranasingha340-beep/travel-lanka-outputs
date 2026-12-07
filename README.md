# Travel Lanka

Travel Lanka is a travel and tourism website for exploring destinations, tours, and activities in Sri Lanka. It includes a public-facing website for visitors and an admin panel for managing content.

## Tech Stack

- **Backend:** PHP 8+ (native, no framework)
- **Database:** MySQL / MariaDB via `mysqli` (prepared statements)
- **Frontend:** HTML, CSS, JavaScript (vanilla)
- **Web Server:** Apache (XAMPP)
- **Session/Auth:** PHP sessions with CSRF tokens and rate limiting
- **File Uploads:** Local storage with extension/size validation

## Project Structure

```
travel-lanka-new/
├── config/              # Configuration & core services
│   ├── config.php       # Constants (DB, URLs, upload limits, rate limits)
│   ├── Database.php     # Singleton mysqli connection + query/execute helpers
│   ├── Auth.php         # Admin session, CSRF, rate limiting
│   └── Upload.php       # File upload handling
├── classes/             # Business logic models (extend Model)
│   ├── Model.php        # Abstract base model (CRUD via Database)
│   ├── Admin.php        # Admin authentication
│   ├── Destination.php  # Destination management
│   ├── Tour.php         # Tour management
│   ├── Activity.php     # Activity management
│   ├── Gallery.php      # Gallery images
│   ├── Booking.php      # Booking management
│   ├── ContactMessage.php
│   ├── Testimonial.php
│   ├── Page.php
│   └── Setting.php
├── website/             # Public-facing site
│   ├── index.php
│   ├── pages/           # Destination, tour, booking, contact, etc.
│   ├── components/      # Header, footer, hero
│   └── assets/          # CSS, JS
├── adminPanel/          # Admin dashboard
│   ├── index.php, login.php, logout.php
│   ├── pages/           # Dashboard, destinations, tours, bookings, etc.
│   ├── components/      # Sidebar, topbar
│   ├── ajax/php/        # AJAX controllers for admin actions
│   └── ajax/css, ajax/js
├── uploads/             # User-uploaded files
└── outputs/
```

## Key Features

- Browse destinations, tours, and activities
- View destination/tour details
- Booking and contact forms
- Admin panel with full CRUD for destinations, tours, activities, galleries, bookings, testimonials, pages, and settings
- Admin authentication with password hashing (`password_verify`)
- CSRF protection and login rate limiting
- File uploads for gallery and content images

## Setup

1. Place the project in your web root (e.g., `xampp/htdocs/travel-lanka-new`).
2. Create a MySQL database named `travel_lanka` and import the schema (see `outputs/` or create tables matching the model classes).
3. Update `config/config.php` if your DB credentials differ (default: `root` / no password).
4. Ensure the `uploads/` directory is writable by the web server.
5. Visit `http://localhost/projects/travel-lanka-new/website/` for the public site.
6. Visit `http://localhost/projects/travel-lanka-new/adminPanel/login.php` for the admin panel.

## Security Notes

- All database queries use prepared statements (no raw string interpolation of user input).
- Passwords are hashed with `password_hash()` and verified with `password_verify()`.
- CSRF tokens protect state-changing requests.
- Login attempts are rate-limited per session.
- File uploads are restricted by extension and size.
