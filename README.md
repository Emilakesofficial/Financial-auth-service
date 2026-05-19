# 🔐 Financial Auth Service

Production-grade authentication microservice for financial systems built with Django, PostgreSQL, Redis, and Celery.

## 🌟 Features

### Authentication
- ✅ JWT-based authentication with access and refresh tokens
- ✅ Email verification required before account activation
- ✅ Secure password reset flow
- ✅ Session management (view and revoke active sessions)
- ✅ Token rotation on each refresh

### Security
- ✅ Argon2 password hashing
- ✅ Rate limiting (5 failed login attempts = 15 min lockout)
- ✅ Suspicious activity detection
- ✅ Comprehensive audit logging
- ✅ CORS protection
- ✅ Security headers middleware
- ✅ Password strength validation

### Monitoring
- ✅ Health check endpoint
- ✅ Structured JSON logging
- ✅ Audit trail for all actions
- ✅ Authentication statistics reporting

## 📋 Prerequisites

- Docker & Docker Compose
- Python 3.11+ (for local development)
- PostgreSQL 15+
- Redis 7+

## 🚀 Quick Start

### Development

1. **Clone the repository**
```bash
git clone <repository-url>
cd financial-auth-service

2. Copy environment file
cp .env.example .env

3. Update .env with your configuration
# Edit .env and set:
# - EMAIL_HOST_USER
# - EMAIL_HOST_PASSWORD
# - SECRET_KEY (generate a strong random string)

4. Start services
docker-compose up -d

5. Run migrations
docker-compose exec web python manage.py migrate

6. Create superuser
docker-compose exec web python manage.py createsuperuser

7. Access the application
- API Documentation: http://localhost:8000/api/docs/
- Admin Panel: http://localhost:8000/admin/
- Health Check: http://localhost:8000/api/auth/health/


8. Production
- Prepare production environment
cp .env.production.example .env.production
# Edit .env.production with production values

9. Deploy
./deploy.sh

📚 API Documentation
Visit /api/docs/ for interactive Swagger documentation.

Key Endpoints
Authentication:

POST /api/auth/register/ - Register new user
POST /api/auth/login/ - User login
POST /api/auth/logout/ - User logout
POST /api/auth/refresh/ - Refresh access token
Email Verification:

POST /api/auth/verify-email/ - Verify email address
POST /api/auth/resend-verification/ - Resend verification email
Password Management:

POST /api/auth/forgot-password/ - Request password reset
POST /api/auth/reset-password/ - Reset password with token
POST /api/auth/change-password/ - Change password (authenticated)

Profile:
GET /api/auth/me/ - Get user profile
PUT /api/auth/profile/ - Update profile
DELETE /api/auth/account/ - Delete account

Sessions:
GET /api/auth/sessions/ - View active sessions
POST /api/auth/revoke-session/ - Revoke specific session
POST /api/auth/revoke-all-sessions/ - Revoke all other sessions
