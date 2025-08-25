## JavaScript API

This project exposes a small in-page script that renders a grid of cars by category. It is defined inline in `index.html`.

### Data Structures

- **cars**: An object keyed by category name with arrays of car objects.
  - Car object fields:
    - `name` (string): Display name
    - `price` (string): Price label (formatted)
    - `img` (string): Image URL or data URI

### Functions

- **renderCars(category: string): void**
  - Renders cards for the given `category` into the `#cars-container` grid.
  - Requires that `category` is one of: `sedan`, `suv`, `sports`, `electric`.

### DOM Elements

- `#cars-container`: Target grid container for cards.
- `.category-btn`: Buttons that set the current category. The active button has the `active` class.

### Events

- Click on any `.category-btn` will:
  - Remove `active` from all buttons
  - Add `active` to the clicked button
  - Call `renderCars(btn.dataset.category)`

### Usage Example

To programmatically render a category from the browser console:

```js
// In the page console after load
renderCars('sports');
```

To add a new car at runtime:

```js
cars.sedan.push({ name: 'New Sedan', price: '$22,000', img: 'https://example.com/new-sedan.jpg' });
renderCars('sedan');
```

### Extending

- To add a new category (e.g., `luxury`):
  1. Add a new key to `cars` with an array of car objects.
  2. Add a button with class `category-btn` and `data-category="luxury"` to the navigation.
  3. No further JavaScript changes are required.

