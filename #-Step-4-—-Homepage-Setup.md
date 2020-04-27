The homepage will serve as the landing page when users first visit the application.

In the MVC pattern, controller receive specific requests and pass them along to the appropriate model or view. Currently rhe application displays the Rails welcome page when the root URL is loaded in the browser. To change this, create a controller and view for the homepage and match it to a route.

Rails provides a controller generator for creating a controller. The controller generator receives a controller name, along with a matching action.

Official rails [documentation](https://guides.rubyonrails.org/action_controller_overview.html)

```
$ rails g controller Homepage index

      create  app/controllers/homepage_controller.rb
       route  get 'homepage/index'
      invoke  erb
      create    app/views/homepage
      create    app/views/homepage/index.html.erb
      invoke  test_unit
      create    test/controllers/homepage_controller_test.rb
      invoke  helper
      create    app/helpers/homepage_helper.rb
      invoke    test_unit
      invoke  assets
      invoke    scss
      create      app/assets/stylesheets/homepage.scss
```

