# Learnify — Online Learning Platform (Web Dev I Lab Assignment 5)

## Project Theme
**Learnify** is a responsive, static Online Learning Platform landing page built with semantic **HTML5** and modern **CSS3** (without JavaScript). It showcases course discovery, category browsing, learner testimonials, flexible pricing plans, and an inquiry form.

---

## Sections Implemented
- **Header & Navigation:** Sticky Flexbox navbar with brand logo (`Learnify`), search bar, internal section links, Login/Sign Up buttons, and an accessible `"Skip to main content"` link.
- **Hero / Banner:** Full-width gradient banner with headline, tagline, course search form, and a CSS `@keyframes fadeInUp` entrance animation.
- **Popular Categories:** 8-card responsive CSS Grid covering Development, Design, Business, Languages, Academics, Music, Lifestyle, and Science.
- **Featured Courses:** Visual filter controls (`Level`, `Price`, `Certificate`) paired with a 3-column CSS Grid of course cards with ratings, pricing, and hover elevation effects.
- **Testimonials:** 3-column grid highlighting feedback from students and professionals.
- **Pricing Plans:** 3-tier comparison cards (`Basic`, `Pro Learner` highlighted as Most Popular, and `Team`).
- **Contact / Inquiry Section:** Two-column layout with contact details and a validated inquiry form using accessible `<label>` elements.
- **Footer:** Flexbox footer with brand summary, quick navigation links, inline SVG social icons (GitHub & LinkedIn), and copyright notice.

---

## Layout Techniques & Responsive Breakpoints
- **CSS Variables (`:root`):** Centralized tokens for colors, typography (`Inter`), spacing, border radii, shadows, and smooth transitions (`all 0.25s ease`).
- **CSS Flexbox:** Used for header alignment, navigation links, hero search bar, course filter controls, and footer layout.
- **CSS Grid:** Used for the categories grid, featured courses grid, testimonials grid, pricing cards, and contact section.
- **Responsive Breakpoints:**
  - **Desktop (`> 1024px`):** 4-column categories grid, 3-column course/testimonial/pricing grids, and 2-column contact layout.
  - **Tablet / Small Laptop (`<= 1024px`):** 3-column categories grid and 2-column course/testimonial/pricing grids.
  - **Tablet & Mobile (`<= 768px`):** Stacked header/navigation and single-column (`1fr`) content grids.
  - **Small Mobile (`<= 480px`):** Adjusted base font size (`15px`), stacked hero search form, and vertical footer layout.

---

## How to Run & View
1. **Run Locally:**
   - Clone or download this repository:
     ```bash
     git clone [https://github.com/parammaan0511-web/capstone-Param-Maan-lab5.git](https://github.com/parammaan0511-web/capstone-Param-Maan-lab5.git)
     ```
   - Open `index.html` in any modern web browser (Chrome, Edge, Firefox).
2. **Live Demo (GitHub Pages):**
   - `https://parammaan0511-web.github.io/capstone-Param-Maan-lab5/`

---

## Author
- **Name:** Param Maan
- **Course:** B.Tech CSE (AI & ML) — Web Dev I Lab Assignment 5
