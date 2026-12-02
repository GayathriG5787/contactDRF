# Contact Directory – Django REST Framework

A Contact Directory application developed using Django REST Framework (DRF) to understand and implement RESTful APIs. This project allows users to create, view, update, and delete contact information through API endpoints.

The primary goal of this project was to gain hands-on experience with Django REST Framework by implementing CRUD operations, working with serializers, handling API requests and responses, performing data validation, and connecting a JavaScript frontend with a Django REST API.

---

# Project Overview

This application demonstrates a simple contact management system with the following functionality:

- Add new contacts
- View all saved contacts
- Edit existing contact details
- Delete contacts

The backend is developed using Django REST Framework, while the frontend uses HTML, CSS, JavaScript, and Bootstrap to interact with the API.

The application follows a RESTful architecture, where the frontend communicates with the backend using HTTP methods and JSON data.

---

# Screenshots

## Contact Directory

![Contact Directory](screenshots/contact-directory.png)

## Add Contact

![Add Contact](screenshots/add-contact.png)

## Edit Contact

![Edit Contact](screenshots/edit-contact.png)

## Delete Contact

![Delete Contact](screenshots/delete-contact.png)

---

# Features

## Contact Management

- Add new contacts
- Display all contacts
- Edit existing contacts
- Delete contacts
- Automatically refresh the contact list after operations

## API Functionality

- RESTful API endpoints
- GET requests to retrieve contacts
- POST requests to create contacts
- PUT and PATCH requests to update contacts
- DELETE requests to remove contacts
- JSON-based request and response handling

## Data Validation

- Contact name must contain at least 3 characters
- Contact name must contain at least one alphabet
- Phone number must contain exactly 10 digits
- Phone number must start with a digit between 6 and 9
- Phone numbers must be unique
- Email address is optional but must be valid when provided

## Frontend

- Responsive contact directory interface
- Add contact form
- Edit contact using Bootstrap modal
- Delete confirmation modal
- Success toast notifications
- Display validation errors returned by the API

---

# Project Structure

```text
contactDRF/
│
├── api/                            # REST API implementation
│   ├── serializers.py              # Contact serializer and validation
│   ├── urls.py                      # API URL configuration
│   ├── views.py                     # API views using generic CBVs
│   └── __init__.py
│
├── contacts/                       # Contact management application
│   ├── migrations/
│   ├── admin.py
│   ├── apps.py
│   ├── models.py                    # Contact model
│   ├── tests.py
│   ├── views.py
│   └── __init__.py
│
├── contactDRF/                     # Project configuration
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── frontend/                       # Frontend implementation
│   ├── index.html
│   ├── main.js                      # API integration using Fetch API
│   └── style.css
│
├── manage.py                       # Django management script
├── requirements.txt                # Project dependencies
└── db.sqlite3                      # SQLite database (development)
```

---

# Applications

## Contacts

The `contacts` application manages contact-related information.

Responsibilities include:

- Contact model
- Storing contact details
- Phone number validation
- Ensuring phone number uniqueness

## API

The `api` module handles REST API operations using Django REST Framework.

Responsibilities include:

- Contact serializer
- Data serialization and deserialization
- Field-level validation
- API endpoints
- CRUD operations using generic class-based views

## Frontend

The `frontend` directory contains the user interface that communicates with the Django REST API.

Responsibilities include:

- Displaying contacts
- Adding contacts using POST requests
- Updating contacts using PATCH requests
- Deleting contacts using DELETE requests
- Fetching contact details using GET requests
- Handling API responses and validation errors

---

# Database Design

## Contact Model

The project uses a `Contact` model to store contact information.

Each contact contains the following fields:

| Field | Data Type | Description |
|---|---|---|
| id | UUIDField | Unique identifier and primary key |
| name | CharField | Contact name (maximum 100 characters) |
| phone | CharField | Unique 10-digit phone number |
| email | EmailField | Optional email address |

Additional implementation includes:

- UUID as the primary key
- Unique constraint on phone number
- Regex-based phone number validation
- Optional email field

---

# REST API Endpoints

The project implements the following API endpoints:

**Base URL:** `http://127.0.0.1:8000/`

| HTTP Method | Endpoint | Operation |
|---|---|---|
| GET | `/contacts/` | Retrieve all contacts |
| POST | `/contacts/` | Create a new contact |
| GET | `/contacts/<uuid:pk>/` | Retrieve a specific contact |
| PUT | `/contacts/<uuid:pk>/` | Update all fields of a contact |
| PATCH | `/contacts/<uuid:pk>/` | Partially update a contact |
| DELETE | `/contacts/<uuid:pk>/` | Delete a contact |

## Example JSON Request

**POST – Create Contact**

```json
{
    "name": "John",
    "phone": "9876543210",
    "email": "john@example.com"
}
```

**PATCH – Update Contact**

```json
{
    "name": "John Smith"
}
```

---

# API Request Flow

The frontend communicates with the Django REST API using JavaScript Fetch API.

```text
User Interaction
       |
       ▼
JavaScript Fetch API
       |
       ▼
Django REST Framework
       |
       ▼
API View
       |
       ▼
Serializer
       |
       ▼
Data Validation
       |
       ▼
Contact Model
       |
       ▼
SQLite Database
```

The API returns JSON responses to the frontend, which updates the contact directory accordingly.

---

# Django REST Framework Concepts Implemented

This project was built as a learning exercise to understand several Django REST Framework concepts, including:

- RESTful API architecture
- Django REST Framework setup
- ModelSerializer
- Serialization and Deserialization
- Field-level validation
- Serializer ValidationError
- Generic Class-Based Views
- ListCreateAPIView
- RetrieveUpdateDestroyAPIView
- HTTP methods (GET, POST, PUT, PATCH, DELETE)
- JSON request and response handling
- UUID primary keys
- API URL routing
- CORS (Cross-Origin Resource Sharing)
- Fetch API
- Frontend and backend integration
- CRUD Operations

---

# Technologies Used

- Python
- Django
- Django REST Framework
- SQLite
- HTML5
- CSS3
- JavaScript
- Bootstrap 5
- Fetch API
- django-cors-headers

---

# Installation

## Clone the repository

```bash
git clone <repository-url>
```

## Navigate to the project directory

```bash
cd contactDRF
```

## Create a virtual environment

```bash
python -m venv .venv
```

## Activate the virtual environment

### Windows

```bash
.venv\Scripts\activate
```

### Linux/macOS

```bash
source .venv/bin/activate
```

## Install dependencies

```bash
pip install -r requirements.txt
```

## Apply migrations

```bash
python manage.py migrate
```

## Run the Django development server

```bash
python manage.py runserver
```

The backend API will be available at:

```text
http://127.0.0.1:8000/
```

## Run the Frontend

Open the `frontend` directory in VS Code and launch `index.html` using the Live Server extension.

The frontend will typically be available at:

```text
http://127.0.0.1:5500/
```

The Django project is configured to allow requests from `localhost:5500` and `127.0.0.1:5500` using `django-cors-headers`.

---

# Learning Outcomes

Through this project, I gained practical experience with:

- Building RESTful APIs using Django REST Framework
- Understanding the difference between Django and Django REST Framework
- Creating serializers using ModelSerializer
- Understanding serialization and deserialization
- Implementing field-level validation
- Working with generic class-based views
- Understanding HTTP methods and their purposes
- Implementing CRUD operations through REST APIs
- Handling JSON data between frontend and backend
- Integrating JavaScript Fetch API with Django REST Framework
- Understanding Cross-Origin Resource Sharing (CORS)
- Working with UUID primary keys
- Handling API validation errors and responses

---

# Author

**Gayathri G**

Full Stack Developer

GitHub: https://github.com/GayathriG5787

LinkedIn: https://www.linkedin.com/in/gayathri-g-146442252