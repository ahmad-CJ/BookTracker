

# BookTracker - Documentation

## Project Overview
BookTracker is a comprehensive web application for book lovers to organize and manage their personal libraries. Users can track reading progress, add reviews, and manage their book collections.

## Setup and Installation

### Prerequisites
- Python 3.8+
- Django 4.2+
- SQLite Database

### Installation Steps
1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd booktracker
   ```

2. **Create virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install django
   ```

4. **Run migrations**
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

5. **Create superuser**
   ```bash
   python manage.py createsuperuser
   ```

6. **Run development server**
   ```bash
   python manage.py runserver
   ```

### Access Points
- **Main Application**: http://127.0.0.1:8000/
- **Admin Panel**: http://127.0.0.1:8000/admin/

## Feature Walkthrough

### Core Features
1. **User Authentication**
   - User registration and login
   - Secure password management
   - Session-based authentication

2. **Book Management**
   - Add new books with detailed information
   - Edit and update book details
   - Delete books from library
   - Mark books as read/unread

3. **Review System**
   - Add ratings (1-5 stars)
   - Write detailed comments
   - View review history

4. **Library Statistics**
   - Total books count
   - Read vs unread books
   - Reading progress tracking

### User Journy
1. **New User**: Register → Login → Add first book → Track reading
2. **Returning User**: Login → View library → Update progress → Add reviews

### User Story
User Story 1: Authintication
1. As a user, I want to log out to keep my account secure.
2. As a user, I want to create a new account so that I can access the platform.
3. As a user, I want to log in to my account so that I can manage my books and reviews.

User Story 2: Add and manage books

As a registered user,
I want to add, edit, and delete books in my collection,
 so that I can keep track of the books I own or want to read.

User Story 3: Track reading progress

As a user,
 I want to mark books as “read” or “unread”,
 so that I can easily monitor my reading progress.

User Story 4: Review books

As a user,
 I want to leave a rating and review for books I’ve read,
 so that I can share my opinions and remember what I thought about each book.

User Story 5: Personalized experience

As a user,
 I want to have my own private list of books linked to my account,
 so that my data is secure and not shared with other users.

User Story 6: Book Detailes

 As a user, I want to view book details (title, author, description, category, rating) so that I can learn more about each book.


## Technical Implementation

### Models Architecture

#### Book Model
```python
class Book(models.Model):
    GENRE_CHOICES = [
        ('Novel', 'Novel'),
        ('Science Fiction', 'Science Fiction'),
        ('History', 'History'),
        ('Self Development', 'Self Development'),
        ('Biography', 'Biography'),
        ('Literature', 'Literature'),
        ('Poetry', 'Poetry'),
        ('Children', 'Children'),
        ('Other', 'Other'),
    ]
    title = models.CharField(max_length=200)
    author = models.CharField(max_length=100)
    genre = models.CharField(choices=GENRE_CHOICES)
    description = models.TextField()
    publication_year = models.IntegerField()
    is_read = models.BooleanField(default=False)
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    created_at = models.DateTimeField(auto_now_add=True)
```

#### Review Model
```python
class Review(models.Model):
    book = models.ForeignKey(Book, on_delete=models.CASCADE)
    rating = models.IntegerField(validators=[MinMaxValidator(1, 5)])
    comment = models.TextField()
    date = models.DateField(auto_now_add=True)
```

### Views Implementation

#### Class-Based Views
- **BookList**: Displays user's book collection
- **BookDetail**: Shows individual book details
- **BookCreate**: Handles new book creation
- **BookUpdate**: Manages book editing
- **BookDelete**: Handles book deletion

#### Function-Based Views
- **Home**: Dashboard with statistics
- **Authentication**: Login, logout, registration
- **Review Management**: Add and display reviews

### Templates Structure
```
templates/
├── base.html              # Main layout template
├── home.html             # Dashboard
├── about.html            # About page
├── registration/         # Auth templates
│   ├── login.html
│   └── signup.html
└── books/               # Book management
    ├── book_list.html
    ├── book_detail.html
    ├── book_form.html
    └── book_confirm_delete.html
```

### URL Configuration
```python
urlpatterns = [
    path('', views.home, name='home'),
    path('books/', BookList.as_view(), name='book_list'),
    path('books/<int:pk>/', BookDetail.as_view(), name='book_detail'),
    path('books/create/', BookCreate.as_view(), name='book_create'),
    # ...more URLs
]
```

## Key Challenges and Solutions

### Challenge 1: User-Specific Data Isolation
**Problem**: Ensuring users only access their own books
**Solution**: Implemented UserAccessMixin and query filtering
```python
class UserAccessMixin(UserPassesTestMixin):
    def test_func(self):
        return self.get_object().user == self.request.user
```

### Challenge 2: Responsive Design
**Problem**: Creating mobile-friendly interface without frameworks
**Solution**: Custom CSS Grid and Flexbox implementation
```css
.books-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    gap: 1.5rem;
}
```

### Challenge 3: Form Validation
**Problem**: Handling user input validation across multiple forms
**Solution**: Django ModelForm with custom validation
```python
class BookForm(forms.ModelForm):
    publication_year = forms.IntegerField(
        min_value=1000, 
        max_value=2025
    )
```

### Challenge 4: Authentication Flow
**Problem**: Managing user sessions and redirects
**Solution**: Django's built-in authentication with custom views
```python
def signup(request):
    if request.method == 'POST':
        form = UserCreationForm(request.POST)
        if form.is_valid():
            user = form.save()
            login(request, user)
            return redirect('home')
```

## Future Features and Improvements

### Short-term Enhancements
1. **Book Search & Filtering**
   - Search by title, author, genre
   - Advanced filtering options
   - Real-time search results

2. **Reading Goals**
   - Set annual reading targets
   - Progress tracking
   - Achievement badges

3. **Book Import**
   - ISBN-based book lookup
   - Bulk import from CSV
   - Goodreads integration

### Medium-term Features
1. **Social Features**
   - Share reading progress
   - Friend connections
   - Book recommendations

2. **Advanced Statistics**
   - Reading speed analysis
   - Genre preferences
   - Monthly reading reports

3. **Mobile Application**
   - React Native mobile app
   - Offline functionality
   - Push notifications

### Long-term Vision
1. **AI-Powered Features**
   - Personalized recommendations
   - Reading habit analysis
   - Automated book categorization

2. **API Development**
   - RESTful API for third-party integration
   - Webhook support
   - Developer documentation

3. **Multi-language Support**
   - Internationalization (i18n)
   - Localized content

## Security Considerations

### Implemented Security Measures
- CSRF protection on all forms
- SQL injection prevention through ORM
- XSS protection through template auto-escaping
- Password hashing and salting
- Session security management

### Planned Security Enhancements
- Two-factor authentication
- Rate limiting on authentication endpoints
- Security headers implementation
- Regular security audits

## Performance Optimizations

### Current Optimizations
- Database query optimization
- Static file compression
- Template caching
- Efficient pagination

### Planned Optimizations
- Database indexing strategy
- CDN integration for static files
- Background task processing
- Database connection pooling

---
## ER Drawing

![1000442999](https://git.generalassemb.ly/ahmadhamed/django-capstone-project-booktracker/assets/55746/d47c7e26-0022-4d61-8e2e-63ba76d870ab)

---
## Project ScreenShots


![Add](https://git.generalassemb.ly/ahmadhamed/django-capstone-project-booktracker/assets/55746/32529c92-5ff0-4721-8cce-022abee6f571)
![about2](https://git.generalassemb.ly/ahmadhamed/django-capstone-project-booktracker/assets/55746/297ffecd-64a6-4ecb-bd20-e802e7879137)
![about1](https://git.generalassemb.ly/ahmadhamed/django-capstone-project-booktracker/assets/55746/75cfad3e-b780-46db-bff2-bb909f25504d)
![about](https://git.generalassemb.ly/ahmadhamed/django-capstone-project-booktracker/assets/55746/1bd805eb-c4a7-478d-b54a-6fb44d3f3427)
![signin](https://git.generalassemb.ly/ahmadhamed/django-capstone-project-booktracker/assets/55746/50a98f78-8e27-4ec2-9e8e-5eec87773c17)
![signed in home](https://git.generalassemb.ly/ahmadhamed/django-capstone-project-booktracker/assets/55746/84b22e80-6b8a-4016-b610-0cad5e8f7e3e)
![Review and Rating](https://git.generalassemb.ly/ahmadhamed/django-capstone-project-booktracker/assets/55746/d8648644-f1db-4c07-9e77-6f74b2c0d9f7)
![login](https://git.generalassemb.ly/ahmadhamed/django-capstone-project-booktracker/assets/55746/cb4ecaa0-91f8-4400-9794-b14ae9f70ceb)
![icon](https://git.generalassemb.ly/ahmadhamed/django-capstone-project-booktracker/assets/55746/fa85a6ee-538e-4ab0-afb8-22d35ea1f248)
![Home](https://git.generalassemb.ly/ahmadhamed/django-capstone-project-booktracker/assets/55746/89a9c3bb-65bf-4047-8c23-20e4c9a51c2f)
![footer](https://git.generalassemb.ly/ahmadhamed/django-capstone-project-booktracker/assets/55746/5286c3ff-b020-4d39-98cb-4269983df6ed)
![edit](https://git.generalassemb.ly/ahmadhamed/django-capstone-project-booktracker/assets/55746/46f9b82c-a0e5-425b-8843-2cc958eba704)
![Detailes](https://git.generalassemb.ly/ahmadhamed/django-capstone-project-booktracker/assets/55746/f172c50e-cdc9-4dd9-a177-0fee4e7177cf)
![Delete](https://git.generalassemb.ly/ahmadhamed/django-capstone-project-booktracker/assets/55746/afb1b4aa-4e55-4647-b0ac-7649fe414a5d)
![All books](https://git.generalassemb.ly/ahmadhamed/django-capstone-project-booktracker/assets/55746/eca23f03-7024-4d44-b669-f383fc70aa83)
![Admin](https://git.generalassemb.ly/ahmadhamed/django-capstone-project-booktracker/assets/55746/c381e9a4-580d-4740-8617-611746d9b0ab)
![mobile](https://git.generalassemb.ly/ahmadhamed/django-capstone-project-booktracker/assets/55746/b366274d-0783-401d-ac54-a1fda8833b5d)
![Add book phone](https://git.generalassemb.ly/ahmadhamed/django-capstone-project-booktracker/assets/55746/3f136c33-b6f6-418b-9348-989ec979b04f)

## Our Resources
##  **CSS Grid & Layout**
- **MDN CSS Grid**: https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Grid_Layout
- **W3C Grid Specification**: https://www.w3.org/TR/css-grid-1/
- **CSS Flexbox**: https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout


##  **Responsive Design**
- **CSS Media Queries**: https://www.w3.org/TR/css3-mediaqueries/
- **MDN Responsive Design**: https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Responsive_Design
- **Viewport Units**: https://developer.mozilla.org/en-US/docs/Web/CSS/length

##  **CSS Transitions & Animations**
- **CSS Transitions**: https://www.w3.org/TR/css-transitions-1/
- **CSS Transforms**: https://developer.mozilla.org/en-US/docs/Web/CSS/transform
- **CSS Animations**: https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Animations

##  **Card Design & Shadows**
- **CSS Box Shadow**: https://developer.mozilla.org/en-US/docs/Web/CSS/box-shadow
- **Border Radius**: https://developer.mozilla.org/en-US/docs/Web/CSS/border-radius
- **Material Design Cards**: https://m3.material.io/components/cards

##  **Form Styling**
- **CSS Form Styling**: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input
- **Modern Form Design**: https://moderncss.dev/custom-css-styles-for-form-inputs-and-textareas/

##  **General Resources**
- **MDN CSS Reference**: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference
- **W3C CSS Specifications**: https://www.w3.org/Style/CSS/
- **CSS-Tricks**: https://css-tricks.com/
- **Can I Use**: https://caniuse.com/
- **W3Schools**: https://W3Schools.com

##  **CSS Methodology**
- **BEM Methodology**: http://getbem.com/
- **SMACSS**: http://smacss.com/
- **CSS Architecture**: https://developer.mozilla.org/en-US/docs/Learn/CSS/Building_blocks/Organizing

---

## Project By Ahmad Hamed and Fadi Alnshiewat
