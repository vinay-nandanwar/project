## Styles (CSS)

This project uses Tailwind CSS via CDN for utility classes and a small custom stylesheet `stylel.css` for behavior not covered by utilities.

### Custom CSS

File: `stylel.css`

```css
body { color: aqua; }
.car-card { color: antiquewhite; }
.category-btn.active { border-bottom: 3px solid #e58210; color: #3b82f6; font-weight: 600; }
.car-card:hover { transform: translateY(-5px); box-shadow: 0 20px 25px -5px rgba(59, 130, 246, 0.3), 0 10px 10px -5px rgba(59, 130, 246, 0.2); }
.car-card { transition: transform 0.3s ease, box-shadow 0.3s ease; }
.car-image { transition: transform 0.3s ease; }
.car-image:hover { transform: scale(1.05); }
```

### Key Classes

- **.category-btn.active**: Highlights the selected category button.
- **.car-card**: Applies hover animation and transition to cards.
- **.car-image**: Slight zoom on hover.

### Tailwind Utilities

Commonly used utilities in `index.html` include:

- Layout: `container`, `grid`, `grid-cols-1`, `sm:grid-cols-2`, `lg:grid-cols-3`, `gap-8`, `flex`, `justify-between`, `items-center`
- Spacing: `px-6`, `py-4`, `mt-20`, `p-8`
- Typography: `text-3xl`, `font-bold`, `text-blue-600`, `text-gray-700`, `text-lg`
- Effects: `shadow-md`, `shadow-inner`, `rounded-lg`, `hover:text-blue-500`

### Customization Tips

- Change the active indicator color by editing `.category-btn.active` border and color.
- Adjust card hover intensity via the `.car-card:hover` shadow values.
- Modify image zoom by tweaking `.car-image:hover` transform scale.

