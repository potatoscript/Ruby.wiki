1. include the line `<%= javascript_include_tag "turbo", type: "module" %>` in your `application.html.erb`
   - a declaration is required to have it load
   -  While the preference is to load it on the action that requires it, this was added to the application.html.erb file.
```ruby
<header>
 <%= render "layouts/navbar" %>
 <%= render "layouts/alert" %>
 <%= javascript_include_tag "turbo", type: "module" %>
</header>
```
2. use the turbo method as below
```ruby
 <%= link_to "削除", job_path(job), data: {turbo_method: :delete, turbo_confirm: "削除しますか？" } %>
```