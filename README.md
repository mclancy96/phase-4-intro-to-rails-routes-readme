# Rails Routing

Rails uses the `config/routes.rb` file to map URLs to controllers and actions in your application.

## Simple Routes

You can define a route that maps a URL to a controller action:

```ruby
get '/welcome', to: 'welcome#index'
```

This means a GET request to `/welcome` will be handled by the `index` action in `WelcomeController`.

## Root Route

Set the root URL of your app (i.e., `/`) to a specific controller action:

```ruby
root 'welcome#index'
```

## RESTful Resource Routing

Rails can generate all the standard routes for a resource (like articles) with one line:

```ruby
resources :articles
```

This creates routes for all CRUD actions (index, show, new, create, edit, update, destroy).

## Inspecting Routes

To see all the routes in your app, run:

```sh
bin/rails routes
```

This will list all available routes, their HTTP verbs, and the controller actions they map to.

---

This is how routing works in Rails!
