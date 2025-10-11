# Personal Website - Capstone Project 2 (+CSS)

**Author:** Fuad Abbaszada  
**Project:** Personal Portfolio Website with Advanced CSS Styling and Layouts

---

## 🎯 Project Purpose

This is a personal portfolio website created as part of a web development course. The website serves multiple purposes:
- Showcase my educational background and skills
- Display my weekly schedule and activities
- Provide contact information and interactive forms
- Demonstrate various CSS layout techniques and responsive design
- Practice modern web development technologies including Bootstrap

---

## 📋 What I Have Done

### Part 1: CSS Styling
- ✅ Created a unified external stylesheet (`style.css`) connected to all pages
- ✅ Applied consistent background gradient and typography using Google Font (Poppins)
- ✅ Centered body content at 90% browser width
- ✅ Styled horizontal rules with dotted borders and centered alignment
- ✅ Created circular profile picture (200px) with hover effect that scales to 220px
- ✅ Applied comprehensive table styling with hover effects
- ✅ Styled lists with custom bullets and hover animations
- ✅ Enhanced form elements with focus states and transitions
- ✅ Used pseudo-classes (`:hover`, `:focus`, `:nth-child`)
- ✅ Used pseudo-elements (`::before`, `::after`) for decorative elements

### Part 2: CSS Layouts
I implemented **Option A** - created three versions of the Weekly Schedule page:
- **Float + Position Layout** (`schedule-float.html` + `layout-float.css`)
  - Uses floated columns with clearfix
  - Demonstrates traditional CSS layout techniques
- **Flexbox Layout** (`schedule-flexbox.html` + `layout-flexbox.css`)
  - Uses flexible box model for responsive columns
  - Shows modern single-dimension layout approach
- **Grid Layout** (`schedule-grid.html` + `layout-grid.css`)
  - Uses CSS Grid for precise 2D layout control
  - Demonstrates the most modern layout technique

### Part 3: Unified Navigation
- ✅ Created sticky navigation bar that appears on all pages
- ✅ Implemented hover effects with smooth transitions
- ✅ Added active page styling that's visually distinct
- ✅ Made navigation responsive for mobile devices

### Part 4: Gallery & Responsiveness
- ✅ Created photo gallery page with 6 images
- ✅ Implemented responsive design with media queries:
  - Desktop: 3 images per row (CSS Grid)
  - Mobile: 1 image per row
- ✅ Added hover effects with scale transformations

### Part 5: Bootstrap Integration
- ✅ Created Bootstrap version of homepage (`index-bootstrap.html`)
- ✅ Used Bootstrap CDN for CSS and JS
- ✅ Implemented Bootstrap components:
  - Responsive navbar with hamburger menu
  - Grid system (rows and columns)
  - Cards for content organization
  - Buttons with various styles
  - Alert component
  - List groups
- ✅ Used Bootstrap utility classes (spacing, colors, text alignment)

---

## 📚 What I Learned

### CSS Fundamentals
- Deep understanding of the CSS box model
- Mastery of selectors, pseudo-classes, and pseudo-elements
- How to create smooth transitions and hover effects
- Importance of semantic HTML for better styling

### Layout Techniques
**Float Layout:**
- Traditional but powerful for simple layouts
- Requires clearfix to prevent layout issues
- Less flexible than modern alternatives

**Flexbox:**
- Excellent for one-dimensional layouts (rows OR columns)
- Very intuitive for centering and spacing
- Great browser support
- Perfect for navigation bars and card layouts

**CSS Grid:**
- Best for two-dimensional layouts (rows AND columns)
- Most powerful and flexible layout system
- Reduces need for nested containers
- Ideal for complex page layouts

### Responsive Design
- How to use media queries effectively
- Mobile-first vs desktop-first approaches
- Importance of testing on different screen sizes
- How to make images and containers fluid

### Bootstrap Framework
**What Bootstrap Made Easier:**
- Rapid prototyping with pre-built components
- Consistent cross-browser styling
- Built-in responsive grid system
- Professional-looking UI without custom CSS
- Accessibility features built-in

**What Was Harder/More Restrictive:**
- Less control over exact styling details
- Need to override Bootstrap styles for customization
- Larger file size compared to minimal custom CSS
- Learning Bootstrap class naming conventions
- Sometimes fighting against framework defaults

---

## 🗂️ Project Structure

```
project/
│
├── index.html                 # Main homepage (custom CSS)
├── index-bootstrap.html       # Bootstrap version of homepage
├── education.html             # Education page with table
├── schedule.html              # Original schedule page
├── schedule-float.html        # Float layout version
├── schedule-flexbox.html      # Flexbox layout version
├── schedule-grid.html         # Grid layout version
├── gallery.html               # Photo gallery
├── contact.html               # Contact form
├── questionnaire.html         # Questionnaire form
│
├── style.css                  # Main stylesheet
├── layout-float.css           # Float layout specific styles
├── layout-flexbox.css         # Flexbox layout specific styles
├── layout-grid.css            # Grid layout specific styles
│
├── images/                    # Image assets
│   ├── photo_2025-09-27_20-08-14.jpg
│   └── football.jpeg
│
└── README.md                  # This file
```

---

## 🚀 Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Advanced styling and animations
  - Flexbox
  - Grid
  - Transitions & Transforms
  - Media Queries
- **Bootstrap 5** - Component framework
- **Google Fonts** - Poppins font family

---

## 🌐 Deployment

This website is deployed using **GitHub Pages** and can be accessed at:
[Live Website Link]

To deploy your own version:
1. Push all files to a GitHub repository
2. Go to repository Settings → Pages
3. Select the main branch as source
4. Your site will be live at `https://[username].github.io/[repo-name]`

---

## 📱 Responsive Breakpoints

- **Desktop:** 769px and above (3-column gallery, full navigation)
- **Mobile:** 768px and below (1-column gallery, stacked navigation)

---

## 🎨 Design Decisions

- **Color Scheme:** Purple gradient (667eea to 764ba2) for modern, professional look
- **Typography:** Poppins font for clean, contemporary appearance
- **Spacing:** Consistent padding and margins for visual harmony
- **Animations:** Subtle hover effects for better user experience
- **Navigation:** Sticky positioning for easy access while scrolling

---

## 🔄 Future Improvements

- Add dark mode toggle
- Implement more interactive JavaScript features
- Create additional pages (projects portfolio, blog)
- Add loading animations
- Integrate a backend for form submissions
- Add more accessibility features (ARIA labels, keyboard navigation)

---

## 🤝 Feedback & Improvements

This project is continuously being improved based on feedback. Feel free to suggest improvements or report issues!

**Contact:** fuadabbaszade600@gmail.com  
**GitHub:** [FuadAbbaszade](https://github.com/FuadAbbaszade)

---

## 📝 License

This project is created for educational purposes as part of a web development course.

---

*Last Updated: October 2025*