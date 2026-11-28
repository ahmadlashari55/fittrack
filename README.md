# 🏋️ FitTrack - Personal Health & Fitness Tracker

A modern, full-stack health and fitness tracking web application built with Laravel 12 and Bootstrap 5. FitTrack helps users log their daily food intake, track exercises, and get smart suggestions to reach their fitness goals.

![Laravel](https://img.shields.io/badge/Laravel-12-red?style=flat-square&logo=laravel)
![PHP](https://img.shields.io/badge/PHP-8.2-blue?style=flat-square&logo=php)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-purple?style=flat-square&logo=bootstrap)
![MySQL](https://img.shields.io/badge/MySQL-Database-orange?style=flat-square&logo=mysql)

## 📸 Screenshots

### Modern Dashboard & Analytics
![Dashboard](screenshots/dashboard.png)

### Dynamic Food Logging (Multiple Items)
![Food Log](screenshots/food-log.png)

### Smart AI Analyzer
![Analyzer](screenshots/analyzer.png)

---

## 🚀 Key Features

- **Dynamic Food Logging:** Log multiple food items at once with a dynamic form. Comes with a pre-seeded database of 40+ Pakistani foods with accurate calorie counts.
- **Smart Exercise Tracker:** Log exercises (Walking, Running, Gym, etc.) and let the system automatically calculate calories burned using the standard MET formula based on user weight.
- **AI Analyzer (Rule-Based):** Analyzes daily food intake and exercise to provide personalized suggestions for weight loss, gain, or maintenance.
- **Modern Interactive Dashboard:** Beautiful UI with Doughnut charts (Chart.js), progress bars, and daily calorie summaries.
- **User Profiles:** Stores user height, weight, target weight, and daily calorie goals to personalize the experience.
- **Responsive UI:** Fully responsive split-screen authentication and a modern mobile-friendly sidebar layout.

## 🛠️ Tech Stack

- **Backend:** Laravel 12 (PHP 8.2)
- **Database:** MySQL
- **Frontend:** Bootstrap 5, Chart.js, Vanilla JavaScript
- **Authentication:** Laravel Breeze

## ⚙️ Installation & Setup

Requirements: PHP 8.2+, Composer, Node.js + npm. The default database in `.env.example` is SQLite; for MySQL, set `DB_CONNECTION=mysql` in `.env` and fill in the `DB_*` values.

1. Clone the repository:
   ```bash
   git clone https://github.com/ahmadlashari55/fittrack.git
   cd fittrack
   ```

2. Install dependencies and set up the app in one command (runs `composer install`, copies `.env.example` to `.env`, generates the app key, runs migrations, then `npm install && npm run build`):
   ```bash
   composer run setup
   ```

   Or run the steps manually:
   ```bash
   composer install
   cp .env.example .env
   php artisan key:generate
   php artisan migrate
   npm install
   npm run build
   ```

3. Seed demo data (a demo user, the Pakistani food list and exercises):
   ```bash
   php artisan db:seed
   ```

   Demo account (password: `password`):
   - Test User — `test@gmail.com` (22, male, 175 cm, 70 kg, target 65 kg, 2,000 kcal/day goal)

4. Start the app:
   ```bash
   composer run dev
   ```

   Then open http://localhost:8000 in your browser.
