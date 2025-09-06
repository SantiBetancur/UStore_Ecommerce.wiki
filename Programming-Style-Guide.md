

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
