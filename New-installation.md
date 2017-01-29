#!!INSTALL HOMESTEAD INSTEAD OF THIS!!

I'm assuming most of you encounter because you're using Git Clone, just for note, if you check the .gitignore file, you can see that .env is excluded from push for security reason. 

# REMEMBER TO BE IN THE LARAVEL FOLDER TO RUN ARTISAN COMMANDS!!

Just follow these steps:

## 1. Clone the directory
### If you're git cloning using Windows or Mac
If you're using MAMP, things are simple. Just clone the whole directory to your MAMP. If you run the built-in server php artisan serve, just follow along this step, then run the server in the end.

### If you're git cloning using Ubuntu or fellow Linux
This step is simpler for Linux user, just git clone the directory to non-root folder. No need for XAMPP/LAMPP, you can use the built-in server.

## 2. Composer Update
Quickly run the composer update command in case.

`$ composer update`

## 3. Set Up Database Connection
Open up the .env.example and edit this line:  
```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=homestead
DB_USERNAME=your_username
DB_PASSWORD=your_password
```
After that, save it as .env file. This is Important!

The credentials are given when MAMP is launched.
Click on Webstart page

[![Screen Shot 2017-01-27 at 7.40.29 PM.png](https://s24.postimg.org/60z40uudh/Screen_Shot_2017_01_27_at_7_40_29_PM.png)](https://postimg.org/image/j54odjmf5/)

Scroll down to get the host,port,username,password

[![Screen Shot 2017-01-27 at 7.40.36 PM.png](https://s27.postimg.org/sd68kprv7/Screen_Shot_2017_01_27_at_7_40_36_PM.png)](https://postimg.org/image/s0euej9lb/)

If you haven't created a database, then create a new database by going to tools->phpmyadmin

[![Screen Shot 2017-01-27 at 7.49.37 PM.png](https://s27.postimg.org/scj9nv3rn/Screen_Shot_2017_01_27_at_7_49_37_PM.png)](https://postimg.org/image/wlnzq170v/)

click on new (left column)->type whatever name you want (ex: buddyme), click create.

[![Screen Shot 2017-01-27 at 7.50.33 PM.png](https://s24.postimg.org/m2sjxm8vp/Screen_Shot_2017_01_27_at_7_50_33_PM.png)](https://postimg.org/image/knqz8w7sh/)

In this example the edited '.env' file looks like this:

```
DB_CONNECTION=mysql
DB_HOST=localhost
DB_PORT=3306
DB_DATABASE=buddyme
DB_USERNAME=root
DB_PASSWORD=root
```

## 3. Setup the Key
This one is simple, but make sure you've done step 2 above, which is renaming the file.

`$ php artisan key:generate`

And Laravel will automatically generate random key for you.

## 4. Run The Website
### Windows and Mac User
If you know how to use MAMP, just set it up. Else, you can type:  

`$ php artisan serve`

### Fellow Linux User
If you know how to use Apache, just set it up. Else, you can type:  

`$ php artisan serve`

Windows user can use this command also.

## 5. Sync Database (required for each pull)
Run the migrate and seed command to create/update the database.
This step is required each time one pulls from the master.  

```$ php artisan migrate```

```$ php artisan db:seed```
