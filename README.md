# Cozy Beans Coffee Landing Page                                                                                    │
│                                                                                                                      │
│  A modern, responsive landing page for a coffee shop built with **vanilla HTML/CSS/JS** and a simple                 │
│  **Node.js/Express** backend for handling contact and newsletter submissions.                                        │
│                                                                                                                      │
│  ## Project Overview                                                                                                 │
│                                                                                                                      │
│  - **Hero section** with a striking background image, shop name, tagline, and primary CTA.                           │
│  - **About** section sharing the shop's story and key values (ethical sourcing, artisan roasting, local ownership).  │
│  - **Menu/Products** grid showcasing coffee drinks and pastries with images, descriptions, and prices.               │
│  - **Testimonials** carousel of happy customers.                                                                     │
│  - **Location/Contact** section with address, hours, phone, email, an embedded map, and a contact form.              │
│  - **Footer** with social media links, a newsletter signup form, quick links, and copyright.                         │
│                                                                                                                      │
│  All pages are fully responsive, accessible, and follow modern web best practices.                                   │
│                                                                                                                      │
│  ## Technical Stack                                                                                                  │
│                                                                                                                      │
│  - **Frontend:** HTML5 (semantic), CSS3 (Custom Properties, Flexbox, Grid), vanilla JavaScript.                      │
│  - **Backend:** Node.js, Express (no database needed; submissions are logged to the console).                        │
│  - **Animations:** IntersectionObserver for fade-in/slide-up effects on scroll.                                      │
│  - **Performance:** Lazy-loading images, minified assets (CSS/JS files are already compact), and a lightweight       │
│  codebase.                                                                                                           │
│  - **Accessibility:** ARIA attributes, proper heading hierarchy, focus styling, and high contrast colors.            │
│                                                                                                                      │
│  ## Installation & Setup                                                                                             │
│                                                                                                                      │
│  1. **Clone the repository**                                                                                         │
│     ```bash                                                                                                          │
│     git clone https://github.com/yourusername/cozy-beans.git                                                         │
│     cd cozy-beans                                                                                                    │
│     ```                                                                                                              │
│                                                                                                                      │
│  2. **Install backend dependencies**                                                                                 │
│     ```bash                                                                                                          │
│     npm install                                                                                                      │
│     ```                                                                                                              │
│                                                                                                                      │
│  3. **Run the development server**                                                                                   │
│     ```bash                                                                                                          │
│     npm run dev   # uses nodemon, watches for changes                                                                │
│     ```                                                                                                              │
│                                                                                                                      │
│  4. **Open the site**                                                                                                │
│     - Navigate to `http://localhost:3000` in your browser.                                                           │
│     - The Express server will serve `public/index.html` and static assets.                                           │
│                                                                                                                      │
│  ### Running the frontend only                                                                                       │
│                                                                                                                      │
│  If you only want to view the page (e.g., for design review), you can open `public/index.html` in a browser; all     │
│  CSS and JS files are linked locally.                                                                                │
│                                                                                                                      │
│  ## Backend API                                                                                                      │
│                                                                                                                      │
│  - **POST /api/contact** – Receives JSON `{ name, email, message }`. Validates required fields and email format.     │
│  Returns a success or validation error.                                                                              │
│  - **POST /api/newsletter** – Receives JSON `{ email }`. Validates email format. Returns a success or error.         │
│                                                                                                                      │
│  Both endpoints log the submission to the console (in a production app you would save to a database or send an       │
│  email).                                                                                                             │
│                                                                                                                      │
│  ## Project Structure                                                                                                │
│                                                                                                                      │
│  ```                                                                                                                 │
│  coffee-shop-landing/                                                                                                │
│  │                                                                                                                   │
│  ├─ public/               # Frontend files                                                                           │
│  │  ├─ index.html                                                                                                    │
│  │  ├─ style.css                                                                                                     │
│  │  └─ script.js                                                                                                     │
│  │                                                                                                                   │
│  ├─ server.js             # Express backend                                                                          │
│  ├─ package.json                                                                                                     │
│  ├─ README.md                                                                                                        │
│  └─ TECHNICAL_BREAKDOWN.md                                                                                           │
│  ```                                                                                                                 │
│                                                                                                                      │
│  ## Performance & SEO Considerations                                                                                 │
│                                                                                                                      │
│  - **Responsive design** with breakpoints at 640px, 1024px, and 1280px using CSS media queries.                      │
│  - **Image optimization**: All product and testimonial images use `loading="lazy"` and are sized appropriately.      │
│  - **Semantic HTML5** elements provide clear page structure for screen readers and search engines.                   │
│  - **Meta tags** for viewport and description improve mobile usability and SEO.                                      │
│  - **No external fonts** beyond Google Fonts (pre-connected) to reduce latency.                                      │
│  - **CSS custom properties** allow easy theme changes and maintainability.                                           │
│  - **IntersectionObserver** only triggers animations when elements are visible, reducing unnecessary reflows.        │
│                                                                                                                      │
│  ## Accessibility Features                                                                                           │
│                                                                                                                      │
│  - **Color contrast** meets WCAG AA standards (warm browns vs. cream/gold).                                          │
│  - **Keyboard navigation**: Focus outlines are styled (`:focus-visible`), all interactive elements are reachable     │
│  via tab order.                                                                                                      │
│  - **ARIA labels** are used for decorative SVG icons (`aria-hidden="true"`) and for map iframe (`title`).            │
│  - **Form validation** provides user-friendly error messages via `aria-live` regions.                                │
│                                                                                                                      │
│  ## Animations                                                                                                       │
│                                                                                                                      │
│  Fade-in and slide-up effects are applied to sections as they enter the viewport. The CSS class                      │
│  `.animate-on-scroll` is toggled to `.visible` by a vanilla IntersectionObserver script.                             │
│                                                                                                                      │
│  ## Future Enhancements                                                                                              │
│                                                                                                                      │
│  - Add a **lightbox/gallery** for menu items.                                                                        │
│  - Store submissions in a **MongoDB or PostgreSQL** database for persistence.                                        │
│  - Implement **email notifications** via Nodemailer or SendGrid.                                                     │
│  - Add a **simple cart** or **online ordering** system.                                                              │
│  - Include **user-generated content** moderation for testimonials.                                                   │
│  - Optimize **bundle size** with CSS-nano/JS-minify if needed.                                                       │
│                                                                                                                      │
│  ## License                                                                                                          │
│                                                                                                                      │
│  MIT © 2023 Cozy Beans Coffee 