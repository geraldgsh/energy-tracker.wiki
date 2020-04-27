In this step, you will install the JavaScript dependencies needed on the frontend of energy tracker application. They include:

* `React Router`, for handling navigation in a React application.
* `Redux` is a predictable state container for JavaScript apps.
* `react-redux`
* 'redux-localstorage', store enhancer that syncs (a subset) of Redux store state to localstorage.
* 'fontawesome'

```
$ npm install react-redux redux react-router-dom redux-localstorage
+ react-redux@7.2.0
+ redux@4.0.5
+ react-router-dom@5.1.2
+ redux-localstorage@0.4.1
added 97 packages from 80 contributors, removed 49 packages, updated 1028 packages and audited 13678 packages in 109.771s

38 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
```

```
$ npm i --save @fortawesome/fontawesome-svg-core
+ @fortawesome/fontawesome-svg-core@1.2.28
added 2 packages from 6 contributors, removed 8 packages, updated 10 packages and audited 13680 packages in 13.078s

38 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
```
```
$ npm i --save @fortawesome/free-solid-svg-icons
+ @fortawesome/free-solid-svg-icons@5.13.0
added 1 package from 6 contributors, removed 8 packages and audited 13682 packages in 9.35s

38 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
```

```
$ npm i --save @fortawesome/react-fontawesome
+ @fortawesome/react-fontawesome@0.1.9
added 2 packages from 12 contributors and removed 8 packages in 14.188s

38 packages are looking for funding
  run `npm fund` for details
```