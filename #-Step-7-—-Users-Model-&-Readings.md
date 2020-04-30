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

## Split Signin code block to Signup component

```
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

```
./app/javascript/components/Signip.jsx


```

## User Model Setup

Create a user model and controller. The user model will represent the database table that will hold information about the user while the controller will receive and handle requests to create, read, update, or delete recipes. When a user requests a user, the user controller receives this request and passes it to the user model, which retrieves the requested data from the database. The model then returns the user data as a response to the controller. Finally, this information is displayed in the browser.

Start by creating a user model by using the generate model sub command provided by Rails and by specifying the name of the model along with its columns and data types.

```

```