# **Create Your First Project in Ruby on Rails**

---

#### **What Are We Doing?**
In this step, we are going to create your very first project using Rails! It’s like setting up a new notebook where you will write your first pieces of code. Rails will help you quickly set everything up so you can start building cool things, like websites and apps!

---

#### **Step 1: Open Your Command Line**
First, you need to open a program called **Command Line**. This is like a special window where you tell your computer what to do by typing commands. 

- On **Windows**, search for **Command Prompt** or **PowerShell**.
- On **Mac**, search for **Terminal**.
- On **Linux**, you can usually press **Ctrl + Alt + T** to open the terminal.

---

#### **Step 2: Make Sure Rails is Installed**
Before we can create a project, let’s make sure Rails is installed correctly.

- In the **Command Line** (the window you opened in Step 1), type this command:
  ```
  rails -v
  ```
  This command asks your computer what version of Rails is installed. If Rails is installed, it will show a number like `Rails 6.1.4`. If it doesn’t show a version number, you might need to reinstall Rails. 

---

#### **Step 3: Create Your Project**
Now, we’re going to create your very first Rails project. This is where all your code and files will go.

1. **In the Command Line**, type this command to create a new project:
   ```
   rails new my_first_project
   ```
   - **my_first_project**: This is the name of your project. You can change it to whatever you like, but make sure it’s one word with no spaces. If you want to call it `MyAwesomeApp`, you can, but it’s better to use `my_awesome_app` (with underscores) for easier typing.

   When you press **Enter**, Rails will create a folder with your project’s name. It will automatically set up the basic files and folders you’ll need to build your project.

---

#### **Step 4: Go to Your Project Folder**
Once Rails finishes creating your project, you need to go inside the folder where your project is saved. This is like opening the notebook you just created.

- In the **Command Line**, type:
  ```
  cd my_first_project
  ```
  This will take you into the `my_first_project` folder so you can start working on it.

---

#### **Step 5: Start the Rails Server**
To see your project in action, you need to start something called a **Rails server**. The server is like a mini computer that runs your website.

- In the **Command Line**, type:
  ```
  rails server
  ```
  This will start the server, and your project will be ready to view.

---

#### **Step 6: Open Your Project in the Web Browser**
Now that your server is running, it’s time to open your project in a web browser. 

1. Open your **web browser** (like Google Chrome, Safari, or Firefox).
2. In the address bar, type:
   ```
   http://localhost:3000
   ```
   This tells your web browser to go to your Rails project. If everything worked correctly, you’ll see the **Rails Welcome Page**. It’s a page that says “Welcome aboard!”—this means your Rails project is up and running!

---

#### **What Happens in the Background?**
- **rails new my_first_project**: This command creates a brand-new folder with everything set up for you. It gives you a place to write your code and store your files.
- **rails server**: This starts your Rails server, which makes your website or app available to view in the browser. It runs in the background and listens for requests from your computer, like when you type in the web address.

---

#### **Step 7: What’s Next?**
Congratulations! You've just created your first Rails project! You now have the basics to start building your website or app.

Here are some things you can try next:
- **Explore the Rails Welcome Page**: You can click on different links that show you more details about your project.
- **Create a Simple Webpage**: Let’s create a simple page that says “Hello, World!”:
   - Go to the `app/views` folder in your project.
   - Create a new file called `home.html.erb`.
   - Inside that file, type:
     ```html
     <h1>Hello, World!</h1>
     ```
   - Now, open your browser and go to `http://localhost:3000/home`. You should see the message “Hello, World!” on the page.
  
- **Learn More**: Dive deeper into Rails by exploring features like creating models (to store data), controllers (to manage your website’s logic), and views (the web pages users see).

---

#### **Troubleshooting Tips**
If you run into any problems, here are some common issues and how to fix them:
- **Rails server not starting**: If you get an error when typing `rails server`, try typing `rails s` instead. Sometimes the shorter version works better.
- **"Command not found" error**: If you get an error saying the command is not found, it might mean Ruby or Rails isn’t installed correctly. Go back to the steps where you installed Ruby and Rails and check if everything was installed correctly.

---

### **Summary**
- You’ve learned how to create a new Rails project by typing a command in the **Command Line**.
- You started the **Rails server** to see your project in a web browser.
- You learned how to explore your first Rails project and try simple things like showing “Hello, World!” on a webpage.


---

- If you got anything just refer to `https://edgeguides.rubyonrails.org/active_record_migrations.html` 
- type `rails new projectName`
 - to run  type `rails s`
 - if you got problem to run due to the `txinfo` issue
   `remove the platforms option in the line gem 'tzinfo-data' in the `Genfile`
 - to set the init route `config -> routes.rb` and add root `home#index`
```ruby
Rails.application.routes.draw do
  get 'home/index'
  root 'home#index'
  # Define your application routes per the DSL in https://guides.rubyonrails.org/routing.html

  # Defines the root path route ("/")
  # root "articles#index"
end
```
 - to create your first webpage use `generator` by typing `rails g controller home index`
 - to create your first crud app use `scaffold` by typing `rails g scaffold tablename col_1:string col_2:sting`
   Next you need to push the data into the database via migration `rails db:migrate `

 - to include the bootstrap into your app go to `https://getbootstrap.com/docs/5.2/getting-started/introduction`
   copy the template and replace into your application.html.erb
 - to make a link to your page 
```ruby
<%= link_to 'Friend App', root_path, class:"navbar-brand" %> 
```

 - to create partial view for your nav bar
   - create a file and name it `_header.html.erb` 
   - add it into your `application.html.erb` in the Layout folder: with the keyword 'render' `<%= render 'home/header' %>`
 
  - Next go to the 'https://getbootstrap.com/docs/5.2/getting-started/introduction/'
    - look for the `NavBar` and copy the example you like into your header.html.erb






