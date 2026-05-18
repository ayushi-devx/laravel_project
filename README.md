# Quietude Sanctuary - Mental Wellness Web Application

A comprehensive digital wellness platform designed to support mental health through mindfulness practices, mood tracking, and personalized meditation techniques.

![Laravel](https://img.shields.io/badge/Laravel-10.50.2-red.svg)
![PHP](https://img.shields.io/badge/PHP-8.2+-blue.svg)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3.1.0-38B2AC.svg)
![Alpine.js](https://img.shields.io/badge/Alpine.js-3.4.2-8BC34A.svg)

## 🌿 About Quietude Sanctuary

Quietude Sanctuary serves as a "digital sanctuary" where users can escape daily stress and engage in structured wellness activities. The application provides a personalized, data-driven approach to mental wellness through guided meditation, breathing exercises, mood logging, and progress tracking.

## ✨ Features

### 🎯 Core Functionality
- **Daily Mood Logging**: Track emotional states with intuitive emoji-based selection or 1-10 stress scale
- **Personalized Recommendations**: AI-driven technique suggestions based on current mood and stress levels
- **Guided Wellness Sessions**: Interactive breathing exercises, meditation, and physical practices
- **Progress Tracking**: Visual analytics showing mood patterns and wellness journey
- **Reflection Journaling**: Daily prompts for mindful self-reflection

### 🧘 Available Techniques
- **Box Breathing** (5 mins) - Tactical nervous system reset
- **4-7-8 Ritual** (8 mins) - Natural tranquilizer for sleep preparation
- **Ocean Floor Breath** (20 mins) - Deep focus meditation with ocean visualization
- **Body Scan Release** (15 mins) - Progressive muscle relaxation
- **Morning Sun Salutation** (15 mins) - Energizing physical sequence
- **Gratitude Flow** (10 mins) - Guided journaling for daily appreciation

## 🛠 Technical Stack

### Backend
- **Laravel 10.50.2** - PHP Framework
- **PHP 8.2.12** - Runtime Environment
- **SQLite** - Database
- **Laravel Breeze** - Authentication System

### Frontend
- **Tailwind CSS 3.1.0** - Utility-first CSS framework
- **Alpine.js 3.4.2** - Lightweight JavaScript framework
- **Vite 8.0.0** - Build tool and dev server
- **Material Design Icons** - Consistent iconography

## 🚀 Installation & Setup

### Prerequisites
- PHP 8.1 or higher
- Composer
- Node.js & npm
- Git

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/quietude-sanctuary.git
   cd quietude-sanctuary
   ```

2. **Install PHP dependencies**
   ```bash
   composer install
   ```

3. **Install Node.js dependencies**
   ```bash
   npm install
   ```

4. **Environment setup**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

5. **Database setup**
   ```bash
   touch database/database.sqlite
   php artisan migrate
   php artisan db:seed
   ```

6. **Build frontend assets**
   ```bash
   npm run build
   ```

7. **Start the development server**
   ```bash
   php artisan serve
   ```

   The application will be available at `http://127.0.0.1:8000`

### Development Mode

For development with hot reloading:

```bash
# Terminal 1 - Laravel server
php artisan serve

# Terminal 2 - Vite dev server
npm run dev
```

## 📊 Database Schema

### Core Tables
- **users** - User authentication and profile data
- **mood_logs** - Daily mood entries with stress scores and reflections
- **techniques** - Wellness techniques with categorization and difficulty levels
- **password_histories** - Security compliance for password management

## 🎨 Design Philosophy

- **Calming Aesthetics**: Earth-tone color palette with primary color #59694b
- **Intuitive Navigation**: Minimal cognitive load with clear visual hierarchy
- **Responsive Design**: Seamless experience across desktop and mobile
- **Accessibility**: High contrast ratios and keyboard navigation support

## 🔒 Security Features

- **Password Hashing**: Bcrypt encryption
- **CSRF Protection**: Cross-site request forgery prevention
- **Input Validation**: Server-side validation for all user inputs
- **Session Security**: Secure session management with automatic logout

## 📱 Mobile Experience

- Touch-friendly interface design
- Bottom navigation for easy thumb access
- Optimized loading for mobile networks
- Progressive Web App capabilities (future enhancement)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Laravel community for the excellent framework
- Tailwind CSS for the utility-first approach
- Material Design for the icon system
- Mental health professionals who inspired the wellness techniques

## 📞 Support

If you encounter any issues or have questions, please [open an issue](https://github.com/yourusername/quietude-sanctuary/issues) on GitHub.

---

**Made with ❤️ for mental wellness and mindful living**