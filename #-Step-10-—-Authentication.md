### Create signout button

```js
app/javascript/components/home/Signout.jsx

/* eslint-disable react/destructuring-assignment */
import React, { Component } from 'react';
import axios from 'axios';
import PropTypes from 'prop-types';
import { connect } from 'react-redux';
import { Redirect } from 'react-router-dom';
import { SIGNEDOUT } from '../../actions';

export class SignoutBtn extends Component {
  onSubmit(e) {
    e.preventDefault();
    axios.delete('/api/users/sessions')
      .then(() => this.props.logout());
  }

  render() {
    const { login } = this.props;
    if (login === false) return <Redirect to="/" />;
    return (
      <>
        <button
          type="button"
          className="btn btn-warning"
          onClick={(e) => this.onSubmit(e)}
        >
          Logout
        </button>
      </>
    );
  }
}
const mapStateToProps = (state) => {
  const { login, name } = state;
  return {
    login, name,
  };
};
const mapDispatchToProps = (dispatch) => ({
  logout: () => dispatch(SIGNEDOUT()),
});

SignoutBtn.propTypes = {
  login: PropTypes.bool.isRequired,
  logout: PropTypes.func.isRequired,
};

export default connect(mapStateToProps, mapDispatchToProps)(SignoutBtn);

```

### Add Signout button to navbar

```js
app/javascript/components/Navbar.jsx

```

### Add React-Router-DOM to signin component

```
app/javascript/components/home/sigin.jsx

/* eslint-disable react/destructuring-assignment */
/* eslint-disable react/no-unused-state */
import React from 'react';
import axios from 'axios';
import PropTypes from 'prop-types';
import { withRouter } from 'react-router-dom';
import { connect } from 'react-redux';
import { SIGNEDIN } from '../../actions';


class Signin extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      email: '',
      password: '',
      errors: {},
      success: true,
    };
  }

  onSubmit(e) {
    e.preventDefault();
    const { email, password } = this.state;
    axios.post('/api/users/sessions', {
      user: {
        email,
        password,
      },
    })
      .then((response) => response.data)
      .then((response) => {
        if (response.code === 200) {
          this.props.login(response.user.name);
          this.props.history.push('/addreading');
        } else if (response.code === 400) {
          this.setState({
            errors: response.errors,
          });
        }
      });
  }

  handleChange(e) {
    this.setState(
      {
        [e.target.id]: e.target.value,
      },
    );
  }

  render() {
    const { email, password } = this.state;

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
                onChange={(e) => this.handleChange(e)}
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
                onChange={(e) => this.handleChange(e)}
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
    );
  }
}

const mapDispatchToProps = (dispatch) => ({
  login: ((name) => {
    dispatch(SIGNEDIN(name));
  }),
});

Signin.propTypes = {
  login: PropTypes.func.isRequired,
  // eslint-disable-next-line react/forbid-prop-types
  history: PropTypes.object.isRequired,
};

export default withRouter(connect(null, mapDispatchToProps)(Signin));

```