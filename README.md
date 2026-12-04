# Sistem Pendaftaran Magang

Aplikasi untuk mengelola pendaftaran magang siswa.

## Features

- User authentication & role-based access control
- RESTful API / CRUD operations for core resources
- Responsive UI built with DaisyUI

## Tech Stack

- **Framework:** Laravel 12.x
- **Language:** PHP 8.2+
- **Frontend:** DaisyUI
- **Database:** SQLite
- **Build Tool:** Vite

## Prerequisites

Ensure the following tools are installed on your local machine before getting started:

- PHP >= 8.2
- [Composer](https://getcomposer.org/)
- [Node.js](https://nodejs.org/) (v24+ recommended)
- Database server (MySQL, PostgreSQL, or SQLite)

## Installation & Local Setup

1.  Clone the repository:

    ```bash
    git clone [https://github.com/your-username/your-repository.git](https://github.com/your-username/your-repository.git)
    cd your-repository
    ```

2.  Install PHP dependencies:

    ```bash
    composer install
    ```

3.  Install frontend dependencies & build assets:

    ```bash
    npm install
    npm run build
    ```

4.  Set up environment variables by duplicating the `.env.example` file and generate the application encryption key:

    ```bash
    cp .env.example .env
    php artisan key:generate
    ```

5.  Configure your database by opening `.env` and update the database connection settings:

    ```env
    DB_CONNECTION=mysql
    DB_HOST=127.0.0.1
    DB_PORT=3306
    DB_DATABASE=your_database_name
    DB_USERNAME=your_database_user
    DB_PASSWORD=your_database_password
    ```

    > **Note:** If you are using SQLite, set `DB_CONNECTION=sqlite` and remove the other `DB_*` variables.

6.  Run migrations and database seeders

    ```bash
    php artisan migrate --seed
    ```

7.  Link public storage
    ```bash
    php artisan storage:link
    ```

## Running the Application

Start the local Laravel development server:

```bash
php artisan serve
```

If you are actively modifying CSS/JS files, run the Vite development server in a separate terminal:

```bash
npm run dev
```

Once running, open your browser and visit `http://127.0.0.1:8000`.
