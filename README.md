# Document Storage System

A complete, production-ready Django web application for secure document storage and management with a modern, professional UI.

## Features

### Core Functionality
- **User Authentication**: Registration, login, logout, profile management
- **Document Upload**: Drag & drop interface with file validation
- **Document Organization**: Folder-based organization system
- **Document Management**: Edit, delete, move documents between folders
- **Search & Filter**: Advanced search with AJAX functionality
- **Document Preview**: Built-in preview for PDFs, images, and text files
- **Download System**: Secure file downloads
- **Role-Based Access Control**: Admin and user roles
- **Activity Logging**: Track all document activities
- **Tag System**: Organize documents with custom tags

### Technical Features
- **Modern UI**: Bootstrap 5 with custom styling
- **Responsive Design**: Works on all devices
- **AJAX Integration**: Dynamic search and interactions
- **Security**: File validation, access control, CSRF protection
- **Database**: SQLite (PostgreSQL compatible)
- **File Storage**: Local filesystem with Django MEDIA_ROOT

## Tech Stack

### Backend
- **Django 4.2.7** - Python web framework
- **Python** - Programming language

### Frontend
- **HTML5** - Semantic markup
- **CSS3** - Styling with custom CSS
- **Bootstrap 5** - UI framework
- **JavaScript** - Interactive features
- **jQuery** - DOM manipulation
- **AJAX** - Dynamic content loading

### Database
- **SQLite** (default) - Development database
- **PostgreSQL** (supported) - Production database

## Installation

### Prerequisites
- Python 3.8+
- pip (Python package manager)

### Setup Instructions

1. **Clone or extract the project**
   ```bash
   cd doc_storeapp
   ```

2. **Create and activate virtual environment**
   ```bash
   python -m venv venv
   
   # Windows
   venv\Scripts\activate
   
   # macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run database migrations**
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

5. **Create a superuser (admin account)**
   ```bash
   python manage.py createsuperuser
   ```

6. **Start the development server**
   ```bash
   python manage.py runserver
   ```

7. **Access the application**
   - Open your browser and go to: `http://127.0.0.1:8000/`
   - Register a new account or login with the superuser account

## Project Structure

```
document_storage_system/
├── manage.py                           # Django management script
├── requirements.txt                    # Python dependencies
├── README.md                          # This file
├── document_storage_system/           # Main Django project
│   ├── __init__.py
│   ├── settings.py                    # Django settings
│   ├── urls.py                        # Main URL configuration
│   ├── wsgi.py                        # WSGI configuration
│   └── asgi.py                        # ASGI configuration
├── accounts/                          # User authentication app
│   ├── __init__.py
│   ├── admin.py                       # Admin configuration
│   ├── apps.py                        # App configuration
│   ├── forms.py                       # User forms
│   ├── models.py                      # User models
│   ├── urls.py                        # App URLs
│   └── views.py                       # App views
├── documents/                         # Document management app
│   ├── __init__.py
│   ├── admin.py                       # Admin configuration
│   ├── apps.py                        # App configuration
│   ├── forms.py                       # Document forms
│   ├── models.py                      # Document models
│   ├── urls.py                        # App URLs
│   ├── utils.py                       # Utility functions
│   └── views.py                       # App views
├── templates/                         # HTML templates
│   ├── base.html                      # Base template
│   ├── accounts/                      # Account templates
│   │   ├── login.html
│   │   ├── register.html
│   │   ├── profile.html
│   │   └── password_change.html
│   └── documents/                     # Document templates
│       ├── dashboard.html
│       ├── upload.html
│       ├── document_list.html
│       ├── document_detail.html
│       ├── document_update.html
│       ├── document_confirm_delete.html
│       ├── document_preview.html
│       ├── folder_management.html
│       ├── folder_confirm_delete.html
│       └── activity_log.html
├── static/                            # Static files
│   ├── css/
│   │   └── style.css                  # Custom CSS
│   └── js/
│       └── main.js                    # Custom JavaScript
└── media/                             # User uploaded files
    ├── documents/                     # Document files
    └── profile_pics/                  # Profile pictures
```

## Database Models

### UserProfile
- `user` - Link to Django User model
- `profile_picture` - User profile image
- `created_at` - Profile creation timestamp

### Folder
- `name` - Folder name
- `owner` - User who owns the folder
- `parent` - Parent folder (for nested folders)
- `created_at` - Folder creation timestamp

### Document
- `file` - Uploaded file
- `file_name` - Original filename
- `file_type` - File type/extension
- `file_size` - File size in bytes
- `owner` - User who uploaded the document
- `folder` - Folder containing the document
- `tags` - Comma-separated tags
- `description` - Document description
- `uploaded_at` - Upload timestamp

### ActivityLog
- `user` - User who performed the action
- `action` - Type of action (upload, download, delete, etc.)
- `document` - Related document (if applicable)
- `folder` - Related folder (if applicable)
- `timestamp` - Action timestamp
- `details` - Additional details about the action

## URL Routes

### Authentication
- `/` - Login page
- `/accounts/register/` - User registration
- `/accounts/profile/` - User profile
- `/accounts/password_change/` - Change password
- `/accounts/logout/` - User logout

### Documents
- `/documents/dashboard/` - User dashboard
- `/documents/upload/` - Upload documents
- `/documents/list/` - List all documents
- `/documents/document/<id>/` - Document details
- `/documents/document/<id>/update/` - Update document
- `/documents/document/<id>/delete/` - Delete document
- `/documents/document/<id>/download/` - Download document
- `/documents/document/<id>/preview/` - Preview document
- `/documents/folders/` - Folder management
- `/documents/folders/<id>/delete/` - Delete folder
- `/documents/search/` - AJAX search
- `/documents/activity/` - Activity log (admin only)

## File Upload Guidelines

### Supported File Types
- PDF documents (.pdf)
- Microsoft Word documents (.doc, .docx)
- Text files (.txt)
- Images (.jpg, .jpeg, .png, .gif)
- Microsoft Excel spreadsheets (.xls, .xlsx)

### File Size Limits
- Maximum file size: 50MB per file
- Multiple files supported

### Security Features
- File type validation
- File size validation
- User access control
- CSRF protection
- Secure file serving

## Admin Panel

Access the Django admin panel at `/admin/` with superuser credentials:

### Features
- User management
- Document management
- Folder management
- Activity log viewing
- System configuration

## Customization

### Adding New File Types
1. Update `ALLOWED_FILE_TYPES` in `settings.py`
2. Add file type to `FILE_TYPE_CHOICES` in `documents/models.py`
3. Update file validation in `documents/utils.py`

### Custom Styling
- Edit `static/css/style.css` for custom styles
- Modify templates in `templates/` directory

### Database Configuration
For PostgreSQL production deployment:
1. Install `psycopg2-binary`
2. Update `DATABASES` setting in `settings.py`
3. Run migrations

## Security Considerations

- All file uploads are validated for type and size
- Users can only access their own documents
- Admin users have access to all documents
- CSRF protection enabled
- Secure file serving through Django
- Password hashing with Django's built-in system

## Deployment

### Production Settings
1. Set `DEBUG = False` in `settings.py`
2. Configure `ALLOWED_HOSTS`
3. Set up proper `SECRET_KEY`
4. Configure database for production
5. Set up static file serving
6. Configure media file serving
7. Set up HTTPS/SSL

### Recommended Hosting
- Heroku
- DigitalOcean
- AWS
- PythonAnywhere

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is open source and available under the MIT License.

## Support

For issues and questions:
1. Check the documentation
2. Review the code comments
3. Create an issue in the repository

---

**Built with Django, Bootstrap 5, and modern web technologies.**
