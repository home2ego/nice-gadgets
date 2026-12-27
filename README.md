# Nice Gadgets

An e-commerce web app for Apple devices built with React and TypeScript.

## [Live Demo](https://nice-gadgets.pages.dev/)

## PageSpeed Insights

Achieved 100/100 on both mobile and desktop. See [Technical Notes](#technical-notes) for details.

<div align="center">
    <img src="/docs/nice-gadgets-speed-m.png" width="400" alt="100/100 Performance on mobile" />
    <img src="/docs/nice-gadgets-speed-d.png" width="400" alt="100/100 Performance on desktop" />
</div>

## Tech Stack

React, TypeScript, SCSS, Redux Toolkit, React Router, i18next, Vite, Biome, Stylelint.

## Key Features

- Multi-language support using i18next, with browser language detection, dynamic pluralization, and locale-aware currency formatting.
- Persistent cart and favorites managed with Redux Toolkit and `localStorage`.
- Two custom carousels built without external libraries.
- Custom sorting (Cheapest, Newest, Alphabetically) and pagination synced to URL query parameters.
- Responsive UI for mobile, tablet, and desktop.

## Accessibility

- Semantic HTML with ARIA labels and live regions so screen readers announce dynamic updates.
- Full keyboard navigation: skip links, arrow-key support for widgets, `Esc` to close overlays, focus trapping inside active overlays, and visible focus outlines.
- Respects the `prefers-reduced-motion` system setting for users who disable animations.

## Technical Notes

### Performance

<details>
<summary>Details about performance</summary>

- **Challenge**  
Performance can become a bottleneck in medium to large apps, so I aimed to achieve high performance without compromising UX.

- **Solution**  
1. I optimized loading time by splitting React and ReactDOM into vendor chunks with `advancedChunks` in Rolldown and reducing bundle size using `React.lazy()`.
2. I improved perceived performance by rendering skeleton UI for lazy-loaded routes.
3. I improved LCP (mobile ~1.5s, desktop ~0.5s) by preloading the LCP image, controlling `fetchpriority`, and serving responsive images via `<picture>` with WebP.
4. I reduced layout thrashing by animating only GPU-accelerated CSS properties like `transform` or `opacity`.
</details>

### **Vanilla Carousels**

- **Motivation**:  
Most carousel libraries add unnecessary bundle weight, have poor accessibility, and limit styling freedom, so I designed custom carousels to meet my needs.

<details>
<summary>Details about the "Hero" carousel (<b>PicturesCarousel</b> component)</summary>

- **Challenge**  
For the first carousel, my goal was to make it infinite with full accessibility compliance, smart autoplay lifecycle management, and mobile touch support.

- **Solution**  
1. To create the infinite effect, I added duplicates of the first and last slides. When reaching the duplicate slides, I reset the index to the actual first/last slide to loop smoothly and temporarily disable the transition to avoid jumps.
2. To implement a smart autoplay, I pause it when the carousel controls gain focus, when the mobile menu opens/closes, or when visibility changes (like switching between tabs, etc.).
3. I created a custom hook to track `touchstart`/`touchend` events for managing mobile swipe gestures.
4. I added support for `prefers-reduced-motion` with a custom hook for motion-sensitive users.
</details>

<details>
<summary>Details about the "Product Strip" carousel (<b>ProductsCarousel</b> component)</summary>

- **Challenge**  
For the second carousel, my goal was to combine native scroll behavior with accurate detection of the first/last visible product for correct focus management during keyboard navigation and control button disabling.

- **Solution**  
I used the `IntersectionObserver` API with a `Set` to track visible products for better performance and simpler management. This way I could preserve native scrolling, disable control buttons when the first/last list product is fully visible, and land focus on the first/last visible product during navigation instead of jumping to the first/last product in the list.
</details>

## Run Locally

```bash
git clone [https://github.com/home2ego/nice-gadgets.git](https://github.com/home2ego/nice-gadgets.git)
cd nice-gadgets
npm install
npm run dev
