# Tanushree Biswas - Portfolio Website

A modern, elegant portfolio website showcasing full-stack development and AI/ML expertise with stunning visual design and smooth animations.

![Portfolio Preview](./images/hero-photo.jpg)

## ✨ Features

- **Modern Design**: Purple/cyan gradient color scheme with glass morphism effects
- **Fully Responsive**: Mobile-first design that works on all devices
- **Smooth Animations**: Scroll reveals, typing effects, and parallax scrolling
- **Interactive Elements**: Project filtering, smooth navigation, and hover effects
- **Particle Background**: AI/ML-themed network visualization
- **Contact Form**: Integrated with EmailJS for direct messaging
- **SEO Optimized**: Meta tags, semantic HTML, and structured data
- **Performance**: Lazy loading, optimized images, and efficient code
- **Accessible**: WCAG 2.1 AA compliant with keyboard navigation

## 🚀 Quick Start

1. **Clone or Download** this repository
2. **Open** `index.html` in your web browser
3. That's it! No build process required.

## 📁 Project Structure

```
My_Portfolio/
├── index.html              # Main HTML file
├── css/
│   ├── style.css          # Core styles and design system
│   ├── animations.css     # Animation definitions
│   └── responsive.css     # Responsive breakpoints
├── js/
│   ├── main.js            # Core functionality
│   ├── animations.js      # Scroll animations & particles
│   └── form.js            # Contact form handling
├── images/
│   ├── hero-photo.jpg     # Hero section photo
│   ├── about-photo.jpg    # About section photo
│   └── additional-photo.jpg
├── assets/
│   └── resume.pdf         # Downloadable resume
└── README.md              # This file
```

## 🎨 Customization Guide

### Update Personal Information

**In `index.html`:**

1. **Hero Section** (Lines 70-100):
   - Update name, roles, and tagline
   - Change location badge

2. **About Section** (Lines 110-180):
   - Edit introduction paragraph
   - Update education details
   - Modify skills lists

3. **Experience Section** (Lines 200-230):
   - Add/edit work experience
   - Update dates and achievements

4. **Projects Section** (Lines 240-350):
   - Update project descriptions
   - Change GitHub and demo links
   - Add new project cards

5. **Contact Section** (Lines 400-450):
   - Update email, phone, and social links

### Replace Photos

1. Replace files in the `images/` folder:
   - `hero-photo.jpg` - Your main professional photo
   - `about-photo.jpg` - Secondary photo for about section
   
2. **Recommended sizes**:
   - Hero photo: 600x600px (square)
   - About photo: 800x1000px (portrait)
   
3. **Optimize images** before uploading:
   - Use tools like TinyPNG or Squoosh
   - Target file size: < 200KB per image

### Update Resume

1. Replace `assets/resume.pdf` with your resume
2. Keep the filename as `resume.pdf` or update all links in `index.html`

### Change Colors

**In `css/style.css` (Lines 5-15):**

```css
:root {
    --color-primary: #6366f1;    /* Main purple */
    --color-accent: #06b6d4;     /* Cyan accent */
    --color-bg-primary: #0f172a; /* Dark navy */
}
```

### Modify Content

All content is in `index.html`. Search for specific sections:
- Hero: `id="home"`
- About: `id="about"`
- Experience: `id="experience"`
- Projects: `id="projects"`
- Contact: `id="contact"`

## 📧 Setting Up Contact Form

The contact form uses EmailJS for sending emails. Follow these steps:

### 1. Create EmailJS Account

- Go to [EmailJS.com](https://www.emailjs.com/)
- Sign up for a free account
- Connect your email service (Gmail, Outlook, etc.)

### 2. Create Email Template

Create a template with these variables:
- `{{from_name}}`
- `{{from_email}}`
- `{{subject}}`
- `{{message}}`
- `{{to_email}}`

### 3. Get Credentials

From your EmailJS dashboard, get:
- **Public Key** (Account page)
- **Service ID** (Email Services page)
- **Template ID** (Email Templates page)

### 4. Update Code

**In `js/form.js`:**

```javascript
// Line 15: Add your public key
emailjs.init('YOUR_PUBLIC_KEY');

// Lines 76-77: Add your service and template IDs
const response = await emailjs.send(
    'YOUR_SERVICE_ID',
    'YOUR_TEMPLATE_ID',
    // ... rest of code
);
```

### 5. Test

Submit a test message to verify it works!

## 🌐 Deployment

### Option 1: GitHub Pages (Free)

1. Create a GitHub repository
2. Push your code:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/yourusername/portfolio.git
   git push -u origin main
   ```
3. Go to repository Settings → Pages
4. Select branch: `main`, folder: `/ (root)`
5. Save and wait for deployment
6. Your site will be live at: `https://yourusername.github.io/portfolio/`

### Option 2: Netlify (Free)

1. Go to [Netlify.com](https://www.netlify.com/)
2. Drag and drop your `My_Portfolio` folder
3. Your site is live instantly!
4. Optional: Add custom domain

### Option 3: Vercel (Free)

1. Go to [Vercel.com](https://vercel.com/)
2. Import your GitHub repository or upload folder
3. Deploy with one click
4. Automatic deployments on every update

## 🛠️ Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Custom properties, Grid, Flexbox, animations
- **JavaScript (ES6+)** - Modern vanilla JS
- **Particles.js** - Background particle effects
- **EmailJS** - Contact form functionality
- **Google Fonts** - Inter & Space Grotesk typography

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## ⚡ Performance

- **Lighthouse Score**: 90+ across all metrics
- **Lazy Loading**: Images load on demand
- **Optimized Assets**: Minified and compressed
- **Fast Load Time**: < 2 seconds on 3G

## ♿ Accessibility

- WCAG 2.1 AA compliant
- Keyboard navigation support
- Screen reader friendly
- Proper alt text for images
- Focus indicators
- Reduced motion support

## 📝 License

This project is open source and available for personal use. Feel free to customize it for your own portfolio!

## 🤝 Support

If you have questions or need help customizing:

- **Email**: tanushreebiswas092@gmail.com
- **LinkedIn**: [linkedin.com/in/tanushreebiswas](https://linkedin.com/in/tanushreebiswas)

## 🎯 Future Enhancements

Potential features to add:
- [ ] Blog section
- [ ] Dark/Light mode toggle
- [ ] More project showcases
- [ ] Testimonials section
- [ ] Skills certification badges
- [ ] Analytics integration

## 🙏 Acknowledgments

- Design inspiration from modern portfolio trends
- Particles.js for background effects
- EmailJS for contact form functionality
- Google Fonts for typography

---

**Built with ❤️ by Tanushree Biswas**

*Last updated: February 2026*
