This "_sub-apps" folder is designated for loading the subapps of the application.
Each subapp manage its modules and plays the role of mediator for those modules
Each subapp communicates with the application through the application channel
Each subapp communicates with its modules through it’s own subapp channel

## Description 

The entry point of the subapp is index.js (sandbox). 
The subapp is build using pages which most of the time is linked to a screen of the app.
The navigation between pages of the subapp is insured by attached router.

## File structure

An example `dashboard` subapp :

```
└── dashboard
    ├── pages
    | └── dashboard-home.js
    ├── sass
    | └── dashboard.scss
    ├── templates
    | └── dashboard-layout.hbs
    | └── dashboard-home-layout.hbs
    ├── views
    | └── dashboard-layout-view.js
    ├── index.js
    └── router.js
```

### Pages 
Usually used to display a screen of the app,
a page could include one or several Modules.

To initialize a page :

```
var Marionette = require('backbone.marionette');

// List of the Modules used in the page
var Example = require('../_modules/example-name');

// A Page is associate to a View Layout
var ExampeLayout = require('../views/example-name-layout-view');

module.exports = Marionette.Object.extend({

  initialize: function(options) {
    // container, layout and parentChannel are initialized in the parent
    this.container = options.container;
    this.layout = new ExampeLayout();
    this.container.show(this.layout);    
    this.parentChannel = options.parentChannel;
    
    // Initializing data
    this.initData();
    // Initializing modules (using previously initialized data)
    this.initModules();
    // Fetch data
    this.fetchData();
  }
  
});
```

### Sass
All the styles needed for the subapp.

### Templates
All the templates needed for the layouts.

### Views
Most of the time it will be a layout-view to be able to structure the subapp or the pages.





