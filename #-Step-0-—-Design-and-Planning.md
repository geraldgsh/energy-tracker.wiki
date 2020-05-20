## Page Architecture

![Design](https://github.com/geraldgsh/energy-tracker/blob/feature/app/assets/images/design-diagram.jpg?raw=true)

## Files and folder structure for Frontend (React)

```
energy-tracker
├── app
    ├── javascript
        ├── Actions
        │   └──index.js
        │
        ├── Components
        │   ├── addReading
        │   |   ├── ReadingForm.jsx
        │   |   └── Rooms.jsx
        │   |
        │   ├── graph
        │   |   ├── InputGraph.jsx
        │   |   ├── OutputGraph.jsx
        │   |   └── ReadGraph.jsx
        │   |
        │   ├── home
        │   |   ├── Sigin.jsx
        │   |   ├── SignOut.jsx
        │   |   └── SignUp.jsx
        │   |
        │   ├── profile
        │   |   └── Settings.jsx
        │   |
        │   ├── reading
        │   |   └── DayStats.jsx
        │   |
        │   ├── readings
        │   |   └── ReadingList.jsx
        ├── Head.jsx
        ├── Navbar.jsx
        |
        ├── containers
        │   ├── AddReading.jsx
        │   ├── Home.jsx
        │   ├── More.jsx
        │   ├── Reading.jsx
        │   ├── Reading.jsx
        │   └── Report.jsx
        |
        ├── packs
        │   ├── App.jsx
        │   ├── Application.jsx
        │   └── Index.jsx
        |   
        ├── reducer
        │   └── sessions.js
        |
        ├── routes
        │   └── index.jsx
        |
        └── src
            └── font-awesome.js

```

## Files and folder structure for RSPEC tests (Rails)

```

├── spec
    ├── controllers
    │   └── api
    │       ├── v1
    │       │   └── users
    │       │       └── sessions_controller.rb
    │       ├── readings_controller.rb
    │       ├── users_controller.rb
    │
    └── models
        ├── reading.rb
        └── user.rb
```

## Files and folder structure for Backen API (Rails)

```
energy-tracker
├── spec
    ├── factories
    │   ├── readings.rb
    │   └── users.rb
    │       
    ├── models
    │   ├── reading_spec.rb       
    │   └── user_spec.rb
    │
    ├── requests
    │   ├── reading_request_spec.rb
    │   └── user_request_spec.rb
    │
    ├── support
        └── request_spec_helper.rb
```