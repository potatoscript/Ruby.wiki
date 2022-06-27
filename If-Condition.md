- Create a alert partial view in `Layouts/_alert.html.erb`
```ruby
<div class="alert alert-warning alert-dismissible fade show" role="alert">
  <%= notice %>
  <button type="button" class="btn-close" data-bs-dismiss="alert" aria-label="Close"></button>
</div>
```
- render the partial view `_alert.html.erb`
```ruby
     <div class="container-sm">
      <% if notice %>
        <% render 'layouts/alerts' %>
      <% end %>
      <br/>
      <%= yield %>
    </div>
```