# Get Started Building Apps in Q-Play

Welcome to Q-Play app development! This guide will help you understand the platform architecture, terminology, and get you building your first app quickly.

## 🏗️ Understanding Q-Play Architecture

Based on the official [Q-Play Developer Documentation](https://github.com/NordicScreen/Q-Play_Developer/wiki/Development#getting-started), Q-Play uses a **two-track development approach**:

```
Track 1: App Development          Track 2: Integration Development
App → App Template                Integration Template → Integration
    ↓                                        ↓
Static/Dynamic Content            Data Resources (APIs, Web Captures)
```

### The Q-Play Development Ecosystem

| Component | Purpose | What It Contains | Development Track |
|-----------|---------|------------------|-------------------|
| **App** | Application identity | Name, description, icon, market visibility | App Development |
| **App Template** | Display definition | HTML/LiquidJS content, links to integrations | App Development |
| **Integration Template** | Data source blueprint | Script templates, resource definitions | Integration Development |
| **Integration** | Live data instance | Configured scripts, active data fetching | Integration Development |

## 📱 App Development Track

### Apps: The Market Presence

**Apps** are the components that appear in the Q-Play App Market. They define the basic identity and global configuration.

### App Templates: The Display Layer  

**App Templates** define the visual output shown on screens. They can work with:
- **Static Content**: Self-contained templates with no external data needs
- **Dynamic Content**: Templates that link to integrations for live data

## 🔄 Integration Development Track

### Integration Templates: The Data Blueprints

**Integration Templates** are reusable blueprints for connecting to external data sources. They contain **Script Templates** that define how to fetch and process data.

```json
{
    "name": "Weather API Connector",
    "description": "Fetches weather data from OpenWeatherMap",
    "scripts": {
        "fetch_weather": {
            "type": "webapi",
            "url": "https://api.openweathermap.org/data/2.5/weather",
            "method": "GET",
            "parameters": {
                "q": "{{city}}",
                "appid": "{{api_key}}"
            },
            "schedule": {
                "interval": 900,
                "enabled": true
            },
            "output": {
                "weather_data": {
                    "temperature": "$.main.temp",
                    "description": "$.weather[0].description",
                    "humidity": "$.main.humidity"
                }
            }
        }
    }
}
```

**Key Components:**
- **Scripts**: Define how to fetch data (WebAPI, WebCapture, etc.)
- **Scheduling**: When to fetch data (cron expressions)
- **Output Mapping**: How to structure the fetched data
- **Parameters**: Configurable values (API keys, cities, etc.)

### Integrations: The Live Data Instances

**Integrations** are configured instances of Integration Templates. They use the Script Templates to actually fetch and generate data resources.

```json
{
    "template_id": "weather_api_connector_template_id", 
    "name": "Copenhagen Weather",
    "settings": {
        "city": "Copenhagen",
        "api_key": "your_actual_api_key_here"
    },
    "enabled": true
}
```

**Key Relationship:**
- **Integration Templates** contain **Script Templates** (the "how to fetch" instructions)
- **Integrations** use those Script Templates with specific configuration
- **Apps** link to **Integrations** through their **App Templates** to access the generated resources

> 📖 **Deep Dive**: [Building Integration Templates](https://github.com/NordicScreen/Q-Play_Developer/wiki/Integration-Template)

## 📱 Apps & App Templates

### App: The Application Identity

**Apps** define the basic information shown in the Q-Play App Market.

```json
{
    "name": "WeatherDisplay",
    "type": "dataapp",
    "header": "Weather Display Settings",
    "app_description": "Beautiful weather displays for digital signage",
    "icon": "/images/apps/weather.svg",
    "visible": true
}
```

**App Versions** contain global settings and translations:

```json
{
    "version": "1.0",
    "settings": {
        "refresh_interval": {
            "type": "number",
            "label": "Refresh Interval (minutes)",
            "min": 1,
            "max": 60,
            "default": 15
        },
        "temperature_unit": {
            "type": "select",
            "label": "Temperature Unit",
            "options": ["celsius", "fahrenheit"],
            "default": "celsius"
        }
    },
    "translations": {
        "da": {
            "Temperature": "Temperatur",
            "Humidity": "Fugtighed"
        },
        "en": {
            "Temperature": "Temperature", 
            "Humidity": "Humidity"
        }
    }
}
```

### App Templates: The Display Definition

**App Templates** define what appears on screen. They can be:

1. **Static Templates**: Self-contained with no external data dependencies
2. **Dynamic Templates**: Link to Integrations to display live data

```json
{
    "name": "WeatherDisplay - Current Conditions",
    "app_id": "{{weather_app_id}}"
}
```

**For Dynamic Templates**, App Templates link to **Integration Templates** (not Integration instances):

```json
{
    "version": "1.0",
    "resources": {
        "weather_source": {
            "label": "Weather Data Source",
            "template": "{{weather_integration_template_id}}",
            "resources": {
                "current_weather": {
                    "label": "Current Weather",
                    "script": "fetch_weather",
                    "resource": "weather_data"
                }
            }
        }
    },
    "settings": {
        "show_humidity": {
            "type": "boolean", 
            "label": "Show Humidity",
            "default": true
        }
    },
    "template": "<!-- HTML/LiquidJS template here -->"
}
```

**Key Point**: App Templates reference **Integration Templates**, which allows users to select specific Integration instances when configuring the app for deployment.

> 📖 **Deep Dive**: [App Development](https://github.com/NordicScreen/Q-Play_Developer/wiki/App-Development)

## 🔧 How Settings, Scripts, and Resources Work

### Settings Hierarchy

Q-Play has a **3-level settings hierarchy** that determines configuration priority:

```
App Version Settings (Global)
    ↓ (inherited by all templates)
App Template Settings (Template-specific)
    ↓ (combined and available in template)
Template Access: data.settings
```

**Example Settings Flow:**
```json
// App Version (Global Settings)
{
    "company_name": {
        "type": "string",
        "label": "Company Name",
        "default": "My Company",
        "required": false,
        "visible": true,
        "order": 10,
        "description": "Company name displayed in app"
    }
}

// App Template Version (Template Settings)
{
    "background_color": {
        "type": "color", 
        "label": "Background Color",
        "default": "#ffffff",
        "required": false,
        "visible": true,
        "order": 20,
        "description": "Main background color for the template"
    }
}

// In Template - Access Both:
{{ data.settings.company_name }}      // From App Version
{{ data.settings.template.background_color }}  // From Template Version
```

### Script Types & Functions

**Integration Templates** support multiple script types for data fetching:

| Script Type | Purpose | Use Cases |
|-------------|---------|-----------|
| **webapi** | HTTP API calls | REST APIs, JSON data, weather services |
| **webcapture** | Screenshot websites | Web page captures, dashboards |
| **browser** | Browser automation | Complex interactions, form filling |

**WebAPI Script Example:**
```json
{
    "fetch_news": {
        "type": "webapi",
        "url": "https://api.example.com/news",
        "method": "GET",
        "headers": {
            "Authorization": "Bearer {{api_token}}"
        },
        "schedule": "0 */6 * * *",  // Every 6 hours
        "output": {
            "articles": {
                "title": "$.data[*].title",
                "summary": "$.data[*].summary",
                "published": "$.data[*].published_at"
            }
        }
    }
}
```

**WebCapture Script Example:**
```json
{
    "capture_dashboard": {
        "type": "webcapture",
        "url": "https://dashboard.example.com",
        "viewport": {
            "width": 1920,
            "height": 1080
        },
        "wait_for": "#main-content",
        "schedule": {
            "interval": 1800,
            "enabled": true
        },
        "output": {
            "dashboard_image": "screenshot"
        }
    }
}
```

> 📖 **Deep Dive**: [Integration Scripting](https://github.com/NordicScreen/Q-Play_Developer/wiki/Integration-Scripting)

### Resource Mapping & Data Flow

**Resources** connect Integration data to App Templates through a specific flow:

```
Integration Template (Script Templates) → Integration (Live Data) → App Template (Resource Mapping) → Template Variables
```

**Complete Resource Flow Example:**

1. **Integration Template** contains **Script Templates** that define data structure:
```json
{
    "scripts": {
        "get_weather": {
            "type": "webapi",
            "url": "https://api.openweathermap.org/data/2.5/weather",
            "output": {
                "current_conditions": {
                    "temp": "$.main.temp",
                    "humidity": "$.main.humidity", 
                    "description": "$.weather[0].description"
                }
            }
        }
    }
}
```

2. **Integration** uses the Script Templates with specific configuration to fetch live data

3. **App Template** maps to the **Integration Template**:
```json
{
    "resources": {
        "weather_data": {
            "template": "{{weather_integration_template_id}}",
            "resources": {
                "conditions": {
                    "script": "get_weather",
                    "resource": "current_conditions"
                }
            }
        }
    }
}
```

4. **Template** accesses the live data:
```liquid
<div class="weather">
    <h1>{{ data.resources.weather_data.conditions.temp }}°</h1>
    <p>{{ data.resources.weather_data.conditions.description }}</p>
    {% if data.settings.template.show_humidity %}
        <span>Humidity: {{ data.resources.weather_data.conditions.humidity }}%</span>
    {% endif %}
</div>
```

**Key Insight**: App Templates link to **Integration Templates**, and when the app is deployed, users can select which specific Integration instance to use from those based on the template.

### Scheduling & Data Updates

**Scheduling in Q-Play** uses interval-based scheduling, not cron expressions:

```json
{
  "schedule": {
    "interval": 900,  // 15 minutes in seconds
    "enabled": true
  }
}
```

**Common Schedule Intervals:**
- `300` - Every 5 minutes
- `900` - Every 15 minutes  
- `1800` - Every 30 minutes
- `3600` - Every hour
- `21600` - Every 6 hours
- `86400` - Every 24 hours

**Data Freshness:**
- Integrations fetch data according to their schedule intervals
- Apps display the most recent data available
- Failed fetches don't break the display (previous data remains)

## 🚀 Quick Start: Building Your First App in the UI

### Step 1: Access the Developer Interface

1. **Navigate to Developer Section**: In Q-Play, go to the **Developer** page
2. **Choose Your Starting Point**: You'll see three main tabs:
   - **Integration Editor**: For creating data sources (APIs, web captures)
   - **App Editor**: For creating the app identity and global settings  
   - **App Template Editor**: For creating the display templates

### Step 2: Choose Your Development Path

**For Static Content Apps** (no external data needed):
- Skip to Step 3 - Create the Base App
- Your app template will be self-contained

**For Dynamic Content Apps** (needs external data):
- First create an Integration Template and Integration
- Then create your App that links to the Integration

#### Creating an Integration Template (for Dynamic Apps)

1. **Click "Integration Editor" tab**
2. **Click "Create New Integration Template" button**
3. **Fill in the template details**:
   - **Name**: "My Weather API Template" 
   - **Type**: Choose "Web API" for REST APIs or "Web capture" for screenshots
   - **Visible**: Check to make it available to others
4. **Click "Save"**

5. **Configure the Integration Template** using the editor tabs:
   - **Template Info Tab**: Basic information, description, visibility
   - **Resources Tab**: Define resources (data outputs) that apps can use
   - **Settings Tab**: Create configurable parameters for the template
   - **Setup Tab**: Configure initialization and setup macros
   - **Translations Tab**: Add multi-language support
   - **Migration Tab**: Handle version upgrades

#### Creating an Integration Instance

1. **Still in Integration Editor, find your template**
2. **Click "Create Integration" button**
3. **Configure the specific instance**:
   - **Name**: "Copenhagen Weather Data"
   - **Template**: Select your Integration Template
   - **Settings**: Configure specific values (API keys, URLs, etc.)
4. **Click "Save"**

### Step 3: Create the Base App

1. **Click "App Editor" tab** 
2. **Click "Create New App" button**
3. **Fill in the app details**:
   - **Name**: "MyFirstApp" (must be unique)
   - **Header**: "My First App Settings" (shown during configuration)
   - **Visible**: Check to show in App Market
4. **Click "Save"**

### Step 4: Configure App Settings (Global)

Once your app is created, you'll see the **App Editor** interface:

1. **Settings Tab**: Click to configure global app settings
   - **Click the "+" button** to add new settings
   - **Choose setting type**: String, Number, Boolean, Select, etc.
   - **Configure each setting**:
     - **Key**: `app_title` (used in templates as `data.settings.app_title`)
     - **Label**: "App Title" (shown to users)  
     - **Required**: Check if mandatory
     - **Default**: Set default value
   - **Click "Save"** for each setting

2. **Translations Tab**: Add multi-language support
   - **Add language**: Select "da" for Danish, "en" for English
   - **Add translations**: `"Hello": "Hej"` for Danish
   - **Click "Save"**

3. **Info Tab**: Update app description, icon, and visibility

### Step 5: Create an App Template

1. **Click "App Template Editor" tab**
2. **Click "Create New App Template" button** 
3. **Fill in template details**:
   - **Name**: "MyFirstApp - Display Template"
   - **App**: Select your app from dropdown
   - **App Version**: Select the version to link to
4. **Click "Save"**

### Step 6: Configure Template Content

The **App Template Editor** opens with several tabs:

#### **Template Tab** - The HTML/LiquidJS Content
```liquid
<html>
<head>
  <style>
    body { font-family: Arial, sans-serif; padding: 2rem; }
    h1 { color: #004078; }
  </style>
</head>
<body>
  <h1>{{ data.settings.app_title }}</h1>
  <p>{{ 'Hello' | translate }}</p>
  
  {% if data.resources.weather_data %}
    <div>Temperature: {{ data.resources.weather_data.temperature }}°</div>
  {% endif %}
</body>
</html>
```

#### **Settings Tab** - Template-Specific Settings
- **Click "+" to add settings** specific to this template
- **Configure display options**:
  - Key: `background_color`, Type: Color, Label: "Background Color"
  - Key: `show_weather`, Type: Boolean, Label: "Show Weather"
- **Access in template**: `{{ data.settings.template.background_color }}`

#### **Resources Tab** - Connect External Data
1. **Click "Add Resource" button**
2. **Configure resource mapping**:
   - **Key**: `weather_data` (used as `data.resources.weather_data`)
   - **Label**: "Weather Information"  
   - **Template**: Select your Integration Template ID (e.g., `weather_api_template_id`)
   - **Resources mapping**:
     - **Label**: "Current Weather"
     - **Script**: `fetch_weather` (from the Integration Template's Resources)
     - **Resource**: `current_conditions` (from the Script Template output)
3. **Click "Save"**

**Important**: You link to **Integration Templates**, which allows users to select specific Integration instances when deploying the app.

#### **Translations Tab** - Template-Specific Translations
- Add template-specific translations that supplement app-level ones
- Example: `"Current Weather": "Aktuelt vejr"` for Danish

### Step 7: Test Your App

1. **Preview Tab**: See live preview of your template
2. **Save all changes**: Each tab saves independently  
3. **Deploy**: Your app is now available in the Q-Play App Market!

## 🎯 Key Concepts & Terminology

### Data Access Patterns

Q-Play templates use **LiquidJS** templating with a standardized data structure:

```liquid
<!-- Settings from App Version or Template Version -->
{{ data.settings.global_setting }}
{{ data.settings.template.template_setting }}

<!-- External data from integrations -->
{{ data.resources.api_name.resource_name }}

<!-- Iteration over data collections -->
{%- for item in data.resources.job_list.jobs %}
    {{ item.title }}
{%- endfor %}

<!-- Conditional rendering -->
{% if data.settings.template.show_feature %}
    <div>Feature is enabled!</div>
{% endif %}

<!-- Default values -->
{{ item.title | default: 'No Title Available' }}
```

### Translation System

Q-Play has a built-in internationalization system:

```json
// In App Version or Template Version
"translations": {
    "da": {
        "Work place": "Arbejdssted",
        "Application deadline": "Ansøgningsfrist"
    },
    "en": {
        "Work place": "Work place",
        "Application deadline": "Application deadline"
    }
}
```

```liquid
<!-- In your template -->
<span>{{ "Work place" | translate }}</span>
```

> 📖 **Deep Dive**: [App Content Translations](https://github.com/NordicScreen/Q-Play_Developer/wiki/App-Development#app-content-translations)

### Resource Management

Apps can consume data from external sources through **Integration Templates**:

```json
"resources": {
    "job_data": {
        "label": "Job Listings",
        "template": "jobnet_integration_template_id",
        "resources": {
            "job_list": {
                "label": "Available Jobs",
                "script": "fetch_jobs",
                "resource": "jobs"
            }
        }
    }
}
```

Access in template:
```liquid
{%- for job in data.resources.job_data.job_list %}
    <div>{{ job.title }}</div>
{%- endfor %}
```

> 📖 **Deep Dive**: [Data and Image Resources](https://github.com/NordicScreen/Q-Play_Developer/wiki/App-Development#data-and-image-resource)

## 🛠️ Development Best Practices

### 1. **Clean Architecture**
- Organize CSS with logical sections and comments
- Use CSS custom properties for theming
- Structure templates with reusable components

```css
/* === VARIABLES & RESET === */
:root {
  --primary-color: #004078;
  --secondary-color: #49C688;
}

/* === LAYOUT === */
.app-container { /* ... */ }

/* === COMPONENTS === */
.job-card { /* ... */ }
```

### 2. **Responsive Design**
Use modern CSS techniques for cross-device compatibility:

```css
/* Responsive typography */
font-size: clamp(0.9rem, 2.2vh, 1.4rem);

/* Flexible layouts */
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: clamp(1rem, 3vw, 3rem);
}

/* Media queries for specific breakpoints */
@media (max-width: 768px) {
  .mobile-specific { /* ... */ }
}
```

### 3. **Error Handling & Fallbacks**
Always provide fallbacks for dynamic content:

```liquid
<!-- Safe property access -->
{{ job.title | default: 'Untitled Job' }}

<!-- Conditional rendering with fallbacks -->
{% if data.resources.job_list.jobs.size > 0 %}
  {%- for job in data.resources.job_list.jobs %}
    <!-- Job content -->
  {%- endfor %}
{% else %}
  <p>No jobs available at this time.</p>
{% endif %}
```

### 4. **Performance Optimization**
- Generate images/QR codes at appropriate sizes
- Use efficient CSS selectors
- Minimize external dependencies

```javascript
// Example: Dynamic QR code sizing
const containerSize = Math.min(code.offsetWidth, code.offsetHeight) || 80;
const qrSize = Math.max(containerSize * 2, 128); // 2x for crisp display

new QRCode(code, {
  text: url,
  width: qrSize,
  height: qrSize
});
```

## 🔧 Settings & Configuration

Based on the official [App and Integration Settings](https://github.com/NordicScreen/Q-Play_Developer/wiki/App-and-integration-settings) documentation, Q-Play supports comprehensive setting types:

### Setting Structure

All settings follow this structure:
```json
{
  "type": "string",
  "label": "Setting Label",
  "default": "default_value",
  "required": false,
  "visible": true,
  "secret": false,
  "debounce": false,
  "section": "primary",
  "layout": "default",
  "alignment": "default",
  "description": "Setting description",
  "order": 30,
  "conditions": { ... }
}
```

### Available Setting Types

| Type | Purpose | Extra Properties |
|------|---------|------------------|
| `string` | Text input | - |
| `text` | Multi-line text | - |
| `password` | Password input | - |
| `boolean` | Checkbox | - |
| `integer` | Number input | `min`, `max` |
| `decimal` | Decimal input | `min`, `max` |
| `range` | Slider input | `min`, `max`, `show_input_field` |
| `select` | Dropdown | `options` array |
| `advanced_select` | Enhanced select | Coming soon |
| `color` | Color picker | - |
| `media_library` | File selector | `origin`, `mime_group` |
| `redirect` | Action button | `button_text`, `button_url`, etc. |

### Select Setting Example
```json
{
  "type": "select",
  "label": "Theme Style",
  "options": [
    {
      "label": "Light Theme",
      "value": "light",
      "paid_level": 1
    },
    {
      "label": "Dark Theme", 
      "value": "dark"
    }
  ],
  "default": "light",
  "required": true,
  "visible": true,
  "order": 10
}
```

### Conditional Settings
Settings can be shown/hidden based on other setting values:
```json
{
  "api_token": {
    "type": "string",
    "label": "API Token",
    "required": true,
    "conditions": {
      "api_enabled": {
        "type": "hide",
        "value": true
      }
    }
  }
}
```

> 📖 **Deep Dive**: [App and Integration Settings](https://github.com/NordicScreen/Q-Play_Developer/wiki/App-and-integration-settings)

## 🎨 Real-World Example: Job Board App

Here's a complete example based on a production app:

```liquid
<html>
<head>
  <style>
    .job-list {
      display: flex;
      flex-direction: column;
      gap: clamp(0.25rem, 1vh, 0.75rem);
      height: 100vh;
    }
    
    .job-card {
      background: white;
      border-radius: 8px;
      padding: clamp(0.75rem, 2vh, 1.5rem);
      border: 1px solid #f0f0f0;
      display: grid;
      grid-template-columns: 2fr 1fr auto;
      gap: 1rem;
    }
    
    @media (max-width: 768px) {
      .job-card {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>
  <div class="job-list">
    {%- for job in data.resources.job_data.job_list %}
      <div class="job-card">
        <div class="job-info">
          <h2>{{ job.title | default: 'No Title' }}</h2>
          <p>{{ job.company }}</p>
          <p>{{ job.location }}</p>
        </div>
        
        <div class="job-details">
          <div class="deadline">
            <label>{{ "Application deadline" | translate }}</label>
            <span>{{ job.deadline | date: "%d/%m-%Y" }}</span>
          </div>
          
          {% if job.employment_type %}
          <div class="employment-type {{ job.employment_type }}">
            {{ job.employment_type | translate }}
          </div>
          {% endif %}
        </div>
        
        {% if data.settings.template.show_qr_codes %}
        <div class="qr-section">
          <div class="qr-code" data-url="{{ job.apply_url }}"></div>
          <span class="qr-label">{{ "Scan to apply" | translate }}</span>
        </div>
        {% endif %}
      </div>
    {%- endfor %}
  </div>
  
  <script>
    // Dynamic QR code generation
    document.addEventListener('DOMContentLoaded', function() {
      const qrElements = document.querySelectorAll('.qr-code');
      qrElements.forEach(element => {
        if (element.dataset.url) {
          new QRCode(element, {
            text: element.dataset.url,
            width: 128,
            height: 128
          });
        }
      });
    });
  </script>
</body>
</html>
```

## 📚 Next Steps

### Essential Reading
- **[App Development](https://github.com/NordicScreen/Q-Play_Developer/wiki/App-Development)** - Complete development guide
- **[App Template Development](https://github.com/NordicScreen/Q-Play_Developer/wiki/App-Template-Development)** - Template-specific guidance
- **[App and Integration Settings](https://github.com/NordicScreen/Q-Play_Developer/wiki/App-and-integration-settings)** - Configuration options

### Use Cases & Examples
- **[Data App Use Case](https://github.com/NordicScreen/Q-Play_Developer/wiki/Use-Case-%E2%80%90-Data-App)** - Building data-driven apps
- **[WebCapture App Use Case](https://github.com/NordicScreen/Q-Play_Developer/wiki/Use-Case-%E2%80%90-WebCapture-App)** - Screen capture apps
- **[Webpage App Use Case](https://github.com/NordicScreen/Q-Play_Developer/wiki/Use-Case-%E2%80%90-Webpage-App)** - Web page display apps

### Development Tools
- **[Working with Postman and Rest API](https://github.com/NordicScreen/Q-Play_Developer/wiki/Development#working-with-postman-and-rest-api)** - API testing
- **[Testing in Q-Play](https://github.com/NordicScreen/Q-Play_Developer/wiki/Development#testing-in-q-play)** - App testing strategies

## 💡 Pro Tips

1. **Start Simple**: Begin with a basic template and gradually add features
2. **Use the Hierarchy**: Leverage the 4-tier structure to organize your app logically
3. **Think Responsive**: Design for various screen sizes from mobile to large displays
4. **Test Early**: Use the Q-Play testing environment frequently during development
5. **Follow Conventions**: Use the established patterns for settings, translations, and data access

---

**Ready to build your first Q-Play app?** Start with the basic structure above and gradually expand your functionality. Remember, great apps start simple and grow with user needs!

> 🔗 **Official Documentation**: [Q-Play Developer Wiki](https://github.com/NordicScreen/Q-Play_Developer/wiki)
