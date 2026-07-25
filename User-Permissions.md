OWA user permissions are determined by a their role they are assigned. 

## Roles

The default roles are as follows:

- admin
- analyst
- viewer
- everyone

## Capabilities

Roles are made up of "capabilities". Controllers specifies a required capability in order to make sure users have enough permissions to perform the controller's action. 

### Role/Capability Matrix

Default capabilities are stored in the bases modules default settings array and are as follows:

|Capability | admin | analyst | Viewer | Everyone | 
|-----------|-------|---------|--------|----------|
|install_schema|x|x|x|x|
|view_site_list|x|x|x| |
|view_reports|x|x|x| |
|view_reports_ecommerce|x|x| | |
|edit_settings|x| | | |
|edit_sites|x| | | |
|edit_users|x| | | |
|edit_modules|x| | | |

## Altering Roles and Capabilities

Several settings methods exist to change the capabilities assigned to a role. This must only be used within your owa-config.php file.

```php
// allow analysts to add/edit sites
$this->addCapabilityToRole('analyst', 'edit_sites' );
// do not allow analysts to view commerce reports
$this->removeCapabilityFromRole('analyst', 'view_reports_ecommerce');
// Allow anyone ot view reports without authentication
$this->addCapabilityToRole('everyone', array('view_site_list', 'view_reports', 'view_reports_ecommerce') );
```     