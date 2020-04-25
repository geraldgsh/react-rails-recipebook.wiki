```
$ rails g controller Homepage index
      create  app/controllers/homepage_controller.rb
       route  get 'homepage/index'
      invoke  erb
      create    app/views/homepage
      create    app/views/homepage/index.html.erb
      invoke  helper
      create    app/helpers/homepage_helper.rb
      invoke  assets
      invoke    scss
      create      app/assets/stylesheets/homepage.scss
```

##### Edit route
```
config/routes.rb

Rails.application.routes.draw do
  root 'homepage#index'
  # For details on the DSL available within this file, see http://guides.rubyonrails.org/routing.html
end
```

##### Run server
```
rails s --binding=127.0.0.1
```

##### Delete the contents of the ~/rails_react_recipebook/app/views/homepage/index.html.erb

```html
<h1>Homepage#index</h1>
<p>Find me in app/views/homepage/index.html.erb</p>
```