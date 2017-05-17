# Rails 5.1 + React Application

## Create New Project

```sh
$ rails new rails_react_app -d mysql --webpack=react
$ rails s
```

## Start Webpack Server

```sh
$ rails g controller homes index
$ bin/webpack-dev-server
```

## Rendering React Component

- 通常
```javascript
ReactDOM.render(
  <Hello name="React" />,
  document.getElementById("root")
);
```

- Rails 5.1 + React
```javascript
document.addEventListener('DOMContentLoaded', () => {
  ReactDOM.render(
    <Hello name="React" />,
    document.body.appendChild(document.createElement('div')),
  );
});
```

## Create Single Page Application

```sh
$ npm i -s react-router-dom
```

```javascript
import { BrowserRouter, Switch, Route, Link } from 'react-router-dom';

<BrowserRouter>
  <section id="application">
    <div id="container">
      <Switch>
        <Route exact path="/"        component={Home} />
        <Route exact path="/mypage"  component={MyPage} />
        <Route path="*"              component={NoMatch} />
      </Switch>
    </div>
  </section>
</BrowserRouter>
```