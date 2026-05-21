# CSS Layout Basics — Fixed Header + Scrollable Content

A single-page website built for the **CSS Layout Basics** assignment.  
It demonstrates `display`, `position`, `z-index`, and `overflow` using HTML and CSS only.

---

## Screenshots

### Home
![Home section](images/Home.png)

### Features
![Features section](images/Features.png)

### Reviews
![Reviews section](images/Reviews.png)

---

## What This Project Covers

### 1. display

| Value | Where Used | Behaviour |
|---|---|---|
| `block` | `img`, `section`, `h1`, `p` | Full width, forces a new line |
| `inline-block` | `.btn`, `.hero-badge`, `.stack-pill` | Sits inline but accepts padding, width, height |
| `flex` | `header`, `nav`, `.hero`, `.review-container`, `.hero-stats` | Arranges children in a row or column |
| `grid` | `.features-grid`, `.gallery-grid` | Two-dimensional column/row layout |

```css
/* block — default for div, p, h1 */
img { display: block; }

/* inline-block — button sits in text flow but accepts padding */
.btn { display: inline-block; padding: 13px 28px; }

/* flex — header lays out logo and nav in a row */
header { display: flex; justify-content: space-between; align-items: center; }

/* grid — features cards fill columns automatically */
.features-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); }
```

---

### 2. position

| Value | Where Used | Effect |
|---|---|---|
| `fixed` | `header` | Stays at the top of the viewport on scroll |
| `relative` | `.hero-image`, `.feature-box`, `nav a` | Creates a positioning context for absolute children |
| `absolute` | `.floating-card`, `nav a::after`, `.feature-box::before` | Placed relative to nearest positioned ancestor |

```css
/* fixed — header stays visible while page scrolls */
header {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 1000;
}

/* relative — hero-image is the anchor for the floating card */
.hero-image { position: relative; }

/* absolute — floating card placed over the hero image */
.floating-card {
  position: absolute;
  bottom: -25px;
  left: -25px;
}

/* absolute — underline animation on nav links */
nav a::after {
  position: absolute;
  left: 0;
  bottom: -6px;
  width: 0%;
  height: 2px;
}
```

---

### 3. z-index

Controls which element appears on top when elements overlap.  
Only works on elements that have a `position` other than `static`.

```css
/* header sits above all page content */
header { z-index: 1000; }

/* floating card sits above the hero image */
.floating-card { z-index: 10; }
```

---

### 4. overflow

| Value | Where Used | Effect |
|---|---|---|
| `hidden` | `body`, `.feature-box` | Clips content that spills outside the container |
| `auto` | `.review-container` | Shows a horizontal scrollbar when cards overflow |

```css
/* hidden — prevents horizontal scroll caused by absolute elements */
body { overflow-x: hidden; }

/* hidden — clips the ::before top bar at the card's border-radius */
.feature-box { overflow: hidden; }

/* auto — review cards scroll sideways when they exceed the row width */
.review-container { overflow-x: auto; }
```

---

### 5. Responsive Design

```css
/* Tablet — below 900px */
@media (max-width: 900px) {
  header { flex-direction: column; }
  .hero  { flex-direction: column; padding-top: 100px; }
}

/* Mobile — below 600px */
@media (max-width: 600px) {
  .hero-text h1       { font-size: 34px; }
  .features-grid      { grid-template-columns: 1fr; }
  .gallery-grid       { grid-template-columns: 1fr; }
}
```

---

### 6. Other Techniques Used

```css
/* Smooth scroll to anchor links */
html { scroll-behavior: smooth; }

/* Offset scroll target below fixed header */
section { scroll-margin-top: 100px; }

/* Frosted glass header */
header { backdrop-filter: blur(10px); background: rgba(15,23,42,0.9); }

/* Hover lift animation */
.btn:hover         { transform: translateY(-5px); }
.feature-box:hover { transform: translateY(-10px); }
.gallery-grid img:hover { transform: scale(1.04); }
```

---

## File Structure

```
CSS-Layout/
├── images/
│   ├── Home.png
│   ├── Features.png
│   └── Reviews.png
├── index.html
└── README.md
```

---

## How to Run

```bash
# double-click index.html in your file explorer

# or from terminal:
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

---

## Key Learning Points

- `position: fixed` removes an element from normal flow and pins it to the viewport
- `position: relative` keeps the element in flow AND creates a context for `absolute` children
- `position: absolute` is placed relative to the nearest ancestor that has a non-static position
- `z-index` only works on positioned elements (`relative`, `absolute`, `fixed`, `sticky`)
- `overflow: hidden` clips content AND ensures `border-radius` clips child elements correctly
- `overflow-x: auto` adds a scrollbar only when content actually overflows
- `display: inline-block` is the go-to for buttons — inline position but block-style sizing

---

## Author

**Satyam Tripathi**  
🐙 [github.com/Sktripathii](https://github.com/Sktripathii)