# Dr. Mohasina's Homeopathy Clinic - Website

A single-page static website for Dr. Mohasina's Homeopathy Clinic built with HTML, CSS, and JavaScript.

## Features

- **Single Page Design**: All content on one page with smooth scrolling navigation
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Modern UI**: Clean and professional design with smooth animations
- **Sections Included**: 
  - Hero section with welcome message
  - Features section highlighting clinic benefits
  - About section with clinic information and mission
  - Team section
  - Services section with detailed treatment information
  - Consultation process
  - Contact section with contact form and information
  - Map section (placeholder for Google Maps)
- **Interactive Elements**: 
  - Mobile-friendly navigation menu
  - Smooth scrolling to sections
  - Form validation
  - Scroll-to-top button
  - Active navigation highlighting on scroll

## File Structure

```
hospital-website/
├── index.html          # Single page website
├── styles.css          # Main stylesheet
├── script.js           # JavaScript functionality
├── logo.jpeg          # Clinic logo
└── README.md          # This file
```

## Customization

### Update Contact Information

Edit the contact information in `index.html`:
- Address in the contact section
- Phone numbers
- Email addresses
- Working hours

### Update Clinic Address

Replace "Your Address Here" and "Your Clinic Address Here" with your actual address in the contact section.

### Update Phone Numbers

Replace "+91 XXXXX XXXXX" with your actual phone numbers.

### Update Email Addresses

Replace "info@mohasinaclinic.com" with your actual email addresses.

### Add Google Maps

In the map section of `index.html`, replace the map placeholder with your Google Maps embed code:

```html
<iframe 
    src="YOUR_GOOGLE_MAPS_EMBED_URL"
    width="100%" 
    height="400" 
    style="border:0;" 
    allowfullscreen="" 
    loading="lazy">
</iframe>
```

### Update Colors

Modify the CSS variables in `styles.css`:

```css
:root {
    --primary-color: #2c5f8d;    /* Main brand color */
    --secondary-color: #4a90a4;  /* Secondary color */
    --accent-color: #6ab04c;      /* Accent/highlight color */
}
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Deployment

You can deploy this website to:
- GitHub Pages
- Netlify
- Vercel
- Any static hosting service

Simply upload all files to your hosting provider.

## License

© 2024 Dr. Mohasina's Homeopathy Clinic. All rights reserved.
