# Integration & App Development 

## Getting started

### App and template development

App development is about creating apps for the Q-Play App Market.

An app consists of a basic app plus a set of app templates, which defines the output that is shown on a screen.

When developing static content apps this will be enough to create content.

When relying on data or generated images, this must be provided by an integration. The app template must link to which integrations and resources they need.

To get started read the [App Development](https://github.com/NordicScreen/Q-Play_Developer/wiki/App-Development) section.

### Integration development

Developing integrations will consist of creating a template from which the integrations will be created from. Then adding script templates which then can be configured and setup to generate resources.

To get started read the [Building Integration Templates](https://github.com/NordicScreen/Q-Play_Developer/wiki/Integration-Template) section.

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
