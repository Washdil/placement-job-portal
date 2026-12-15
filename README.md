# Placement Job Portal

A Job and Application Tracker Portal built using Laravel, Vue 3, Inertia.js, Tailwind CSS, and MySQL.

## Technologies Used

- PHP 8.4+
- Laravel
- Vue 3
- Inertia.js
- Tailwind CSS
- MySQL
- Composer
- Node.js and npm

## Requirements

Make sure you have installed:

- PHP 8.3 or higher
- Composer
- Node.js and npm
- MySQL
- Git

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/washdil/placement-job-portal.git
cd placement-job-portal
```

### 2. Install PHP dependencies

```bash
composer install
```

### 3. Configure environment

```bash
cp .env.example .env
```

Generate the application key:

```bash
php artisan key:generate
```

### 4. Configure MySQL

Create a database named:

placement_job_portal

Update your database credentials in the `.env` file.

### 5. Run migrations

```bash
php artisan migrate
```

### 6. Install frontend dependencies

```bash
npm install
```

### 7. Build frontend assets

```bash
npm run build
```

### 8. Start the development server

```bash
php artisan serve
```

Open:

http://127.0.0.1:8000

For frontend development, run `npm run dev`
in a separate terminal.

## Environment Configuration

The `.env` file contains local environment
settings and must never be committed.

Use `.env.example` as the configuration reference.

## Project Structure

- app/ - Application logic
- routes/ - Application routes
- resources/ - Frontend resources
- database/ - Migrations and seeders
- public/ - Public assets
- tests/ - Application tests

## Development Workflow

- main: Stable branch
- develop: Development integration branch
- feat/\*: Feature development branches

## Security

Only use fake/sample data during development.
Never commit passwords, API keys, or private information.

## License

For educational and internship purposes.
