### Project Architecture

> **Note:** This project will use these three applications to maintain a clear separation of responsibilities based on our team roles (e.g., Backend Developers, Frontend Designers, Frontend Engineers, etc.).

We will **not** follow a feature-based app structure such as `products`, `users`, `orders`, and similar applications. This approach would introduce unnecessary separation for our current team workflow and could slow down development.

Instead, we will maintain a simple three-app structure:

* **`core`** - Contains shared application and domain logic used by both `api` and `pages`. This includes shared models, services, managers, permissions, utilities, and other backend functionality that does not belong exclusively to a specific interface.

* **`api`** - Contains API-related backend logic, such as API views, serializers, and API-specific functionality. This is primarily handled by Backend Developers.

* **`pages`** - Contains the application's server-rendered page logic and Django templates.

  - **Backend Developers** may work on the `.py` files within this app, such as `views.py`, `forms.py`, `urls.py`, and other backend-related logic and should not directly modify `.html` files unless absolutely necessary.
  - **Frontend Designers** are responsible for the creation `.html` files (Django templates) mock UI and routing in `views.py` in `pages` app.
  - **Frontend Engineers** handles all the interactivity, functionality of buttons, api fetch calls, and many more that makes the frontend fully functional and integrated with backend.

### Application Responsibilities

The intended dependency structure is:

```text
                 ┌──────────────┐
                 │     core     │
                 │ Shared Logic │
                 │    Models    │
                 │   Services   │
                 └──────┬───────┘
                        │
              ┌─────────┴─────────┐
              │                   │
       ┌──────▼──────┐     ┌──────▼──────┐
       │     api     │     │    pages    │
       │             │     │             │
       │ API Layer   │     │ Page Layer  │
       └─────────────┘     └──────┬──────┘
                                  │
                           ┌──────▼──────┐
                           │  Templates  │
                           │    .html    │
                           └─────────────┘
```

`core` serves as the shared foundation for both `api` and `pages`. This prevents shared models and business logic from being unnecessarily tied to either interface.

This structure provides a clear division of responsibilities while allowing Backend Developers to work across the backend codebase and allowing Frontend Designers and Frontend Engineers to independently work on the templates and UI implementation.