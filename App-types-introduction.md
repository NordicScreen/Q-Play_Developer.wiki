This guide outlines the different types of apps available in Q-Play. An app is used to display content within a presentation in the DesignTool. The type of content an app displays depends on its intended function. Below, you will find descriptions of the various app types and their specific purposes.
Each app serves a unique role within the Q-Play platform, allowing users to create dynamic presentations by integrating different content formats and functionalities. The apps range from simple media displays, like images and videos, to more complex integrations with external data sources, enabling personalized and interactive user experiences.
For example, some apps are designed to display static content such as text or images, while others are more interactive, pulling data from external systems like social media, databases, or even live dashboards from tools like PowerBi. These apps are essential for customizing how content is presented across different players, providing versatility in digital signage, event management, and real-time data display.
Below is an overview of the different app types and their applications within Q-Play. Each app type is designed to meet specific needs, helping users easily tailor their presentations to fit diverse scenarios, from retail displays to corporate communication.

# Web App
A Web App displays web pages directly within Q-Play. Each player showing a Web App will fetch the content directly from the customer's source, bypassing Q-Play servers.
The Web App allows users to insert fields in the app settings that modify parameters in a URL address. For instance, a dropdown field can be used to change a language parameter in the URL, thereby altering the display language. It could also be a text field where users can input tokens or keys to define which specific view or content should be shown.

This functionality provides great flexibility, especially for scenarios where external web-based content needs to be customized dynamically for different audiences or contexts. By embedding customizable parameters into the Web App, users can personalize the web content without needing to change the core website. For example, a retailer might use the Web App to display localized product catalogs in different regions, simply by altering the language or currency parameters in the URL.

Additionally, this feature supports more advanced use cases, such as integrating third-party services that require secure tokens or API keys. The Web App can then fetch data or display content based on those tokens, enabling a seamless connection between Q-Play and external systems like CRM platforms, data dashboards, or user-specific content.
This customization makes the Web App a powerful tool in Q-Play for managing and displaying real-time, web-based information while maintaining control over how the content is presented and to whom.

## Idea
The Web App is used to create the Q-Cal app, where a screen key is entered. This key is combined to form a URL that displays content from Q-Cal. Another example is the GoVisit app, where multiple parameters can be set within the app. The language is determined by the URL based on the customer’s selection in the app settings.
The Web App’s flexibility allows for dynamic URL generation, enabling the display of tailored content. In the case of Q-Cal, the screen key is crucial for identifying specific screens or views. For GoVisit, additional settings like language preferences enhance user experience by allowing the app to automatically adapt to the user's preferred language or other parameters based on the configuration within the app.
Warning

## Attention
- A Web App loads individual web pages directly on a player, meaning the Chrome version on the specific player is crucial in determining whether the content can be displayed correctly. Additionally, it’s important to note that if a web page requires special features or significant processing power, it can impact the performance and experience on the player.
- The web page is displayed in an iframe, so it’s essential that any web page used as a Web App is compatible with being displayed in a frame.

The performance of a Web App on Q-Play is highly dependent on the capabilities of the individual player’s browser, particularly its Chrome version. Since web technologies evolve quickly, features like HTML5, CSS, JavaScript, and other web-based functionalities may require newer browser versions. If the player’s Chrome version is outdated, certain elements of the web page may not render properly, leading to potential issues like missing content or interactive features not functioning as expected.

Moreover, web pages with heavy graphics, videos, or requiring high computational power could strain the player’s resources, causing slower load times, stuttering, or a degraded user experience. Therefore, it is important to optimize the web pages for the player’s hardware specifications, ensuring smooth operation.

In terms of iframe compatibility, many websites restrict embedding in iframes for security reasons or to prevent misuse. This limitation can hinder certain pages from being displayed as Web Apps. It is crucial to verify that the websites intended for use with Web Apps support being displayed within an iframe to avoid issues where the page refuses to load or shows a “frame not allowed” error.

By keeping these considerations in mind—browser compatibility, resource demands, and iframe restrictions—users can ensure a smoother and more reliable experience when using Web Apps in Q-Play.



# Data app
Coming Soon