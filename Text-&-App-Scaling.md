# Text Scaling in Q-Play

## Overview

Text scaling is a critical aspect of Q-Play app development that ensures your applications display correctly across different screen sizes and resolutions. Unlike traditional responsive web design, Q-Play uses a specialized scaling system optimized for digital signage contexts.

## Understanding Q-Play's Text Scaling System

Q-Play apps run inside iframes that are arranged proportionally on a canvas with predefined sizes (Full HD, 4K, etc.). The platform handles all scaling and responsive behavior automatically, which means:

- You don't need to build responsive apps with media queries
- You should focus on building for fixed dimensions
- Q-Play's text scaling system ensures text remains proportional and readable

## Root Scaling: The Recommended Approach

### Basic Setup

To implement root scaling in your Q-Play app, add these attributes to your `<body>` tag:

```html
<body 
    data-font-scaling-methods="root-scaling" 
    data-font-base="35">
```

### Key Parameters

- **`data-font-scaling-methods="root-scaling"`**: Specifies the scaling method
- **`data-font-base="35"`**: Sets the base scaling factor (recommended range: 25-35)

## Best Practices for Text Scaling

1. **Use ONLY root scaling**
   - Always use `data-font-scaling-methods="root-scaling"`
   - Avoid other scaling methods, especially grouped scaling

2. **Use rem units for all measurements**
   - Font sizes: `font-size: 2rem;`
   - Padding/margins: `padding: 0.5rem;`
   - Element dimensions: `width: 20rem;`

3. **Avoid grouped scaling**
   - Grouped scaling can cause infinite loops during resize events
   - Stick exclusively to root scaling for consistent results

4. **Set appropriate data-font-base values**
   - Use lower values (25-35) instead of higher values (50+)
   - Higher values can cause over-scaling and layout issues
   - Start with 25 and adjust as needed for your specific app

5. **Remove explicit body font-size**
   - Let the body font-size inherit from root scaling
   - Don't set `font-size` directly on the body element

6. **Avoid viewport units**
   - Don't use `vw`, `vh`, `vmin`, or `vmax` units
   - These can conflict with Q-Play's scaling system

## Implementation Examples

### Basic HTML Structure

```html
<!DOCTYPE html>
<html>
<head>
  <style>
    /* Use rem units for all measurements */
    .title {
      font-size: 3rem;
      margin-bottom: 1rem;
    }
    .content {
      font-size: 1.5rem;
      padding: 1rem;
    }
    .footer {
      font-size: 1rem;
      margin-top: 2rem;
    }
  </style>
</head>
<body data-font-scaling-methods="root-scaling" data-font-base="30">
  <div class="title">Main Title</div>
  <div class="content">Content text that will scale properly</div>
  <div class="footer">Footer information</div>
</body>
</html>
```

### CSS Best Practices

```css
/* ✅ DO: Use static rem values */
.time-display { font-size: 8rem; }
.date-display { font-size: 2.5rem; }

/* ❌ DON'T: Use clamp() or viewport units */
.time-display { font-size: clamp(3rem, 12vw, 6rem); } /* AVOID */

/* ✅ DO: Simple percentage-based sizing */
body {
    width: 100%;
    height: 100%;
    margin: 0;
    padding: 0;
}

/* ❌ DON'T: Viewport units or max constraints */
body {
    width: 100vw;        /* AVOID */
    height: 100vh;       /* AVOID */
    max-width: 95vw;     /* AVOID */
}

/* ❌ DON'T: Media queries are unnecessary */
@media (max-width: 768px) { /* DELETE THESE */ }
@media (max-height: 600px) { /* DELETE THESE */ }
```

## Testing Text Scaling

To ensure your text scaling works correctly:

1. Test your app at different canvas sizes in Q-Play
2. Verify text remains proportional and readable
3. Check that layouts don't break when scaled
4. Ensure no scrollbars appear due to overflow

## Troubleshooting Common Issues

### Text Too Large or Small

If text appears too large or small when scaled:

- Adjust the `data-font-base` value (lower for smaller text, higher for larger text)
- Ensure you're using appropriate rem values for your font sizes

### Layout Breaking When Scaled

If your layout breaks when scaled:

- Check that all measurements use rem units, not px or viewport units
- Avoid fixed pixel dimensions for containers
- Use percentage-based widths for containers (100% instead of viewport units)

### Infinite Resize Loops

If you notice performance issues or continuous resizing:

- Ensure you're using ONLY root scaling, not grouped scaling
- Remove any JavaScript that manipulates font sizes dynamically
- Check for conflicting CSS that might override the scaling system

### Text Not Scaling at All

If text isn't scaling properly:

- Verify the `data-font-scaling-methods` attribute is set correctly
- Check that you're using rem units, not px units
- Ensure no CSS is overriding the root scaling

## Cross-Platform Considerations

Q-Play apps run on diverse platforms with varying levels of support:

- **Tizen** (Samsung TVs)
- **WebOS 4 & 6** (LG TVs)
- **Windows** (Desktop players)
- **Android** (Mobile/tablet players)

To ensure consistent text scaling across all platforms:

- Stick to the core text scaling approach (root scaling + rem units)
- Test on multiple platforms when possible
- Avoid platform-specific CSS features

## Summary

- Use root scaling with `data-font-scaling-methods="root-scaling"`
- Set `data-font-base` to a value between 25-35
- Use rem units for all measurements
- Avoid grouped scaling, viewport units, and media queries
- Don't set explicit body font-size
- Test on multiple platforms and canvas sizes

By following these guidelines, your Q-Play apps will maintain proper text scaling across all supported platforms and screen sizes, ensuring a consistent and professional appearance for your digital signage applications.
