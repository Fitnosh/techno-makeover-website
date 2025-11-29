# Techno Makeover Solutions

A professional single-page website for Techno Makeover Solutions - a leading Business Analyst coaching and placement company.

## Overview

Techno Makeover Solutions is dedicated to empowering aspiring Business Analysts with comprehensive training, placement assistance, and career development support. With over 5 years of experience and 100+ successful placements, we are committed to excellence in BA education.

**Tagline:** "Path to success starts here"

## Features

### Website Highlights

- **Fully Responsive Design** - Optimized for all devices (desktop, tablet, mobile)
- **Modern UI/UX** - Clean, professional design with smooth animations
- **Sticky Navigation** - Easy-to-use navigation with mobile hamburger menu
- **Scroll Animations** - Engaging scroll-reveal animations throughout
- **Single HTML File** - All CSS and JavaScript embedded for easy deployment
- **Contact Form** - Interactive form for user inquiries
- **Performance Optimized** - Fast loading and smooth scrolling

### Sections

1. **Hero Section**
   - Eye-catching banner with company tagline
   - Key statistics (5+ years, 100+ placements)
   - Call-to-action buttons

2. **Courses**
   - Market Crash Course - Quick BA brushup
   - Group Course - 1-1.5 month program for up to 25 people
   - Self/Focused Sessions - Personalized 1-on-1 coaching

3. **Features**
   - Placements Guaranteed
   - All BA Templates
   - Mock Interviews
   - On-the-Job Training & Placement
   - Internship Offers with Partner Companies

4. **About Us**
   - Company background and mission
   - Success metrics and statistics
   - Industry experience showcase

5. **Testimonials**
   - Success stories from placed students
   - Real-world feedback and reviews

6. **Contact**
   - Email: solutionstechnomakeover@gmail.com
   - Phone: +91 9876543210
   - Interactive contact form

## Brand Guidelines

### Colors
- **Primary Color:** #e2854b (Orange)
- **Primary Dark:** #c56d38
- **Primary Light:** #f5a36b
- **Text Dark:** #2c3e50
- **Background Light:** #f8f9fa

### Typography
- **Headings:** Carter One (Google Fonts)
- **Body Text:** Source Serif 4 (Google Fonts)

## Technology Stack

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with animations and transitions
- **JavaScript (Vanilla)** - Interactive functionality
- **Google Fonts** - Carter One & Source Serif 4

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- Text editor (VS Code, Sublime Text, etc.) for modifications

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/techno-makeover-solutions.git
   ```

2. Navigate to the project directory:
   ```bash
   cd techno-makeover-solutions
   ```

3. Open the website:
   - Simply open `index.html` in your web browser
   - Or use a local server (recommended):
     ```bash
     # Using Python
     python -m http.server 8000

     # Using Node.js
     npx serve
     ```

4. Visit `http://localhost:8000` in your browser

## File Structure

```
techno-makeover-solutions/
│
├── index.html          # Main HTML file with embedded CSS and JS
├── README.md           # Project documentation
└── .gitignore         # Git ignore rules
```

## Customization

### Updating Content

All content is contained within `index.html`. To modify:

1. **Company Information:** Update text in respective section containers
2. **Colors:** Modify CSS variables in the `:root` selector
3. **Fonts:** Change Google Fonts import links and font-family properties
4. **Images:** Add images to an `images/` folder and update `src` attributes

### Contact Form Integration

The contact form currently shows an alert on submission. To integrate with a backend:

1. **Email Service:** Use services like Formspree, EmailJS, or Netlify Forms
2. **Backend API:** Connect to your own backend API
3. **Update JavaScript:** Modify the form submission handler in the `<script>` section

Example with Formspree:
```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

## Deployment

### GitHub Pages

1. Push your code to GitHub
2. Go to repository Settings > Pages
3. Select main branch as source
4. Your site will be available at `https://yourusername.github.io/techno-makeover-solutions/`

### Netlify

1. Sign up at [Netlify](https://www.netlify.com/)
2. Drag and drop your project folder
3. Your site will be live instantly

### Vercel

1. Install Vercel CLI: `npm i -g vercel`
2. Run `vercel` in your project directory
3. Follow the prompts

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- **Lightweight:** Single HTML file approach
- **Fast Loading:** Minimal external dependencies
- **Optimized Animations:** Hardware-accelerated CSS animations
- **Responsive Images:** Scalable vector graphics where possible

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is created for Techno Makeover Solutions. All rights reserved.

## Contact

**Techno Makeover Solutions**

- Email: solutionstechnomakeover@gmail.com
- Phone: +91 9876543210
- Website: [Coming Soon]

## Acknowledgments

- Google Fonts for Carter One and Source Serif 4 typefaces
- Design inspiration from modern web design trends
- Built with dedication to empowering Business Analysts

---

**Empowering Business Analysts since 2019**

Path to success starts here! 🚀
