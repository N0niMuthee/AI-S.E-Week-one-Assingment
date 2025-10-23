#  LearnHub - Mini E-Learning Platform

A simple, functional e-learning platform prototype built with HTML, CSS, and JavaScript. This project was created as part of the Week 1 VibeCoding session assignment.

![Platform Preview](https://img.shields.io/badge/Status-Complete-success)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

##  Project Overview

LearnHub is a mini e-learning platform that allows users to browse courses, view course details, mark courses as completed, and manage their learning progress. The platform includes user authentication functionality and maintains session data.

##  Features

### Core Features
- ** Course Catalog** - Browse through 3 different courses
- ** Course Details** - View detailed information about each course including lessons
- ** Progress Tracking** - Mark courses as completed
- ** User Authentication** - Login and Sign up functionality
- ** Session Persistence** - Your progress is saved during the session

### Technical Features
- **Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices
- **Interactive UI** - Smooth animations and hover effects
- **Modal System** - Clean popups for course details and authentication
- **Session Storage** - Maintains user data and course progress
- **No External Dependencies** - Pure HTML, CSS, and JavaScript

##  Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, or Edge)
- Text editor (VS Code, Sublime Text, Notepad++, etc.) - optional for editing

### Installation

1. **Download the HTML file**
   - Save the HTML code as `index.html`

2. **Open in browser**
   - Double-click the `index.html` file, OR
   - Right-click → Open with → Your browser

3. **Start learning!**
   - The platform will load and you can start exploring courses

##  Available Courses

### 1.  Web Development Fundamentals
Learn HTML, CSS, and JavaScript from scratch.
- **Lessons:** 5
- **Topics:** HTML, CSS, JavaScript, Responsive Design, Project Building

### 2.  Python for Data Science
Master Python programming and data analysis.
- **Lessons:** 5
- **Topics:** Python Basics, NumPy, Pandas, Data Visualization, Projects

### 3.  Digital Marketing Mastery
Learn SEO, social media marketing, and content strategy.
- **Lessons:** 5
- **Topics:** Marketing Fundamentals, SEO, Social Media, Content, Analytics

##  How to Use

### Browsing Courses
1. View all available courses on the home page
2. Each course card shows:
   - Course icon and title
   - Brief description
   - Number of lessons
   - Completion status

### Viewing Course Details
1. Click on any course card
2. A modal will open showing:
   - Course description
   - Complete list of lessons
   - Lesson duration
   - Completion button

### Marking Courses as Completed
1. Open a course detail modal
2. Click **"Mark as Completed"** button
3. The course status will update to "✓ Completed"
4. Completed status persists during your session

### User Authentication
1. Click **"Login"** or **"Sign Up"** in the header
2. Enter your email and password
3. Click submit
4. Your user profile will appear in the header
5. Click **"Logout"** to sign out

##  Code Structure

```
index.html
├── HTML Structure
│   ├── Header (Logo + Auth buttons)
│   ├── Welcome Section
│   ├── Courses Grid
│   ├── Course Detail Modal
│   └── Authentication Modal
│
├── CSS Styles
│   ├── Layout & Grid System
│   ├── Card Designs
│   ├── Modal Styling
│   ├── Button Styles & Hover Effects
│   └── Responsive Media Queries
│
└── JavaScript Logic
    ├── Course Data (JSON array)
    ├── Render Functions
    ├── Modal Controls
    ├── Completion Tracking
    ├── Authentication System
    └── Session Management
```

##  Customization

### Adding New Courses

Edit the `courses` array in the JavaScript section:

```javascript
{
    id: 4,
    title: "Your Course Title",
    description: "Course description here",
    icon: "",
    lessons: [
        { title: "Lesson 1", duration: "30 min" },
        { title: "Lesson 2", duration: "45 min" }
    ],
    completed: false
}
```

### Changing Colors

Modify the CSS gradient values:

```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

### Modifying Lessons

Update the `lessons` array for any course in the JavaScript section.

##  Browser Compatibility

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Opera (latest)

## 🐛 Known Limitations

- **Session-only storage:** Data is cleared when you close the browser tab
- **No backend:** Authentication is simulated (no actual server validation)
- **No database:** Course data is hardcoded in JavaScript
- **Single-user:** No multi-user support

##  Future Enhancements

Potential features for future versions:
- [ ] Backend integration with Node.js/Express
- [ ] Database integration (MongoDB/PostgreSQL)
- [ ] Real user authentication with JWT
- [ ] Course search and filtering
- [ ] User dashboard with statistics
- [ ] Course ratings and reviews
- [ ] Video lessons integration
- [ ] Quiz functionality
- [ ] Certificates on completion
- [ ] Payment integration

##  Learning Outcomes

This project demonstrates:
- ✅ HTML5 semantic structure
- ✅ CSS3 modern layouts (Flexbox, Grid)
- ✅ CSS animations and transitions
- ✅ JavaScript ES6+ features
- ✅ DOM manipulation
- ✅ Event handling
- ✅ Session storage API
- ✅ Modal design patterns
- ✅ Responsive web design
- ✅ User authentication flow

##  Contributing

This is a learning project, but suggestions are welcome!

1. Fork the project
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Open a pull request

##  License

This project is open source and available for educational purposes.

##  Author

**Maureen Gathoni**
- Passionate about coding and problem-solving
- Week 1 VibeCoding Session Project

##  Acknowledgments

- VibeCoding Session instructors
- AI-assisted development techniques
- Modern web design inspiration

##  Support

If you have questions or need help:
- Review the code comments
- Check browser console for errors
- Ensure JavaScript is enabled
- Try clearing browser cache

---

**Made with  for learning and education**

*Last Updated: October 2025*