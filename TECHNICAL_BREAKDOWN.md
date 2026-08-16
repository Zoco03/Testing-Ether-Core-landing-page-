 # Technical Breakdown                                                                                               │
│                                                                                                                      │
│  ## Overview                                                                                                         │
│  This project delivers a production-ready landing page for a coffee shop, combining a polished frontend with a       │
│  lightweight backend. The goal was to create a visually appealing, accessible, and performant web experience         │
│  without relying on external frameworks.                                                                             │
│                                                                                                                      │
│  ## Architecture Decisions                                                                                           │
│                                                                                                                      │
│  ### Frontend                                                                                                        │
│  - **Vanilla HTML/CSS/JS**: Keeps the project lightweight, avoids framework overhead, and gives full control over    │
│  performance optimizations.                                                                                          │
│  - **Semantic HTML5**: Sections like `<header>`, `<main>`, `<footer>`, and `<article>` improve accessibility and     │
│  SEO.                                                                                                                │
│  - **CSS Custom Properties**: Centralize the coffee-themed color palette (`--primary-brown`, `--secondary-cream`,    │
│  `--accent-gold`). Allows easy theme updates.                                                                        │
│  - **Responsive Design**: Mobile-first approach with breakpoints at `640px`, `1024px`, and `1280px`. Flexbox and     │
│  CSS Grid handle layout fluidly.                                                                                     │
│  - **IntersectionObserver**: Powers scroll-based animations (`fade-in`, `slide-up`) without using JavaScript timers  │
│  or `setTimeout`.                                                                                                    │
│  - **Lazy Loading**: All images have `loading="lazy"` attribute, reducing initial load time.                         │
│  - **Accessibility**: Proper heading hierarchy (`h1` → `h2` → `h3`), ARIA labels for decorative SVGs, focus styles,  │
│  and live regions for form feedback.                                                                                 │
│                                                                                                                      │
│  ### Backend                                                                                                         │
│  - **Express.js**: Minimal, focused server that serves static assets and provides two simple API endpoints.          │
│  - **JSON Body Parsing**: `express.json()` handles form data without extra middleware.                               │
│  - **Validation**: Simple regex for email format and required-field checks on both client and server sides.          │
│  - **Logging**: Submissions are printed to the console (ideal for demonstration; would be replaced with a database   │
│  or email service in production).                                                                                    │
│                                                                                                                      │
│  ## Frontend Implementation Details                                                                                  │
│                                                                                                                      │
│  ### HTML Structure                                                                                                  │
│  - **Hero**: Background image (`<div class="hero__bg">`), shop name (`<h1>`), tagline (`<p>`), and CTA (`<a          │
│  href="#menu">`).                                                                                                    │
│  - **About**: Story paragraph and three value boxes (`.feature`). Each box includes an inline SVG icon               │
│  (`aria-hidden="true"`).                                                                                             │
│  - **Menu**: Grid of `.menu-item` articles. Each item contains a `<picture>` with a `loading="lazy"` image,          │
│  description, and price.                                                                                             │
│  - **Testimonials**: Flex container with three `.testimonial` cards. Stars are represented using Unicode for         │
│  simplicity.                                                                                                         │
│  - **Contact**: Two-column layout (`.contact__info` & `.contact__form`). Form fields include real-time error         │
│  messages via `.error_msg` spans.                                                                                    │
│  - **Footer**: Contains branding, quick links, social icons (SVGs with `aria-label`), and a newsletter signup form.  │
│                                                                                                                      │
│  ### CSS Design                                                                                                      │
│  - **Palette**: Warm browns, cream backgrounds, gold accents for highlights.                                         │
│  - **Typography**: `Montserrat` for headings, `Open Sans` for body copy (Google Fonts, pre-connected).               │
│  - **Components**:                                                                                                   │
│    - `.btn`: Primary button with hover transition.                                                                   │
│    - `.menu-item`, `.testimonial`, `.feature`: Card-like styling with shadows and border radius.                     │
│    - `.animate-on-scroll`: Initial `opacity: 0`, `transform: translateY(20px)`. Becomes `opacity: 1` and             │
│  `transform: translateY(0)` when `.visible` is added.                                                                │
│  - **Responsive tweaks**:                                                                                            │
│    - Mobile: Single column menus, stacked contact sections.                                                          │
│    - Tablet (`>=640px`): Two-column menu grid, horizontal feature layout.                                            │
│    - Desktop (`>=1024px`): Three-column menu, wider contact layout.                                                  │
│                                                                                                                      │
│  ### JavaScript Interactions                                                                                         │
│  - **Smooth scrolling**: All internal anchor links (`a[href^="#"]`) smoothly scroll to the target section.           │
│  - **IntersectionObserver**: Observes elements with `.animate-on-scroll`. Once visible, the `.visible` class is      │
│  toggled, triggering CSS transitions.                                                                                │
│  - **Form handling**:                                                                                                │
│    - **Contact form**: Prevents default submission, validates fields client-side, sends data to `/api/contact` via   │
│  `fetch`, and displays server response.                                                                              │
│    - **Newsletter form**: Similar flow for `/api/newsletter`.                                                        │
│  - **Error handling**: Simple console logs and user-friendly messages in `.form_status` areas.                       │
│                                                                                                                      │
│  ## Backend Implementation Details                                                                                   │
│                                                                                                                      │
│  ### Server Setup                                                                                                    │
│  - `express` creates the app, serving static files from the `public` directory.                                      │
│  - `express.json()` parses incoming JSON payloads.                                                                   │
│  - The server runs on `PORT` environment variable or `3000`.                                                         │
│                                                                                                                      │
│  ### Routes                                                                                                          │
│  - **POST /api/contact**: Validates `name`, `email`, `message`. Returns `400` on validation failure, otherwise logs  │
│  and returns a success message.                                                                                      │
│  - **POST /api/newsletter**: Validates `email`. Returns `400` on failure, otherwise logs and returns a success       │
│  message.                                                                                                            │
│                                                                                                                      │
│  ### Validation & Security (basic)                                                                                   │
│  - **Required fields**: Checked on both client and server.                                                           │
│  - **Email regex**: Simple pattern to ensure basic email format.                                                     │
│  - **Logging**: Submissions are printed to the console for demonstration. In production, you would store these       │
│  securely (e.g., database) and optionally send notifications.                                                        │
│                                                                                                                      │
│  ## Performance & SEO Considerations                                                                                 │
│                                                                                                                      │
│  1. **Mobile-first CSS**: Only necessary styles are loaded first; additional styles are added via media queries.     │
│  2. **Image optimization**: All product and testimonial images use `loading="lazy"` and are sized with               │
│  `srcset`-like URLs (Unsplash). In a production build, you would compress and possibly use WebP.                     │
│  3. **Inline critical CSS**: Not done here for simplicity; could be extracted using a build tool.                    │
│  4. **No external scripts**: All JavaScript is internal, reducing dependency chain.                                  │
│  5. **Meta tags**: Viewport and description meta tags improve mobile usability and SEO.                              │
│  6. **Accessibility**: Proper ARIA attributes and keyboard navigation ensure screen readers can interpret the page.  │
│                                                                                                                      │
│  ## Deployment & Setup Instructions (expanded)                                                                       │
│                                                                                                                      │
│  1. **Clone / download** the repository.                                                                             │
│  2. **Navigate to the root folder** and run `npm install` to fetch Express and Nodemon.                              │
│  3. **Start the backend** with `npm run dev`. This launches Nodemon, which watches for file changes and restarts     │
│  the server automatically.                                                                                           │
│  4. **Open a browser** and go to `http://localhost:3000`. The Express server will serve `public/index.html`.         │
│  5. **Testing**:                                                                                                     │
│     - Verify responsive behavior using browser dev tools (Device Toolbar).                                           │
│     - Test form submissions via the Network tab to confirm `/api/contact` and `/api/newsletter` routes receive       │
│  data.                                                                                                               │
│     - Use `axe` or similar tools to audit accessibility.                                                             │
│                                                                                                                      │
│  ## Future Enhancements (roadmap)                                                                                    │
│                                                                                                                      │
│  | Feature | Description |                                                                                           │
│  |---------|-------------|                                                                                           │
│  | **Database Integration** | Store contact/newsletter submissions in PostgreSQL or MongoDB for persistence. |       │
│  | **Email Notifications** | Use Nodemailer or SendGrid to notify the shop owner of new inquiries. |                 │
│  | **Menu Cart/Ordering** | Simple JavaScript cart that adds items, calculates totals, and submits orders. |         │
│  | **Testimonial Moderation** | Admin panel to approve user-submitted testimonials before publishing. |              │
│  | **SEO Optimization** | Generate `sitemap.xml` and `robots.txt`, add structured data (JSON-LD) for local           │
│  business. |                                                                                                         │
│  | **Performance Budgets** | Use Lighthouse CI to enforce load-time and bundle-size limits. |                        │
│  | **Internationalization** | Support multiple languages for a broader audience. |                                   │
│                                                                                                                      │
│  ---                                                                                                                 │
│                                                                                                                      │
│  All files are provided as-is and can be directly edited or extended to meet additional business requirements.       │
│  Happy brewing!  