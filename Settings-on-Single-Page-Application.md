# Settings on Single Page Application

- /config/routes.rb
```ruby
Rails.application.routes.draw do
  root to: 'homes#index'

  get '*path', controller: 'application', action: 'render_404'
end
```

- /app/controllers/application_controller.rb
```ruby
class ApplicationController < ActionController::Base
  protect_from_forgery with: :exception

  def render_404
    render 'homes/index', status: 200, layout: 'application', content_type: 'text/html'
  end
end
```

- /app/javascript/pack/application.js
```jsx
class Home extends React.Component {
  render(){
    return(
      <div id="home">
        <h1>Home Component</h1>
        <Links />
      </div>
    );
  }
}

class MyPage extends React.Component {
  render(){
    return(
      <div id="mypage">
        <h1>MyPage Component</h1>
        <Links />
      </div>
    );
  }
}

class NoMatch extends React.Component {
  render(){
    return(
      <div id="error404">
        <h1>404 Not Found</h1>
        <Links />
      </div>
    );
  }
}

class Links extends React.Component {
  render(){
    return(
      <div className="links">
        <p><Link to="/">Home</Link></p>
        <p><Link to="/mypage">MyPage</Link></p>
      </div>
    );
  }
}
```