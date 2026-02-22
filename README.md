# Subashini's Portfolio Website

A modern, responsive personal portfolio website for Periyasamy Subashini - Geography Graduate specializing in GIS and Spatial Data Analysis.

## Features

- ✨ **Animated Particle Background** - Dynamic particle system with connecting lines
- 🎨 **Modern Design** - Blue, teal, and white color palette with glassmorphism effects
- 📱 **Fully Responsive** - Mobile-first design that works on all devices
- 🎭 **Smooth Animations** - Scroll-triggered animations and transitions
- 📝 **Contact Form** - JavaScript validation for user input
- 🚀 **Fast & Lightweight** - No frameworks, pure HTML/CSS/JavaScript

## Sections

1. **Home** - Hero section with animated background and call-to-action buttons
2. **About Me** - Professional summary and highlights
3. **Education** - Timeline-based education history
4. **Skills** - Technical and professional skills with animated progress bars
5. **Experience** - Internship at Disaster Management Centre
6. **Projects** - Portfolio projects with modal popups
7. **Languages** - Language proficiency indicators
8. **Contact** - Contact form and information

## How to Run Locally

### Option 1: Direct File Opening
1. Navigate to the project folder: `C:\Users\mhamj\Desktop\Suba_portfolio`
2. Double-click on `index.html` to open it in your default browser

### Option 2: Using a Local Server (Recommended)
If you have Python installed:

```bash
# Navigate to the project directory
cd C:\Users\mhamj\Desktop\Suba_portfolio

# For Python 3.x
python -m http.server 8000

# Then open your browser and go to:
# http://localhost:8000
```

If you have Node.js installed:

```bash
# Install live-server globally (one time only)
npm install -g live-server

# Navigate to the project directory
cd C:\Users\mhamj\Desktop\Suba_portfolio

# Run live-server
live-server
```

### Option 3: Using VS Code Live Server
1. Open the project folder in Visual Studio Code
2. Install the "Live Server" extension
3. Right-click on `index.html` and select "Open with Live Server"

## File Structure

```
Suba_portfolio/
│
├── index.html          # Main HTML file with semantic structure
├── style.css           # Complete styling with animations
├── script.js           # JavaScript for interactivity
└── README.md           # This file
```

## Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with animations, gradients, and transitions
- **JavaScript (ES6+)** - Canvas animations, form validation, scroll effects

## Browser Compatibility

Works on all modern browsers:
- Chrome (recommended)
- Firefox
- Safari
- Edge

## Customization

### Colors
Edit the CSS variables in `style.css`:
```css
:root {
    --primary-color: #0891b2;
    --secondary-color: #06b6d4;
    --accent-color: #22d3ee;
}
```

### Content
Update the content directly in `index.html` to personalize:
- Name and title in the hero section
- About me text
- Education details
- Skills and percentages
- Experience information
- Project descriptions
- Contact information

### Background Animation
Adjust particle count and behavior in `script.js`:
```javascript
const numberOfParticles = 100; // Change particle count
```

## Performance

- Lightweight: ~50KB total (HTML + CSS + JS)
- No external dependencies
- Optimized animations using CSS transforms
- Efficient canvas rendering

## Contact

For any questions or modifications, contact:
- **Email**: psubashini265@gmail.com
- **Phone**: 077 480 8401
- **Location**: Nuwara Eliya, Sri Lanka

---

**© 2026 Periyasamy Subashini. All rights reserved.**
