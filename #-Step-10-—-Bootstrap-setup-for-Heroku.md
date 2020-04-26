Tweak assets pipeline in rails 6 with Webpacker;

### Step 1:

```
$ yarn add bootstrap@4.4.1 jquery popper.js

[1/4] Resolving packages...
[2/4] Fetching packages...
[3/4] Linking dependencies...
[4/4] Building fresh packages...
success Saved lockfile.
success Saved 3 new dependencies.
info Direct dependencies
├─ bootstrap@4.4.1
├─ jquery@3.5.0
└─ popper.js@1.16.1
info All dependencies
├─ bootstrap@4.4.1
├─ jquery@3.5.0
└─ popper.js@1.16.1
Done in 16.85s.
```

### Step 2: 

In `config/webpack/environment.js` add the following:

```ruby
const { environment } = require('@rails/webpacker')

const webpack = require('webpack')
environment.plugins.append('Provide', new webpack.ProvidePlugin({
  $: 'jquery',
  jQuery: 'jquery',
  Popper: ['popper.js', 'default']
}))

module.exports = environment
```

### Step 3:

In `app/javascript/packs/application.js` add the following:

```ruby
import 'bootstrap'
import './src/application.scss'
```

### Step 4:

Create the following folder `app/javascript/packs/src` and create the file `application.scss` and place `@import '~bootstrap/scss/bootstrap'`;