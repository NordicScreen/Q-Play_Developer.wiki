# Integration & App Development 

## Getting started

Q-Play uses a **two-track development approach** for building apps and integrations:

```
Track 1: App Development          Track 2: Integration Development
App → App Template                Integration Template → Integration
    ↓                                        ↓
Static/Dynamic Content            Data Resources (APIs, Web Captures)
```

### App and template development

App development is about creating apps for the Q-Play App Market.

**Apps** are the components that appear in the Q-Play App Market. They define the basic identity and global configuration.

**App Templates** define the visual output shown on screens. They can work with:
- **Static Content**: Self-contained templates with no external data needs
- **Dynamic Content**: Templates that link to integrations for live data

When developing static content apps, you only need to create the app and app template.

When relying on data or generated images, this must be provided by an integration. The app template must link to which integrations and resources they need.

To get started read the [App Development](https://github.com/NordicScreen/Q-Play_Developer/wiki/App-Development) section.

### Integration development

**Integration Templates** are reusable blueprints for connecting to external data sources. They contain **Script Templates** that define how to fetch and process data.

**Integrations** are configured instances of Integration Templates. They use the Script Templates to actually fetch and generate data resources.

**Key Relationship:**
- **Integration Templates** contain **Script Templates** (the "how to fetch" instructions)
- **Integrations** use those Script Templates with specific configuration
- **Apps** link to **Integrations** through their **App Templates** to access the generated resources

Developing integrations will consist of creating a template from which the integrations will be created from. Then adding script templates which then can be configured and setup to generate resources.

To get started read the [Building Integration Templates](https://github.com/NordicScreen/Q-Play_Developer/wiki/Integration-Template) section.

### Quick Start: Building Your First App

1. **Choose Your Development Path:**
   - **Static Content Apps**: Create app and app template only
   - **Dynamic Content Apps**: First create integration template and integration, then create your app

2. **For Dynamic Apps - Create Integration Template:**
   - Go to **Integration Editor** in Q-Play
   - Create new integration template with type "Web API"
   - Configure scripts, resources, settings, and translations

3. **Create Integration Instance:**
   - Use your integration template to create a configured integration
   - Set specific values (API keys, URLs, etc.)

4. **Create Your App:**
   - Go to **App Editor** in Q-Play
   - Create new app with name, description, and visibility settings
   - Configure global app settings and translations

5. **Create App Template:**
   - Go to **App Template Editor** in Q-Play
   - Create template linked to your app
   - Add HTML/LiquidJS content, template settings, and resource mappings
   - Link to integration templates for external data

6. **Test and Deploy:**
   - Use preview functionality to test your app
   - Submit for approval when ready
   - Deploy to Q-Play App Market

### Key Concepts & Data Access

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
```

**Translation System:**
```liquid
<!-- In your template -->
<span>{{ "Work place" | translate }}</span>
```

**Resource Management:**
Apps can consume data from external sources through Integration Templates. App Templates link to Integration Templates, which allows users to select specific Integration instances when deploying the app.

## Developing with Q-Play

### Working with Postman and REST API

The Q-Play-M platform provides a comprehensive REST API for developers to create and manage apps and integrations. All endpoints require OAuth2 authentication with the `system:developer` scope.

_see the Rest API general documentation at [https://api.nordicscreen.com/q-play](https://api.nordicscreen.com/q-play)._
#### Integration Management

**Integration Templates** (`/developer/integration-template`)
- `GET /developer/integration-template` - List integration templates
- `GET /developer/integration-template/{id}` - Get template details
- `POST /developer/integration-template` - Create new template
- `PATCH /developer/integration-template/{id}` - Update template details

**Integration Scripts** (`/developer/integration-templates/{id}/script`)
- `GET /developer/integration-templates/{id}/script` - List script versions
- `GET /developer/integration-templates/{id}/script/{version}` - Get script details
- `POST /developer/integration-templates/{id}/script` - Create new script version
- `PATCH /developer/integration-templates/{id}/script/{version}` - Update script details

**Integration Resources** (`/developer/integration-templates/{id}/script/{version}/resource`)
- `GET /developer/integration-templates/{id}/script/{version}/resource` - List script resources
- `GET /developer/integration-templates/{id}/script/{version}/resource/{resource}` - Get resource details
- `POST /developer/integration-templates/{id}/script/{version}/resource` - Create new resource
- `PATCH /developer/integration-templates/{id}/script/{version}/resource/{resource}` - Update resource details

#### App Management

**Apps** (`/developer/apps`)
- `GET /developer/apps` - List all available apps
- `GET /developer/apps/{id}` - Get app details
- `POST /developer/apps` - Create new app
- `PATCH /developer/apps/{id}` - Update app details

**App Versions** (`/developer/apps/{id}/version`)
- `GET /developer/apps/{id}/version` - List app versions
- `GET /developer/apps/{id}/version/{version}` - Get version details
- `POST /developer/apps/{id}/version` - Create new version
- `PATCH /developer/apps/{id}/version/{version}` - Update version details

**App Templates** (`/developer/app-template`)
- `GET /developer/app-template` - List app templates
- `GET /developer/app-template/{id}` - Get template details
- `POST /developer/app-template` - Create new template
- `PATCH /developer/app-template/{id}` - Update template details

**App Template Versions** (`/developer/app-template/{id}/version`)
- `GET /developer/app-template/{id}/version` - List template versions
- `GET /developer/app-template/{id}/version/{version}` - Get version details
- `POST /developer/app-template/{id}/version` - Create new version
- `PATCH /developer/app-template/{id}/version/{version}` - Update version details
