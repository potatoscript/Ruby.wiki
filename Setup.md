# **How to Set Up Ruby and Rails**

---

#### **1. What is Ruby?**
- **Ruby** is a programming language. Think of it like a special language that computers understand. It's used to make websites and apps. Imagine you’re giving instructions to a robot, and Ruby is the language you use to tell it what to do!

#### **2. What is Rails?**
- **Rails** is a special tool that helps Ruby build websites and apps quickly and easily. It’s like a helper that takes care of many complicated things for you, so you can focus on building cool stuff!

#### **3. What Do We Need?**

Before you can start using Ruby and Rails, we need to install some tools on your computer. Think of these tools like the building blocks you need to create something. You’ll need:

1. **Ruby**: The language itself, which will be the foundation for everything you do.
2. **Rails**: A tool that helps you build websites with Ruby.
3. **A Text Editor**: A place where you will write your code (like a notebook for your computer instructions).
4. **Command Line**: This is like a magical chat window where you can tell your computer what to do.

Let’s go step by step!

---

#### **Step 1: Install Ruby**
1. **Go to the Ruby website**: Open your internet browser (like Chrome, Safari, or Edge) and go to [https://www.ruby-lang.org](https://www.ruby-lang.org).
   
2. **Download Ruby**: On the homepage, click on the “Download Ruby” button. Choose the version recommended for your computer. If you're not sure which one to pick, it’s safe to download the version that’s recommended.

3. **Install Ruby**: After the file is downloaded, double-click it to start the installation process. Just follow the instructions that appear on your screen. When it's done, Ruby is ready to be used!

4. **Check if Ruby is installed**: Open the **Command Line** (a special program where you type commands for your computer to do things).
   - On Windows, you can open it by typing "Command Prompt" in the search bar.
   - On Mac, open **Terminal** by searching for it in your apps.
   
   Then type this command:
   ```
   ruby -v
   ```
   This will show you the version of Ruby installed. If you see something like `ruby 3.0.0` or another number, Ruby is installed successfully!

---

#### **Step 2: Install Rails**
Rails needs Ruby to work, so we need to install it on top of Ruby.

1. **Open the Command Line** again.
   
2. **Install Rails**: Type the following command in the Command Line:
   ```
   gem install rails
   ```
   This command will download and install Rails on your computer. It might take a few minutes, so be patient!

3. **Check if Rails is installed**: Once Rails is installed, check by typing:
   ```
   rails -v
   ```
   If everything is set up correctly, you should see something like `Rails 6.1.4` (the version number might be different).

---

#### **Step 3: Install a Text Editor**
To write your code, you need a place to type it! A **text editor** is like a special notebook where you can write and save your code.

1. **Install VS Code (Visual Studio Code)**:
   - Go to [https://code.visualstudio.com](https://code.visualstudio.com).
   - Click on the "Download" button, and follow the instructions for your computer.

2. **Open VS Code**: After it’s installed, open VS Code. It’s like opening a notebook where you can start writing your code.

---

#### **Step 4: Install a Database (SQLite)**
To store information like user accounts or blog posts, we need a **database**. Rails uses a database to save and manage data for your website.

1. **SQLite** comes pre-installed with Rails, so you don’t need to install anything extra. It’s like a big invisible filing cabinet where Rails keeps all your data.

---

#### **Step 5: Create Your First Rails Project**
Now that everything is installed, let’s create your very first Rails project!

1. **Open the Command Line** again.
2. **Type the following command** to create your new project:
   ```
   rails new my_first_project
   ```
   Replace `my_first_project` with whatever name you want for your project.

   - Rails will automatically set up everything for you: folders, files, and even the database!
   
3. **Go to Your Project**: After the project is created, type:
   ```
   cd my_first_project
   ```
   This will take you inside the project you just created.

4. **Start the Rails Server**: Now, let’s see your project in action! Type this command:
   ```
   rails server
   ```
   This will start the Rails server, which is like turning on your website. Now, open a web browser and go to:
   ```
   http://localhost:3000
   ```
   You should see a welcome page from Rails! Congratulations, you’ve just created your first Rails project!

---

#### **Step 6: What’s Next?**
Now that you have Ruby and Rails set up, you can start building amazing things! Here's what you can do next:

- **Learn Ruby Basics**: Start writing small Ruby programs, like making a calculator or guessing game.
- **Create More Projects**: Use Rails to build websites! Try making a blog, a to-do list, or even a photo gallery.
- **Explore Rails Features**: Learn about things like creating databases, displaying data, and adding interactive features to your website.

---

#### **Troubleshooting**
If anything goes wrong during the setup, don’t worry! Here’s what to do:

- **Ruby or Rails Commands Not Working**: Double-check that Ruby and Rails are installed by typing `ruby -v` and `rails -v` in the Command Line. If they’re not showing the version numbers, try reinstalling Ruby and Rails.
- **Installation Errors**: Sometimes, the installation might not work because of missing tools. You can try searching for the error message online or ask an adult to help you!

---

### **Summary**
- **Ruby** is the language we use to talk to computers and tell them what to do.
- **Rails** is a tool that helps us build websites easily with Ruby.
- We’ve installed Ruby, Rails, a text editor, and set up your very first Rails project!



---

### home
- You need to Install the following to run Ruby

|||
|---|---|
|  1. [Node.js](#Node.js)|`https://nodejs.org/en/` |
|  2. [Yarn](#Yarn)|`https://classic.yarnpkg.com/lang/en/docs/install/#windows-stable` |
|  3. [Subline Text Editor](#SUbline-Text-Editor)| Optional `https://www.sublimetext.com/` |
|  2. [Ruby and SQLite3](#Ruby)| The SQLite3 will auto included when you create project |

[home](#home)
### Yarn
- It is a package manager for your code and it allow you to use and share code with other developers from around the world.
- After you installed the Node.js you can use npm to install yarn `npm install --global yarn`

[home](#home)
### Ruby
1. Use RailsInstaller `https://railsinstaller.org/` to install Ruby and Rails
2. Update Ruby and Rails to the latest version
   - open your command terminate (git bash)
   - Use ruby to install rails type `gem install rails` and it will update the Rails version for you















