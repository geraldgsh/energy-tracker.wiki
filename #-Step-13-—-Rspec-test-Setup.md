## Add RSpec in gemfile

Ensure rspec-rails present in both the :development and :test groups of your app’s Gemfile:

```
/gemfile

group :development, :test do
  gem 'rspec-rails', '~> 4.0'
end
```

## Install RSpec Gem

In app root directory run the following command in terminal

```
# Download and install
$ bundle update
$ bundle install
$ bundle update rspec-rails

# Generate boilerplate configuration files
# (check the comments in each generated file for more information)
$ rails generate rspec:install
      create  .rspec
      create  spec
      create  spec/spec_helper.rb
      create  spec/rails_helper.rb
```

## Install RSpec user model

Create boilerplate specs with rails generate after coding is complete

```
$ rails generate rspec:model user

```

```ruby
/rspec/models/user_spec.rb
require 'rails_helper'

RSpec.describe User, type: :model do
  before :each do
    User.create(name: 'test', email: 'test@test.com', password: "foobar", password_confirmation: "foobar")
  end

  describe '#name' do
    before :each do
      User.create(name: 'test', email: 'test@test.com', password: "foobar", password_confirmation: "foobar")
    end
    it 'doesnt take user without the name' do
      user = User.new
      user.name = nil
      user.valid?
      expect(user.errors[:name]).to include("can't be blank")

      user.name = 'test'
      user.valid?
      expect(user.errors[:name]).to_not include("can't be blank")
    end
  end

  describe '#email' do
    it 'validates for presence of email adress' do
      user = User.new
      user.name = 'test3334'
      user.email = ''
      user.valid?
      expect(user.errors[:email]).to include("can't be blank")

      user.email = 'test3334@gmail.com'
      user.valid?
      expect(user.errors[:email]).to_not include("can't be blank")
    end

    it 'validates for format of email adress' do
      user = User.new
      user.name = 'test9999'
      user.email = 'testtest..com'
      user.valid?
      expect(user.errors[:email]).to include('is invalid')

      user.email = 'test9999@gmail.com'
      user.valid?
      expect(user.errors[:email]).to_not include('is valid')
    end

  it 'validates email uniqueness' do
      user = User.new
      user.name = 'test'
      user.email = 'test@test.com'
      user.password = 'foobar'
      user.valid?
      expect(user.errors[:email]).to_not include('has already been taken')

      user.name = 'greenpeace'
      user.email = 'greenpeace@test.com'
      expect(user.errors[:email]).to_not include('accepted')
      
    end
  end

  describe '#password' do
    it 'validates the presence of password' do
      user = User.new
      user.name = 'test12'
      user.email = 'test12@test.com'
      user.password = ''
      user.valid?
      expect(user.errors[:password]).to include("can't be blank")

      user.password = '123456'
      expect(user.errors[:password]).to_not eql(false)
    end

    it 'validates the password confirmation' do
      user = User.new
      user.name = 'test13'
      user.email = 'test13@test.com'
      user.password = '1234567'
      user.password_confirmation = '123456'
      user.valid?
      expect(user.errors[:password_confirmation]).to include("doesn't match Password")

      user.password_confirmation = '1234567'
      expect(user.errors[:password_confirmation]).to_not eql(false)
    end

    it 'validates the wrong password length' do
      user = User.new
      user.name = 'test12'
      user.email = 'test12@test.com'
      user.password = '1'
      user.valid?
      expect(user.errors[:password]).to include("is too short (minimum is 6 characters)")
      
      user.password_confirmation = '123'
      expect(user.valid?).to eql(false)      
    end
  end
end

```

## Run user model test with the following command in terminal

```
$ bundle exec rspec spec/models
.......

Finished in 0.26756 seconds (files took 2.63 seconds to load)
7 examples, 0 failures
```

##  Install RSpec Reading model controller

```ruby
$ rails generate rspec:model reading
      create  spec/models/reading_spec.rb

spec/models/reading_spec.rb

require 'rails_helper'

RSpec.describe Reading, type: :model do
  before :each do
    @user = User.create(name: 'test', email: 'test@test.com', password: 'foobar')
  end
  describe 'content' do
    it 'should not be empty' do
      @reading = @user.readings.build(bedroom: '')
      expect(@reading.valid?).to eql(false)
      expect(@reading.errors.messages[:bedroom]).to include("can't be blank")
    end
    it 'should not be empty' do
      @reading = @user.readings.build(study: '')
      expect(@reading.valid?).to eql(false)
      expect(@reading.errors.messages[:study]).to include("can't be blank")
    end
    it 'should not be empty' do
      @reading = @user.readings.build(garage: '')
      expect(@reading.valid?).to eql(false)
      expect(@reading.errors.messages[:bedroom]).to include("can't be blank")
    end
    it 'should not be empty' do
      @reading = @user.readings.build(living: '')
      expect(@reading.valid?).to eql(false)
      expect(@reading.errors.messages[:living]).to include("can't be blank")
    end
    it 'should not be empty' do
      @reading = @user.readings.build(kitchen: '')
      expect(@reading.valid?).to eql(false)
      expect(@reading.errors.messages[:kitchen]).to include("can't be blank")
    end
    it 'should not be empty' do
      @reading = @user.readings.build(guest: '')
      expect(@reading.valid?).to eql(false)
      expect(@reading.errors.messages[:guest]).to include("can't be blank")
    end
    it 'should not be empty' do
      @reading = @user.readings.build(consumption: '')
      expect(@reading.valid?).to eql(false)
      expect(@reading.errors.messages[:consumption]).to include("can't be blank")
    end
    it 'should not be empty' do
      @reading = @user.readings.build(available: '')
      expect(@reading.valid?).to eql(false)
      expect(@reading.errors.messages[:available]).to include("can't be blank")
    end
    it 'should not be empty' do
      @reading = @user.readings.build(saved: '')
      expect(@reading.valid?).to eql(false)
      expect(@reading.errors.messages[:saved]).to include("can't be blank")
    end
    it 'should have an user' do
      @reading = Reading.new(bedroom: 'A' * 10)
      expect(@reading.valid?).to eql(false)
      expect(@reading.errors.messages[:user]).to include('must exist')
    end
  end
end
```

## Run all model test with the following command in terminal

```
$ bundle exec rspec spec/models
.......

Finished in 0.26756 seconds (files took 2.63 seconds to load)
7 examples, 0 failures
```

# RSpec for API request

## Add gems

```ruby
/gemfile

group :test do
  gem 'database_cleaner'
  gem 'factory_bot_rails'
  gem 'shoulda-matchers'
end
```

## Create helper

```ruby
spec/support/request_spec_helper.rb

require 'rails_helper'

RSpec.describe "Users", type: :request do
  let! (:users) { create_list(:user, 15) }
  let (:user_id) { users.last.id }

  describe 'Get /api/v1/users' do
    before { get '/api/v1/users' }

    it 'return all users' do
      expect(json).not_to be_empty
      expect(json["data"].size).to eq(15)
    end

    it 'return status code 200' do
      expect(response).to have_http_status(200)
    end
  end

  describe 'GET /api/v1/users/:id' do
    before { get "/api/v1/users/#{user_id}" }

    context 'when userexists' do
      it 'resturns the user' do
        expect(json).not_to be_empty
        expect(json["data"]["id"]).to eq(user_id)
      end

      it 'returns status code 200' do
        expect(response).to have_http_status(200)
      end
    end
  end
  context 'when user does not exist' do
    let(:user_id) { 9 }
    it 'returns nil' do
      expect(response).to eq(nil)
    end
  end
end

describe 'POST /api/v1/users' do
  let! (:valid_attributes) { { name: 'Bruce Wayne', email: 'batman@email.com', password: 'password', password_confirmation: 'password', units: 1800, target: 5 } }

  context 'when the request is valid' do
    before { post '/api/v1/users', params: valid_attributes }

    it 'returns status code 200 when request is accepted' do
      expect(response).to have_http_status(200)
    end
  end

  context 'when the request is invalid' do
    before { post '/api/v1/users', params: { name: ' ', email: ' ', password: 'password', password_confirmation: 'password', units: 1800, target: 5 } }

    it 'return status code 400' do
      expect(json["code"]).to eq(400)
    end

    it 'returns a validation error message' do
      expect(response.body).to match(/can't be blank/)
    end
  end
end
```

## Create RSpec for users controller

```
$ rails g rspec:controller users
      create  spec/requests/users_request_spec.rb
```

## Build user factory

```ruby
spec/factories/users.rb

FactoryBot.define do
  factory :user do
    name { Faker::Name.name }
    email { Faker::Internet.email }
    password { "somepassword" }
    password_confirmation { "somepassword"}
    units { 1800 }
    target { 5 }
  end
end
```

## Build Test cases for users

```ruby
spec/requests/user_request_spec.rb

require 'rails_helper'

RSpec.describe "Users", type: :request do
  let! (:users) { create_list(:user, 15) }
  let (:user_id) { users.last.id }

  describe 'Get /api/v1/users' do
    before { get '/api/v1/users' }

    it 'return all users' do
      expect(json).not_to be_empty
      expect(json["data"].size).to eq(15)
    end

    it 'return status code 200' do
      expect(response).to have_http_status(200)
    end
  end

  describe 'GET /api/v1/users/:id' do
    before { get "/api/v1/users/#{user_id}" }

    context 'when userexists' do
      it 'resturns the user' do
        expect(json).not_to be_empty
        expect(json["data"]["id"]).to eq(user_id)
      end

      it 'returns status code 200' do
        expect(response).to have_http_status(200)
      end
    end
  end
  context 'when user does not exist' do
    let(:user_id) { 9 }
    it 'returns nil' do
      expect(response).to eq(nil)
    end
  end
end

describe 'POST /api/v1/users' do
  let! (:valid_attributes) { { name: 'Bruce Wayne', email: 'batman@email.com', password: 'password', password_confirmation: 'password', units: 1800, target: 5 } }

  context 'when the request is valid' do
    before { post '/api/v1/users', params: valid_attributes }

    it 'returns status code 200 when request is accepted' do
      expect(response).to have_http_status(200)
    end
  end

  context 'when the request is invalid' do
    before { post '/api/v1/users', params: { name: ' ', email: ' ', password: 'password', password_confirmation: 'password', units: 1800, target: 5 } }

    it 'return status code 400' do
      expect(json["code"]).to eq(400)
    end

    it 'returns a validation error message' do
      expect(response.body).to match(/can't be blank/)
    end
  end
end
```

## Create RSpec for readings controller

```
$ rails g rspec:controller readings
      create  spec/requests/readings_request_spec.rb
```