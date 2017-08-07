Use a separate class to generate the UI for the dashboard.
All GUI classes are stored on App\Backend\Interfaces.
The interface class should use App\Backend\Gui.

## Gui Usage
```
<?php
namespace App\Backend\Interfaces;

use App\Backend\Gui;

class YourInterface
{
    public function __construct() {
    
        // Run the GUI service container
        $this->gui                  =   app()->make( Gui::class );
        ....
    }
}
```

We make sure to resole Gui:class first.

### Page Configuration
```
...
$this->gui->config([
     'page.title'         =>  __( 'Tendoo Settings' ),
     'page.subTitle'      =>  __( 'All application settings.' )
]);
...
```
You can replace the page.title and the page.subTitle.
### Creating a page with tabs
```
...
$this->gui->tabs([
            
      // General Setting Tab

     'general.title'             =>  __( 'General' ),
     'general.namespace'         =>  'general',
      
     // remplace "general" by the namespace of your column
     // you'll still have to define the namespace at the key [your tab namespace].namespace = [your tab namespace]


]);
...
```
### Create Tab Section
```
...
$this->gui->tabsColumns( 'general', [
      'details.width'     =>  6, // define the section "details" with to 6
      'details.title'     =>  __( 'Informations' ), // define the section "details" section title
      'timezone.width'    =>  6, // define the section "timezone" width to 6 (up to 12 like on bootstrap).
      'timezone.title'    =>  __( 'Timezone' ) // define the section "timezone" title
]);
...
```
### Create Section Item
Item let you create custom control/view for a specific section. Let see how to create a basic field with validation.
```
$this->gui->tabColumnItems( 'general', 'details', [
       'type'          =>  'text', // define the field type you have to choose with : text, password, email, textarea
       'name'          =>  'app_name', // field name, it will be used to be store in the database
       'label'         =>  __( 'Application Name' ), // field label
       'validation'    =>  'required', // field validation, refer to laravel validation rules
       'description'   =>  __( 'Provide a name for your installation.' ) // field description
]);
```
tabColumnItems support 3 parameters : 
- @param string : tab namespace
- @param string : column namespace
- @param array : component data.
- @return void