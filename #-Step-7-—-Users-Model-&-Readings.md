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

### User Model Setup

Create a user model and controller. The user model will represent the database table that will hold information about the user while the controller will receive and handle requests to create, read, update, or delete recipes. When a user requests a user, the user controller receives this request and passes it to the user model, which retrieves the requested data from the database. The model then returns the user data as a response to the controller. Finally, this information is displayed in the browser.

Start by creating a user model by using the generate model sub command provided by Rails and by specifying the name of the model along with its columns and data types.

```

```