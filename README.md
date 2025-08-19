
# Rails Routing

Routing is how Rails connects incoming web requests (like visiting a URL in your browser) to the code that handles them. All your app’s routes are defined in the `config/routes.rb` file. Understanding routing is key to building any Rails application.

---

## What is a Route? 

When you type a web address (URL) into your browser—like `http://localhost:3000/welcome`—your browser sends a request to your Rails server. But how does Rails know what code to run for that URL?

This is where **routes** come in. A route is like a traffic sign for your app: it tells Rails, “When someone visits this URL, run this specific piece of code.”

**How does it work?**

1. **The Request:**
	- You visit a URL in your browser (e.g., `/welcome`).
2. **The Server:**
	- The Rails server receives the request and looks at the URL and the HTTP verb (GET, POST, etc.).
3. **The Router:**
	- Rails checks your `config/routes.rb` file to find a matching route.
4. **The Controller:**
	- If a match is found, Rails runs the specified controller and action (method) for that route.
5. **The Response:**
	- The controller prepares a response (often rendering a view), and Rails sends it back to your browser.


**Analogy:**
Think of your Rails app as a mail sorting center:
- The front door (the URL) is where letters and packages (requests) arrive.
- The sorting machine (the router) reads the address label (the URL and HTTP verb) and checks the routing chart (`routes.rb`).
- The machine sends each item to the correct department (controller and action) to be handled.

Just like a sorting center needs a chart to know where to send each package, Rails needs `routes.rb` to know where to send each request.

**Why do we need routes?**
Without routes, Rails wouldn’t know what to do with incoming requests. The `routes.rb` file is the map that connects URLs to your Ruby code.

---

## Simple Routes

You can define a route that maps a URL to a controller action. For example:

```ruby
get '/welcome', to: 'welcome#index'
```

This means a GET request to `/welcome` will be handled by the `index` action in `WelcomeController`.

**Other HTTP verbs:**

```ruby
post '/articles', to: 'articles#create'      # Handles form submissions to create an article
patch '/articles/:id', to: 'articles#update' # Updates an existing article
delete '/articles/:id', to: 'articles#destroy' # Deletes an article
```

**Dynamic segments:**

You can capture parts of the URL as parameters:

```ruby
get '/articles/:id', to: 'articles#show' # :id will be available as params[:id]
```

---

## Root Route

The root route sets the default page for your app (what users see at `/`). For example:

```ruby
root 'welcome#index'
```

This means visiting the homepage will run the `index` action in `WelcomeController`.

---

## RESTful Resource Routing

Rails can generate all the standard routes for a resource (like articles) with one line:

```ruby
resources :articles
```

This creates routes for all CRUD actions (index, show, new, create, edit, update, destroy). Here’s what gets generated:

| HTTP Verb | Path              | Controller#Action |
|-----------|-------------------|-------------------|
| GET       | /articles         | articles#index    |
| GET       | /articles/new     | articles#new      |
| POST      | /articles         | articles#create   |
| GET       | /articles/:id     | articles#show     |
| GET       | /articles/:id/edit| articles#edit     |
| PATCH/PUT | /articles/:id     | articles#update   |
| DELETE    | /articles/:id     | articles#destroy  |

**Example:**

To create a new article, you’d visit `/articles/new` (GET), fill out a form, and submit it to `/articles` (POST).

**Nested resources:**

You can nest resources to show relationships:

```ruby
resources :users do
	resources :articles
end
# This creates routes like /users/:user_id/articles/:id
```

---

## Named Routes

Rails automatically creates named route helpers for you. For example, with `resources :articles`, you can use:

```ruby
articles_path      # "/articles"
new_article_path   # "/articles/new"
article_path(@article) # "/articles/1"
```

These helpers make it easy to generate links in your views and controllers.

---

## Inspecting Routes

To see all the routes in your app, run:

```sh
bin/rails routes
```

This will list all available routes, their HTTP verbs, URL patterns, and the controller actions they map to. It’s a great way to debug and understand your app’s routing.

---

## More Routing Examples

**Custom named route:**

```ruby
get '/dashboard', to: 'users#dashboard', as: 'dashboard'
# Now you can use dashboard_path in your code
```

**Redirects:**

```ruby
get '/old-home', to: redirect('/welcome')
```

**Constraints:**

```ruby
get '/photos/:id', to: 'photos#show', constraints: { id: /[A-Z]\d{5}/ }
# Only matches IDs like A12345
```

---

## Wrapping Up

Routing is the first step in handling any web request in Rails. By defining clear routes, you control how users interact with your app and how your controllers respond. As your app grows, you’ll use a mix of simple, resourceful, and custom routes to support all your features.

**Next Steps:**
- Try adding your own routes for new features.
- Experiment with dynamic segments and nested resources.
- Read more in the [Rails Routing Guide](https://guides.rubyonrails.org/routing.html).

With practice, you’ll be able to design flexible and powerful routing for any Rails application!
