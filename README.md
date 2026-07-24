# Monica Personal CRM

A self-hosted Personal CRM designed to help individuals organize, maintain, and strengthen personal relationships by managing contacts, reminders, activities, notes, and life events in one secure and private platform.

## Features

- 👥 Personal contact management
- 🎂 Birthday and anniversary reminders
- 📝 Notes and conversation history
- 📅 Tasks and reminders
- ❤️ Relationship tracking
- 📷 Photo and file attachments
- 🏷️ Contact tagging and categorization
- 🏢 Company and address management
- 📱 Responsive web application
- 🔒 Privacy-first and self-hosted

## Tech Stack

### Frontend
- Vue.js
- JavaScript
- Blade
- Tailwind CSS

### Backend
- PHP
- Laravel
- MySQL / PostgreSQL
- Redis

### DevOps
- Docker
- Docker Compose
- GitHub Actions
- Nginx

## My Contributions

As a Monica Personal CRM contributor, I worked on improving user experience, backend functionality, and application reliability.

### Frontend Development

- Developed responsive user interfaces using Vue.js and Blade.
- Enhanced contact management pages for improved usability.
- Implemented reusable UI components and optimized page performance.
- Improved form validation and user interactions.

### Backend Development

- Developed RESTful API endpoints using Laravel.
- Implemented business logic for contacts, reminders, notes, and activities.
- Optimized database queries to improve application performance.
- Added validation and error handling for critical workflows.

### Database

- Designed and updated database migrations.
- Managed Eloquent models and relationships.
- Improved query efficiency and indexing.

### Testing

- Wrote unit and feature tests.
- Fixed bugs reported by the community.
- Improved application stability through continuous testing.

### DevOps

- Built Docker development environments.
- Assisted with CI/CD workflows using GitHub Actions.
- Improved deployment documentation.

## Key Achievements

- Improved overall application performance.
- Enhanced contact management workflow.
- Reduced page loading time through frontend optimization.
- Increased API reliability with better validation.
- Fixed multiple usability and stability issues.

## Project Structure

```
app/
bootstrap/
config/
database/
public/
resources/
routes/
storage/
tests/
```

## Getting Started

```bash
git clone https://github.com/ForwardAva/Monica-CRM.git
cd monica
docker compose up -d
```

## Run Locally

```bash
composer install
npm install

cp .env.example .env

php artisan key:generate

php artisan migrate

npm run build

php artisan serve
```

## Testing

```bash
php artisan test
```

## License

Licensed under the AGPL-3.0 License.

## Repository

https://github.com/ForwardAva/Monica-CRM