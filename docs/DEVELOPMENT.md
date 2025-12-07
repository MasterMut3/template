# Development Guide

## Coding Standards

### Python/Django
- Follow PEP 8
- Use Django's built-in conventions
- Write docstrings for all functions/classes
- Use type hints where possible

### Model Naming
- Singular nouns for models: `Product`, `User`, `Order`
- Related names: `products`, `orders`, `reviews`

### URL Patterns
- Use kebab-case for URLs: `/api/products/`
- Version APIs: `/api/v1/products/`

## Database Conventions

### Field Naming
- `created_at`, `updated_at` for timestamps
- `is_active`, `is_verified` for boolean flags
- `FK_id` for foreign keys: `user_id`, `product_id`

### Model Methods
- `__str__()` method for all models
- `get_absolute_url()` for models with detail views
- Property methods for computed values

## Testing Strategy
- Unit tests for models and utilities
- Integration tests for APIs
- Fixtures for test data
