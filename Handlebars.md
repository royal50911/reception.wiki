### What is Handlebars
[Handlebars](http://handlebarsjs.com/) is a templating engine based on the Mustache templating engine. It is extremely robust and provides numerous [features](https://github.com/wycats/handlebars.js#differences-between-handlebarsjs-and-mustache).

### Usage
Receptional uses Handlebars to dynamically generate pages for the frontend portion of our application.

### Configuration
Download Handlebars [here](http://handlebarsjs.com/installation.html). Put downloaded files in the `node_modules` directory. In `app.js`, load handlebars.js with `var handlebars = require('express-handlebars');`, then set it as the view engine with `app.engine('handlebars', handlebars({defaultLayout: 'layout'}));`
`app.set('view engine', 'handlebars');`. Then, duplicate all the `.html` views if any have been made already, and change the `.html` extensions to `.handlebars`, and link the views and controllers with routes in `app.js`.

### Tips
Handlebars partials save a lot of code duplication, and Handlebars helpers include some very convenient features such as iteration with the `{{#each}} {{/each}}` block and conditionals with the `{{#if}} {{/if}}`, `{{else if}}`, and `{{else}}` blocks.