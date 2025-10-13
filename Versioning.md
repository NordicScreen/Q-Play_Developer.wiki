# Versioning

Q-Play uses a comprehensive versioning system for managing apps, app templates, and integration templates. This system allows developers to maintain multiple versions of their resources while ensuring backward compatibility and proper release management.

## Version Format

Q-Play uses semantic versioning with a **major.minor.patch** format:

- **Major Version** (e.g., `1.0.0`): Significant changes that may break backward compatibility
- **Minor Version** (e.g., `1.1.0`): New features and improvements that maintain backward compatibility
- **Patch Version** (e.g., `1.0.1`): Bug fixes and small improvements

### Version Validation

Version numbers must follow these rules:
- Must be a string
- Follows the pattern: `major.minor.patch`
- Major, minor, and patch must be numeric values
- Examples: `1.0.0`, `2.1.5`, `0.9.1`

## Versioning Components

### 1. Apps and App Templates

Both apps and app templates follow the same versioning pattern:

#### App Versioning
- **App**: The main app entity with metadata
- **App Version**: Specific version of an app with settings, translations, and migration data
- **App Template**: Template for creating app instances
- **App Template Version**: Specific version of an app template with template data, resources, and translations

#### Version Fields
- `version`: The major.minor version (e.g., "1.0", "2.1")
- `patch_version`: The patch number (e.g., 0, 1, 2)
- `approved_at`: Timestamp when the version was approved for production (set internally by Q-Play team)
- `settings`: Configuration settings for the version
- `translations`: Localization data
- `migration`: Migration scripts for upgrading integration data

### 2. Integration Templates

Integration templates have a more complex versioning system:

#### Integration Template Versioning
- **Integration Template**: The main template entity
- **Integration Script Version**: Specific version of the integration script
- **Integration Script Resource**: Resources associated with a script version

#### Version Fields
- `version`: The major.minor version (e.g., "1.0", "2.1")
- `patch_version`: The patch number (e.g., 0, 1, 2)
- `settings`: Integration settings and configuration
- `setup`: Setup instructions and parameters
- `script`: The actual integration script steps
- `translations`: Localization data
- `migration`: Migration scripts for upgrading integration data

## Version Management

### Creating New Versions

#### Minor Version (Patch)
Creates a new patch version with incremented patch number:
- Current: `1.0.0` → New: `1.0.1`
- Maintains the same major.minor version
- Increments patch version by 1
- Starts with empty data - you must manually copy settings, translations, and resources

#### Major Version
Creates a new major version:
- Current: `1.0.0` → New: `1.1.0`
- Increments minor version by 0.1
- Resets patch version to 0
- Starts with empty data - you must manually copy settings, translations, and resources

### Version States

#### Approved Versions
- `approved_at` is not null (set internally by Q-Play team)
- Available for production use
- Can be used by end users
- Considered stable and tested

#### Unapproved Versions
- `approved_at` is null
- In development or testing
- Not available for production use
- Used for development and testing
- Must be submitted for approval to become available to users

### Version Queries

You can query versions through the REST API:

#### Finding Specific Versions
- Get a specific version: `GET /developer/apps/{id}/version/{version}`
- List all versions: `GET /developer/apps/{id}/version`
- Get latest approved and unapproved versions through the API

## Version Workflow

### Development Workflow

1. **Create Initial Version**
   - Start with version `1.0.0`
   - Set as unapproved (`approved_at = null`)

2. **Development Iterations**
   - Create patch versions for bug fixes (`1.0.1`, `1.0.2`)
   - Create major versions for new features (`1.1.0`, `2.0.0`)

3. **Testing and Approval**
   - Test unapproved versions thoroughly
   - Submit for approval using the [approval form](https://form-1377.zapier.app/submit-your-app-for-review)
   - Q-Play team reviews and approves the version
   - `approved_at` timestamp is set internally by Q-Play team

4. **Production Release**
   - Approved versions are available to users
   - Users can select specific versions
   - System tracks which version is currently active

### Data Migration

When upgrading integration versions, the system uses migration scripts to:
- Automatically upgrade integration data using the `migration` field
- Transform variables and settings from old to new versions
- Handle data structure changes between versions
- Ensure data integrity during upgrades

#### Migration Script Actions

The migration system supports these actions:

**Set Variable**
```json
{
  "action": "set",
  "variable": "new_setting",
  "value": "default_value",
  "overwrite": false
}
```

**Delete Variable**
```json
{
  "action": "delete",
  "variable": "old_setting"
}
```

**Copy Variable**
```json
{
  "action": "copy",
  "variable": "new_setting",
  "from": "old_setting",
  "overwrite": false
}
```

These migration scripts are automatically processed when users upgrade their integrations to newer versions.

## Approval Process

All integration templates, apps, and app templates must be submitted for approval before they can be made available to users. The approval process ensures quality and security of all resources in the Q-Play platform.

### Submitting for Approval

To submit your resource for approval:

1. **Complete Development**: Ensure your integration template, app, or app template is fully developed and tested
2. **Submit via Form**: Use the [Submit for Review form](https://form-1377.zapier.app/submit-your-app-for-review) to submit your resource
3. **Provide Required Information**:
   - App or Integration Name
   - Privacy Level (private to your account or public to everyone)
   - Your Account ID (found in the top right when logged in to Q-Play)
   - Your email address
   - App, Integration or Template ID(s)
   - Description of what your resource does
   - Screenshots (optional but recommended)
4. **Accept Terms**: Agree to the terms and conditions regarding permissions and documentation

### Review Process

- **Review Timeline**: The NordicScreen development team aims to review submissions within 24 hours
- **Approval**: Once approved, the `approved_at` timestamp is set internally
- **Availability**: Approved resources become available for production use
- **Rejection**: If rejected, you'll receive feedback on what needs to be improved

### Important Notes

- Only Q-Play team members can approve resources for production use
- Developers cannot set the `approved_at` field themselves
- Unapproved resources remain in development state and are not available to users
- You can submit multiple versions for approval as you iterate on your resources

## Best Practices

### Version Naming
- Use semantic versioning consistently
- Increment major version for breaking changes
- Increment minor version for new features
- Increment patch version for bug fixes

### Development Process
- Keep unapproved versions for development
- Test thoroughly before submitting for approval
- Manually copy settings, translations, and resources when creating new versions
- Document changes between versions
- Create migration scripts for data structure changes
- Submit versions for approval using the [approval form](https://form-1377.zapier.app/submit-your-app-for-review) when ready

### Release Management
- Submit versions for approval only when ready
- Maintain backward compatibility when possible
- Provide migration scripts for breaking changes
- Communicate changes to users
- Test migration scripts with sample data
- Note: Only Q-Play team can approve versions for production use

## API Integration

### REST API Endpoints

The versioning system is accessible through REST API endpoints:

#### App Versions
- `GET /developer/apps/{id}/version` - List app versions
- `GET /developer/apps/{id}/version/{version}` - Get specific version
- `POST /developer/apps/{id}/version` - Create new version
- `PATCH /developer/apps/{id}/version/{version}` - Update version

#### App Template Versions
- `GET /developer/app-template/{id}/version` - List template versions
- `GET /developer/app-template/{id}/version/{version}` - Get specific version
- `POST /developer/app-template/{id}/version` - Create new version
- `PATCH /developer/app-template/{id}/version/{version}` - Update version

#### Integration Script Versions
- `GET /developer/integration-templates/{id}/script` - List script versions
- `GET /developer/integration-templates/{id}/script/{version}` - Get specific version
- `POST /developer/integration-templates/{id}/script` - Create new version
- `PATCH /developer/integration-templates/{id}/script/{version}` - Update version

### Version Data Structure

```typescript
interface VersionDetails {
    version: string;           // "1.0"
    patch_version: number;     // 1
    approved_at: string | null; // "2024-01-01T00:00:00Z"
    full_version: string;      // "1.0.1"
}
```

## Integration with Q-Play Platform

### Template References
- App templates reference integration templates
- Integration templates reference script versions
- Users select specific versions when configuring apps
- System maintains version compatibility

### Resource Management
- Each version can have different resources
- Media files are versioned separately
- You must manually copy resources when creating new versions
- Version-specific collections are maintained

### Deployment
- Only approved versions are available for deployment
- Users can select specific versions
- System tracks active versions
- Rollback to previous versions is supported

### Migration Handling
- Migration scripts are automatically applied when users upgrade integrations
- Migration scripts handle data transformation between versions
- Users' integration data is automatically upgraded to match new version requirements

This versioning system ensures that Q-Play developers can maintain stable, versioned resources while providing flexibility for development and deployment.