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
