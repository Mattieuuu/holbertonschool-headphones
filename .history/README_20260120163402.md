# Headphones - Responsive Landing Page

A fully responsive headphones landing page built from scratch using only HTML5 and CSS3, without any external frameworks or libraries. This project demonstrates modern web development techniques and best practices.

## Key Technical Implementation

### 1. CSS Architecture & Variables

The project uses CSS custom properties for maintainability and consistency:

```css
:root {
    --color-primary: #FF6565;
    --color-white: #FFFFFF;
    --color-dark: #071629;
    --max-width: 1000px;
    --transition: all 0.3s ease;
}
```

This approach allows for:
- Easy theme modifications
- Consistent color usage across components
- Centralized spacing and sizing values
- Simple transition management

### 2. Responsive Design Strategy

**Mobile-First Breakpoint**: 480px
```css
@media (max-width: 480px) {
    /* Mobile styles */
}
```

The layout adapts from 4-column grid on desktop to single-column on mobile:
```css
.features-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);  /* Desktop */
}

@media (max-width: 480px) {
    .features-grid {
        grid-template-columns: 1fr;  /* Mobile */
    }
}
```

### 3. Pure CSS Hamburger Menu

No JavaScript required - using checkbox hack technique:

```html
<input type="checkbox" id="menu-toggle" class="menu-toggle">
<label for="menu-toggle" class="menu-icon">
    <span></span>
    <span></span>
    <span></span>
</label>
<ul class="nav-menu">...</ul>
```

```css
.menu-toggle:checked ~ .nav-menu {
    max-height: 300px;
}
```

This technique leverages:
- CSS sibling selector (`~`)
- `:checked` pseudo-class
- `max-height` transition for smooth animation

### 4. Pentagon Shapes with CSS

Created using `clip-path` without any images:

```css
.pentagon {
    width: 190px;
    height: 190px;
    background-color: var(--color-primary);
    clip-path: polygon(50% 0%, 100% 38%, 82% 100%, 18% 100%, 0% 38%);
}
```

Benefits:
- Scalable vector shape
- No external SVG files needed
- Easy color modification
- Better performance than images

### 5. Custom Icon Font Integration

Using `@font-face` for icon implementation:

```css
@font-face {
    font-family: 'holberton_school-icon';
    src: url('holberton_school-icon/fonts/holberton_school-icon.eot?sq4eq4');
    /* Multiple format fallbacks */
}

.holberton_school-icon-ic_sound:before {
    content: "\e90e";
}
```

Advantages:
- Infinitely scalable icons
- CSS color control
- Better than image sprites
- Font smoothing support

### 6. Background Image Overlays

Creating darkened backgrounds with pseudo-elements:

```css
.our-results::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background-color: rgba(0, 0, 0, 0.15);
    z-index: 0;
}
```

This technique:
- Maintains image flexibility
- Allows opacity control without affecting content
- No image editing required

### 7. Smooth Scroll Navigation

Enhanced UX with pure CSS:

```css
html {
    scroll-behavior: smooth;
}
```

Works with anchor links:
```html
<a href="#contact-us">contact us</a>
```

### 8. Form Input Styling & Validation

Custom input fields with animated focus states:

```css
.form-input {
    border: none;
    border-bottom: 1px solid var(--color-border);
    transition: var(--transition);
}

.form-input:focus {
    border-bottom-color: var(--color-primary);
    transform: translateY(-2px);
}
```

HTML5 validation attributes:
```html
<input type="email" required maxlength="100">
```

### 9. Reusable Component Pattern

Generic, reusable CSS classes:

```css
/* Generic section styling */
.section {
    padding: 100px 0;
}

.section-title {
    text-align: center;
    font-size: 32px;
}

/* Reusable grid component */
.features-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 60px;
}
```

Benefits:
- DRY principle (Don't Repeat Yourself)
- Easy to extend
- Consistent spacing
- Faster development

### 10. Interaction States

Hover and active states for better UX:

```css
a:hover,
a:active {
    color: var(--color-primary);
}

button:hover,
button:active {
    opacity: 0.9;
}
```

## Project Structure

```
holbertonschool-headphones/
├── 0-index.html / 0-styles.css    # Header/Hero section
├── 1-index.html / 1-styles.css    # + What we do section
├── 2-index.html / 2-styles.css    # + Our results section
├── 3-index.html / 3-styles.css    # + Contact form
├── 4-index.html / 4-styles.css    # + Footer (complete)
├── holberton_school-icon/         # Custom icon font
├── images/                        # Image assets
└── README.md
```

## Technical Specifications

- **Max Width**: 1000px (centered)
- **Mobile Breakpoint**: 480px
- **Primary Color**: #FF6565
- **No JavaScript**: Pure HTML/CSS implementation
- **No Frameworks**: Vanilla CSS only

## Browser Compatibility

- Modern browsers (Chrome, Firefox, Safari, Edge)
- CSS Grid support required
- Flexbox support required
- CSS Custom Properties support required

## Author

**Mattieuuu**
- GitHub: [@Mattieuuu](https://github.com/Mattieuuu)

## School

**Holberton School** - Full-Stack Software Engineering Program

---

*Project completed as part of the Holberton School curriculum - January 2026*
