## Description 

Each subapp manage its modules and plays the role of mediator for those modules, it communicates with the application through the application channel and with its modules through it’s own subapp channel. It has its own router which will help to navigate between pages.

The entry point of the subapp is index.js (sandbox). 
The subapp is build using pages which most of the time is linked to a screen of the app.
The navigation between pages of the subapp is insured by attached router.

## File structure

An example `subapp` subapp :

```
└── subapp
    ├── pages
    | └── subapp-home.js
    ├── sass
    | └── subapp.scss
    ├── templates
    | └── subapp-layout.hbs
    | └── subapp-home-layout.hbs
    ├── views
    | └── subapp-layout-view.js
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