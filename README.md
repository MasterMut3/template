# DigitalWarehouse - Software Marketplace

## Project Overview
A Django-based marketplace for selling software downloads (BIM plugins, productivity tools, educational software).

## Tech Stack
- **Backend**: Django 4.x + Django REST Framework
- **Database**: PostgreSQL (production), SQLite (development)
- **Frontend**: React/Next.js (to be implemented)
- **Payments**: Stripe, PayPal
- **Storage**: AWS S3

## Development Setup

### 1. Prerequisites
- Python 3.9+
- PostgreSQL 13+ (for production)
- Git

### 2. Installation
```bash
# Clone repository
git clone <repository-url>
cd digitalwarehouse

# Create virtual environment
python -m venv venv

# Activate (Windows)
venv\Scripts\activate

# Activate (Mac/Linux)
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Set up environment variables
cp .env.example .env
# Edit .env with your settings

# Run migrations
cd backend
python manage.py migrate

# Create superuser
python manage.py createsuperuser

# Run development server
python manage.py runserver
