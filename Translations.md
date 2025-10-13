# Translations

Q-Play supports internationalization (i18n) for apps, app templates, and integration templates through a comprehensive translation system. This allows developers to create multilingual resources that can be used by users in different languages.

## Supported Languages

Q-Play currently supports the following languages:
- **Danish (da)**: Primary language for Nordic markets
- **English (en)**: International language support

## Translation Structure

Translations are stored as JSON objects with language codes as keys and key-value pairs for the actual translations:

```json
{
  "da": {
    "title": "Velkommen",
    "description": "Dette er en beskrivelse",
    "button_text": "Klik her"
  },
  "en": {
    "title": "Welcome",
    "description": "This is a description",
    "button_text": "Click here"
  }
}
```

## Translation Fields

### Apps
- **App Versions**: Each app version can have its own translations
- **Field**: `translations` in the app version record
- **Type**: JSON object with language-specific key-value pairs

### App Templates
- **App Template Versions**: Each app template version can have its own translations
- **Field**: `translations` in the app template version record
- **Type**: JSON object with language-specific key-value pairs

### Integration Templates
- **Integration Script Versions**: Each integration script version can have its own translations
- **Field**: `translations` in the integration script version record
- **Type**: JSON object with language-specific key-value pairs

## Translation Validation

The system validates translations using the following rules:

### Language Support
- Only `da` (Danish) and `en` (English) are supported
- Unsupported languages will be rejected with validation errors

### Data Structure
- Must be a valid JSON object
- Each language must contain a key-value object
- Keys must be strings
- Values must be strings
- Numeric keys and values are automatically converted to strings

### Example Valid Translation
```json
{
  "da": {
    "title": "Min App",
    "description": "Dette er min app",
    "version": "1.0"
  },
  "en": {
    "title": "My App",
    "description": "This is my app",
    "version": "1.0"
  }
}
```

## API Endpoints

### App Translations

#### Update App Version Translations
- **Endpoint**: `PUT /app-editor/app-versions/{appId}/{version}/translations`
- **Method**: PUT
- **Parameters**:
  - `appId`: The app ID
  - `version`: The version (e.g., "1.0.0")
- **Body**:
  ```json
  {
    "translations": {
      "da": {
        "title": "Min App",
        "description": "Dette er min app"
      },
      "en": {
        "title": "My App",
        "description": "This is my app"
      }
    }
  }
  ```

### App Template Translations

#### Update App Template Version Translations
- **Endpoint**: `PUT /app-template-editor/app-template-versions/{appTemplateId}/{version}/translations`
- **Method**: PUT
- **Parameters**:
  - `appTemplateId`: The app template ID
  - `version`: The version (e.g., "1.0.0")
- **Body**:
  ```json
  {
    "translations": {
      "da": {
        "title": "Min Skabelon",
        "description": "Dette er min skabelon"
      },
      "en": {
        "title": "My Template",
        "description": "This is my template"
      }
    }
  }
  ```

### Integration Template Translations

#### Update Integration Script Version Translations
- **Endpoint**: `PUT /integration-template-editor/translations/{templateId}/{version}`
- **Method**: PUT
- **Parameters**:
  - `templateId`: The integration template ID
  - `version`: The version (e.g., "1.0.0")
- **Body**:
  ```json
  {
    "translations": {
      "da": {
        "title": "Min Integration",
        "description": "Dette er min integration"
      },
      "en": {
        "title": "My Integration",
        "description": "This is my integration"
      }
    }
  }
  ```

## Translation Management

### Creating Translations

1. **Start with English**: Always provide English translations as the base language
2. **Add Danish**: Provide Danish translations for Nordic market support
3. **Use Consistent Keys**: Use the same keys across all languages
4. **Keep it Simple**: Use clear, descriptive keys for your translations

### Best Practices

#### Key Naming
- Use snake_case for keys: `button_text`, `error_message`
- Use descriptive names: `welcome_title` instead of `title`
- Group related translations: `form_username`, `form_password`, `form_submit`

#### Translation Content
- Keep translations concise but clear
- Consider cultural differences between languages
- Test translations with native speakers when possible
- Use consistent terminology across your app

#### Example Good Translation Structure
```json
{
  "da": {
    "welcome_title": "Velkommen til Q-Play",
    "welcome_message": "Dette er din personlige dashboard",
    "button_login": "Log ind",
    "button_register": "Opret konto",
    "error_network": "Netværksfejl. Prøv igen senere."
  },
  "en": {
    "welcome_title": "Welcome to Q-Play",
    "welcome_message": "This is your personal dashboard",
    "button_login": "Login",
    "button_register": "Create Account",
    "error_network": "Network error. Please try again later."
  }
}
```

## Version Control

### Translation Versioning
- Translations are versioned with their parent resource
- Each version can have different translations
- Translations are copied when creating new versions (manual process)
- Migration scripts can handle translation updates

### Updating Translations
- Update translations through the API endpoints
- Changes are saved immediately
- No automatic versioning for translation updates
- Test translations before submitting for approval

## Integration with Q-Play Platform

### User Experience
- Users see content in their preferred language
- Fallback to English if translation is missing
- Language selection based on user preferences
- Automatic language detection for Nordic users

### Developer Experience
- Edit translations through the Q-Play developer interface
- JSON editor with validation
- Real-time validation feedback
- Easy copy-paste between languages

## Common Use Cases

### App Interface Text
- Button labels and navigation text
- Error messages and notifications
- Form labels and help text
- Status messages and confirmations

### App Template Content
- Template titles and descriptions
- Configuration labels
- Help text and instructions
- Default content placeholders

### Integration Templates
- Integration names and descriptions
- Setup instructions
- Error messages and warnings
- Configuration help text

## Troubleshooting

### Common Issues

#### Validation Errors
- **Unsupported Language**: Only `da` and `en` are supported
- **Invalid Structure**: Must be key-value objects for each language
- **Non-string Values**: All values must be strings

#### Missing Translations
- Check that both `da` and `en` objects exist
- Verify key names match across languages
- Ensure JSON is valid and properly formatted

#### API Errors
- Verify version format (e.g., "1.0.0")
- Check that the resource exists
- Ensure proper authentication and permissions

### Debugging Tips
- Use JSON validators to check format
- Test with minimal translation objects first
- Check API responses for detailed error messages
- Verify language codes are lowercase (`da`, `en`)

This translation system ensures that Q-Play resources can be used by international audiences while maintaining consistency and quality across different languages.