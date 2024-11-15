# Integration Scripting

## General information

### Integration template types

There are two types of integration templates: `webapi` and `webcapture`.

- WebApi

    Primary goal to get structured data (JSON/XML) from service APIs and make it available to apps.

- WebCapture

    Primary goal to capture screenshots and making them availbe to apps.

### Scheduling modes

Scripts will be executed in two differint ways.

- On-demand
    
    When the image is requested, generation will be initiated. A minimum refresh setting will ensure a certain time between execution jobs.

- Scheduled

    Is scheduled to run scheduled, independently of image requests.


### Structure

Integrations templates are created in two parts. The template and the resources.

- The template is the main part of an integration, and contains general settings and configurations for all resources.

    Often defines general authentication scripts or initial data retrieval.

- The resources are templates responsible for generating singe resources. Usually one specific image or dataset.

    Often used to generate image from one specific URL or retrieve data from one specific API endpoint.

### Execution and scopes

When a resource generation is initiated, it will run in x steps

- In template scope
    - Setup integration template script
    - Execute integration template script
- In resource scope
    - Setup resource script
    - Execute integration template script
- Capture image _(WebCapture type only)_

**Note** that when using variables in the scripts, the scope variables set in script by using `as` configuration or `setVariable` function, will only be available in their own scope. If defined in the template scope, it will not be defined in the resource scope or during image capturing.

**Only variables** defined in the setup at creation or variable set with the `setGlobalVariable` function will be availble in all subsequent steps.


### WebCapture or WebAPI

- [Creating WebAPI integration template](https://github.com/NordicScreen/Q-Play_Developer/wiki/WebAPI-scripts)
- [Creating WebCapture integration template](https://github.com/NordicScreen/Q-Play_Developer/wiki/WebCapture-scripts)


## Developing

### Working with Postman

_COMING SOON_

### Testing in Q-Play

_COMING SOON_
