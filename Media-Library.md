## 📋 Table of Contents

- [Overview](#overview)
- [Media Library Settings](#media-library-settings)
- [Accessing Media Properties](#accessing-media-properties)
- [Media Object Structure](#media-object-structure)
- [Common Use Cases](#common-use-cases)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

## 🎯 Overview

The Q-Play media library system allows users to upload and manage media files (images, videos, documents) that can be used in app templates. When you add a media library setting to your app, users can select files from their media library, and your template can access detailed information about those files.

## 📁 Media Library Settings

### Setting Configuration

To enable media library selection in your app, add a `media_library` type setting:

```json
{
  "customMediaLibrary": {
    "type": "media_library",
    "label": "Select Media File",
    "required": false,
    "visible": true,
    "order": 10,
    "description": "Choose a file from your media library",
    "origin": "local",
    "mime_group": "image"
  }
}
```

### Setting Properties

| Property | Type | Description | Options |
|----------|------|-------------|---------|
| `origin` | string | Source of media files | `"local"`, `"external"` |
| `mime_group` | string | File type filter | `"image"`, `"video"`, `"audio"`, `"document"` |

### Setting Levels

Media library settings can be configured at different levels:

- **App Level**: `data.settings.app.customMediaLibrary`
- **Template Level**: `data.settings.template.customMediaLibrary`

## 🔍 Accessing Media Properties

### Basic Access Pattern

When a user selects a media file, you can access its properties in your template:

```liquid
<!-- ❌ This will show [object Object] -->
<span>{{data.settings.app.customMediaLibrary}}</span>

<!-- ✅ Access specific properties -->
<img src="{{data.settings.app.customMediaLibrary.url}}" 
     alt="{{data.settings.app.customMediaLibrary.label}}">
```

### Template vs App Settings

```liquid
<!-- App-level media library -->
{{data.settings.app.customMediaLibrary.url}}

<!-- Template-level media library -->
{{data.settings.template.customMediaLibrary.url}}
```

## 📊 Media Object Structure

When a media file is selected, it provides the following properties:

### Core Properties

```liquid
<!-- File URL for display/download -->
URL: {{data.settings.template.customMediaLibrary.url}}

<!-- Original filename -->
File Name: {{data.settings.template.customMediaLibrary.file_name}}

<!-- Thumbnail URL (for images/videos) -->
Thumbnail: {{data.settings.template.customMediaLibrary.thumbnail_url}}

<!-- MIME type (image/jpeg, video/mp4, etc.) -->
Type: {{data.settings.template.customMediaLibrary.type}}

<!-- User-defined label/description -->
Label: {{data.settings.template.customMediaLibrary.label}}
```

### Debug: View Full Object

To see all available properties, use the JSON filter:

```liquid
<pre>{{data.settings.template.customMediaLibrary | json}}</pre>
```

### Example Output Structure

```json
{
  "url": "https://media.qplay.com/files/12345/my-image.jpg",
  "file_name": "my-image.jpg",
  "thumbnail_url": "https://media.qplay.com/thumbnails/12345/my-image_thumb.jpg",
  "type": "image/jpeg",
  "label": "Company Logo",
  "size": 1024768,
  "width": 1920,
  "height": 1080,
  "created_at": "2024-01-15T10:30:00Z"
}
```

## 🎨 Common Use Cases

### 1. Display Images

```liquid
{% if data.settings.template.backgroundImage %}
<div class="hero-section" 
     style="background-image: url('{{data.settings.template.backgroundImage.url}}');">
  <h1>{{data.settings.template.backgroundImage.label}}</h1>
</div>
{% endif %}
```

### 2. Image Gallery with Thumbnails

```liquid
{% if data.settings.template.galleryImages %}
<div class="image-gallery">
  <img src="{{data.settings.template.galleryImages.thumbnail_url}}" 
       alt="{{data.settings.template.galleryImages.label}}"
       onclick="showFullImage('{{data.settings.template.galleryImages.url}}')">
  <p class="caption">{{data.settings.template.galleryImages.label}}</p>
</div>
{% endif %}
```

### 3. Video Display

```liquid
{% if data.settings.template.videoFile and data.settings.template.videoFile.type contains 'video' %}
<video controls poster="{{data.settings.template.videoFile.thumbnail_url}}">
  <source src="{{data.settings.template.videoFile.url}}" 
          type="{{data.settings.template.videoFile.type}}">
  Your browser does not support the video tag.
</video>
{% endif %}
```

### 4. Document Download Link

```liquid
{% if data.settings.template.documentFile %}
<a href="{{data.settings.template.documentFile.url}}" 
   download="{{data.settings.template.documentFile.file_name}}"
   class="download-btn">
  📄 Download {{data.settings.template.documentFile.label}}
</a>
{% endif %}
```

### 5. Conditional Media Types

```liquid
{% if data.settings.template.mediaFile %}
  {% if data.settings.template.mediaFile.type contains 'image' %}
    <!-- Display as image -->
    <img src="{{data.settings.template.mediaFile.url}}" 
         alt="{{data.settings.template.mediaFile.label}}">
         
  {% elsif data.settings.template.mediaFile.type contains 'video' %}
    <!-- Display as video -->
    <video controls>
      <source src="{{data.settings.template.mediaFile.url}}" 
              type="{{data.settings.template.mediaFile.type}}">
    </video>
    
  {% else %}
    <!-- Display as download link -->
    <a href="{{data.settings.template.mediaFile.url}}">
      {{data.settings.template.mediaFile.file_name}}
    </a>
  {% endif %}
{% endif %}
```

### 6. Responsive Images with Fallbacks

```liquid
{% assign media = data.settings.template.heroImage %}
{% if media %}
<picture class="hero-image">
  <source media="(max-width: 768px)" 
          srcset="{{media.thumbnail_url}}">
  <img src="{{media.url}}" 
       alt="{{media.label | default: media.file_name}}"
       loading="lazy">
</picture>
{% else %}
<!-- Fallback when no media is selected -->
<div class="hero-placeholder">
  <p>No image selected</p>
</div>
{% endif %}
```

## 🎯 Best Practices

### 1. Always Check for Media Existence

```liquid
{% if data.settings.template.mediaFile %}
  <!-- Media content here -->
{% else %}
  <!-- Fallback content -->
  <div class="no-media-placeholder">No media selected</div>
{% endif %}
```

### 2. Use Appropriate Properties

```liquid
<!-- ✅ Good: Use thumbnail for previews -->
<img src="{{media.thumbnail_url}}" class="preview">

<!-- ✅ Good: Use full URL for main display -->
<img src="{{media.url}}" class="main-image">

<!-- ✅ Good: Use label for alt text with fallback -->
<img src="{{media.url}}" alt="{{media.label | default: media.file_name}}">
```

### 3. Handle Different Media Types

```liquid
{% assign mediaType = data.settings.template.mediaFile.type %}
{% if mediaType contains 'image' %}
  <img src="{{data.settings.template.mediaFile.url}}">
{% elsif mediaType contains 'video' %}
  <video src="{{data.settings.template.mediaFile.url}}" controls></video>
{% elsif mediaType contains 'audio' %}
  <audio src="{{data.settings.template.mediaFile.url}}" controls></audio>
{% endif %}
```

### 4. Optimize Performance

```liquid
<!-- Use thumbnails for small displays -->
{% if data.settings.template.useHighQuality %}
  <img src="{{media.url}}" alt="{{media.label}}">
{% else %}
  <img src="{{media.thumbnail_url}}" alt="{{media.label}}">
{% endif %}
```

### 5. Provide Meaningful Labels

```json
{
  "backgroundImage": {
    "type": "media_library",
    "label": "Background Image",
    "description": "Choose an image for the background. Recommended size: 1920x1080px",
    "mime_group": "image"
  }
}
```

## 🚨 Troubleshooting

### Common Issues

#### 1. Getting `[object Object]` Instead of URL

**Problem**: Directly outputting the media object
```liquid
<!-- ❌ Wrong -->
<img src="{{data.settings.template.mediaFile}}">
```

**Solution**: Access specific properties
```liquid
<!-- ✅ Correct -->
<img src="{{data.settings.template.mediaFile.url}}">
```

#### 2. Media Not Displaying

**Checklist**:
- Verify the setting key matches your configuration
- Check if media is selected in the app configuration
- Ensure you're using the correct settings level (`app` vs `template`)
- Verify the media file exists and is accessible

**Debug Template**:
```liquid
<div class="debug-info">
  <h3>Media Debug Info:</h3>
  <p>Media exists: {{data.settings.template.mediaFile | size > 0}}</p>
  <p>URL: {{data.settings.template.mediaFile.url}}</p>
  <p>Type: {{data.settings.template.mediaFile.type}}</p>
  <pre>{{data.settings.template.mediaFile | json}}</pre>
</div>
```

#### 3. Thumbnail Not Available

Some media types may not have thumbnails:
```liquid
{% if data.settings.template.mediaFile.thumbnail_url %}
  <img src="{{data.settings.template.mediaFile.thumbnail_url}}">
{% else %}
  <img src="{{data.settings.template.mediaFile.url}}">
{% endif %}
```

#### 4. Wrong Settings Level

Make sure you're accessing the correct settings level:
```liquid
<!-- App-level setting -->
{{data.settings.app.mediaFile.url}}

<!-- Template-level setting -->
{{data.settings.template.mediaFile.url}}
```

## 📝 Complete Example

Here's a complete example of a template using media library settings:

```liquid
<html>
<head>
  <style>
    .media-showcase {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 2rem;
      padding: 2rem;
    }
    
    .media-item {
      border: 1px solid #ddd;
      border-radius: 8px;
      padding: 1rem;
      text-align: center;
    }
    
    .media-item img, .media-item video {
      max-width: 100%;
      height: auto;
      border-radius: 4px;
    }
    
    .media-info {
      margin-top: 1rem;
      font-size: 0.9rem;
      color: #666;
    }
  </style>
</head>
<body>
  <div class="media-showcase">
    
    <!-- Hero Image -->
    {% if data.settings.template.heroImage %}
    <div class="media-item">
      <h3>Hero Image</h3>
      <img src="{{data.settings.template.heroImage.url}}" 
           alt="{{data.settings.template.heroImage.label}}">
      <div class="media-info">
        <p><strong>{{data.settings.template.heroImage.label}}</strong></p>
        <p>File: {{data.settings.template.heroImage.file_name}}</p>
        <p>Type: {{data.settings.template.heroImage.type}}</p>
      </div>
    </div>
    {% endif %}
    
    <!-- Video Content -->
    {% if data.settings.template.videoContent %}
    <div class="media-item">
      <h3>Video Content</h3>
      {% if data.settings.template.videoContent.type contains 'video' %}
        <video controls poster="{{data.settings.template.videoContent.thumbnail_url}}">
          <source src="{{data.settings.template.videoContent.url}}" 
                  type="{{data.settings.template.videoContent.type}}">
        </video>
      {% else %}
        <p>Selected file is not a video</p>
      {% endif %}
      <div class="media-info">
        <p><strong>{{data.settings.template.videoContent.label}}</strong></p>
        <p>File: {{data.settings.template.videoContent.file_name}}</p>
      </div>
    </div>
    {% endif %}
    
  </div>
</body>
</html>
```

**Corresponding Settings Configuration:**

```json
{
  "heroImage": {
    "type": "media_library",
    "label": "Hero Image",
    "description": "Main image for the display",
    "mime_group": "image",
    "required": false,
    "order": 10
  },
  "videoContent": {
    "type": "media_library", 
    "label": "Video Content",
    "description": "Video file to display",
    "mime_group": "video",
    "required": false,
    "order": 20
  }
}
```

---

## 📚 Related Documentation

- [App and Integration Settings](./App-and-Integration-Settings.md) - Complete settings reference
- [App Development](./App-Development.md) - General app development guide
- [Getting Started](./Getting-Started.md) - Basic Q-Play development concepts

## 💡 Pro Tips

1. **Use Descriptive Labels**: Always provide meaningful labels for media library settings
2. **Filter by Type**: Use `mime_group` to limit file types for better UX
3. **Provide Fallbacks**: Always handle cases where no media is selected
4. **Optimize for Performance**: Use thumbnails for previews and full URLs for main display
5. **Debug with JSON**: Use `| json` filter to inspect the full media object structure

---

*This documentation is based on community discussions and real-world usage patterns. For the most up-to-date information, refer to the official Q-Play Developer documentation.*
