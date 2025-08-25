## Components

This project is a static HTML page enhanced with Tailwind CSS and a small inline script. Components are expressed as HTML structures with utility classes.

### Header

- Contains project title and the main navigation.
- Category buttons:
  - Element: `<button class="category-btn" data-category="...">` with Tailwind typography and hover classes.
  - Adds `active` class when selected.

Example:

```html
<button class="category-btn text-gray-700 hover:text-blue-500" data-category="sedan">Sedan</button>
```

### Mobile Category Menu

- A condensed nav shown on small screens (`md:hidden`). Uses the same `.category-btn` pattern.

### Cars Grid

- Container: `<div id="cars-container" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8"></div>`
- Cards are injected by JavaScript via `renderCars(category)`.

Card structure (rendered):

```html
<div class="car-card bg-white rounded-lg shadow-md overflow-hidden cursor-pointer">
  <img src="..." alt="..." class="car-image w-full h-48 object-cover" />
  <div class="p-4">
    <h3 class="text-lg font-semibold text-gray-800">Model Name</h3>
    <p class="text-blue-600 font-bold mt-2">$00,000</p>
  </div>
  
</div>
```

### Contact Form

- Fields: `#name`, `#email`, `#message`
- Submit button with Tailwind focus and hover states

Usage example (basic validation handled by HTML `required` attributes):

```html
<form class="space-y-6">
  <input id="name" required />
  <input id="email" type="email" required />
  <textarea id="message" required></textarea>
  <button type="submit">Send Message</button>
  
</form>
```

### Footer

- Simple copyright area.

