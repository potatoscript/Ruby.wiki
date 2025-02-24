# **Rendering Partial Views in Rails**

---

#### **What Are Partial Views?**

In Rails, **partial views** allow you to break your webpage into smaller, reusable pieces. Imagine you’re building a big jigsaw puzzle. Each small piece is like a partial view. When you put all the pieces together, you get the full picture, or in this case, the full webpage!

A **partial view** is a part of the HTML that can be reused across multiple pages. For example, if you have a header, footer, or a sidebar that’s used across all pages, you can create a partial for those elements and render them in your views.

---

#### **Why Use Partial Views?**

1. **Reusability**: You can use the same code in multiple places without repeating it.
2. **Cleaner Code**: Splitting your code into smaller parts makes it easier to maintain and understand.
3. **Efficient Changes**: If you need to change something that’s in a partial (like updating the header), you can do it in one place, and it’ll be reflected everywhere the partial is used.

---

#### **How Do You Create a Partial View?**

Let’s walk through how you can create and render a partial view in Rails.

---

#### **1. Naming the Partial View**

In Rails, partial views are always named with a leading underscore (`_`) to indicate they’re partials. For example, if you want to create a partial for the header, you would name it `_header.html.erb`. The underscore at the beginning is important because it tells Rails that this is a partial and not a full page.

Here’s an example:

```
app/views/layouts/_header.html.erb
```

Inside this file, you might have something like this:

```erb
<header>
  <h1>Welcome to My Awesome Website!</h1>
  <nav>
    <ul>
      <li><a href="/">Home</a></li>
      <li><a href="/about">About</a></li>
      <li><a href="/contact">Contact</a></li>
    </ul>
  </nav>
</header>
```

This code is for your website's header, which can be used across multiple pages.

---

#### **2. Rendering the Partial View**

To include or “render” a partial in another view, you use the `render` method in your view file. Let’s say you want to show the `_header.html.erb` partial inside your `home.html.erb` file (which is located in `app/views/pages/`).

Here’s how you would do it:

```erb
<%= render 'layouts/header' %>
```

Notice that we don't need to include the leading underscore or the `.html.erb` extension. We just specify the path from the `app/views` folder, and Rails knows to look for the partial with the underscore and the `.html.erb` extension automatically.

---

#### **3. Passing Data to the Partial**

Sometimes, you want to pass data from the parent view (the one calling the partial) into the partial view. You can do this by passing **locals**. Locals are like special variables that you send to the partial.

For example, let’s say you want to display the user’s name in the header. You can pass the user’s name from the controller to the view and then to the partial.

- **In your controller**:

```ruby
class PagesController < ApplicationController
  def home
    @user_name = "Lucy"
  end
end
```

- **In your view (`home.html.erb`)**:

```erb
<%= render 'layouts/header', user_name: @user_name %>
```

- **In your partial (`_header.html.erb`)**:

```erb
<header>
  <h1>Welcome, <%= user_name %>!</h1>
  <nav>
    <ul>
      <li><a href="/">Home</a></li>
      <li><a href="/about">About</a></li>
      <li><a href="/contact">Contact</a></li>
    </ul>
  </nav>
</header>
```

In this example, we passed the `@user_name` variable from the controller to the `home.html.erb` view, and then we passed it to the `_header.html.erb` partial using `user_name: @user_name`.

Now, when the page is rendered, the user will see:

```
Welcome, Lucy!
```

---

#### **4. Rendering a Collection of Objects**

You can also render a collection of objects in a partial. For example, if you want to display a list of recipes, you could create a `_recipe.html.erb` partial and loop through an array of recipes to render them.

- **In your controller**:

```ruby
class RecipesController < ApplicationController
  def index
    @recipes = Recipe.all
  end
end
```

- **In your view (`index.html.erb`)**:

```erb
<%= render partial: 'recipe', collection: @recipes %>
```

- **In your partial (`_recipe.html.erb`)**:

```erb
<div class="recipe">
  <h2><%= recipe.name %></h2>
  <p><%= recipe.description %></p>
</div>
```

In this example:
- The `render` method is called with the `partial: 'recipe'` argument, meaning we’re rendering the `_recipe.html.erb` partial.
- The `collection: @recipes` argument tells Rails to loop through each recipe in `@recipes` and render the partial for each one.

This will result in a list of all the recipes being displayed on the page.

---

#### **5. Using Partials for Form Handling**

Partials are often used for rendering forms, especially if you have forms that are reused in different parts of your application. For example, you can create a partial for the form used to create or edit a recipe.

- **In your form view (`new.html.erb` or `edit.html.erb`)**:

```erb
<%= render 'form', recipe: @recipe %>
```

- **In the partial (`_form.html.erb`)**:

```erb
<%= form_with model: recipe do |form| %>
  <div>
    <%= form.label :name %>
    <%= form.text_field :name %>
  </div>
  <div>
    <%= form.label :description %>
    <%= form.text_area :description %>
  </div>
  <div>
    <%= form.submit %>
  </div>
<% end %>
```

In this example, the form is used to create or edit a recipe, and the `recipe` object is passed into the partial. The form will automatically handle the creation and updating of the `recipe` based on the provided model.

---

#### **6. Partials with Layouts**

Sometimes, you want to include a partial inside a layout, which is a template for your entire page (like a header, footer, and main content). The `application.html.erb` file in the `app/views/layouts/` folder is the default layout for your application.

You can include partials in the layout file to make it easier to reuse elements across all pages.

For example:

- **In the layout (`application.html.erb`)**:

```erb
<!DOCTYPE html>
<html>
<head>
  <title>My Application</title>
</head>
<body>
  <%= render 'layouts/header' %>
  <%= yield %>
  <%= render 'layouts/footer' %>
</body>
</html>
```

In this example:
- The `render 'layouts/header'` and `render 'layouts/footer'` are rendering the header and footer partials.
- The `<%= yield %>` will insert the content from the current page, like the homepage or about page, into the layout.

---

### **Summary**

- **Partial views** are small pieces of reusable HTML that help you organize your code.
- You can create partials by naming them with a leading underscore (e.g., `_header.html.erb`).
- Use the `render` method to include partials in your views.
- You can pass data from the controller to the partial by using **locals**.
- Partials can also be used to render collections of objects, such as lists of recipes.
- **Forms** and **layouts** can also benefit from partials, making your code more modular and clean.

---

- Create a partial view `_header.html.rbs`
```ruby
<nav class="navbar navbar-expand-lg navbar-dark bg-dark">
  <div class="container-fluid">
  	<%= link_to 'Friend App', root_path, class:"navbar-brand" %> 
    <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarSupportedContent" aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">
      <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse" id="navbarSupportedContent">
      <ul class="navbar-nav me-auto mb-2 mb-lg-0">
        <li class="nav-item">
          <%= link_to 'About us', about_index_path, class:"nav-link" %>
        </li>
        <li class="nav-item">
          <%= link_to 'Friends', friends_path, class:"nav-link" %>
        </li>
      </ul>
      <form class="d-flex" role="search">
        <input class="form-control me-2" type="search" placeholder="Search" aria-label="Search">
        <button class="btn btn-outline-success" type="submit">Search</button>
      </form>
    </div>
  </div>
</nav>
```
- render the page as below
```ruby
<%= render 'home/header' %>
<%= yield %>
```

