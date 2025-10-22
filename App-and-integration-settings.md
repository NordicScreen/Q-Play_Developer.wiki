# ⚙️ App and Integration Settings Reference

> Complete guide to configuring user-customizable settings in Q-Play applications

## 🎯 Settings Overview

Settings in Q-Play allow end users to customize apps without requiring code changes. There are three levels of settings hierarchy:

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
  "type": "string|text|password|boolean|integer|decimal|range|select|advanced_select|color|media_library|redirect_button",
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
  "conditions": [
    {
      "setting": "other_setting_key",
      "value": "expected_value",
      "type": "hide|disable"
    }
  ],
  "disabled": true|false,
  "readonly": true|false,
  "fixed": true|false,
  "metadata": "additional_info"
}
```

### Core Properties

All setting types support these base properties:

| Property | Type | Description | Values |
|----------|------|-------------|---------|
| `key` | string | Unique identifier for the setting | Any valid identifier |
| `type` | string | The input type and data format | See [Setting Types](#-setting-types) below |
| `label` | string | Display name shown to users | Any descriptive text |
| `default` | any | Default value when not configured | Must match the setting type |
| `required` | boolean | Whether the setting must have a value | `true`, `false` (default: `false`) |
| `visible` | boolean | Whether the setting is shown in UI | `true`, `false` (default: `true`) |
| `secret` | boolean | Encrypt value before storage (for sensitive data) | `true`, `false` (default: `false`) |
| `debounce` | boolean | Enable debouncing for input changes | `true`, `false` (default: `false`) |
| `section` | string | Group settings into sections | Any section identifier |
| `layout` | string | UI layout width | `"default"`, `"narrow"`, `"wide"`, `"full"` |
| `alignment` | string | Text alignment in UI | `"left"`, `"center"`, `"right"` |
| `description` | string | Help text shown to users | Descriptive explanation |
| `order` | number | Display order within section | Numeric ordering (default: 100) |
| `conditions` | array | Show/hide based on other settings | See [Conditional Settings](#conditional-settings) |
| `disabled` | boolean | Whether the setting is disabled | `true`, `false` (default: `false`) |
| `readonly` | boolean | Whether the setting is read-only | `true`, `false` (default: `false`) |
| `fixed` | boolean | Whether the setting value is fixed | `true`, `false` (default: `false`) |
| `metadata` | string | Additional metadata for the setting | Any additional information |

## 🎨 Setting Types

### Text Input Types

#### `string` - Single Line Text

Basic single-line text input for short values like names, URLs, or identifiers.

```json
{
  "key": "website_url",
  "type": "string",
  "label": "Website URL",
  "default": "https://example.com",
  "required": true,
  "description": "The website to display (include https://)"
}
```

**Available Properties:**
- `query_params` - Array of HTTP query parameters to append (for webapp type only)

**Query Parameters Example:**
```json
{
  "key": "api_endpoint",
  "type": "string",
  "label": "API Endpoint",
  "default": "https://api.example.com/data",
  "query_params": [
    {"key": "format", "value": "json"},
    {"key": "version", "value": "v2"}
  ]
}
```

#### `text` - Multi-Line Text

Multi-line textarea for longer content like descriptions, custom CSS, or JSON configurations.

```json
{
  "key": "custom_css",
  "type": "text",
  "label": "Custom CSS",
  "default": "/* Custom styles */\n.header { color: blue; }",
  "description": "Additional CSS to customize the display",
  "rows": 10,
  "cols": 50
}
```

**Extra Properties:**
- `rows`: Number of visible text rows (number, default: 2)
- `cols`: Number of columns/width (number, default: 20)

**JSON Configuration Example:**
```json
{
  "key": "api_config",
  "type": "text",
  "label": "API Configuration",
  "rows": 8,
  "cols": 50,
  "default": "{\n  \"endpoint\": \"https://api.example.com\",\n  \"timeout\": 5000\n}",
  "description": "JSON configuration for API settings"
}
```

#### `password` - Secure Input

Masked text input for sensitive information. Values are automatically encrypted when `secret: true`.

```json
{
  "key": "api_key",
  "type": "password",
  "label": "API Key",
  "required": true,
  "secret": true,
  "description": "Your service API key (will be encrypted)"
}
```

### Boolean Type

#### `boolean` - Toggle Switch

Checkbox for true/false values.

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

Numeric input that only accepts whole numbers (no decimals).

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

**Extra Properties:**
- `min`: Minimum value (number)
- `max`: Maximum value (number)
- `step`: Step increment (number)

#### `decimal` - Decimal Numbers

Numeric input that accepts decimal/floating-point numbers.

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
- `min`: Minimum value (number)
- `max`: Maximum value (number)
- `step`: Step increment (number)
- `decimals`: Number of decimal places to display (number)

#### `range` - Slider Control

Interactive slider for selecting numeric values within a defined range.

```json
{
  "key": "opacity",
  "type": "range",
  "label": "Background Opacity",
  "default": 80,
  "min": 0,
  "max": 100,
  "step": 5,
  "show_input_field": true,
  "description": "Background transparency level"
}
```

**Extra Properties:**
- `min`: Minimum value (number, required)
- `max`: Maximum value (number, required)
- `step`: Step increment (number)
- `show_input_field`: Show numeric input alongside slider (boolean, default: `false`)

**Advanced Range Example:**
```json
{
  "key": "volume_level",
  "type": "range",
  "label": "Volume Level",
  "default": 75,
  "min": 0,
  "max": 100,
  "step": 1,
  "show_input_field": true,
  "description": "Audio volume percentage"
}
```

### Selection Types

#### `select` - Dropdown Menu

Dropdown menu with predefined options.

```json
{
  "key": "theme",
  "type": "select",
  "label": "Theme",
  "default": "modern",
  "options": [
    {"value": "modern", "label": "Modern"},
    {"value": "classic", "label": "Classic"},
    {"value": "minimal", "label": "Minimal"}
  ],
  "description": "Choose the visual theme"
}
```

**Extra Properties:**
- `options`: Array of option objects with `value` and `label` (required)

#### `advanced_select` - Dynamic Select with API Support

Dropdown that can load options dynamically from an API endpoint or use static options. Supports searching and filtering.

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
- `placeholder`: Placeholder text when no option is selected (string)
- `no_option_text`: Text shown when no options are available (string)
- `option_object`: Configuration object for options and API fetching (required)

**Option Object Properties:**
- `value_property`: Property name for option values (string, default: `"value"`)
- `label_property`: Property name for option labels (string, default: `"label"`)
- `options`: Static array of options (array)
- `url`: API endpoint for dynamic options (string, optional)
- `search_param`: Query parameter name for search (string, optional)
- `response_data`: JSONPath to extract options from API response (string, optional)
- `should_fetch_on_load`: Fetch options when component loads (boolean, default: `false`)
- `should_throttle_request`: Throttle API requests during typing (boolean, default: `false`)
- `should_use_local_filter`: Filter options locally vs server-side (boolean, default: `true`)

**API Integration Example:**
```json
{
  "key": "user_selection",
  "type": "advanced_select",
  "label": "Select User",
  "placeholder": "Search users...",
  "option_object": {
    "value_property": "id",
    "label_property": "name",
    "url": "https://api.example.com/users",
    "search_param": "q",
    "response_data": "data.users",
    "should_fetch_on_load": true,
    "should_throttle_request": true,
    "should_use_local_filter": false
  }
}
```

### Visual Types

#### `color` - Color Picker

Interactive color picker interface for selecting colors in hex format.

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
- `hide_color_palette`: Hide the predefined color palette (boolean, default: `false`)
- `hide_alpha`: Hide alpha/transparency controls (boolean, default: `false`)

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

#### `media_library` - File Selection

File browser that allows users to select media files from their Q-Play media library.

```json
{
  "key": "background_image",
  "type": "media_library",
  "label": "Background Image",
  "description": "Choose an image from your media library",
  "mime_group": "image",
  "origin": "https://your-qplay-instance.com"
}
```

**Extra Properties:**
- `mime_group`: File type filter (string: `"image"`, `"video"`, `"audio"`, `"document"`, or empty for all)
- `origin`: Base URL for media files (string, typically your Q-Play instance URL)

**Media Object Structure:**

When a user selects a media file, the setting value becomes an object with these properties:

```javascript
{
  "url": "https://media.qplay.com/files/12345/image.jpg",
  "file_name": "image.jpg", 
  "thumbnail_url": "https://media.qplay.com/thumbnails/12345/image_thumb.jpg"
}
```

**Template Usage:**
```liquid
<!-- ❌ Wrong: This shows [object Object] -->
<span>{{data.settings.template.background_image}}</span>

<!-- ✅ Correct: Access specific properties -->
<img src="{{data.settings.template.background_image.url}}" 
     alt="{{data.settings.template.background_image.file_name}}">

<!-- Access other properties -->
<p>File: {{data.settings.template.background_image.file_name}}</p>

<!-- Debug: View full object -->
<pre>{{data.settings.template.background_image | json}}</pre>
```

**Common Use Cases:**
```liquid
<!-- Image display with fallback -->
{% if data.settings.template.heroImage %}
  <img src="{{data.settings.template.heroImage.url}}" 
       alt="{{data.settings.template.heroImage.file_name}}">
{% else %}
  <div class="no-image-placeholder">No image selected</div>
{% endif %}

<!-- Video display -->
{% if data.settings.template.videoFile %}
  <video controls poster="{{data.settings.template.videoFile.thumbnail_url}}">
    <source src="{{data.settings.template.videoFile.url}}">
  </video>
{% endif %}

<!-- Document download -->
{% if data.settings.template.documentFile %}
  <a href="{{data.settings.template.documentFile.url}}" 
     download="{{data.settings.template.documentFile.file_name}}">
    📄 Download {{data.settings.template.documentFile.file_name}}
  </a>
{% endif %}
```

### Special Types

#### `redirect_button` - External Configuration

Button that redirects users to an external URL for configuration (like OAuth flows or API key generation).

```json
{
  "key": "oauth_setup",
  "type": "redirect_button",
  "label": "Connect Social Media Account",
  "button_url": "https://api.social.com/oauth/authorize?client_id=YOUR_CLIENT_ID",
  "button_text": "Connect Account",
  "button_variant": "primary",
  "button_size": "normal",
  "query_param_key": "access_token",
  "description": "Authorize access to your social media account"
}
```

**Extra Properties:**
- `button_url`: The URL to redirect to when button is clicked (string, required)
- `button_text`: Text displayed on the button (string, default: `"Go to URL"`)
- `button_variant`: Button style (`"primary"` or `"secondary"`, default: `"primary"`)
- `button_size`: Button size (`"normal"` or `"small"`, default: `"normal"`)
- `query_param_key`: Query parameter name for return value (string)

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
  "description": "Connect your Google account for authentication"
}
```

**Return URL Pattern:**

The redirect URL should return to: `app.q-play.io/integration/manage?state=<integration_id>&<query_param_key>=<value>`

- The `query_param_key` specifies which parameter contains the return value
- The return value will be stored as the setting's value

## 🔧 Advanced Setting Features

### Conditional Settings

You can make settings conditional based on the values of other settings. This allows for dynamic control of visibility and interactivity in your application's interface.

#### Condition Structure

```json
{
  "conditions": [
    {
      "setting": "other_setting_key",
      "value": "expected_value",
      "type": "hide|disable"
    }
  ]
}
```

**Condition Properties:**
- `setting`: The key of another setting to check (string)
- `value`: The value the referenced setting must have (any type)
- `type`: The action to take (`"hide"` or `"disable"`)

**Condition Types:**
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
    "conditions": [
      {
        "setting": "enable_forecast",
        "value": true,
        "type": "hide"
      }
    ]
  }
]
```

#### Multiple Conditions Example

Multiple conditions in the array act as AND logic - all must be satisfied.

```json
{
  "key": "advanced_config",
  "type": "text",
  "label": "Advanced Configuration",
  "conditions": [
    {
      "setting": "user_level",
      "value": "advanced",
      "type": "hide"
    },
    {
      "setting": "enable_advanced",
      "value": true,
      "type": "hide"
    }
  ],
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
    "conditions": [
      {
        "setting": "api_enabled",
        "value": true,
        "type": "hide"
      }
    ]
  },
  {
    "key": "api_timeout",
    "type": "integer",
    "label": "API Timeout (seconds)",
    "default": 30,
    "conditions": [
      {
        "setting": "api_enabled",
        "value": false,
        "type": "disable"
      }
    ]
  }
]
```

In this example:
- `api_key` is **hidden** until API is enabled
- `api_timeout` is **disabled** (grayed out) when API is disabled, but still visible

### Setting Sections

Group related settings using the `section` property. All settings with the same section value will be grouped together.

```json
[
  {
    "key": "api_key",
    "type": "password",
    "label": "API Key",
    "section": "authentication"
  },
  {
    "key": "api_endpoint",
    "type": "string",
    "label": "API Endpoint",
    "section": "authentication"
  },
  {
    "key": "theme_color",
    "type": "color",
    "label": "Theme Color",
    "section": "appearance"
  },
  {
    "key": "font_size",
    "type": "integer",
    "label": "Font Size",
    "section": "appearance"
  }
]
```

### Layout Control

Control the width and alignment of settings in the UI:

```json
{
  "key": "title",
  "type": "string",
  "label": "Title",
  "layout": "full",
  "alignment": "center"
}
```

**Layout Options:**
- `"default"` - Standard width
- `"narrow"` - Narrow width
- `"wide"` - Wide width
- `"full"` - Full width

**Alignment Options:**
- `"left"` - Left aligned (default)
- `"center"` - Center aligned
- `"right"` - Right aligned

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
    "section": "branding",
    "order": 1
  },
  {
    "key": "company_name",
    "type": "string",
    "label": "Company Name",
    "default": "",
    "section": "branding",
    "order": 2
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
    "section": "localization",
    "order": 1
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
    "section": "layout",
    "order": 1
  },
  {
    "key": "show_forecast",
    "type": "boolean",
    "label": "Show Forecast",
    "default": true,
    "section": "content",
    "order": 1
  },
  {
    "key": "forecast_days",
    "type": "range",
    "label": "Forecast Days",
    "default": 5,
    "min": 1,
    "max": 7,
    "show_input_field": true,
    "conditions": [
      {
        "setting": "show_forecast",
        "value": true,
        "type": "hide"
      }
    ],
    "section": "content",
    "order": 2
  },
  {
    "key": "temperature_unit",
    "type": "select",
    "label": "Temperature Unit",
    "default": "celsius",
    "options": [
      {"value": "celsius", "label": "Celsius (°C)"},
      {"value": "fahrenheit", "label": "Fahrenheit (°F)"}
    ],
    "section": "formatting",
    "order": 1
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
    "section": "authentication",
    "order": 1
  },
  {
    "key": "location",
    "type": "string",
    "label": "Location",
    "default": "London,UK",
    "required": true,
    "description": "City name or coordinates (lat,lon)",
    "section": "location",
    "order": 1
  },
  {
    "key": "units",
    "type": "select",
    "label": "API Units",
    "default": "metric",
    "options": [
      {"value": "metric", "label": "Metric (Celsius)"},
      {"value": "imperial", "label": "Imperial (Fahrenheit)"}
    ],
    "section": "configuration",
    "order": 1
  },
  {
    "key": "refresh_interval",
    "type": "integer",
    "label": "Refresh Interval (minutes)",
    "default": 30,
    "min": 5,
    "max": 1440,
    "description": "How often to fetch new weather data",
    "section": "performance",
    "order": 1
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
    "description": "Your Shopify store URL",
    "section": "store_connection",
    "order": 1
  },
  {
    "key": "access_token",
    "type": "password",
    "label": "Store Access Token",
    "required": true,
    "secret": true,
    "section": "store_connection",
    "order": 2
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
    "section": "data_filtering",
    "order": 1
  },
  {
    "key": "auto_refresh",
    "type": "boolean",
    "label": "Auto Refresh",
    "default": true,
    "section": "performance",
    "order": 1
  },
  {
    "key": "refresh_rate",
    "type": "range",
    "label": "Refresh Rate (minutes)",
    "default": 5,
    "min": 1,
    "max": 60,
    "show_input_field": true,
    "conditions": [
      {
        "setting": "auto_refresh",
        "value": true,
        "type": "hide"
      }
    ],
    "section": "performance",
    "order": 2
  }
]
```

## 🔒 Security Best Practices

### Sensitive Data Handling

Always use `secret: true` with `password` type for sensitive data:

```json
{
  "key": "database_password",
  "type": "password",
  "label": "Database Password",
  "secret": true,
  "required": true,
  "description": "Database password (will be encrypted)"
}
```

### API Keys and Tokens

```json
{
  "key": "api_token",
  "type": "password",
  "label": "API Token",
  "secret": true,
  "required": true,
  "description": "Your API authentication token"
}
```

## 📊 Settings in Templates

### Accessing Settings Values

```liquid
<!-- App global settings -->
<div style="color: {{ data.settings.brand_color }};">
  <h1>{{ data.settings.company_name }}</h1>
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

```liquid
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

4. **Type-Appropriate Inputs**
   - Use `boolean` for yes/no choices
   - Use `select` for limited predetermined options
   - Use `range` for numeric values where visual feedback helps
   - Use `integer`/`decimal` for precise numeric input

### Common Patterns

#### Feature Toggles
```json
[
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
    "conditions": [
      {
        "setting": "enable_feature_x",
        "value": true,
        "type": "hide"
      }
    ]
  }
]
```

#### Tiered Settings
```json
[
  {
    "key": "user_level",
    "type": "select",
    "label": "User Level",
    "default": "basic",
    "options": [
      {"value": "basic", "label": "Basic User"},
      {"value": "advanced", "label": "Advanced User"}
    ]
  },
  {
    "key": "advanced_options",
    "type": "text",
    "label": "Advanced Options",
    "conditions": [
      {
        "setting": "user_level",
        "value": "advanced",
        "type": "hide"
      }
    ]
  }
]
```

## 🔍 Troubleshooting Settings

### Common Issues

**Settings not appearing:**
- Check `visible` property is set to `true` (or omitted, as `true` is default)
- Verify conditional logic - ensure referenced setting exists
- Check that condition `value` matches the exact type (string vs boolean vs number)

**Settings not saving:**
- Validate JSON syntax in setting definitions
- Check required field validation
- Ensure setting `key` is unique within the same level
- Verify `default` value matches the setting type

**Conditional settings not working:**
- Verify condition structure uses array format: `[{setting, value, type}]`
- Check `type` is either `"hide"` or `"disable"`
- Ensure value types match exactly (e.g., `true` not `"true"`)
- Verify parent setting key exists and is correct

**Media library settings showing [object Object]:**
- Use specific properties: `{{setting.url}}`, `{{setting.file_name}}`
- Don't output the entire object: `{{setting}}`
- Use `{{setting | json}}` for debugging

**Number inputs not working:**
- For `integer`: ensure default value is a whole number
- For `decimal`: ensure default value is a number
- For `range`: ensure `min` and `max` are set
- Check that `step` value makes sense for the range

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
