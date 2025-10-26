# Rustic Retreat - Wedding Venue Website

A beautiful, responsive wedding venue website for Rustic Retreat, located near Lac La Nonne, Alberta (99km from Edmonton).

## Features

- **6 Pages**: Homepage, About, The Cabin, Wedding Décor House, Weddings, and Contact
- **Responsive Design**: Fully mobile-responsive for all devices
- **SEO Optimized**: Meta tags and semantic HTML structure
- **Custom Styling**: Rustic elegance with forest green (#2d5016) and gold (#c9a96e) color scheme
- **Google Fonts**: Playfair Display (headings) and Lato (body text)
- **Interactive Elements**: Mobile menu, smooth scrolling, form validation

## File Structure

```
RusticRetreat/
├── index.html          # Homepage
├── about.html          # About page
├── cabin.html          # The Cabin page
├── decor.html          # Wedding Décor House page
├── weddings.html       # Weddings & Packages page
├── contact.html        # Contact page with form
├── css/
│   └── style.css       # Main stylesheet
├── js/
│   └── script.js       # JavaScript for interactivity
├── images/             # Image folder (add your photos here)
└── README.md           # This file
```

## Setup Instructions

### 1. Add Your Images

Place your 13 wedding photos in the `images/` folder. Update the following image references in the HTML files:

**Homepage (index.html):**
- `images/hero.jpg` - Main hero background
- `images/venue-1.jpg` - About preview section

**About Page (about.html):**
- `images/about-hero.jpg` - Page hero background
- `images/venue-2.jpg` - About content
- `images/venue-3.jpg` - Philosophy section
- `images/venue-4.jpg` - Property section

**Cabin Page (cabin.html):**
- `images/cabin-hero.jpg` - Page hero background
- `images/cabin-1.jpg` to `cabin-6.jpg` - Cabin gallery
- `images/camping.jpg` - Tent/RV sites

**Décor House Page (decor.html):**
- `images/decor-hero.jpg` - Page hero background
- `images/decor-1.jpg` to `decor-5.jpg` - Décor house images
- `images/decor-storage.jpg`, `decor-setup.jpg`, `decor-details.jpg` - Gallery

**Weddings Page (weddings.html):**
- `images/wedding-hero.jpg` - Page hero background
- `images/venue-5.jpg` - Booking info section

**Contact Page (contact.html):**
- `images/contact-hero.jpg` - Page hero background

### 2. Set Up Contact Form

The contact form uses Formspree for handling submissions. To activate it:

1. Go to [Formspree.io](https://formspree.io/) and create a free account
2. Create a new form and get your form ID
3. In `contact.html`, replace `YOUR_FORM_ID` on line 88:
   ```html
   <form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
   ```
4. Alternatively, you can change the form action to `mailto:rusticretreatalberta@gmail.com` for basic email submissions

### 3. Customize Content

All content can be edited directly in the HTML files:
- Contact information is in `contact.html`
- Package pricing is in `weddings.html` and `index.html`
- Social media links are in all page footers

### 4. Deploy Your Website

**Option 1: GitHub Pages (Free)**
1. Push this repository to GitHub
2. Go to Settings > Pages
3. Select your branch and save
4. Your site will be live at `https://yourusername.github.io/RusticRetreat`

**Option 2: Netlify (Free)**
1. Create a Netlify account
2. Drag and drop this folder to Netlify
3. Your site will be live instantly with a custom URL

**Option 3: Traditional Web Hosting**
1. Upload all files via FTP to your web host
2. Ensure file structure is maintained
3. Set `index.html` as your homepage

## Colors Used

- Forest Green: `#2d5016`
- Gold: `#c9a96e`
- White: `#ffffff`
- Cream: `#faf8f5`
- Dark Text: `#333333`
- Light Text: `#666666`

## Fonts

- Headings: [Playfair Display](https://fonts.google.com/specimen/Playfair+Display)
- Body: [Lato](https://fonts.google.com/specimen/Lato)

Both fonts are loaded via Google Fonts CDN.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## SEO Features

- Semantic HTML5 structure
- Meta descriptions on all pages
- Open Graph tags for social sharing
- Descriptive alt text for images (add when you upload images)
- Clean URL structure

## Future Enhancements

Consider adding:
- Image lightbox gallery
- Booking calendar integration
- Testimonials section
- Blog for wedding tips
- Virtual tour or 360° photos
- Instagram feed integration

## Contact Information

**Rustic Retreat**
- Email: rusticretreatalberta@gmail.com
- Phone: (780) 210-6252
- Instagram: @rustic.retreat.alberta
- Facebook: [Rustic Retreat Alberta](https://www.facebook.com/share/1ZvcmFLDSr/)
- Location: 99km from Edmonton, near Lac La Nonne, Alberta

## License

This website is proprietary to Rustic Retreat.

---

Built with care for Rustic Retreat - Where Weekends Become Celebrations
