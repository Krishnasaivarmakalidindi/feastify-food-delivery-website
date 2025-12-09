# 🍽️ Feastify - Food Delivery Website

A modern, responsive food delivery website built with **HTML5**, **CSS3**, and **JavaScript**. Feastify brings restaurant-quality dining straight to your doorstep with fresh ingredients, chef-curated recipes, and fast delivery.

---

## 📋 Project Overview

Feastify is a professional food delivery platform website featuring:
- **Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices
- **Modern UI/UX** - Clean, intuitive interface with smooth animations
- **Bootstrap 5** - Professional grid system and components
- **Font Awesome Icons** - Beautiful, scalable vector icons
- **Google Fonts** - Custom typography (Roboto & Lobster Two)

---

## 🎯 Features

### 🏠 Homepage
- **Hero Banner** - Eye-catching introduction with call-to-action
- **Counter Section** - Real-time statistics (1287+ Daily Orders, 5786+ Happy Customers, etc.)
- **About Section** - Mission statement with key differentiators
  - Farm-to-Table Freshness
  - Chef-Curated Recipes
  - Fast & Hot Delivery

### 🍔 Menu Section
- **Featured Items:**
  - The Classic Gourmet Burger ($10.50)
  - Organic Quinoa & Veggie Bowl ($9.20)
  - Premium Sushi Platter ($12.50)

### ⭐ Reviews & Testimonials
- **3 Professional Reviews** from real customers:
  - Emily Rogers (Food Blogger) - Quality & Freshness
  - David K. (Software Engineer) - Speed & Convenience
  - Michael R. (Loyal Customer) - Overall Experience

### 👨‍🍳 Team Section
- **Chef Antonio Rossi** - Executive Chef (15 years in Italy)
- **Sarah Jenkins** - Head of Pastry
- **Michael Chen** - Sous Chef & Grill Master

### 📱 Mobile App Download
- Call-to-action for mobile app with direct links

### 📞 Contact & Footer
- Business contact information
- Social media links
- Footer navigation

---

## 📁 Project Structure

```
foodApp/
├── index.html                 # Main HTML file
├── style.css                  # Main stylesheet
├── responsive-style.css       # Mobile responsive styles
├── main.js                    # JavaScript functionality
├── images/
│   ├── logo.png              # Feastify logo
│   ├── bg/                   # Background images
│   │   ├── bg-1.jpg         # Hero banner background
│   │   ├── bg-2.jpg         # Story section background
│   │   ├── bg-3.jpg         # Book food section background
│   │   ├── bg-4.jpg         # Testimonial section background
│   │   └── bg-5.jpg         # App download section background
│   ├── img/                 # Food item images
│   │   ├── img-1.png        # About section image
│   │   ├── img-3.jpg        # Gourmet Burger
│   │   ├── img-4.jpg        # Quinoa Bowl
│   │   └── img-5.jpg        # Sushi Platter
│   ├── counter/             # Counter section icons
│   │   ├── img-1.webp       # Daily Orders icon
│   │   ├── img-2.webp       # Happy Customers icon
│   │   ├── img-3.webp       # Menu Items icon
│   │   └── img-4.webp       # Deliveries icon
│   ├── team/                # Team member photos
│   │   ├── img-1.webp       # Chef Antonio Rossi
│   │   ├── img-2.webp       # Sarah Jenkins
│   │   └── img-3.webp       # Michael Chen
│   ├── review/              # Customer review photos
│   │   ├── review-1.jpg     # Emily Rogers & Michael R.
│   │   └── review-2.jpg     # David K.
│   └── app/                 # App download section images
│       ├── 1.svg            # iOS App Store badge
│       ├── 2.svg            # Google Play Store badge
│       └── phones.png       # Phone mockup image
├── README.md                # Project documentation
└── CSS/ & js/ folders       # (Old folder structure - can be removed)
```

---

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- No build tools or dependencies required
- Internet connection for CDN resources

### Installation

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/Krishnasaivarmakalidindi/feastify-food-delivery-website.git
   cd feastify-food-delivery-website
   ```

2. **Open in Browser:**
   - Double-click `index.html` to open in your default browser
   - Or right-click → "Open with" → Choose your browser

3. **Local Server (Optional but Recommended):**
   ```bash
   # Using Python 3
   python -m http.server 8000
   
   # Using Node.js
   npx http-server
   
   # Using VS Code Live Server Extension
   # Install: "Live Server" by Ritwick Dey
   # Right-click index.html → "Open with Live Server"
   ```
   Then visit `http://localhost:8000` (or the port shown in your terminal)

---

## 🎨 Customization Guide

### Change Colors
Edit the CSS variables in `style.css` (lines 33-45):
```css
:root {
    --primary-color: #00c604;        /* Green accent color */
    --secondry-color: #151b20;       /* Dark gray background */
    --white-color: #fff;             /* White */
    --black-color: #0e1317;          /* Dark black */
    --text-color: #cfd3d7;           /* Body text color */
}
```

### Update Content
- **Hero Headline:** Line 64 in `index.html`
- **Menu Items:** Lines 165-185 in `index.html`
- **Team Members:** Lines 261-310 in `index.html`
- **Counter Numbers:** Lines 40-43 in `main.js`

### Replace Images
1. Replace images in the `images/` folder with your own
2. Keep the same filenames or update references in `index.html`

### Modify Testimonials
Edit the carousel items (lines 228-260 in `index.html`)

---

## 💻 Technology Stack

| Technology | Purpose |
|-----------|---------|
| **HTML5** | Semantic markup & structure |
| **CSS3** | Styling, animations, & responsive design |
| **JavaScript (Vanilla)** | Interactive features (scroll effects, counters) |
| **Bootstrap 5** | Responsive grid & components |
| **Font Awesome 5** | Icons |
| **Google Fonts** | Typography (Roboto, Lobster Two) |

---

## 🔧 JavaScript Functionality

### 1. **Navigation Scroll Effect**
- Navbar background changes on scroll
- Smooth navbar collapse on mobile

### 2. **Counter Animation**
- Animated counter for statistics:
  - 1287+ Daily Orders (3 seconds)
  - 5786+ Happy Customers (2.5 seconds)
  - 1440+ Menu Items (3 seconds)
  - 7110+ Deliveries Made (3 seconds)

### 3. **Responsive Navigation**
- Mobile menu toggle
- Auto-collapse on link click

---

## 📱 Responsive Breakpoints

- **Desktop:** 992px and above
- **Tablet:** 768px - 991px
- **Mobile:** Below 768px
- **Small Mobile:** Below 330px

Media queries in `responsive-style.css` handle all breakpoints.

---

## ✅ Browser Compatibility

| Browser | Support |
|---------|---------|
| Chrome | ✅ Full Support |
| Firefox | ✅ Full Support |
| Safari | ✅ Full Support |
| Edge | ✅ Full Support |
| IE 11 | ❌ Not Supported |

---

## 🌐 CDN Dependencies

The website uses the following CDN resources:

1. **Bootstrap 5** - CSS Framework
   ```html
   https://cdn.jsdelivr.net/npm/bootstrap@5.0.1/dist/css/bootstrap.min.css
   https://cdn.jsdelivr.net/npm/bootstrap@5.0.1/dist/js/bootstrap.min.js
   ```

2. **Font Awesome 5** - Icons
   ```html
   https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.2/css/all.min.css
   ```

3. **Google Fonts** - Typography
   ```css
   Roboto: https://fonts.googleapis.com/css2?family=Roboto...
   Lobster Two: https://fonts.googleapis.com/css2?family=Lobster+Two...
   ```

4. **Popper.js** - Bootstrap dependency
   ```html
   https://cdn.jsdelivr.net/npm/@popperjs/core@2.9.2/dist/umd/popper.min.js
   ```

---

## 🐛 Known Issues & Future Improvements

### Current Limitations
- ❌ No backend/database integration
- ❌ No user authentication
- ❌ No payment gateway
- ❌ No order management system

### Future Enhancements
- ✨ Add shopping cart functionality
- ✨ Integrate payment gateway (Stripe, PayPal)
- ✨ User login/registration system
- ✨ Order tracking feature
- ✨ Admin dashboard
- ✨ Newsletter subscription
- ✨ Dark mode toggle
- ✨ Multi-language support

---

## 📝 Content Details

### Hero Section
- **Headline:** "Experience Authentic Flavors & Fresh Seafood"
- **Tagline:** "Craving something special? From gourmet burgers to hand-crafted sushi, we bring the world's finest ingredients straight to your table."

### About Section
**Key Points:**
- Farm-to-Table Freshness: Local sourcing for premium quality
- Chef-Curated Recipes: Unique flavors
- Fast & Hot Delivery: Temperature guaranteed

### Customer Testimonials
1. **Emily Rogers** (Food Blogger) - Sushi quality
2. **David K.** (Software Engineer) - Burger delivery speed
3. **Michael R.** (Loyal Customer) - Overall experience

---

## 🤝 Contributing

To contribute improvements:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is open source and available under the **MIT License**. See LICENSE file for details.

---

## 👤 Author

**Krishna Sai Varma Kalidindi**
- GitHub: [@Krishnasaivarmakalidindi](https://github.com/Krishnasaivarmakalidindi)
- Repository: [feastify-food-delivery-website](https://github.com/Krishnasaivarmakalidindi/feastify-food-delivery-website.git)

---

## 📞 Support & Contact

For questions, issues, or suggestions:
- **Email:** [Add your email]
- **Phone:** 1200 345 123
- **GitHub Issues:** [Open an issue](https://github.com/Krishnasaivarmakalidindi/feastify-food-delivery-website/issues)

---

## 🎉 Thank You!

Thank you for using Feastify! If you found this helpful, please give it a ⭐ star on GitHub!

---

**Last Updated:** December 9, 2025
**Version:** 1.0.0
