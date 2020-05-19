## Page Architecture

![Design](https://github.com/geraldgsh/energy-tracker/blob/feature/app/assets/images/design-diagram.jpg?raw=true)

## Files and folder organization for frontend (React)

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