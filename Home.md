# University Marketplace - Django Style Guide & Programming Rules

## Project Description

In the university community, it is common to find students and other members with small entrepreneurships such as selling food, accessories, or handmade items, which have limited reach. Despite the quality of their products, many do not have adequate channels to showcase their offerings or compete with established businesses.

Furthermore, there is no centralized platform that directly connects these local vendors with potential buyers, which reduces their commercialization and growth opportunities.

**Our Solution:** A Django-based marketplace platform specifically designed for university communities, enabling local entrepreneurs to showcase their products and connect directly with buyers within the academic environment.

---

## Programming Style Guide

### **Code Style Standards**

We follow **PEP 8** (Python Enhancement Proposal 8) as our primary coding standard with the following customizations:

#### **General Python Rules**
- **Line Length:** Maximum 120 characters (extended from PEP 8's 79)
- **Indentation:** 4 spaces (never tabs)
- **Encoding:** UTF-8 for all Python files
- **Imports:** Organize in three groups separated by blank lines:
  1. Standard library imports
  2. Related third-party imports
  3. Local application/library imports

#### **Naming Conventions**
- **Variables and Functions:** `snake_case`
- **Classes:** `PascalCase`
- **Constants:** `UPPER_SNAKE_CASE`
- **Private Methods:** `_single_underscore_prefix`
- **Django Models:** `PascalCase` (e.g., `UserProfile`, `ProductOrder`)
- **URLs:** `kebab-case` (e.g., `/user-profile/`, `/product-detail/`)

#### **Documentation Standards**
- **Docstrings:** Use Google-style docstrings for all functions and classes
- **Comments:** Use `#` for inline comments, explain the "why" not the "what"
- **Type Hints:** Required for all function parameters and return types

#### **Example:**
```python
from typing import Optional, List
from django.db import models
from django.contrib.auth.models import User

class ProductManager(models.Manager):
    """Custom manager for Product model with business logic."""
    
    def get_active_products(self, category: Optional[str] = None) -> List['Product']:
        """
        Retrieve all active products, optionally filtered by category.
        
        Args:
            category: Optional category filter
            
        Returns:
            List of active Product instances
        """
        queryset = self.filter(is_active=True)
        if category:
            queryset = queryset.filter(category__name=category)
        return list(queryset)
```

---

## Django Programming Rules by Category

### **1. Models Rules**

#### **Essential Model Rules:**
- **MR-1:** Every model must inherit from `django.db.models.Model`
- **MR-2:** Use descriptive model names in singular form (e.g., `Product`, not `Products`)
- **MR-3:** Always define `__str__` method for better admin interface
- **MR-4:** Use `blank=True` for optional fields, `null=True` only for non-string fields
- **MR-5:** Define `Meta` class with `ordering` and `verbose_name` when appropriate
- **MR-6:** Use custom managers for complex queries instead of putting logic in views
- **MR-7:** Always add `created_at` and `updated_at` timestamps using `auto_now_add` and `auto_now`
- **MR-8:** Use meaningful field names that reflect business logic (e.g., `is_university_verified`)

#### **Example:**
```python
class Seller(models.Model):
    """Model representing a university community seller."""
    user = models.OneToOneField(User, on_delete=models.CASCADE)
    university_email = models.EmailField(unique=True)
    is_university_verified = models.BooleanField(default=False)
    business_name = models.CharField(max_length=200)
    description = models.TextField(blank=True)
    is_active = models.BooleanField(default=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    objects = SellerManager()
    
    class Meta:
        ordering = ['-created_at']
        verbose_name = 'University Seller'
        verbose_name_plural = 'University Sellers'
    
    def __str__(self) -> str:
        return f"{self.business_name} - {self.user.get_full_name()}"
```

### **2. Views Rules**

#### **Essential View Rules:**
- **VR-1:** Every view must have proper error handling and return appropriate HTTP status codes
- **VR-2:** Use Class-Based Views (CBV) for CRUD operations, Function-Based Views (FBV) for complex logic
- **VR-3:** Always validate user permissions before processing requests
- **VR-4:** Use `get_object_or_404` instead of raw `Model.objects.get()`
- **VR-5:** Implement proper pagination for list views (max 25 items per page)
- **VR-6:** Use `@require_http_methods` decorator to restrict HTTP methods
- **VR-7:** Always sanitize and validate user input
- **VR-8:** Use `messages` framework for user feedback
- **VR-9:** Implement university email validation for seller registration
- **VR-10:** Log all important business actions for audit purposes

#### **Example:**
```python
from django.contrib.auth.decorators import login_required
from django.contrib import messages
from django.shortcuts import render, get_object_or_404, redirect
from django.views.decorators.http import require_http_methods
from django.core.exceptions import PermissionDenied
import logging

logger = logging.getLogger(__name__)

@login_required
@require_http_methods(["GET", "POST"])
def seller_product_create(request):
    """Allow verified sellers to create new products."""
    try:
        seller = get_object_or_404(Seller, user=request.user, is_university_verified=True)
    except Seller.DoesNotExist:
        messages.error(request, 'You must be a verified university seller to create products.')
        return redirect('accounts:seller_verification')
    
    if request.method == 'POST':
        form = ProductForm(request.POST, request.FILES)
        if form.is_valid():
            product = form.save(commit=False)
            product.seller = seller
            product.save()
            logger.info(f"Product created: {product.name} by {seller.business_name}")
            messages.success(request, 'Product created successfully!')
            return redirect('products:detail', pk=product.pk)
    else:
        form = ProductForm()
    
    return render(request, 'products/create.html', {'form': form})
```

### **3. Templates Rules**

#### **Essential Template Rules:**
- **TR-1:** All templates must extend from `base.html`
- **TR-2:** Use semantic HTML5 elements (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`)
- **TR-3:** Always escape user-generated content (use `|safe` only when necessary)
- **TR-4:** Use `{% load static %}` at the top of templates that reference static files
- **TR-5:** Implement proper CSRF protection in all forms
- **TR-6:** Use descriptive block names (e.g., `{% block page_title %}`, `{% block main_content %}`)
- **TR-7:** Keep templates DRY using `{% include %}` for reusable components
- **TR-8:** Use `{% url %}` template tag instead of hardcoded URLs
- **TR-9:** Include accessibility attributes (alt text, ARIA labels)
- **TR-10:** Use responsive design classes for mobile compatibility

#### **Example:**
```html
{% extends 'base.html' %}
{% load static %}

{% block page_title %}{{ product.name }} - University Marketplace{% endblock %}

{% block main_content %}
<main class="product-detail container" role="main">
    <div class="row">
        <div class="col-md-8">
            <section class="product-info">
                <h1 class="product-title">{{ product.name|title }}</h1>
                <div class="seller-badge">
                    <span class="badge badge-success">
                        {% if product.seller.is_university_verified %}
                            ✓ Verified University Seller
                        {% endif %}
                    </span>
                </div>
                
                <img src="{{ product.image.url }}" 
                     alt="{{ product.name }}" 
                     class="product-image img-fluid">
                
                <p class="description">{{ product.description|linebreaks }}</p>
                <p class="price text-primary h4">${{ product.price }}</p>
                
                {% if user.is_authenticated %}
                    <form method="post" action="{% url 'cart:add_item' product.id %}">
                        {% csrf_token %}
                        <div class="form-group">
                            <label for="quantity">Quantity:</label>
                            <input type="number" id="quantity" name="quantity" 
                                   min="1" max="{{ product.stock }}" value="1" 
                                   class="form-control" style="width: 100px;">
                        </div>
                        <button type="submit" class="btn btn-primary btn-lg">
                            Add to Cart
                        </button>
                    </form>
                {% else %}
                    <a href="{% url 'accounts:login' %}" class="btn btn-outline-primary">
                        Login to Purchase
                    </a>
                {% endif %}
            </section>
        </div>
        
        <div class="col-md-4">
            {% include 'products/seller_info.html' with seller=product.seller %}
        </div>
    </div>
</main>
{% endblock %}
```

### **4. URL Configuration Rules**

#### **Essential URL Rules:**
- **UR-1:** Every URL must be associated with a View (no orphaned URLs)
- **UR-2:** Use descriptive URL names with app namespace (e.g., `products:detail`)
- **UR-3:** Group related URLs in separate `urls.py` files per app
- **UR-4:** Use path converters for URL parameters (`<int:id>`, `<slug:slug>`)
- **UR-5:** Always end URL patterns without trailing slash for consistency
- **UR-6:** Use `reverse_lazy` for URL reversing in class-based views
- **UR-7:** Implement proper URL hierarchy (e.g., `/products/`, `/products/1/`, `/products/1/reviews/`)
- **UR-8:** Use meaningful URL patterns that reflect business logic

#### **Example:**
```python
# products/urls.py
from django.urls import path, include
from . import views

app_name = 'products'

urlpatterns = [
    # Product browsing
    path('', views.ProductListView.as_view(), name='list'),
    path('category/<slug:category_slug>', views.ProductByCategoryView.as_view(), name='by_category'),
    path('<int:pk>', views.ProductDetailView.as_view(), name='detail'),
    
    # Seller product management
    path('create', views.ProductCreateView.as_view(), name='create'),
    path('<int:pk>/edit', views.ProductUpdateView.as_view(), name='edit'),
    path('<int:pk>/delete', views.ProductDeleteView.as_view(), name='delete'),
    
    # Product interactions
    path('<int:pk>/reviews', views.ProductReviewsView.as_view(), name='reviews'),
    path('<int:pk>/favorite', views.toggle_favorite, name='toggle_favorite'),
    
    # Search and filtering
    path('search', views.ProductSearchView.as_view(), name='search'),
    path('university/<str:university_code>', views.ProductsByUniversityView.as_view(), name='by_university'),
]
```

### **5. Forms Rules**

#### **Essential Form Rules:**
- **FR-1:** Use Django Forms for all user input validation
- **FR-2:** Always implement `clean()` methods for custom validation
- **FR-3:** Use ModelForm when working with model instances
- **FR-4:** Implement proper CSRF protection in all forms
- **FR-5:** Use widgets to customize form field appearance
- **FR-6:** Always validate form data in views before processing
- **FR-7:** Provide meaningful error messages for validation failures
- **FR-8:** Implement university email domain validation for seller registration
- **FR-9:** Use crispy forms for consistent form styling

#### **Example:**
```python
from django import forms
from django.core.exceptions import ValidationError
from .models import Product, Seller

class SellerRegistrationForm(forms.ModelForm):
    """Form for university seller registration."""
    
    UNIVERSITY_DOMAINS = [
        'unal.edu.co',
        'javeriana.edu.co',
        'uniandes.edu.co',
        # Add more university domains
    ]
    
    class Meta:
        model = Seller
        fields = ['university_email', 'business_name', 'description']
        widgets = {
            'description': forms.Textarea(attrs={'rows': 4}),
            'university_email': forms.EmailInput(attrs={'placeholder': 'your.email@university.edu.co'})
        }
    
    def clean_university_email(self):
        """Validate that email belongs to a recognized university domain."""
        email = self.cleaned_data.get('university_email')
        if email:
            domain = email.split('@')[-1]
            if domain not in self.UNIVERSITY_DOMAINS:
                raise ValidationError(
                    'Please use a valid university email address from a recognized institution.'
                )
        return email
    
    def clean_business_name(self):
        """Ensure business name is not empty and meets requirements."""
        business_name = self.cleaned_data.get('business_name')
        if len(business_name.strip()) < 3:
            raise ValidationError('Business name must be at least 3 characters long.')
        return business_name.strip()
```

### **6. Settings Rules**

#### **Essential Settings Rules:**
- **SR-1:** Use separate settings files for different environments (dev, staging, prod)
- **SR-2:** Never commit sensitive data (use environment variables)
- **SR-3:** Set `DEBUG = False` in production
- **SR-4:** Always configure proper `ALLOWED_HOSTS`
- **SR-5:** Use secure session and CSRF settings in production
- **SR-6:** Configure proper logging for different environments
- **SR-7:** Set up proper email backend for university email verification
- **SR-8:** Configure media and static files handling for product images

#### **Example:**
```python
# settings/production.py
import os
from .base import *

DEBUG = False
ALLOWED_HOSTS = ['universitymarketplace.com', 'www.universitymarketplace.com']

# Database
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': os.environ.get('DB_NAME'),
        'USER': os.environ.get('DB_USER'),
        'PASSWORD': os.environ.get('DB_PASSWORD'),
        'HOST': os.environ.get('DB_HOST', 'localhost'),
        'PORT': os.environ.get('DB_PORT', '5432'),
    }
}

# Email settings for university verification
EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
EMAIL_HOST = os.environ.get('EMAIL_HOST')
EMAIL_PORT = 587
EMAIL_USE_TLS = True
EMAIL_HOST_USER = os.environ.get('EMAIL_HOST_USER')
EMAIL_HOST_PASSWORD = os.environ.get('EMAIL_HOST_PASSWORD')

# Security settings
SECURE_SSL_REDIRECT = True
SECURE_HSTS_SECONDS = 31536000
SECURE_HSTS_INCLUDE_SUBDOMAINS = True
SECURE_HSTS_PRELOAD = True
```

---

## Git Workflow & Branch Management Rules

### **Branch Naming Convention:**
- **Feature branches:** `feature/short-description` (e.g., `feature/seller-verification`)
- **Bug fixes:** `bugfix/issue-description` (e.g., `bugfix/cart-total-calculation`)
- **Hotfixes:** `hotfix/critical-issue` (e.g., `hotfix/payment-security-patch`)
- **Release branches:** `release/version-number` (e.g., `release/v1.2.0`)

### **Commit Message Standards:**
Follow the **Conventional Commits** specification:

#### **Format:**
```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

#### **Types:**
- **feat:** New feature for the university marketplace
- **fix:** Bug fix
- **docs:** Documentation changes
- **style:** Code style changes (formatting, no logic changes)
- **refactor:** Code refactoring
- **test:** Adding or modifying tests
- **chore:** Maintenance tasks

#### **Examples:**
```bash
feat(seller): add university email verification system
fix(cart): resolve price calculation error for bulk orders
docs(api): update seller registration endpoint documentation
refactor(models): optimize product search query performance
test(payments): add integration tests for payment processing
chore(deps): update Django to version 4.2.7
```

### **Branch Protection Rules:**
1. **Main branch (`main`):** 
   - Requires pull request reviews (minimum 2 reviewers)
   - Status checks must pass
   - No direct pushes allowed
   
2. **Develop branch (`develop`):** 
   - Requires pull request
   - Allows administrator force pushes
   - Status checks must pass
   
3. **Feature branches:** 
   - No restrictions
   - Regular pushes allowed
   - Must be up to date with develop before merging
   
4. **Release branches:** 
   - Requires pull request reviews
   - Only hotfixes allowed after creation

### **Workflow Process:**
1. **Feature Development:**
   - Create feature branch from `develop`
   - Follow coding standards and write tests
   - Create pull request to `develop`
   - Code review and approval required
   - Merge to `develop` after approval

2. **Release Process:**
   - Create release branch from `develop`
   - Final testing and bug fixes on release branch
   - Merge release branch to `main` and tag version
   - Deploy to production
   - Merge `main` back to `develop`

3. **Hotfix Process:**
   - Create hotfix branch from `main`
   - Apply critical fixes
   - Test thoroughly
   - Merge to both `main` and `develop`
   - Deploy immediately

---

## Code Quality Tools

### **Required Tools:**
- **Linting:** `flake8` with Django plugin
- **Formatting:** `black` for code formatting
- **Import sorting:** `isort`
- **Type checking:** `mypy`
- **Security:** `bandit` for security issues detection
- **Testing:** `pytest` with Django plugin and coverage reporting
- **Dependency checking:** `safety` for vulnerability scanning

### **Pre-commit Configuration:**
Create a `.pre-commit-config.yaml` file in your project root:

```yaml
repos:
  - repo: https://github.com/psf/black
    rev: 22.3.0
    hooks:
      - id: black
        language_version: python3
        args: [--line-length=120]
  
  - repo: https://github.com/pycqa/flake8
    rev: 4.0.1
    hooks:
      - id: flake8
        additional_dependencies: [flake8-django]
        args: [--max-line-length=120]
  
  - repo: https://github.com/pycqa/isort
    rev: 5.10.1
    hooks:
      - id: isort
        args: ["--profile", "black", "--line-length", "120"]
  
  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v0.942
    hooks:
      - id: mypy
        additional_dependencies: [django-stubs]
  
  - repo: https://github.com/PyCQA/bandit
    rev: 1.7.4
    hooks:
      - id: bandit
        args: ["-r", ".", "-x", "tests/"]
```

### **Testing Standards:**
- **Test Coverage:** Minimum 85% code coverage required
- **Test Types:** Unit tests, integration tests, and end-to-end tests
- **Test Structure:** Follow AAA pattern (Arrange, Act, Assert)
- **Test Data:** Use factories for test data creation
- **Database Testing:** Use pytest-django with transaction isolation

### **Quality Gates:**
Before merging to `develop` or `main`:
1. All tests must pass
2. Code coverage must be above 85%
3. No security vulnerabilities detected
4. Code must pass all linting checks
5. Type hints must be present and valid

---

## Documentation Standards

### **Code Documentation:**
- **API Documentation:** Use Django REST Framework's built-in documentation
- **Model Documentation:** Document all model fields and relationships
- **View Documentation:** Explain business logic and permission requirements
- **Function Documentation:** Use Google-style docstrings

### **Project Documentation:**
- **README.md:** Installation, setup, and basic usage instructions
- **CONTRIBUTING.md:** Guidelines for contributors
- **API.md:** Detailed API endpoint documentation
- **DEPLOYMENT.md:** Production deployment instructions

### **Wiki Documentation:**
- **User Stories:** Detailed user stories with acceptance criteria
- **Technical Decisions:** Document architectural decisions and rationale
- **Database Schema:** ER diagrams and relationship explanations
- **Business Rules:** University-specific business logic documentation

---

**These comprehensive rules ensure consistent, maintainable, and professional Django code for the University Marketplace project while addressing the specific needs of the university community marketplace domain.**