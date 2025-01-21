# Webpage App

## App Template Configuration

WebApps can be created without any integration template and integration template resources. The app template needs to be configured with the type "webapp".

Example webpage app configuration:

```
{
 "name": "Create Own App",
 "type": "webapp",
 "header": "Create Own App Properties",
 "app_description_link": "N/A",
 "icon": "https://nordic-screen.com/CreateApp.svg",
 "style": {
   "backgroundColor": "#ffffff"
 },
 "settings": {
   "iframe_view_mode": {
     "type": "select",
     "default": "normal",
     "visible": false
   }
 },
 "translations": {},
 "persist_app_across_slides": true,
 "visible": true
}
```
