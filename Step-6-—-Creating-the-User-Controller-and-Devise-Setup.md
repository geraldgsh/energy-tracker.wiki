### Devise Setup 

Flexible authentication solution for Rails with Warden. With Devise, creating a User that can log in and out of your application is so simple because Devise takes care of all the controllers necessary for user creation (`users_controller`) and for user sessions (`users_sessions_controller`). It handles authentication with bcrypt, eliminating the need to hash and salt passwords manually.

##### Add devise to the gemfile located in project root folder;

```
./gemfile

gem 'devise'
```

##### Then run `bundle install` on terminal.

##### Run the devise installer:

```
rails g devise:install
      create  config/initializers/devise.rb
      create  config/locales/devise.en.yml
.
.
```

Then, following along with the 4 printed instructions we get after it runs, we'll add default_url_options for action mailer to the development environment file on line 38.

```
# config/environments/development.rb
config.action_mailer.default_url_options = { host: 'localhost', port: 3000 }
```

##### Add some flash messages above the yield tag in our application layout:

```erb
app/views/layouts/application.html.erb

  <p class="notice"><%= notice %></p>
  <p class="alert"><%= alert %></p>
```

##### Skip steps 2 and 4 since we've already got a root route. Customize the login and signup forms, run;

```
$ rails g devise:views
      invoke  Devise::Generators::SharedViewsGenerator
      create    app/views/devise/shared
      create    app/views/devise/shared/_error_messages.html.erb
      create    app/views/devise/shared/_links.html.erb
.
.
```

##### Create users:

```
$ rails generate devise User
      invoke  active_record
      create    db/migrate/20200429213221_devise_create_users.rb
      create    app/models/user.rb
      invoke    test_unit
      create      test/models/user_test.rb
      create      test/fixtures/users.yml
      insert    app/models/user.rb
       route  devise_for :users
```

##### Add addition name column to users table:

```
$ rails generate migration add_name_to_users name:string
      invoke  active_record
      create    db/migrate/20200429213256_add_name_to_users.rb
```

##### To add our table run;

```
$ rails db:migrate
== 20200429213221 DeviseCreateUsers: migrating ================================
-- create_table(:users)
   -> 0.2024s
-- add_index(:users, :email, {:unique=>true})
   -> 0.0946s
-- add_index(:users, :reset_password_token, {:unique=>true})
   -> 0.0577s
== 20200429213221 DeviseCreateUsers: migrated (0.3574s) =======================

== 20200429213256 AddNameToUsers: migrating ===================================
-- add_column(:users, :name, :string)
   -> 0.0034s
== 20200429213256 AddNameToUsers: migrated (0.0040s) ==========================
```

##### Add preferences to users table

User preference includes
1. Monthly purchased units (i.e. 1800, 2100, 2400, 2700, 3000)
2. Monthly target saving (i.e. 5%, 10%, 15%, 20%)

```
$ rails generate migration add_preference_to_users units:string target: string
      invoke  active_record
      create    db/migrate/20200429224210_add_preference_to_users.rb
```

##### Invoke User table modification

```
$ rails db:migrate
== 20200429224210 AddPreferenceToUsers: migrating =============================
-- add_column(:users, :units, :string)
   -> 0.0046s
-- add_column(:users, :target, :string)
   -> 0.0025s
-- add_column(:users, :string, :string)
   -> 0.0019s
```

##### Edit routes files

```ruby
# config/routes.rb

Rails.application.routes.draw do
  devise_for :users, controllers: { registrations: 'users/registrations' }
.
.
```

##### Generate devise controller;

```
$ rails generate devise:controllers users

      create  app/controllers/users/confirmations_controller.rb
      create  app/controllers/users/passwords_controller.rb
      create  app/controllers/users/registrations_controller.rb
      create  app/controllers/users/sessions_controller.rb
      create  app/controllers/users/unlocks_controller.rb
      create  app/controllers/users/omniauth_callbacks_controller.rb
===============================================================================

Some setup you must do manually if you haven't yet:

  Ensure you have overridden routes for generated controllers in your routes.rb.
  For example:

    Rails.application.routes.draw do
      devise_for :users, controllers: {
        sessions: 'users/sessions'
      }
    end

===============================================================================
```

##### Edit Registration Controller

```ruby
# app/controller/users/registration_controller.rb

class Users::RegistrationsController < Devise::RegistrationsController
  before_action :configure_sign_up_params, only: [:create]
  before_action :configure_account_update_params, only: [:update]

  # GET /resource/sign_up
  def new
    super
  end

  # POST /resource
  def create
    super
  end

  # GET /resource/edit
  def edit
    super
  end

  # PUT /resource
  def update
    super
  end

  # DELETE /resource
  def destroy
    super
  end

  def cancel
    super
  end

  def configure_sign_up_params
    devise_parameter_sanitizer.permit(:sign_up, keys: %i[name email password password_confirmation])
  end

  def configure_account_update_params
    devise_parameter_sanitizer.permit(:account_update,
                                      keys: %i[name email password password_confirmation current_password])
  end
end
```



### User Model Setup

Create a user model and controller. The user model will represent the database table that will hold information about the user while the controller will receive and handle requests to create, read, update, or delete recipes. When a user requests a user, the user controller receives this request and passes it to the user model, which retrieves the requested data from the database. The model then returns the user data as a response to the controller. Finally, this information is displayed in the browser.

Start by creating a user model by using the generate model sub command provided by Rails and by specifying the name of the model along with its columns and data types.

```

```