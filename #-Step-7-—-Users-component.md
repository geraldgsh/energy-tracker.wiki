## Gravatar Setup

Gravatar stands for Globally Recognized Avatar. It is globally recognized because millions of people and websites use them. Most popular applications like WordPress have built-in support for Gravatar. When a user leaves a comment (with email) on a site that supports Gravatar, it pulls their Globally Recognized Avatar from Gravatar servers. Then that picture is shown next to the comment. This allows each commenter to have their identity through out the world wide web.

[source](https://www.wpbeginner.com/beginners-guide/what-is-gravatar-and-why-you-should-start-using-it-right-away/)

For the purpose of this project, Gravatar will be used profile pictures.

```ruby
# app/helpers/users_helper.rb

module UsersHelper

  # Returns the Gravatar for the given user.
  def gravatar_for(user, size: 80)
    gravatar_id = Digest::MD5::hexdigest(user.email.downcase)
    gravatar_url = "https://secure.gravatar.com/avatar/#{gravatar_id}?s=#{size}"
    image_tag(gravatar_url, alt: user.name, class: "gravatar")
  end
end
```

## Change Signup function to a class

##### Build Class and add constructor;

```js
./app/javascript/components/Signup.jsx

class Signup extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      name: '',
      email: '',
      password: '',
      units: '',
      target: '',
    }
  }
.
.
``` 

##### Add eventhandlers and functions
1. handleChange to pass values to set state
2. onSubmit send user inputs to users controlller (see `config/routes.rb`)

```js
./app/javascript/components/Signup.jsx

.
.
  handleChange(e) {
    this.setState(
      {
        [e.target.id]: e.target.value
      }
    )
  }
  onSubmit(e) {
    e.preventDefault();
    let { name, email, password, units, target } = this.state;
    
    axios.post("/api/users", {      
        name, email, password, units, target,      
    })
      .then(response => response.data)
      .then(response => {
        if (response.code == 400) {
          console.log(response);
          this.setState({
            errors: response.errors,
          })
        } else if (response.code == 200) {
          this.setState({
            name: "",
            email: "",
            password: "",
            units: "",
            target: "",
            errors: {},
          })
        }
      }
    )
  }
.
.
```

##### Build render and event listeners for signup

1. Render DOM
2. Listens for input and click events to pass functions on with argument.

```js
./app/javascript/components/Signup.jsx
.
.
  render() {
    let { name, email, password, units, target } = this.state;
    return (
      <div className="container text-content sign-in-up">
        <div className="row justify-content-center">
          <div className="col-md-4 col-md-offset-4">
            <br />
            {/* Nav tabs */}
            <div className="text-center">
              <div className="btn-group">
                <a href="#new" role="tab" data-toggle="tab" className="big btn btn-primary">
                  <i className="fa fa-plus" />
                  {' '}
                  Create Account
                </a>
                <a href="#user" role="tab" data-toggle="tab" className="big btn btn-success">
                  <i className="fa fa-user" />
                  {' '}
                  Login
                </a>
              </div>
            </div>
            <p className="click2select">Tap to select</p>
            <div className="tab-content">
              <div className="tab-pane fade in active" id="new">
                <br />
                <fieldset>
                  <div className="form-group">
                    <div className="right-inner-addon">
                      <i className="fa fa-user" />
                      <input
                        className="form-control input-lg" 
                        placeholder="Name" 
                        type="text" 
                        id="name"
                        value={name}
                        onChange={e => this.handleChange(e)}
                      />
                    </div>
                  </div>
                  <div className="form-group">
                    <div className="right-inner-addon">
                      <i className="fa fa-envelope" />
                      <input 
                        className="form-control input-lg" 
                        placeholder="Email" 
                        type="text"
                        id="email" 
                        value={email}
                        onChange={e => this.handleChange(e)}
                      />
                    </div>
                  </div>
                  <div className="form-group">
                    <div className="right-inner-addon">
                      <i className="fa fa-key" />
                      <input 
                        className="form-control input-lg" 
                        placeholder="Password" 
                        type="password"
                        id="password"
                        value={password}
                        onChange={e => this.handleChange(e)}
                      />
                    </div>
                  </div>
                  <div className="form-group">
                    <div className="right-inner-addon">
                      <i className="fa fa-key" />
                      <input 
                        className="form-control input-lg" 
                        placeholder="Password" 
                        type="password"
                        id="password"
                        value={password}
                        onChange={e => this.handleChange(e)}
                      />
                    </div>
                  </div>
                  <div className="form-group">
                    <select 
                      className="custom-select custom-select-md"
                      id="units"
                      value={units}
                      onChange={e => this.handleChange(e)}
                    >
                      <option selected>Choose monthly units</option>
                      <option value="1800">1800</option>
                      <option value="2100">2100</option>
                      <option value="2400">2400</option>
                      <option value="2700">2700</option>
                      <option value="3000">3000</option>
                    </select>
                  </div>
                  <div className="form-group">
                    <select 
                      className="custom-select custom-select-md"
                      id="target"
                      value={target}
                      onChange={e => this.handleChange(e)}
                    >
                      <option selected>Choose month target savings</option>
                      <option value="5">5%</option>
                      <option value="10">10%</option>
                      <option value="15">15%</option>
                      <option value="20">20%</option>
                      <option value="25">25%</option>
                    </select>
                  </div>
                </fieldset>
                <hr />
                <div className="tab-content">
                  <div className="tab-pane active text-center" id="pp">
                    <button 
                      className="btn btn-primary btn-lg btn-block" 
                      type="submit"
                      onClick={(e) => this.onSubmit(e)}
                    >
                      <i className="fa fa-plus" />
                      {' '}
                      Create Account
                    </button>
                  </div>
                </div>
              </div>
              <Signin />
            </div>
          </div>
        </div>
      </div>
    )
  }
.
.
```

## Split Signin code block from Signup component

```js
./app/javascript/components/Signin.jsx

import React from 'react';

const Signin = () => (
  <div className="tab-pane fade" id="user">
    <br />
    <fieldset>
      <div className="form-group">
        <div className="right-inner-addon">
          <i className="fa fa-envelope" />
          <input className="form-control input-lg" placeholder="Email" type="text" />
        </div>
      </div>
      <div className="form-group">
        <div className="right-inner-addon">
          <i className="fa fa-key" />
          <input className="form-control input-lg" placeholder="Password" type="password" />
        </div>
      </div>
    </fieldset>
    <br />
    <div className=" text-center">
      <button className="btn btn-primary btn-success" type="button">
        <i className="fa fa-user" />
        {' '}
        LOGIN
      </button>
    </div>
  </div>
)

export default Signin;
```

```js
./app/javascript/components/Signup.jsx

import React from 'react';
import axios from "axios"
import Signin from './Signin'

class Signup extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      name: '',
      email: '',
      password: '',
      units: '',
      target: '',
    }
  }
  handleChange(e) {
    this.setState(
      {
        [e.target.id]: e.target.value
      }
    )
  }
  onSubmit(e) {
    e.preventDefault();
    let { name, email, password, units, target } = this.state;
    
    axios.post("/api/users", {
      users: {
        name, email, password, units, target
      }
    })
    .then(response => response.data)
    .then(response => {
      if (response.code === 200) {
        this.setState({
          name: '',
          email: '',
          password: '',
          units: '',
          target: '',
        })
      } else if (response.code == 400) {
        console.log(error.response);
      }
    })
  }
  render() {
    let { name, email, password, units, target } = this.state;
    return (
      <div className="container text-content sign-in-up">
        <div className="row justify-content-center">
          <div className="col-md-4 col-md-offset-4">
            <br />
            {/* Nav tabs */}
            <div className="text-center">
              <div className="btn-group">
                <a href="#new" role="tab" data-toggle="tab" className="big btn btn-primary">
                  <i className="fa fa-plus" />
                  {' '}
                  Create Account
                </a>
                <a href="#user" role="tab" data-toggle="tab" className="big btn btn-success">
                  <i className="fa fa-user" />
                  {' '}
                  Login
                </a>
              </div>
            </div>
            <p className="click2select">Tap to select</p>
            <div className="tab-content">
              <div className="tab-pane fade in active" id="new">
                <br />
                <fieldset>
                  <div className="form-group">
                    <div className="right-inner-addon">
                      <i className="fa fa-user" />
                      <input
                        className="form-control input-lg" 
                        placeholder="Name" 
                        type="text" 
                        id="name"
                        value={name}
                        onChange={e => this.handleChange(e)}
                      />
                    </div>
                  </div>
                  <div className="form-group">
                    <div className="right-inner-addon">
                      <i className="fa fa-envelope" />
                      <input 
                        className="form-control input-lg" 
                        placeholder="Email" 
                        type="text"
                        id="email" 
                        value={email}
                        onChange={e => this.handleChange(e)}
                      />
                    </div>
                  </div>
                  <div className="form-group">
                    <div className="right-inner-addon">
                      <i className="fa fa-key" />
                      <input 
                        className="form-control input-lg" 
                        placeholder="Password" 
                        type="password"
                        id="password"
                        value={password}
                        onChange={e => this.handleChange(e)}
                      />
                    </div>
                  </div>
                  <div className="form-group">
                    <div className="right-inner-addon">
                      <i className="fa fa-key" />
                      <input 
                        className="form-control input-lg" 
                        placeholder="Password" 
                        type="password"
                        id="password"
                        value={password}
                        onChange={e => this.handleChange(e)}
                      />
                    </div>
                  </div>
                  <div className="form-group">
                    <select 
                      className="custom-select custom-select-md"
                      id="units"
                      value={units}
                      onChange={e => this.handleChange(e)}
                    >
                      <option selected>Choose monthly units</option>
                      <option value="1800">1800</option>
                      <option value="2100">2100</option>
                      <option value="2400">2400</option>
                      <option value="2700">2700</option>
                      <option value="3000">3000</option>
                    </select>
                  </div>
                  <div className="form-group">
                    <select 
                      className="custom-select custom-select-md"
                      id="target"
                      value={target}
                      onChange={e => this.handleChange(e)}
                    >
                      <option selected>Choose month target savings</option>
                      <option value="5">5%</option>
                      <option value="10">10%</option>
                      <option value="15">15%</option>
                      <option value="20">20%</option>
                      <option value="25">25%</option>
                    </select>
                  </div>
                </fieldset>
                <hr />
                <div className="tab-content">
                  <div className="tab-pane active text-center" id="pp">
                    <button 
                      className="btn btn-primary btn-lg btn-block" 
                      type="submit"
                      onClick={(e) => this.onSubmit(e)}
                    >
                      <i className="fa fa-plus" />
                      {' '}
                      Create Account
                    </button>
                  </div>
                </div>
              </div>
              <Signin />
            </div>
          </div>
        </div>
      </div>
    )
  }
}

export default Signup;
```

## User Model Setup

Create a user model and controller. The user model will represent the database table that will hold information about the user while the controller will receive and handle requests to create, read, update, or delete recipes. When a user requests a user, the user controller receives this request and passes it to the user model, which retrieves the requested data from the database. The model then returns the user data as a response to the controller. Finally, this information is displayed in the browser.

Start by creating a user model by using the generate model sub command provided by Rails and by specifying the name of the model along with its columns and data types.

```

```