### Create Reading model

```
$ rails generate model reading bedroom:integer study:integer garage:integer living:integer kitchen:integer guest:integer consumption:integer available:integer saved:integer
      invoke  active_record
      create    db/migrate/20200505184926_create_readings.rb
      create    app/models/reading.rb
      invoke    test_unit
      create      test/models/reading_test.rb
      create      test/fixtures/readings.yml
```

### Add validation for Reading model

```ruby
app/models/Reading.rb

class Reading < ApplicationRecord
  belongs_to :user
  validates :bedroom, presence: true
  validates :study, presence: true
  validates :garage, presence: true
  validates :living, presence: true
  validates :kitchen, presence: true
  validates :guest, presence: true
  validates :consumption, presence: true
  validates :available, presence: true
  validates :saved, presence: true
end
```

### Edit user model

```ruby
app/model/user.rb

class User < ApplicationRecord
  has_secure_password
  has_many :readings
  validates :name, presence: true, length: { minimum: 3, maximum: 100 }
  validates :email, presence: true, format: { with: URI::MailTo::EMAIL_REGEXP }, uniqueness: true
  validates :units, presence: true
  validates :target, presence: true
end
```

### Migrate DB

```
$ rails db:migrate
== 20200505184926 CreateReadings: migrating ===================================
-- create_table(:readings)
   -> 0.9477s
== 20200505184926 CreateReadings: migrated (0.9485s) ==========================
```

### Generate a DB table to associate readings to user via migration

```
$ rails g migration add_user_id_to_readings user:references
      invoke  active_record
      create    db/migrate/20200505190744_add_user_id_to_readings.rb
```

### Migrate association DB

```
$ rails db:migrate
== 20200505190744 AddUserIdToReadings: migrating ==============================
-- add_reference(:readings, :user, {:null=>false, :foreign_key=>true})
   -> 0.2544s
== 20200505190744 AddUserIdToReadings: migrated (0.2551s) =====================
```

### Edit newly migrated DB file

```
db/migrate/timestamp_add_user_id_to_readings.rb

class AddUserIdToReadings < ActiveRecord::Migration[6.0]
  def change
    add_reference :readings, :user, null: false, foreign_key: true
  end
end
```

### Map the routes for the reading actions

```ruby
config/routes.rb
.
.
    resources :readings, only: %i[create destroy index show]
.
.
```

### Generate Reading Controller for view to model association

```
$ rails generate controller readingsrails generate controller readings index create show destroy -j=false -y=false --skip-template-engine --no-helper
      create  app/controllers/readings_controller.rb
      invoke  erb
      create    app/views/readings
      invoke  test_unit
      create    test/controllers/readings_controller_test.rb
      invoke  helper
      create    app/helpers/readings_helper.rb
      invoke    test_unit
      invoke  assets
      invoke    scss
      create      app/assets/stylesheets/readings.scss
```

n this command, you created a Recipes controller in an api/v1 directory with an index, create, show, and destroy action. The index action will handle fetching all your recipes, the create action will be responsible for creating new recipes, the show action will fetch a single recipe, and the destroy action will hold the logic for deleting a recipe.

You also passed some flags to make the controller more lightweight, including:

* `-j=false` which instructs Rails to skip generating associated JavaScript files.
* `-y=false` which instructs Rails to skip generating associated stylesheet files.
* `--skip-template-engine`, which instructs Rails to skip generating Rails view files, since React is handling your front-end needs.
* `--no-helper`, which instructs Rails to skip generating a helper file for your controller.

### Edit create and show in Readings controller

```ruby
app/controllers/readings_controller.rb

class ReadingsController < ApplicationController
  before_action :logged_in?

  def create
    @reading = current_user.readings.build(reading_params)
    if @reading.save
      render json: {
        code: 200
      }
    else
      render json: {
        code: 400,
        errors: @user.errors.messages
      }
    end
  end

  def index
    render json: {
      code: 200,
      data: Reading.all.as_json(
        only: %i[id bedroom study garage living kitchen guest consumption available saved]
      )
    }
  end

  def show
    render json: {
      code: 200,
      data: Reading.find(params[:id]).as_json(
        only: %i[id bedroom study garage living kitchen guest consumption available saved],
        include: {
          users: { only: %i[id unit target] }
        }
      )
    }
  end

  def find_read
    @read = Reading.find(params[:id])
  end

  private

  def reading_params
    params.require(:micropost).permit(:bedroom, :study, :garage, :living, :kitchen, :guest, :consumption, :available, :saved)
  end

end

```