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
   "iframe_url": {
     "type": "string",
     "label": "URL",
     "default": "https://nordic-screen.com/developers",
     "required": true,
     "fixed": true,
     "visible": false,
     "order": 1,
     "query_params": {}
   },
   "iframe_safe_mode": {
     "type": "select",
     "default": true,
     "visible": false
   },
   "iframe_refresh_time": {
     "type": "select",
     "default": "0",
     "visible": false
   },
   "iframe_view_width": {
     "type": "select",
     "default": 1920,
     "visible": false
   },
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
