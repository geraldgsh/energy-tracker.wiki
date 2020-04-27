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

### Setup Linters

1. Run `npm install eslint eslint-config-airbnb --save-dev` (not sure how to use npm? Read [this](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)).

```
$ npm install eslint eslint-config-airbnb --save-dev
+ eslint-config-airbnb@18.1.0
+ eslint@6.8.0
added 73 packages from 60 contributors, removed 8 packages and audited 13961 packages in 12.574s

44 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
```

2. Run `npx eslint --init`.

3. Make sure you select the following options when prompted.

    `? How would you like to use ESLint?` To check syntax, find problems, and enforce code style

    `? What type of modules does your project use?` JavaScript modules (import/export)

    `? Which framework does your project use?`  React

    `? Does your project use Typescript`  No

    `? Where does your code run?`     Browser

    `? How would you like to define a style for your project?` Use a popular style guide

    `? Which style guide do you want to follow?`      Airbnb

    `? What format do you want your config file to be in?`       JSON

    `The config that you've selected requires the following dependencies: ? Would you like to install them now with npm?`       Yes

4. Copy the contents of [.eslintrc.json](./.eslintrc.json) to the newly generated `.eslintrc.json` overwritting the previous content.

5. **Do not make any changes in config files - they represent style guidelines that you share with your tem - which is a group of all Microverse students.**
    - If you think that change is necessary - open a [Pull Request in this repository](../README.md#contributing) and let your code reviewer know about it.

6. Double check your `./src` folder for any extra unnecesary `.eslint` config files that might have been generated as this might cause an issue with stickler when you create your Pull Request later on.

