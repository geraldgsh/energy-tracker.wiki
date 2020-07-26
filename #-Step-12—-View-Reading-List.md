## Build Reading list component

```js
app/javascript/components/readings/ReadingList.jsx

/* eslint-disable react/no-unused-state */
import React from 'react';
import axios from 'axios';
import moment from 'moment';
import {
  CircularProgressbar,
  buildStyles,
} from 'react-circular-progressbar';
import 'react-circular-progressbar/dist/styles.css';
import { Link } from 'react-router-dom';
import Circle from '../graph/ReadGraph';


class ReadingList extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      readings: [],
    };
  }

  componentDidMount() {
    const userID = JSON.parse(localStorage.getItem('redux')).id;
    const { units } = this.state;
    axios.get(`/api/v1/readings/user/${userID}`, { units })
      .then((response) => response.data)
      .then((response) => {
        if (response.code === 200) {
          this.setState({
            readings: response.data,
          });
        } else if (response.code === 401) {
          this.setState({
            errors: response.errors,
          });
        }
      });
  }

  render() {
    const { readings } = this.state;
    const allReadings = readings.slice(0).reverse().map((reading) => (
      <div className="row list" key={reading.id}>
        <div className="col-2 container graph">
          <Circle>
            <CircularProgressbar
              value={reading.saved}
              styles={buildStyles({
                textColor: '#4b627a',
                pathColor: '#94e490',
              })}
            />
          </Circle>
        </div>
        <div className="col">
          <div className="row container date-list">
            {moment(reading.created_at).format('MMM DD YYYY')}
          </div>
          <div className="row container saving-list">
            <span>
              Units saved:
              {' '}
              {reading.saved}
              %
            </span>
          </div>
        </div>

        <div className="col-3 container graph-valuebox">
          <div className="row graph-value">
            {reading.available}
            <span className="read-units">Units</span>
            <br />
            <span className="read-sym">
              <Link to={`/user/${reading.user_id}/reading/${reading.id}`}>
                <i className="fas fa-angle-right" />
              </Link>
            </span>
          </div>
        </div>
      </div>
    ));
    return (
      <>
        <div className="readlist">
          {readings.length > 0 ? allReadings : ''}
        </div>
      </>
    );
  }
}


export default ReadingList;
```

## Build Reading list container

```js
app/javascript/containters/Readings.jsx

import React from 'react';
import Head from '../components/readings/Head';
import Navbar from '../components/Navbar';
import ReadingList from '../components/readings/ReadingList';

export default () => (
  <div>
    <Head />
    <ReadingList />
    <Navbar />
  </div>
);
```

## Build Single Reading component

```js
app/javascript/components/readong/DayStats.jsx

import React from 'react';
import PropTypes from 'prop-types';
import axios from 'axios';
import moment from 'moment';
import {
  CircularProgressbar,
  buildStyles,
} from 'react-circular-progressbar';
import 'react-circular-progressbar/dist/styles.css';
import Circle from '../graph/OutputGraph';

export class DailyStats extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      reading:
        {
          bedroom: '',
          living: '',
          study: '',
          guest: '',
          kitchen: '',
          saved: '',
          available: '',
          consumption: '',
        },
      user: {
        units: '',
      },
    };
  }

  async componentDidMount() {
    const { userId, id } = this.props;
    const { units } = this.state;
    try {
      const [userData, readingData] = await axios.all([
        axios.get(`/api/v1/users/${userId}`, { units }),
        axios.get(`/api/v1/user/${userId}/reading/${id}`, { units }),
      ]);
      if (userData.data.code === 200 && userData.data.code === 200) {
        this.setState({
          reading: readingData.data.data,
          user: userData.data.data,
        });
      }
    } catch (err) {
      throw err.message;
    }
  }

  render() {
    const { reading, user } = this.state;
    const quota = (Number(user.units) / 30);
    const consumptionPc = Math.floor(((Number(reading.consumption)) / quota) * 100);
    const availablePC = Math.floor(((Number(reading.available)) / quota) * 100);
    return (
      <>
        <div>
          <div className="daily-stats" index={reading.id}>
            <div className="row reading-header">
              <h4>{moment(reading.created_at).format('DD MMM YYYY')}</h4>
            </div>
            <div className="row graph-box">
              <div className="row">
                <div className="col">
                  <Circle>
                    <CircularProgressbar
                      value={consumptionPc}
                      text={`${reading.consumption} Units`}
                      strokeWidth={5}
                      styles={buildStyles({
                        textColor: '#4b627a',
                        pathColor: '#94e490',
                      })}
                    />
                  </Circle>
                  <div className="text-center">
                    <h6>Total</h6>
                    <h6>Consumption</h6>
                  </div>
                </div>
                <div className="col">
                  <Circle>
                    <CircularProgressbar
                      value={availablePC}
                      text={`${reading.available} Units`}
                      strokeWidth={5}
                      styles={buildStyles({
                        textColor: '#4b627a',
                        pathColor: '#94e490',
                      })}
                    />
                  </Circle>
                  <div className="text-center">
                    <h6>Available</h6>
                    <h6>Units left</h6>
                  </div>
                </div>
                <div className="col">
                  <Circle>
                    <CircularProgressbar
                      value={reading.saved}
                      text={`${reading.saved}%`}
                      strokeWidth={5}
                      styles={buildStyles({
                        textColor: '#4b627a',
                        pathColor: '#94e490',
                      })}
                    />
                  </Circle>
                  <div className="text-center">
                    <h6>
                      {reading.saved}
                      %
                      {' '}
                      saved
                    </h6>
                  </div>
                </div>
              </div>
            </div>
            <div className="rows">
              <div className="row">
                <div className="col room-card">
                  <div className="row">
                    <div className="col">
                      <i className="fas fa-bed fa-4x" />
                    </div>
                    <div className="col">
                      <p>Bedroom</p>
                      <h4>
                        {reading.bedroom}
                        {' '}
                        Units
                      </h4>
                    </div>
                  </div>
                </div>
                <div className="col room-card">
                  <div className="row">
                    <div className="col">
                      <i className="fas fa-laptop fa-4x" />
                    </div>
                    <div className="col">
                      <p>Study</p>
                      <h4>
                        {reading.study}
                        {' '}
                        Units
                      </h4>
                    </div>
                  </div>
                </div>
              </div>
              <div className="row">
                <div className="col room-card">
                  <div className="row">
                    <div className="col">
                      <i className="fas fa-car fa-4x" />
                    </div>
                    <div className="col">
                      <p>Garage</p>
                      <h4>
                        {reading.garage}
                        {' '}
                        Units
                      </h4>
                    </div>
                  </div>
                </div>
                <div className="col room-card">
                  <div className="row">
                    <div className="col">
                      <i className="fas fa-couch fa-4x" />
                    </div>
                    <div className="col">
                      <p>Living</p>
                      <h4>
                        {reading.living}
                        {' '}
                        units
                      </h4>
                    </div>
                  </div>
                </div>
              </div>
              <div className="row">
                <div className="col room-card">
                  <div className="row">
                    <div className="col">
                      <i className="fas fa-utensils fa-4x" />
                    </div>
                    <div className="col">
                      <p>Kitchen</p>
                      <h4>
                        {reading.kitchen}
                        {' '}
                        Units
                      </h4>
                    </div>
                  </div>
                </div>
                <div className="col room-card">
                  <div className="row">
                    <div className="col">
                      <i className="fas fa-user-clock fa-4x" />
                    </div>
                    <div className="col">
                      <p>Guest</p>
                      <h4>
                        {reading.guest}
                        {' '}
                        Units
                      </h4>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </>
    );
  }
}

DailyStats.propTypes = {
  userId: PropTypes.string.isRequired,
  id: PropTypes.string.isRequired,
};

export default DailyStats;
```

## Build Single Reading container

```js
app/javascript/components/readings/ReadingList.jsx

/* eslint-disable react/no-unused-state */
import React from 'react';
import axios from 'axios';
import moment from 'moment';
import {
  CircularProgressbar,
  buildStyles,
} from 'react-circular-progressbar';
import 'react-circular-progressbar/dist/styles.css';
import { Link } from 'react-router-dom';
import Circle from '../graph/ReadGraph';


class ReadingList extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      readings: [],
    };
  }

  componentDidMount() {
    const userID = JSON.parse(localStorage.getItem('redux')).id;
    const { units } = this.state;
    axios.get(`/api/v1/readings/user/${userID}`, { units })
      .then((response) => response.data)
      .then((response) => {
        if (response.code === 200) {
          this.setState({
            readings: response.data,
          });
        } else if (response.code === 401) {
          this.setState({
            errors: response.errors,
          });
        }
      });
  }

  render() {
    const { readings } = this.state;
    const allReadings = readings.slice(0).reverse().map((reading) => (
      <div className="row list" key={reading.id}>
        <div className="col-2 container graph">
          <Circle>
            <CircularProgressbar
              value={reading.saved}
              styles={buildStyles({
                textColor: '#4b627a',
                pathColor: '#94e490',
              })}
            />
          </Circle>
        </div>
        <div className="col">
          <div className="row container date-list">
            {moment(reading.created_at).format('MMM DD YYYY')}
          </div>
          <div className="row container saving-list">
            <span>
              Units saved:
              {' '}
              {reading.saved}
              %
            </span>
          </div>
        </div>

        <div className="col-3 container graph-valuebox">
          <div className="row graph-value">
            {reading.available}
            <span className="read-units">Units</span>
            <br />
            <span className="read-sym">
              <Link to={`/user/${reading.user_id}/reading/${reading.id}`}>
                <i className="fas fa-angle-right" />
              </Link>
            </span>
          </div>
        </div>
      </div>
    ));
    return (
      <>
        <div className="readlist">
          {readings.length > 0 ? allReadings : ''}
        </div>
      </>
    );
  }
}


export default ReadingList;
```

## Add routes params for both containers

```js
app/javascript/routes/index.jsx

/* eslint-disable no-underscore-dangle */
import React from 'react';
import { BrowserRouter as Router, Route, Switch } from 'react-router-dom';
import { Provider } from 'react-redux';
import { compose, createStore } from 'redux';
import persistState from 'redux-localstorage';
import Home from '../containers/Home';
import Readings from '../containers/Readings';
import Reading from '../containers/Reading';
import AddReading from '../containers/AddReading';
import Report from '../containers/Report';
import reducer from '../reducer/sessions';


const store = createStore(
  reducer, compose(persistState(),
    window.__REDUX_DEVTOOLS_EXTENSION__ && window.__REDUX_DEVTOOLS_EXTENSION__()),
);

export default (
  <Provider store={store}>
    <Router>
      <Switch>
        <Route exact path="/" component={Home} />
        <Route path="/addreading" component={AddReading} />
        <Route path="/readings" component={Readings} />
        <Route path="/report" component={Report} />
        <Route path="/user/:userId/reading/:id" component={Reading} />
      </Switch>
    </Router>
  </Provider>
);

export { store };
```