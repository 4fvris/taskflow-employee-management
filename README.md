# TaskFlow

TaskFlow is an employee management web app I built using Laravel and PostgreSQL. It helps a company keep track of its employees, managers and their tasks in one place.

I first built it while learning Laravel, and later used it for my Computer Systems Security module at APU. For that module I reviewed my own app against the OWASP Top 10, found the weak spots and fixed them.


## What it does

There are three types of users:

- **Admin** – manages manager accounts and can move employees from one manager to another.
- **Manager** – creates tasks for their team, reviews the work that comes in, and either approves it or sends it back.
- **Employee** – sees their own tasks and keeps them updated.

Everyone gets notifications when something changes, and any task that passes its due date is marked as overdue automatically.


## Security improvements

After reviewing the app, I made these changes:

- Managers can only see and change tasks for their own employees, even if someone tries to edit the request.
- Passwords now need at least 8 characters, with an uppercase letter, a lowercase letter, a number and a symbol.
- Added Google reCAPTCHA to the login page to stop bots from guessing passwords.
- Moved all form validation into one place, so every form is checked the same way.
- Made the login cookies more secure and shortened how long a session stays open.
- Added logs for failed logins, new accounts and unauthorised access attempts.


## Built with

Laravel 12, PHP, PostgreSQL, Blade and Tailwind CSS.


## Running it yourself

1. Clone this repo and open the folder.
2. Run `composer install`, then `npm install` and `npm run build`.
3. Copy `.env.example` to `.env`, then add your own database password and reCAPTCHA keys.
4. Run `php artisan key:generate`.
5. Run `php artisan migrate --seed` to create the tables and some test data.
6. Run `php artisan serve` and open http://localhost:8000.


## Test accounts

These are created when you run the seeder:

- Admin: admin@example.com / password123
- Manager: manager@example.com / password123
- Employee: employee1@example.com / password123


## About me

I'm Mohammed Faris Farook, a Computer Engineering graduate from Asia Pacific University, Malaysia. Feel free to reach out if you have any questions about this project.
