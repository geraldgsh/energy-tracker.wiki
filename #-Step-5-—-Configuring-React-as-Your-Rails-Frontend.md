Configure Rails to use React on the frontend of the application, instead of its template engine. Take advantage of React rendering to create a more visually appealing homepage.

Rails, with the help of the Webpacker gem, bundles all JavaScript code into packs. These can be found in the packs directory at `app/javascript/packs`. Link these packs in Rails views using the `javascript_pack_tag` helper, and link stylesheets imported into the packs using the `stylesheet_pack_tag` helper. To create an entry point to React environment, add one of these packs to application layout.

First, rename the `app/javascript/packs/hello_react.jsx` file to `app/javascript/packs/Index.jsx`.

Add the following lines of code at the end of the head tag in the application layout file;

```erb
./app/views/layouts/application.html.erb

<!DOCTYPE html>
<html>
  <head>
    <title>Energy Tracker</title>
    <%= csrf_meta_tags %>
    <%= csp_meta_tag %>

    <%= stylesheet_link_tag    'application', media: 'all', 'data-turbolinks-track': 'reload' %>
    <%= javascript_include_tag 'application', 'data-turbolinks-track': 'reload' %>
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
    <%= javascript_pack_tag 'Index' %>
  </head>

  <body>
    <%= yield %>
  </body>
</html>
```

Adding the JavaScript pack to application’s header makes all your JavaScript code available and executes the code in your Index.jsx file on the page whenever you run the app. Along with the JavaScript pack, you also added a meta viewport tag to control the dimensions and scaling of pages on your application.



### Home Container

Since entry file is loaded onto the page, create a React component for homepage. Start by creating a components directory in the app/javascript directory:

```
$ mkdir ~/rails_react_recipe/app/javascript/components
```

The 'containers' (below) will house the component for the homepage, along with other React components in the application. The homepage will contain some text and a call to action button to Login or Signup.

Create a Home.jsx file in the components directory:

```js
app/javascript/containers/Home.jsx

import React from 'react';
// import { Link } from 'react-router-dom';
import Head from '../components/Head';
import Signup from '../components/Signup';

export default () => (
  <div>
    <Head />
    <Signup />     
  </div>  
);
```

### Header Component

Create the following file;

```js
app/javascript/components/Head.jsx

import React from 'react';

const Head = () => (
  <div>
    <nav className="navbar navbar-inverse bg-blue fixed-top">
      <h1 className="navbar-brand abs">Home</h1>
    </nav>>
  </div>  
);

export default Head;
```

### Signup sign in component

Create the following file;

```js
app/javascript/components/Signup.jsx

import React from 'react';

const Signup = () => (
  <div class="container text-content sign-in-up">
    <div className="row justify-content-center">
      <div className="col-md-4 col-md-offset-4">
        <br />
        {/* Nav tabs */}
        <div className="text-center">
          <div className="btn-group">
            <a href="#new" role="tab" data-toggle="tab" className="big btn btn-primary"><i className="fa fa-plus"></i> Create Account</a>
            <a href="#user" role="tab" data-toggle="tab" className="big btn btn-success"><i className="fa fa-user"></i> Login</a>
          </div>
        </div>
        <p className="click2select">Tap to select</p>
        <div className="tab-content">
          <div className="tab-pane fade in active" id="new">
            <br />
            <fieldset>
              <div className="form-group">
                <div className="right-inner-addon">
                  <i className="fa fa-envelope"></i>
                  <input className="form-control input-lg" placeholder="Email" type="text" />
                </div>
              </div>
              <div className="form-group">
                <div className="right-inner-addon">
                  <i className="fa fa-key"></i>
                  <input className="form-control input-lg" placeholder="Password" type="password" />
                </div>           
              </div>
              <div className="form-group">
                <div className="right-inner-addon">
                  <i className="fa fa-key"></i>
                  <input className="form-control input-lg" placeholder="Confirm Password" id="" type="password" />
                </div>
              </div>
              <div className="form-group">
                <select class="custom-select custom-select-md">
                  <option selected>Choose monthly units</option>
                  <option value="1800">1800</option>
                  <option value="2100">2100</option>
                  <option value="2400">2400</option>
                  <option value="2700">2700</option>
                  <option value="3000">3000</option>
                </select>
              </div>
              <div className="form-group">
                <select class="custom-select custom-select-md">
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
                <button className="btn btn-primary btn-lg btn-block"><i className="fa fa-plus"></i> Create Account</button>
              </div>
            </div>
          </div>
          <div className="tab-pane fade" id="user">
            <br />
            <fieldset>
              <div className="form-group">
                <div className="right-inner-addon">
                  <i className="fa fa-envelope"></i>
                  <input className="form-control input-lg" placeholder="Email" type="text" />
                </div>
              </div>
              <div className="form-group">
                <div className="right-inner-addon">
                  <i className="fa fa-key"></i>
                  <input className="form-control input-lg" placeholder="Password" type="password" />
                </div>
              </div>
            </fieldset>
            <br />
            <div className=" text-center">
              <button className="btn btn-primary btn-success"><i className="fa fa-user"></i> LOGIN</button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
);

export default Signup
```

### Navbar component

Create the following file;

```js
app/javascript/components/Navbar.jsx

import React from "react";

const Navbar = () => (
  <footer id="sticky-footer" className="bg-grey fixed-bottom">
    <div className="container text-center">
      <ul className="row foot-row nav nav-pills tablist" role="tablist">
        <li className="col foot-col nav-item">
          <a className="nav-link" data-toggle="pill" href="#readings">
            <i className="fas fa-chart-bar"></i>
            <p>Add Readings</p>
          </a>              
        </li>
        <li className="col foot-col nav-item">
          <a className="nav-link" data-toggle="pill" href="#track">
            <i className="fas fa-chart-line"></i>
            <p>Track.it</p>
          </a>              
        </li>
        <li className="col foot-col nav-item">
          <a className="nav-link" data-toggle="pill" href="#report">
            <i className="fas fa-chart-pie"></i>
            <p>Report</p>
          </a>              
        </li>
        <li className="col foot-col nav-item">
          <a className="nav-link" data-toggle="pill" href="#more">
            <i className="fas fa-ellipsis-h"></i>
            <p>More</p>
          </a>
        </li>
      </ul>
    </div>
  </footer>
);

export default Navbar;
```

### Routes creation

In this code, React is imported and also the Link component from React Router. The Link component creates a hyperlink to navigate from one page to another. Then created and exported a functional component containing some Markup language for your homepage, styled with Bootstrap classes.

Create a routes directory in the app/javascript directory.

```
mkdir ~/energy-tracker/app/javascript/routes
```

The routes directory will contain a few routes with their corresponding components. Whenever any specified route is loaded, it will render its corresponding component to the browser.

In the routes directory, create an Index.jsx file:

```
$ nano ~/energy-tracker/app/javascript/routes/Index.jsx
```

Add the following code to it:


```js
~/energy-tracker/app/javascript/routes/Index.jsx

import React from "react";
import { BrowserRouter as Router, Route, Switch } from "react-router-dom";
import Home from "../containers/Home";

export default (
  <Router>
    <Switch>
      <Route path="/" exact component={Home} />
    </Switch>
  </Router>
);
```

In this Index.jsx route file, a couple of modules was import: the React module that allows us to use React, and the BrowserRouter, Route, and Switch modules from React Router, which together help us navigate from one route to another. Lastly,import Head and Signip component, which will be rendered whenever a request matches the root (/) route. To add more pages to your application, declare a route in this file and match it to the component you want to render for that page.

For React to be aware of the available routes and use them, the routes have to be available at the entry point to the application. To achieve this, you will render your routes in a component that React will render in your entry file.

```js
app/javascript/packs/App.jsx

import React from "react";
import Routes from "../routes/Index";

export default props => <>{Routes}</>;
```

In the `App.jsx` file, React is export and the route files that was created. Then exported a component that renders the routes within fragments. This component will be rendered at the entry point of the application, thereby making the routes available whenever the application is loaded.

Its time to render it in entry file. Open the entry Index.jsx file:

```js
app/javascript/packs/Index.jsx

import React from "react";
import { render } from "react-dom";
import 'bootstrap/dist/css/bootstrap.min.css';
import $ from 'jquery';
import Popper from 'popper.js';
import 'bootstrap/dist/js/bootstrap.bundle.min';
import App from "./App";

document.addEventListener("DOMContentLoaded", () => {
  render(
    <App />,
    document.body.appendChild(document.createElement("div"))
  );
});
```

In this code snippet, React is imported, the render method from ReactDOM, Bootstrap, jQuery, Popper.js, and App component. Using ReactDOM’s render method, render App component in a div element, which was appended to the body of the page. Whenever the application is loaded, React will render the content of the App component inside the div element on the page.

### Add some CSS styles;

```css
app/assets/stylesheets/custom.css.scss

@import 'bootstrap/dist/css/bootstrap';
@import "font-awesome";

$blue: #42B5E8;
$gray: #acafb4;
$green: #22C65B;
$grey: #313944;

.bg-blue {
  background-color: $blue;
}

.bg-grey {
  background-color: $grey;
}

nav {
  h1 {
    color: white;
    font-weight: 600;
  }
}

.navbar-brand.abs {
  text-align: center;
  width: 100%;
}

.text-content {
  margin-top: 70px;
}

#sticky-footer {
  flex-shrink: none;
  height: 50px;
}

.nav-pills 
.nav-link.active,
.nav-pills
.show > .nav-link {
	color: #fff;
	background-color: $blue !important;
}

.tablist {
  .col {
    padding-left: unset;
    padding-right: unset;
  }
}

.nav-pills .nav-link {
  border-radius: 0 !important;
  color: $gray;
  i {
    font-size: 1.5em;
    line-height: 1.3;
  }
  p {
    font-size: 13px;
    line-height: 17px;
  }
}

.nav-link {
  padding: 0 !important;
}

.sign-in-up .left-inner-addon {
  position: relative;
}

.sign-in-up .left-inner-addon input {
  padding-left: 30px;
}

.sign-in-up .left-inner-addon i {
  position: absolute;
  padding: 10px 12px;
  pointer-events: none;
}

.sign-in-up .right-inner-addon {
  position: relative;
}

.sign-in-up .right-inner-addon input {
  padding-right: 30px;
}

.sign-in-up .right-inner-addon i {
  position: absolute;
  right: 0px;
  padding: 17px 12px;
  pointer-events: none;
}

.sign-in-up .click2select {
  text-align: center;
  margin-top: 1em;
}

.sign-in-up .paywith {
  padding: 12px 12px 0 0;
  margin: 0;
  font-weight: bold;
}
.btn-danger, .btn-danger:hover {
  background-color: $green;
  border-color: $green;
}
.btn-primary, .btn-primary:hover {
  background-color: $blue;
  border-color: $blue;
}
  input[type="text"], input[type="password"], .btn {
  border-radius: 0px;
}
```
