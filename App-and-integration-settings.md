# ⚙️ App and Integration Settings Reference

> Complete guide to configuring user-customizable settings in Q-Play applications


## 🎯 Settings Overview

Settings in Q-Play allow end users to customize apps without requiring code changes. There are three levels of settings hierarchy:

> ⚠️ **Implementation Status**: This documentation reflects the current Q-Play-M implementation. Features marked with warning notes are either not yet implemented or have limited functionality. Always test settings in the Q-Play developer UI to verify current capabilities.

```mermaid
graph TD
    A[App Settings<br/>🏪 Global Configuration] --> AT[App Template Settings<br/>🎨 Display Options]
    IT[Integration Settings<br/>🔧 Data Source Config] --> I[Integration Instance<br/>⚡ User Values]
    
    AT --> Display[📺 Final Display]
    I --> Display
    
    style A fill:#f3e5f5
    style AT fill:#e8f5e8  
    style IT fill:#e3f2fd
    style Display fill:#fff3e0
```

### Settings Hierarchy

1. **🏪 App Settings** - Global settings that apply to all App Templates
2. **🎨 App Template Settings** - Display-specific configuration options
3. **🔧 Integration Settings** - Data source configuration (API keys, URLs, etc.)

## 📋 Setting Structure

### Complete Setting Object
```json
{
  "key": "setting_identifier",
  "type": "string|text|password|boolean|integer|decimal|number|range|select|advanced_select|color|media_library|redirect_button",
  "label": "Display Name",
  "default": "default_value",
  "required": true|false,
  "visible": true|false,
  "secret": true|false,
  "debounce": true|false,
  "section": "section_name",
  "layout": "default|narrow|wide|full",
  "alignment": "left|center|right",
  "description": "Helpful description for users",
  "order": 1,
  "post_created": true|false,
  "conditions": [],
  "disabled": true|false,
  "readonly": true|false,
  "fixed": true|false,
  "metadata": "additional_info",
  "validation": {
    "pattern": "^[a-zA-Z0-9]+$",
    "min_length": 3,
    "max_length": 50,
    "min": 0,
    "max": 100
  },
  "options": [
    {"value": "option1", "label": "Option 1", "paid_level": 1},
    {"value": "option2", "label": "Option 2"}
  ]
}
```

### Core Properties

| Property | Type | Description | Values |
|----------|------|-------------|---------|
| `type` | string | The input type and data format | See [Setting Types](#-setting-types) below |
| `label` | string | Display name shown to users | Any descriptive text |
| `default` | any | Default value when not configured | Must match the setting type |
| `required` | boolean | Whether the setting must have a value | `true`, `false` |
| `visible` | boolean | Whether the setting is shown in UI | `true`, `false` |
| `secret` | boolean | Encrypt value before storage (for sensitive data) | `true`, `false` |
| `debounce` | boolean | Enable debouncing for input changes | `true`, `false` |
| `section` | string | Group settings into sections | Any section identifier |
| `layout` | string | UI layout width | `default`, `narrow`, `wide`, `full` |
| `alignment` | string | Text alignment in UI | `left`, `center`, `right` |
| `description` | string | Help text shown to users | Descriptive explanation |
| `order` | number | Display order within section | Numeric ordering |
| `post_created` | boolean | Only show after integration is created | `true`, `false` |
| `conditions` | array | Show/hide based on other settings | See [Conditional Settings](#making-settings-conditional) |
| `disabled` | boolean | Whether the setting is disabled | `true`, `false` |
| `readonly` | boolean | Whether the setting is read-only | `true`, `false` |
| `fixed` | boolean | Whether the setting value is fixed | `true`, `false` |
| `metadata` | string | Additional metadata for the setting | Any additional information |

## 🎨 Setting Types

### Text Input Types

#### `string` - Single Line Text

The `string` type creates a single-line text input field for short text values like names, URLs, API keys, or identifiers. It's the most basic input type and supports validation patterns, placeholders, and can be marked as secret for sensitive data like tokens or passwords that need to be encrypted in storage.

```json
{
  "key": "website_url",
  "type": "string",
  "label": "Website URL",
  "default": "https://example.com",
  "required": true,
  "description": "The website to display (include https://)",
  "validation": {
    "pattern": "^https?://.*",
    "min_length": 10,
    "max_length": 500
  }
}
```

#### `text` - Multi-Line Text

The `text` type provides a multi-line textarea for longer content like descriptions, custom CSS, JSON configurations, or code snippets. It supports syntax highlighting for various languages, configurable row/column sizing, and validation rules for content length and format.

```json
{
  "key": "custom_css",
  "type": "text",
  "label": "Custom CSS",
  "default": "/* Custom styles */\n.header { color: blue; }",
  "description": "Additional CSS to customize the display",
  "rows": 10,
  "placeholder": "Enter your custom CSS here...",
  "syntax_highlighting": "css",
  "validation": {
    "max_length": 10000
  }
}
```

**Extra Properties:**
- `rows`: Number of visible text rows (number)
- `placeholder`: Placeholder text when empty (string)
- `syntax_highlighting`: Code syntax highlighting (`"css"`, `"javascript"`, `"json"`, `"html"`, `"sql"`)
- `resize`: Allow textarea resizing (`"vertical"`, `"horizontal"`, `"both"`, `"none"`)
- `wrap`: Text wrapping behavior (`"soft"`, `"hard"`, `"off"`)

**Code Editor Example:**
```json
{
  "key": "custom_script",
  "type": "text",
  "label": "Custom JavaScript",
  "rows": 15,
  "syntax_highlighting": "javascript",
  "placeholder": "// Enter your custom JavaScript code here\nconsole.log('Hello World');",
  "resize": "vertical",
  "validation": {
    "max_length": 50000
  },
  "description": "Custom JavaScript code for advanced functionality"
}
```

**JSON Configuration Example:**
```json
{
  "key": "api_config",
  "type": "text",
  "label": "API Configuration",
  "rows": 8,
  "syntax_highlighting": "json",
  "placeholder": "{\n  \"endpoint\": \"https://api.example.com\",\n  \"timeout\": 5000\n}",
  "validation": {
    "pattern": "^\\s*\\{[\\s\\S]*\\}\\s*$",
    "max_length": 5000
  },
  "description": "JSON configuration for API settings"
}
```

#### `password` - Secure Input

The `password` type creates a masked text input field specifically for sensitive information like passwords, API keys, or tokens. The input is automatically masked in the UI and the value is encrypted before storage in the database, providing an additional layer of security for confidential data.

```json
{
  "key": "api_key",
  "type": "password",
  "label": "API Key",
  "required": true,
  "secret": true,
  "description": "Your service API key (will be encrypted)",
  "validation": {
    "min_length": 20,
    "pattern": "^[a-zA-Z0-9_-]+$"
  }
}
```

### Boolean Type

#### `boolean` - Toggle Switch

The `boolean` type creates a toggle switch or checkbox for true/false values. It's perfect for enabling/disabling features, setting flags, or any binary choice. The UI typically renders as an elegant toggle switch that clearly shows the current state.

```json
{
  "key": "enable_animations",
  "type": "boolean", 
  "label": "Enable Animations",
  "default": true,
  "description": "Enable smooth transitions and effects"
}
```

### Numeric Types

#### `integer` - Whole Numbers

The `integer` type creates a numeric input field that only accepts whole numbers (no decimals). It's ideal for counts, intervals, timeouts, or any setting that requires a whole number value. Supports minimum/maximum validation and step increments.

```json
{
  "key": "refresh_interval",
  "type": "integer",
  "label": "Refresh Interval (seconds)",
  "default": 30,
  "min": 10,
  "max": 3600,
  "step": 5,
  "description": "How often to refresh the data"
}
```

#### `decimal` - Decimal Numbers

The `decimal` type creates a numeric input field that accepts decimal/floating-point numbers. Perfect for percentages, ratios, measurements, or any value requiring precision. You can control the number of decimal places displayed and set validation ranges.

```json
{
  "key": "zoom_level",
  "type": "decimal",
  "label": "Zoom Level",
  "default": 1.0,
  "min": 0.5,
  "max": 3.0,
  "step": 0.1,
  "decimals": 1,
  "description": "Display zoom factor"
}
```

**Extra Properties:**
- `decimals`: Number of decimal places to display (number)

#### `number` - Generic Number Input

The `number` type provides a flexible numeric input that accepts both integers and decimals. It's a general-purpose numeric field when you don't need the specific constraints of `integer` or `decimal` types. For most use cases, prefer the more specific `integer`, `decimal`, or `range` types.

```json
{
  "key": "threshold_value",
  "type": "number",
  "label": "Threshold Value",
  "default": 42.5,
  "min": 0,
  "max": 100,
  "step": 0.5,
  "description": "Numeric threshold for processing"
}
```

> ⚠️ **Note**: The `number` type is a generic numeric input. For specific use cases, prefer `integer`, `decimal`, or `range` types.

#### `range` - Slider Control

The `range` type creates an interactive slider for selecting numeric values within a defined range. It provides an intuitive visual interface for settings like opacity, volume, speed, or any value where users benefit from seeing the relative position within min/max bounds. Can optionally show the current value and include a text input field.

```json
{
  "key": "opacity",
  "type": "range",
  "label": "Background Opacity",
  "default": 80,
  "min": 0,
  "max": 100,
  "step": 5,
  "unit": "%",
  "show_input_field": true,
  "show_value": true,
  "description": "Background transparency level"
}
```

**Extra Properties:**
- `min`: Minimum value (number)
- `max`: Maximum value (number) 
- `step`: Step increment (number)
- `unit`: Display unit suffix (string)
- `show_input_field`: Show numeric input alongside slider (`true`/`false`)
- `show_value`: Display current value on slider (`true`/`false`)
- `marks`: Show tick marks at specific values (array of numbers)
- `precision`: Decimal places for display (number)

**Advanced Range Example:**
```json
{
  "key": "zoom_level",
  "type": "range",
  "label": "Zoom Level",
  "default": 1.0,
  "min": 0.25,
  "max": 4.0,
  "step": 0.25,
  "precision": 2,
  "unit": "x",
  "show_input_field": true,
  "marks": [0.5, 1.0, 2.0, 3.0],
  "description": "Display zoom factor (0.25x to 4x)"
}
```

**Percentage Range Example:**
```json
{
  "key": "volume_level",
  "type": "range",
  "label": "Volume Level",
  "default": 75,
  "min": 0,
  "max": 100,
  "step": 1,
  "unit": "%",
  "show_value": true,
  "marks": [0, 25, 50, 75, 100],
  "description": "Audio volume percentage"
}
```

### Selection Types

#### `select` - Dropdown Menu

The `select` type creates a dropdown menu with predefined options. Perfect for settings where users need to choose from a limited set of values like themes, modes, or categories. Each option has a value (stored) and label (displayed), making it easy to provide user-friendly names for technical values.

```json
{
  "key": "theme",
  "type": "select",
  "label": "Theme",
  "default": "modern",
  "options": [
    {"value": "modern", "label": "Modern"},
    {"value": "classic", "label": "Classic"},
    {"value": "minimal", "label": "Minimal"},
    {"value": "custom", "label": "Custom Theme"}
  ],
  "description": "Choose the visual theme"
}
```

#### `advanced_select` - Dynamic Select with API Support

The `advanced_select` type creates a dropdown that can load options dynamically from an API endpoint or use static options with enhanced features. It supports searching, filtering, and custom object structures for complex data. Ideal for selecting from large datasets like user lists, categories, or external resources that change frequently.

```json
{
  "key": "data_source",
  "type": "advanced_select",
  "label": "Data Source",
  "placeholder": "Select a data source",
  "no_option_text": "No options available",
  "default": {"label": "Weather Data", "value": "weather"},
  "option_object": {
    "value_property": "value",
    "label_property": "label",
    "options": [
      {"value": "weather", "label": "Weather Data"},
      {"value": "news", "label": "News Feed"}
    ],
    "url": "",
    "search_param": "",
    "response_data": "",
    "should_fetch_on_load": false,
    "should_throttle_request": false,
    "should_use_local_filter": true
  },
  "description": "Select a data source for your integration"
}
```

**Extra Properties:**
- `placeholder`: Placeholder text when no option is selected
- `no_option_text`: Text shown when no options are available
- `option_object`: Configuration for options and API fetching

**Option Object Properties:**
- `value_property`: Property name for option values (default: "value")
- `label_property`: Property name for option labels (default: "label")  
- `options`: Static array of options
- `url`: API endpoint for dynamic options (optional)
- `search_param`: Query parameter name for search (optional)
- `response_data`: JSONPath to extract options from API response (optional)
- `should_fetch_on_load`: Fetch options when component loads
- `should_throttle_request`: Throttle API requests during typing
- `should_use_local_filter`: Filter options locally vs server-side

> ⚠️ **Note**: Advanced features like grouping, icons, and multi-select are not yet implemented. For simple dropdowns, use the standard `select` type.

### Visual Types

#### `color` - Color Picker

The `color` type provides an interactive color picker interface for selecting colors in various formats. Users can choose colors from a palette, use a color wheel, or enter hex values directly. Supports transparency/alpha channels and can be configured to hide certain UI elements based on your needs.

```json
{
  "key": "brand_color",
  "type": "color",
  "label": "Brand Color", 
  "default": "#2196F3",
  "placement": "bottom",
  "hide_color_palette": false,
  "hide_alpha": false,
  "description": "Primary color for the interface"
}
```

**Extra Properties:**
- `placement`: Color picker popup position (`"auto"`, `"top"`, `"left"`, `"right"`, `"bottom"`)
- `hide_color_palette`: Hide the predefined color palette (`true`/`false`)
- `hide_alpha`: Hide alpha/transparency controls (`true`/`false`)

**Examples:**
```json
{
  "key": "background_color",
  "type": "color",
  "label": "Background Color",
  "default": "#2196F3FF",
  "hide_alpha": false,
  "description": "Background color with transparency support"
}
```

```json
{
  "key": "text_color",
  "type": "color", 
  "label": "Text Color",
  "default": "#000000",
  "hide_alpha": true,
  "hide_color_palette": true,
  "description": "Solid text color without transparency"
}
```

> ⚠️ **Note**: Features like custom color palettes, format specification, and palette-only mode are not yet implemented.

**Advanced Color Palette:**
```json
{
  "key": "status_colors",
  "type": "color",
  "label": "Status Colors",
  "palette": [
    {"color": "#4CAF50", "label": "Success"},
    {"color": "#FF9800", "label": "Warning"}, 
    {"color": "#F44336", "label": "Error"},
    {"color": "#2196F3", "label": "Info"},
    {"color": "#9E9E9E", "label": "Neutral"}
  ],
  "show_palette_only": true,
  "description": "Select color for status indicators"
}
```

#### `media_library` - File Selection

The `media_library` type creates a file browser that allows users to select media files from their Q-Play media library. It can be filtered by file type (images, videos, audio, documents) and origin (uploaded files vs external URLs). Returns a complete media object with URL, filename, thumbnail, and metadata.

```json
{
  "key": "background_image",
  "type": "media_library",
  "label": "Background Image",
  "description": "Choose an image from your media library",
  "required": false,
  "visible": true,
  "order": 10,
  "origin": "local",
  "mime_group": "image"
}
```

**Extra Properties:**
- `origin`: Source of media files (`"local"` or `"external"`)
- `mime_group`: File type filter (`"image"`, `"video"`, `"audio"`, `"document"`)

**Media Object Structure:**
When a user selects a media file, it provides an object with these properties:

```javascript
{
  "url": "https://media.qplay.com/files/12345/image.jpg",
  "file_name": "image.jpg", 
  "thumbnail_url": "https://media.qplay.com/thumbnails/12345/image_thumb.jpg",
  "type": "image/jpeg",
  "label": "User-defined label",
  "size": 1024768,
  "width": 1920,
  "height": 1080,
  "created_at": "2024-01-15T10:30:00Z"
}
```

**Template Usage:**
```liquid
<!-- ❌ Wrong: This shows [object Object] -->
<span>{{data.settings.template.background_image}}</span>

<!-- ✅ Correct: Access specific properties -->
<img src="{{data.settings.template.background_image.url}}" 
     alt="{{data.settings.template.background_image.label}}">

<!-- Access other properties -->
<p>File: {{data.settings.template.background_image.file_name}}</p>
<p>Type: {{data.settings.template.background_image.type}}</p>

<!-- Debug: View full object -->
<pre>{{data.settings.template.background_image | json}}</pre>
```

**Common Use Cases:**
```liquid
<!-- Image display with fallback -->
{% if data.settings.template.heroImage %}
  <img src="{{data.settings.template.heroImage.url}}" 
       alt="{{data.settings.template.heroImage.label | default: data.settings.template.heroImage.file_name}}">
{% else %}
  <div class="no-image-placeholder">No image selected</div>
{% endif %}

<!-- Video display -->
{% if data.settings.template.videoFile and data.settings.template.videoFile.type contains 'video' %}
  <video controls poster="{{data.settings.template.videoFile.thumbnail_url}}">
    <source src="{{data.settings.template.videoFile.url}}" 
            type="{{data.settings.template.videoFile.type}}">
  </video>
{% endif %}

<!-- Document download -->
{% if data.settings.template.documentFile %}
  <a href="{{data.settings.template.documentFile.url}}" 
     download="{{data.settings.template.documentFile.file_name}}">
    📄 Download {{data.settings.template.documentFile.label}}
  </a>
{% endif %}
```

> 📖 **Detailed Guide:** See [Media Library Handling](./Media-Library-Handling.md) for comprehensive examples and troubleshooting.

### Special Types

#### `redirect_button` - External Configuration

The `redirect_button` type creates a button that redirects users to an external URL for configuration (like OAuth flows or API key generation). After completing the external process, users are redirected back with a value that gets stored as the setting value. Perfect for integrations requiring external authentication or setup.

```json
{
  "key": "oauth_setup",
  "type": "redirect_button",
  "label": "Connect Social Media Account",
  "button_url": "https://api.social.com/oauth/authorize?client_id={{app.client_id}}&redirect_uri={{app.callback_url}}",
  "button_text": "Connect Account",
  "button_variant": "primary",
  "button_size": "normal",
  "query_param_key": "access_token",
  "post_created": true,
  "description": "Authorize access to your social media account"
}
```

**Extra Properties:**
- `button_url`: The URL to redirect to when button is clicked (string)
- `button_text`: Text displayed on the button (string)
- `button_variant`: Button style (`"primary"`, `"secondary"`)
- `button_size`: Button size (`"small"`, `"normal"`, `"large"`)
- `query_param_key`: Query parameter name for return value (string)
- `post_created`: Only show after integration is created (`true`/`false`)

**OAuth Integration Example:**
```json
{
  "key": "google_auth",
  "type": "redirect_button",
  "label": "Google Authentication",
  "button_url": "https://accounts.google.com/oauth/authorize?client_id=${client_id}&redirect_uri=https://app.q-play.io/integration/manage?state=${integration_id}&response_type=code&scope=profile email",
  "button_text": "Connect Google Account",
  "button_variant": "primary",
  "query_param_key": "code",
  "post_created": true,
  "description": "Connect your Google account for authentication"
}
```

**API Key Setup Example:**
```json
{
  "key": "api_setup",
  "type": "redirect_button", 
  "label": "API Key Setup",
  "button_url": "https://developer.example.com/keys/new?callback=https://app.q-play.io/integration/manage?state=${integration_id}",
  "button_text": "Generate API Key",
  "button_variant": "secondary",
  "button_size": "normal",
  "query_param_key": "api_key",
  "description": "Generate and configure your API key"
}
```

**Return URL Pattern:**
The redirect URL should return to: `app.q-play.io/integration/manage?state=<integration_id>&<query_param_key>=<value>`

- Use `${integration_id}` in the button_url to get the actual integration ID
- The `query_param_key` specifies which parameter contains the return value
- The return value will be stored as the setting's value

## 🔧 Advanced Setting Features

### Conditional Settings

You can make settings conditional based on the values of other settings. This allows for dynamic control of visibility and interactivity in your application's interface.

#### How to Add Conditions to a Setting

To add conditions to a setting:
1. Add a `conditions` field to the setting
2. The `conditions` field expects an object, where each property corresponds to the key of another setting
3. Each property in the `conditions` object contains the following fields:
   - **`type`**: Defines the type of condition (`"hide"` or `"disable"`)
   - **`value`**: Specifies the value the referenced setting must have for the condition to be met

#### Behavior of Conditional Settings

- **`hide`**: The setting will not be visible unless the condition is satisfied (required will be ignored if hidden)
- **`disable`**: The setting will be visible but inactive until the condition is satisfied

#### Basic Example

```json
[
  {
    "key": "enable_forecast",
    "type": "boolean",
    "label": "Show Weather Forecast",
    "default": true
  },
  {
    "key": "forecast_days",
    "type": "integer",
    "label": "Forecast Days",
    "default": 5,
    "min": 1,
    "max": 10,
    "conditions": {
      "enable_forecast": {
        "type": "hide",
        "value": true
      }
    }
  }
]
```

#### Multiple Conditions Example

```json
{
  "key": "advanced_config",
  "type": "text",
  "label": "Advanced Configuration",
  "conditions": {
    "user_level": {
      "type": "hide",
      "value": "advanced"
    },
    "enable_advanced": {
      "type": "hide", 
      "value": true
    }
  },
  "description": "Only visible when user level is 'advanced' AND advanced features are enabled"
}
```

#### Disable vs Hide Example

```json
[
  {
    "key": "api_enabled",
    "type": "boolean",
    "label": "Enable API Integration",
    "default": false
  },
  {
    "key": "api_key",
    "type": "password",
    "label": "API Key",
    "conditions": {
      "api_enabled": {
        "type": "hide",
        "value": true
      }
    }
  },
  {
    "key": "api_timeout",
    "type": "integer",
    "label": "API Timeout (seconds)",
    "default": 30,
    "conditions": {
      "api_enabled": {
        "type": "disable",
        "value": false
      }
    }
  }
]
```

In this example:
- `api_key` is **hidden** until API is enabled
- `api_timeout` is **disabled** (grayed out) when API is disabled, but still visible

### Validation Properties

Settings can include validation rules to ensure data quality:

```json
{
  "key": "email_address",
  "type": "string",
  "label": "Email Address",
  "required": true,
  "validation": {
    "pattern": "^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}$",
    "min_length": 5,
    "max_length": 100
  },
  "description": "Valid email address required"
}
```

#### Validation Options

| Property | Type | Description | Applies To |
|----------|------|-------------|------------|
| `pattern` | string | Regular expression pattern | `string`, `text`, `password` |
| `min_length` | number | Minimum character length | `string`, `text`, `password` |
| `max_length` | number | Maximum character length | `string`, `text`, `password` |
| `min` | number | Minimum numeric value | `integer`, `decimal`, `range` |
| `max` | number | Maximum numeric value | `integer`, `decimal`, `range` |
| `step` | number | Valid step increment | `integer`, `decimal`, `range` |

#### Validation Examples

```json
{
  "key": "port_number",
  "type": "integer",
  "label": "Port Number",
  "validation": {
    "min": 1,
    "max": 65535
  }
},
{
  "key": "website_url",
  "type": "string", 
  "label": "Website URL",
  "validation": {
    "pattern": "^https?://[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}(/.*)?$",
    "max_length": 500
  }
}
```

### Setting Sections

Group related settings:

```json
[
  {
    "key": "api_key",
    "section": "authentication",
    "section_label": "🔐 Authentication",
    "section_description": "Configure API access credentials",
    "section_order": 1
  },
  {
    "key": "api_endpoint",
    "section": "authentication"
  },
  {
    "key": "theme_color",
    "section": "appearance", 
    "section_label": "🎨 Appearance",
    "section_order": 2
  },
  {
    "key": "font_size",
    "section": "appearance"
  }
]
```

### Layout Control

```json
{
  "key": "title",
  "layout": "full",        // Full width
  "alignment": "center"
},
{
  "key": "subtitle", 
  "layout": "half",        // Half width
  "alignment": "left"
},
{
  "key": "description",
  "layout": "third",       // One third width
  "alignment": "right"
}
```

## 📊 Setting Examples by Use Case

### Weather App Settings

#### App Level (Global)
```json
[
  {
    "key": "brand_color",
    "type": "color",
    "label": "Brand Color",
    "default": "#2196F3",
    "section": "branding"
  },
  {
    "key": "company_name",
    "type": "string",
    "label": "Company Name",
    "default": "",
    "section": "branding"
  },
  {
    "key": "timezone",
    "type": "select",
    "label": "Display Timezone",
    "default": "UTC",
    "options": [
      {"value": "UTC", "label": "UTC"},
      {"value": "America/New_York", "label": "Eastern Time"},
      {"value": "Europe/London", "label": "London"},
      {"value": "Europe/Copenhagen", "label": "Copenhagen"}
    ],
    "section": "localization"
  }
]
```

#### App Template Level (Display)
```json
[
  {
    "key": "layout_style",
    "type": "select",
    "label": "Layout Style",
    "default": "modern",
    "options": [
      {"value": "modern", "label": "Modern Cards"},
      {"value": "classic", "label": "Classic List"},
      {"value": "minimal", "label": "Minimal Display"}
    ],
    "section": "layout"
  },
  {
    "key": "show_forecast",
    "type": "boolean",
    "label": "Show Forecast",
    "default": true,
    "section": "content"
  },
  {
    "key": "forecast_days",
    "type": "range",
    "label": "Forecast Days",
    "default": 5,
    "min": 1,
    "max": 7,
    "conditions": {
      "show_forecast": {"operator": "equals", "value": true}
    },
    "section": "content"
  },
  {
    "key": "temperature_unit",
    "type": "select",
    "label": "Temperature Unit",
    "default": "celsius",
    "options": [
      {"value": "celsius", "label": "Celsius (°C)"},
      {"value": "fahrenheit", "label": "Fahrenheit (°F)"},
      {"value": "both", "label": "Both Units"}
    ],
    "section": "formatting"
  }
]
```

#### Integration Level (Data Source)
```json
[
  {
    "key": "api_key",
    "type": "password",
    "label": "OpenWeather API Key",
    "required": true,
    "secret": true,
    "description": "Get your API key from openweathermap.org",
    "section": "authentication"
  },
  {
    "key": "location",
    "type": "string",
    "label": "Location",
    "default": "London,UK",
    "required": true,
    "description": "City name or coordinates (lat,lon)",
    "section": "location"
  },
  {
    "key": "units",
    "type": "select",
    "label": "API Units",
    "default": "metric",
    "options": [
      {"value": "metric", "label": "Metric (Celsius)"},
      {"value": "imperial", "label": "Imperial (Fahrenheit)"},
      {"value": "kelvin", "label": "Kelvin"}
    ],
    "section": "configuration"
  },
  {
    "key": "refresh_interval",
    "type": "integer",
    "label": "Refresh Interval (minutes)",
    "default": 30,
    "min": 5,
    "max": 1440,
    "description": "How often to fetch new weather data",
    "section": "performance"
  }
]
```

### E-commerce Dashboard Settings

```json
[
  {
    "key": "store_url",
    "type": "string",
    "label": "Store URL",
    "required": true,
    "validation": {
      "pattern": "^https://.*\\.shopify\\.com/?$"
    },
    "section": "store_connection"
  },
  {
    "key": "access_token",
    "type": "password",
    "label": "Store Access Token",
    "required": true,
    "secret": true,
    "section": "store_connection"
  },
  {
    "key": "metrics_to_show",
    "type": "advanced_select",
    "label": "Metrics to Display",
    "multiple": true,
    "default": ["sales", "orders", "visitors"],
    "options": [
      {"value": "sales", "label": "💰 Total Sales"},
      {"value": "orders", "label": "📦 Order Count"},
      {"value": "visitors", "label": "👥 Visitors"},
      {"value": "conversion", "label": "📈 Conversion Rate"},
      {"value": "inventory", "label": "📊 Inventory Levels"}
    ],
    "section": "display_options"
  },
  {
    "key": "time_period",
    "type": "select",
    "label": "Time Period",
    "default": "today",
    "options": [
      {"value": "today", "label": "Today"},
      {"value": "week", "label": "This Week"},
      {"value": "month", "label": "This Month"},
      {"value": "quarter", "label": "This Quarter"}
    ],
    "section": "data_filtering"
  },
  {
    "key": "auto_refresh",
    "type": "boolean",
    "label": "Auto Refresh",
    "default": true,
    "section": "performance"
  },
  {
    "key": "refresh_rate",
    "type": "range",
    "label": "Refresh Rate (minutes)",
    "default": 5,
    "min": 1,
    "max": 60,
    "conditions": {
      "auto_refresh": {"operator": "equals", "value": true}
    },
    "section": "performance"
  }
]
```

## 🔒 Security Best Practices

### Sensitive Data Handling

```json
{
  "key": "database_password",
  "type": "password",
  "secret": true,           // Never logged or displayed
  "required": true,
  "validation": {
    "min_length": 12,
    "pattern": "^(?=.*[a-z])(?=.*[A-Z])(?=.*\\d)(?=.*[@$!%*?&])[A-Za-z\\d@$!%*?&]+"
  },
  "description": "Strong password with mixed case, numbers, and symbols"
}
```

### Input Validation

```json
{
  "key": "webhook_url",
  "type": "string",
  "validation": {
    "pattern": "^https://[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}(/.*)?$",
    "max_length": 500
  },
  "description": "Must be a valid HTTPS URL"
}
```

### Rate Limiting Settings

```json
{
  "key": "api_rate_limit",
  "type": "integer",
  "label": "API Rate Limit (requests/minute)",
  "default": 60,
  "min": 1,
  "max": 1000,
  "description": "Limit API requests to prevent throttling"
}
```

## 🌍 Internationalization

### Multi-Language Settings

```json
{
  "key": "welcome_message",
  "type": "text",
  "label": "{{welcome_message_label | translate}}",
  "description": "{{welcome_message_desc | translate}}",
  "default": "{{welcome_default | translate}}",
  "translations": {
    "en": {
      "welcome_message_label": "Welcome Message",
      "welcome_message_desc": "Message shown to users",
      "welcome_default": "Welcome to our service!"
    },
    "da": {
      "welcome_message_label": "Velkomstbesked",
      "welcome_message_desc": "Besked vist til brugere", 
      "welcome_default": "Velkommen til vores service!"
    }
  }
}
```

### Locale-Specific Settings

```json
{
  "key": "date_format",
  "type": "select",
  "label": "Date Format",
  "default": "auto",
  "options": [
    {"value": "auto", "label": "Auto (based on locale)"},
    {"value": "US", "label": "MM/DD/YYYY"},
    {"value": "EU", "label": "DD/MM/YYYY"},
    {"value": "ISO", "label": "YYYY-MM-DD"}
  ]
}
```

## 🧪 Testing Settings

### Development Settings

```json
{
  "key": "debug_mode",
  "type": "boolean",
  "label": "Debug Mode",
  "default": false,
  "visible": "{{environment == 'development'}}",
  "description": "Show debug information (development only)"
}
```

### Mock Data Settings

```json
{
  "key": "use_mock_data",
  "type": "boolean",
  "label": "Use Mock Data",
  "default": false,
  "visible": "{{environment != 'production'}}",
  "description": "Use sample data instead of real API calls"
}
```

## 📊 Settings in Templates

### Accessing Settings Values

```html
<!-- App global settings -->
<div style="color: {{ data.settings.brand_color }};">
  <h1>{{ data.settings.company_name || "Default Company" }}</h1>
</div>

<!-- App template settings -->
{% if data.settings.template.show_header %}
<header class="app-header">
  <!-- Header content -->
</header>
{% endif %}

<!-- Integration settings (read-only in templates) -->
<div class="refresh-info">
  Data refreshes every {{ integration.settings.refresh_interval }} minutes
</div>
```

### Conditional Rendering

```html
<!-- Show/hide based on settings -->
{% case data.settings.template.layout_style %}
  {% when 'modern' %}
    <div class="modern-layout">{{ content }}</div>
  {% when 'classic' %}
    <div class="classic-layout">{{ content }}</div>
  {% else %}
    <div class="default-layout">{{ content }}</div>
{% endcase %}

<!-- Boolean settings -->
{% if data.settings.template.enable_animations %}
<style>
  .animated { transition: all 0.3s ease; }
</style>
{% endif %}
```

### Dynamic Styling

```css
:root {
  --brand-color: {{ data.settings.brand_color | default: '#2196F3' }};
  --font-size: {{ data.settings.template.font_size | default: 16 }}px;
  --border-radius: {{ data.settings.template.border_radius | default: 8 }}px;
}

.theme-{{ data.settings.template.theme | default: 'light' }} {
  /* Theme-specific styles */
}
```

## 🚀 Best Practices

### Setting Design Principles

1. **Progressive Disclosure**
   - Start with essential settings
   - Use sections to group advanced options
   - Hide complex settings behind conditions

2. **Clear Labels & Descriptions**
   - Use descriptive labels that explain the purpose
   - Provide helpful descriptions with examples
   - Include units and ranges where applicable

3. **Sensible Defaults**
   - Choose defaults that work for most users
   - Make the app functional with minimal configuration
   - Use industry standards when available

4. **Validation & Feedback**
   - Validate inputs on the client and server side
   - Provide immediate feedback for invalid inputs
   - Use appropriate input types for better UX

### Common Patterns

#### Feature Toggles
```json
{
  "key": "enable_feature_x",
  "type": "boolean",
  "label": "Enable Advanced Feature",
  "default": false
},
{
  "key": "feature_x_config",
  "type": "text",
  "label": "Feature Configuration",
  "conditions": {
    "enable_feature_x": {"operator": "equals", "value": true}
  }
}
```

#### Tiered Settings
```json
{
  "key": "user_level",
  "type": "select",
  "label": "User Level",
  "default": "basic",
  "options": [
    {"value": "basic", "label": "Basic User"},
    {"value": "advanced", "label": "Advanced User"},
    {"value": "expert", "label": "Expert User"}
  ]
},
{
  "key": "expert_options",
  "type": "text",
  "conditions": {
    "user_level": {"operator": "in", "value": ["advanced", "expert"]}
  }
}
```

## 🔍 Troubleshooting Settings

### Common Issues

**Settings not appearing:**
- Check `visible` property is set to `true`
- Verify conditional logic using correct `type` (`hide`/`disable`) and `value`
- Ensure proper section configuration
- Check `post_created` property for integration settings

**Settings not saving:**
- Validate JSON syntax in setting definitions
- Check required field validation rules
- Verify setting key uniqueness within the same level
- Ensure `default` value matches the setting type

**Conditional settings not working:**
- Verify condition `type` is either `"hide"` or `"disable"`
- Check value types match exactly (string vs boolean vs number)
- Ensure parent setting key exists and is accessible
- Test with simple conditions first, then add complexity

**Media library settings showing [object Object]:**
- Use specific properties: `{{setting.url}}`, `{{setting.file_name}}`
- Don't output the entire object: `{{setting}}`
- Use `{{setting | json}}` for debugging

**Validation not working:**
- Check regex patterns are properly escaped
- Verify numeric min/max values are appropriate for the data type
- Test validation rules independently

**Performance issues:**
- Increase debounce time for frequently changing settings
- Minimize complex conditional logic
- Use appropriate setting types (avoid `text` for simple strings)

---

## 🚀 Next Steps

### Deep Dive into Settings
1. **🔧 Integration Scripting** - [Integration Scripting](./Integration-Scripting)
2. **🎨 App Templates** - [App Template Development](./App-Template-Development)
3. **🌍 Translations** - [App Translations](./App-Translations)

### Practical Examples
1. **💡 Use Cases** - [Examples and Use Cases](./Examples-and-Use-Cases)
2. **🌐 Website App** - [Use Case - Webpage App](./Use-Case-Webpage-App)
3. **📊 Data Dashboard** - [Use Case - Data App](./Use-Case-Data-App)

---

> 💡 **Pro Tip:** Great settings make apps configurable without being overwhelming. Start simple, then add advanced options as needed!

---
*Last updated: January 2025*
