### Create signout button

```js
app/javascript/components/home/Signout.jsx

import React, { Component } from 'react';
import axios from "axios";
import { connect } from "react-redux";
import { Redirect } from 'react-router-dom';
import {SIGNEDOUT} from "../../actions";

export class Signout extends Component {
  constructor(props) {
    super(props)
  }
  onSubmit(e) {
    e.preventDefault();
    axios.delete("/api/users/sessions").
      then(() => this.props.logout())
  }

  render() {
    let {login} = this.props;
    if (login == false) return <Redirect to='/' />
    return (
      <React.Fragment>
        <button 
          type="button" 
          className="btn btn-warning"
          onClick={(e) => this.onSubmit(e)}
        >
          Logout
        </button>
      </React.Fragment>
    )
  }
}
const mapStateToProps = (state) => {
  let { login, name } = state
  return {
    login, name
  }
}
const mapDispatchToProps = (dispatch) => {
  return {
    logout: () => dispatch(SIGNEDOUT())
  }
}

export default connect(mapStateToProps, mapDispatchToProps)(Signout);

```

### Add Signout button to navbar

```js
app/javascript/components/Navbar.jsx

import React from 'react';
import { useHistory, Link } from "react-router-dom";
import Signout from "./home/Signout"

class Navbar extends React.Component {

  goReadings() {
    let history = useHistory();
    history.push('/readings');
  }
  render () {
    return (
      <footer id="sticky-footer" className="bg-grey fixed-bottom">
        <div className="container text-center">        
          <ul className="row foot-row nav nav-pills tablist" role="tablist">
            <li className="col foot-col nav-item">                    
              <a onClick={() =>  window.location.href='/addreading'} className="nav-link" data-toggle="pill" href="#">
                <i className="fas fa-chart-bar" />
                <p>Add Readings</p>
              </a>                            
            </li>            
            <li className="col foot-col nav-item">
              <a onClick={() =>  window.location.href='/readings'} className="nav-link" data-toggle="pill" href="#">
                <i className="fas fa-chart-line" />
                <p>Track.it</p>
              </a>
            </li>
            <li className="col foot-col nav-item">
              <a onClick={() =>  window.location.href='/reading'} className="nav-link" data-toggle="pill" href="#">
                <i className="fas fa-chart-pie" />
                <p>Report</p>
              </a>
            </li>
            <li className="col foot-col nav-item">
              <a className="nav-link" data-toggle="pill" href="#">
                <Signout />
                {/* <i className="fas fa-ellipsis-h" />
                <p>More</p> */}
              </a>
            </li>
          </ul>
        </div>
      </footer>
    )
  };
}

export default Navbar;
```

### Add React-Router-DOM to signin component

```
app/javascript/components/home/sigin.jsx

import React from 'react';
import axios from "axios";
import {connect} from "react-redux";
import {SIGNEDIN} from "../../actions";
import { withRouter } from "react-router-dom";

class Signin extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      email: '',
      password: '',
      errors: {},
      success: true,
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
    let { email, password } = this.state;
    axios.post("/api/users/sessions", {
      user: {
        email,
        password,
      }
    }).
      then(response => response.data).
      then(response => {        
        if (response.code == 200) {          
          this.props.login(response.user.name)
          this.props.history.push('/readings')                  
        } else if (response.code == 400) {
          this.setState({
            errors: response.errors,
          })
        }
      }
    )
  }
  render() {
    let { email, password } = this.state;
    
    return (
    <div className="tab-pane" id="user">
      <br />
      <fieldset>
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
      </fieldset>
      <br />
      <div className=" text-center">
        <button 
          className="btn btn-primary btn-success" 
          type="button"
          onClick={(e) => this.onSubmit(e)}
        >
          <i className="fa fa-user" />
          {' '}
          LOGIN
        </button>
      </div>
    </div>    
    )
  }
}

const mapDispatchToProps = (dispatch) => {
  return {
    login: (name => {
      dispatch(SIGNEDIN(name))
    })
  }
}

export default withRouter(connect(null,mapDispatchToProps)(Signin));
```