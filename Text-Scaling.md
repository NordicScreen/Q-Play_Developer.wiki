> **Complete guide to Q-Play's text scaling system for beginners and advanced developers**

## Table of Contents

1. [Quick Start for Beginners](#quick-start-for-beginners)
2. [Understanding Q-Play's Text Scaling System](#understanding-q-plays-text-scaling-system)
3. [Root Scaling (Recommended)](#root-scaling-recommended)
4. [Grouped Scaling (Advanced)](#grouped-scaling-advanced)
5. [Combining Multiple Scaling Methods](#combining-multiple-scaling-methods)
6. [Best Practices](#best-practices)
7. [Troubleshooting](#troubleshooting)

---

## Quick Start for Beginners

**TL;DR**: Add these two things to your Q-Play app template and use `rem` units everywhere:

```html
<!DOCTYPE html>
<html>
<head>
  <!-- 1. Include the required scripts -->
  <script type="text/javascript" src="/app/scripts/q-play-core.js"></script>
  <script type="text/javascript" src="/app/scripts/text-scaling.js"></script>
  
  <style>
    /* 3. Use rem units for all measurements */
    .title { font-size: 3rem; }
    .content { font-size: 1.5rem; }
  </style>
</head>
<!-- 2. Add data attributes to body -->
<body data-font-scaling-methods="root-scaling" data-font-base="30">
  <div class="title">My Title</div>
  <div class="content">My content</div>
</body>
</html>
```

**That's it!** Your app will now scale properly across all screen sizes.

---

## Understanding Q-Play's Text Scaling System

### The Digital Signage Context

Q-Play is digital signage software where apps run inside **iframes** arranged on a canvas:

- **Canvas Sizes**: Full HD (1920×1080), 4K (3840×2160), Portrait 4K, etc.
- **App Placement**: Apps are positioned and sized as a percentage of the canvas
- **Iframe Architecture**: Each app runs in an isolated iframe that Q-Play scales automatically

### Why Special Text Scaling?

Traditional responsive CSS (`clamp()`, `vw`, `vh`, media queries) doesn't work well in this context because:

1. Apps don't know their actual pixel dimensions until runtime
2. The same app template needs to work at vastly different sizes (e.g., 200×200px vs 3840×2160px)
3. Performance is critical for embedded devices (TVs, players)

### The Solution: Q-Play Text Scaling

Q-Play provides two text scaling methods via the `text-scaling.js` script:

1. **Root Scaling** - Scales the root font size, all rem units scale proportionally
2. **Grouped Scaling** - Dynamically calculates optimal font size for groups of elements

---

## Root Scaling (Recommended)

### How Root Scaling Works

Root scaling adjusts the root `font-size` of your HTML document based on the app's dimensions. Here's the algorithm:

```javascript
// Simplified version of the actual algorithm
newFontSize = (baseSize / 500) * dimension
```

Where:
- `baseSize` = Your `data-font-base` value (default: 50)
- `dimension` = Either app height/width or canvas height/width (as a percentage, 0-100)

**Example Calculation:**
```
If data-font-base="30" and app height is 50% of canvas:
newFontSize = (30 / 500) * 50 = 3px

Then 1rem = 3px in your CSS
```

### Setup Requirements

#### 1. Include Required Scripts

```html
<script type="text/javascript" src="/app/script/q-play-core.js"></script>
<script type="text/javascript" src="/app/script/text-scaling.js"></script>
```

**Why both scripts?**
- `q-play-core.js` provides communication with Q-Play and exposes `window.appSize` and `window.canvasSize`
- `text-scaling.js` uses these values to calculate the proper font size

#### 2. Add Data Attributes to Body Tag

**Minimal Setup:**
```html
<body data-font-scaling-methods="root-scaling" data-font-base="30">
```

**Full Configuration:**
```html
<body 
    data-font-scaling-methods="root-scaling"
    data-font-base="30"
    data-scale-direction="height"
    data-scale-variable="app">
```

### Configuration Parameters

#### `data-font-scaling-methods` (Required)
- **Type**: String
- **Values**: `"root-scaling"`, `"grouped-scaling"`, or both separated by space
- **Default**: None (must be explicitly set)
- **Example**: `data-font-scaling-methods="root-scaling"`

#### `data-font-base` (Required for root scaling)
- **Type**: Number
- **Default**: 50 (if not specified)
- **Recommended**: 25-35
- **Purpose**: Base multiplier for font size calculation
- **Example**: `data-font-base="30"`

**How to choose a value:**
- **Lower values (20-30)**: Smaller text, more content fits on screen
- **Medium values (30-40)**: Balanced text size
- **Higher values (40-60)**: Larger text, less content
- **Values above 50**: Risk of over-scaling and layout issues

#### `data-scale-direction` (Optional)
- **Type**: String
- **Values**: `"height"` or `"width"`
- **Default**: `"height"`
- **Purpose**: Which dimension to base scaling calculations on
- **Example**: `data-scale-direction="width"`

**When to use each:**
- `"height"`: Best for vertically-oriented content (default, recommended)
- `"width"`: Best for horizontally-oriented content (wide banners, tickers)

#### `data-scale-variable` (Optional)
- **Type**: String
- **Values**: `"app"` or `"canvas"`
- **Default**: `"app"`
- **Purpose**: Whether to scale based on app size or canvas size
- **Example**: `data-scale-variable="canvas"`

**Understanding the difference:**
- `"app"`: Scales based on app's size relative to canvas (0-100%)
  - App at 50% height → Uses 50 in calculation
  - **Recommended**: Ensures text size is proportional to app size
- `"canvas"`: Scales based on absolute canvas dimensions
  - Always uses 100 in calculation (full canvas size)
  - Use case: When you want consistent text size across different app sizes

### The Root Scaling Formula

Here's the complete formula from the source code:

```javascript
if (scaleDirection == "height" && scaleVariable == "app") {
    newFontSize = baseSize / 500 * appSize.height;
}
if (scaleDirection == "width" && scaleVariable == "app") {
    newFontSize = baseSize / 500 * appSize.width;
}
if (scaleDirection == "height" && scaleVariable == "canvas") {
    newFontSize = baseSize / 500 * canvasSize.height;
}
if (scaleDirection == "width" && scaleVariable == "canvas") {
    newFontSize = baseSize / 500 * canvasSize.width;
}

document.documentElement.style.fontSize = `${newFontSize}px`;
```

**Real-world example:**
```
Setup: data-font-base="30", scale-direction="height", scale-variable="app"
App size: 50% of canvas height (appSize.height = 50)

Calculation:
newFontSize = 30 / 500 * 50 = 3px

Result: 
1rem = 3px
font-size: 2rem = 6px
padding: 1rem = 3px
```

### CSS with Root Scaling

**✅ DO: Use rem units everywhere**
```css
.clock {
    font-size: 8rem;        /* Scales with root */
    padding: 1rem;          /* Scales with root */
    margin: 0.5rem 1rem;    /* Scales with root */
    border-width: 0.1rem;   /* Scales with root */
}
```

**❌ DON'T: Use fixed pixel values**
```css
.clock {
    font-size: 64px;        /* Won't scale! */
    padding: 10px;          /* Won't scale! */
}
```

**❌ DON'T: Use viewport units**
```css
.clock {
    font-size: 5vw;         /* Conflicts with scaling! */
    height: 50vh;           /* Conflicts with scaling! */
}
```

**❌ DON'T: Use responsive techniques**
```css
/* Not needed - Q-Play handles this */
@media (max-width: 768px) { }
font-size: clamp(1rem, 3vw, 5rem);
```

### Complete Root Scaling Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script type="text/javascript" src="/app/script/q-play-core.js"></script>
    <script type="text/javascript" src="/app/script/text-scaling.js"></script>
    
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            width: 100%;
            height: 100%;
            display: flex;
            align-items: center;
            justify-content: center;
            background: #1a1a1a;
            color: white;
        }
        
        .clock-container {
            text-align: center;
            padding: 2rem;
        }
        
        .time {
            font-size: 8rem;
            font-weight: 100;
            line-height: 1;
        }
        
        .date {
            font-size: 2.5rem;
            margin-top: 1rem;
            opacity: 0.8;
        }
        
        .separator {
            font-size: 1rem;
            margin: 1rem 0;
            opacity: 0.5;
        }
    </style>
</head>
<body data-font-scaling-methods="root-scaling" data-font-base="30">
    <div class="clock-container">
        <div class="time">12:34</div>
        <div class="separator">●</div>
        <div class="date">Monday, January 15, 2025</div>
    </div>
</body>
</html>
```

---

## Grouped Scaling (Advanced)

### What is Grouped Scaling?

Grouped scaling dynamically calculates the **optimal font size** for groups of elements to fit their containers. It's useful when you need elements to always fill their container width perfectly, regardless of content length.

### How Grouped Scaling Works

The algorithm:

1. Finds all elements with `text-scaling-<groupid>` class
2. Groups elements by their group ID
3. For each group:
   - Finds the element with the tightest width constraint
   - Uses binary search to find the largest font size where text fits
   - Applies that font size to ALL elements in the group

**Binary Search Algorithm:**
```javascript
minFontSize = 1px
maxFontSize = container height

while (minFontSize <= maxFontSize) {
    midFontSize = (minFontSize + maxFontSize) / 2
    
    if (text fits at midFontSize) {
        optimalFontSize = midFontSize
        minFontSize = midFontSize + 1  // Try larger
    } else {
        maxFontSize = midFontSize - 1  // Try smaller
    }
}
```

### Setup Requirements

```html
<script type="text/javascript" src="/app/script/q-play-core.js"></script>
<script type="text/javascript" src="/app/script/text-scaling.js"></script>

<body data-font-scaling-methods="grouped-scaling">
```

### Using Grouped Scaling

#### Step 1: Add the Class

Add `text-scaling-<groupid>` class to elements:

```html
<div class="text-scaling-1">Short</div>
<div class="text-scaling-1">Medium Text</div>
<div class="text-scaling-1">This is a very long text</div>
```

All three elements will have the **same font size**, calculated to fit the longest text.

#### Step 2: Create Multiple Groups

Use different group IDs for independent scaling:

```html
<!-- Group 1: Player names -->
<div class="player-name text-scaling-players">John</div>
<div class="player-name text-scaling-players">Christina</div>

<!-- Group 2: Scores -->
<div class="score text-scaling-scores">42</div>
<div class="score text-scaling-scores">1337</div>
```

### Complete Grouped Scaling Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script type="text/javascript" src="/app/script/q-play-core.js"></script>
    <script type="text/javascript" src="/app/script/text-scaling.js"></script>
    
    <style>
        body {
            font-family: Arial, sans-serif;
            padding: 20px;
            background: #f0f0f0;
        }
        
        .player-card {
            background: white;
            padding: 20px;
            margin: 10px 0;
            border-radius: 8px;
            display: grid;
            grid-template-columns: 2fr 1fr;
            gap: 20px;
            align-items: center;
        }
        
        .player-name {
            font-weight: bold;
            /* Font size calculated dynamically */
        }
        
        .player-score {
            text-align: right;
            color: #007bff;
            /* Font size calculated dynamically */
        }
    </style>
</head>
<body data-font-scaling-methods="grouped-scaling">
    <div class="player-card">
        <div class="player-name text-scaling-names">Jo</div>
        <div class="player-score text-scaling-scores">42</div>
    </div>
    
    <div class="player-card">
        <div class="player-name text-scaling-names">Christina</div>
        <div class="player-score text-scaling-scores">1337</div>
    </div>
    
    <div class="player-card">
        <div class="player-name text-scaling-names">Alex</div>
        <div class="player-score text-scaling-scores">999</div>
    </div>
</body>
</html>
```

### When to Use Grouped Scaling

**✅ Good use cases:**
- Player names that need uniform size
- Scores or numbers that should align
- Dynamic content with varying lengths
- Tables where rows should have consistent text size

**❌ Poor use cases:**
- General page content (use root scaling)
- Elements that don't need uniform sizing
- Large numbers of elements (performance impact)

### Performance Considerations

Grouped scaling uses a binary search algorithm with a **100-iteration limit** per group:

```javascript
while (minFontSize <= maxFontSize) {
    if (runs > 100) break;  // Safety limit
    // ... calculation
    runs += 1;
}
```

**Performance tips:**
- Limit the number of groups
- Don't use for real-time updating content
- Avoid on low-powered devices if possible
- Use root scaling as default, grouped scaling only when needed

---

## Combining Multiple Scaling Methods

You can use **both** root and grouped scaling in the same app:

```html
<body data-font-scaling-methods="root-scaling grouped-scaling" data-font-base="30">
```

**Example use case:**
```html
<!-- Root scaling for general layout -->
<style>
    .header { font-size: 3rem; }
    .footer { font-size: 1rem; }
</style>

<!-- Grouped scaling for specific elements -->
<div class="player-list">
    <div class="player text-scaling-1">Player 1</div>
    <div class="player text-scaling-1">Player 2 with long name</div>
</div>
```

---

## Best Practices

### ✅ Recommended Practices

1. **Use Root Scaling as Default**
   ```html
   <body data-font-scaling-methods="root-scaling" data-font-base="30">
   ```

2. **Use rem Units Everywhere**
   ```css
   font-size: 2rem;
   padding: 1rem;
   margin: 0.5rem;
   ```

3. **Start with data-font-base="25" and Adjust**
   - Too small? Increase by 5
   - Too large? Decrease by 5

4. **Use Default Parameters Unless You Have a Reason**
   ```html
   <!-- Usually sufficient -->
   data-font-scaling-methods="root-scaling" 
   data-font-base="30"
   ```

5. **Test at Multiple App Sizes**
   - 100% canvas (full screen)
   - 50% canvas (half screen)
   - 25% canvas (quarter screen)

### ❌ Practices to Avoid

1. **Don't Use Grouped Scaling by Default**
   - Can cause infinite resize loops
   - Performance overhead
   - Use only when necessary

2. **Don't Mix Scaling Units**
   ```css
   /* Bad - mixing units */
   .element {
       font-size: 2rem;    /* Root scaled */
       padding: 10px;      /* Fixed - won't scale */
       margin: 2vw;        /* Viewport - conflicts */
   }
   ```

3. **Don't Set High data-font-base Values**
   ```html
   <!-- Avoid -->
   <body data-font-base="50">  <!-- Too high! -->
   <body data-font-base="100"> <!-- Way too high! -->
   ```

4. **Don't Override Root Font Size in CSS**
   ```css
   /* Bad - breaks the scaling system */
   html { font-size: 16px !important; }
   body { font-size: 14px; }
   ```

5. **Don't Use Media Queries**
   ```css
   /* Not needed - Q-Play handles this */
   @media (max-width: 768px) {
       .element { font-size: 1rem; }
   }
   ```

### Cross-Platform Compatibility

Q-Play apps run on diverse platforms:
- **Tizen** (Samsung TVs)
- **WebOS 4 & 6** (LG TVs)
- **Windows** (Desktop players)
- **Android** (Mobile/tablet players)

**Compatibility tips:**
- Stick to standard CSS (avoid experimental features)
- Test on actual devices when possible
- Use web fonts instead of system fonts
- Avoid platform-specific JavaScript APIs

---

## Troubleshooting

### Text Too Large or Small

**Problem:** Text doesn't look right at certain app sizes

**Solutions:**
1. Adjust `data-font-base`:
   - Text too large → Decrease (e.g., 30 → 25)
   - Text too small → Increase (e.g., 30 → 35)

2. Check your rem values in CSS:
   ```css
   /* If text is too large, reduce rem values */
   .title { font-size: 8rem; }  /* Try 6rem */
   ```

3. Consider using width-based scaling:
   ```html
   <body data-scale-direction="width">
   ```

### Text Not Scaling at All

**Problem:** Text stays the same size regardless of app size

**Checklist:**
- [ ] Both scripts are included:
  ```html
  <script src="/app/script/q-play-core.js"></script>
  <script src="/app/script/text-scaling.js"></script>
  ```
- [ ] `data-font-scaling-methods` is set on body
- [ ] You're using `rem` units, not `px`
- [ ] No CSS is overriding with `!important` or fixed sizes

### Infinite Resize Loops / Performance Issues

**Problem:** App keeps resizing continuously, high CPU usage

**Likely causes:**
1. Using grouped scaling when not needed
2. JavaScript manipulating font sizes
3. CSS triggering layout recalculations

**Solutions:**
1. Switch to root scaling only:
   ```html
   <body data-font-scaling-methods="root-scaling">
   ```

2. Remove any JavaScript that modifies font sizes:
   ```javascript
   // Remove code like this
   element.style.fontSize = '...';
   ```

3. Avoid CSS that triggers recalculations:
   ```css
   /* Avoid */
   .element { 
       font-size: calc(1rem + 2px); /* Can cause issues */
   }
   ```

### Layout Breaking at Different Sizes

**Problem:** Layout looks good at one size but breaks at others

**Solutions:**
1. Use percentage-based layouts:
   ```css
   .container { width: 100%; height: 100%; }
   .sidebar { width: 30%; }
   .main { width: 70%; }
   ```

2. Use flexbox or grid with rem-based gaps:
   ```css
   .grid {
       display: grid;
       grid-template-columns: repeat(3, 1fr);
       gap: 1rem;  /* Scales with root */
   }
   ```

3. Avoid fixed pixel dimensions:
   ```css
   /* Bad */
   .element { width: 300px; height: 200px; }
   
   /* Good */
   .element { width: 100%; aspect-ratio: 3/2; }
   ```

### Grouped Scaling Not Working

**Problem:** Elements don't have uniform font size

**Checklist:**
- [ ] `data-font-scaling-methods` includes `"grouped-scaling"`
- [ ] Elements have `text-scaling-<groupid>` class
- [ ] Group ID is the same for all elements in group
- [ ] Elements have defined widths (not auto)

**Debug approach:**
```html
<!-- Add unique group IDs to test -->
<div class="text-scaling-test-1">Test 1</div>
<div class="text-scaling-test-1">Test 2</div>

<!-- Check browser console for errors -->
<script>
    window.addEventListener('error', (e) => {
        console.error('Scaling error:', e);
    });
</script>
```

### Font Not Loading

**Problem:** Text appears in wrong font

**Solution:** Ensure fonts are loaded before scaling:
```html
<head>
    <link href="https://fonts.googleapis.com/css2?family=Roboto" rel="stylesheet">
    <script src="/app/script/q-play-core.js"></script>
    <script src="/app/script/text-scaling.js"></script>
    
    <script>
        // Wait for fonts before initializing
        document.fonts.ready.then(() => {
            console.log('Fonts loaded');
        });
    </script>
</head>
```

---

## Technical Reference

### Event System

The text scaling system responds to these events:

#### `globalsChanged` Event
- **Triggered by**: q-play-core.js when app/canvas size changes
- **Listened by**: text-scaling.js
- **Effect**: Recalculates and applies all active scaling methods

#### `resize` Event
- **Triggered by**: Window resize
- **Listened by**: text-scaling.js
- **Effect**: Recalculates and applies all active scaling methods

### Global Variables

Provided by `q-play-core.js`:

#### `window.appSize`
```javascript
{
    width: number,   // App width as % of canvas (0-100)
    height: number   // App height as % of canvas (0-100)
}
```

#### `window.canvasSize`
```javascript
{
    width: number,   // Canvas width in pixels
    height: number   // Canvas height in pixels
}
```

### Source Code Reference

The complete source code is in:
- `/Q-Play-E/resources/assets/app/scripts/text-scaling.js`
- `/Q-Play-E/resources/assets/app/scripts/q-play-core.js`

---

## Summary Cheat Sheet

### For Beginners
```html
<!DOCTYPE html>
<html>
<head>
  <script src="/app/script/q-play-core.js"></script>
  <script src="/app/script/text-scaling.js"></script>
  <style>
    body { margin: 0; padding: 0; }
    .text { font-size: 2rem; }  /* Use rem! */
  </style>
</head>
<body data-font-scaling-methods="root-scaling" data-font-base="30">
  <div class="text">Hello Q-Play!</div>
</body>
</html>
```

### For Advanced Users

**Root Scaling Formula:**
```javascript
fontSize = (data-font-base / 500) * dimension
// dimension = appSize.height (default) or other configuration
```

**All Parameters:**
```html
<body 
    data-font-scaling-methods="root-scaling grouped-scaling"
    data-font-base="30"
    data-scale-direction="height|width"
    data-scale-variable="app|canvas">
```

**Grouped Scaling:**
```html
<div class="text-scaling-<groupid>">Content</div>
```

### Quick Comparison

| Feature | Root Scaling | Grouped Scaling |
|---------|-------------|-----------------|
| **Use case** | General purpose | Uniform element sizing |
| **Performance** | Excellent | Moderate (binary search) |
| **Setup complexity** | Simple | Moderate |
| **CSS units** | rem | Calculated px |
| **Recommended** | ✅ Yes | Only when needed |
| **Risk of loops** | Low | Higher |

---

*This documentation is based on the actual Q-Play text-scaling.js implementation and real-world app development experience.*
