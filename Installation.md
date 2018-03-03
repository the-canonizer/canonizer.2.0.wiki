To contribute to the Canonizer Repo, User needs to install or Configure the Canonizer Application on their local machine. Please follow the below instructions:

**Prerequisites:**

* User must have [**PHP**](http://php.net/manual/en/install.php) 5.6 or later.
* User needs to install [**Composer**](https://getcomposer.org/doc/00-intro.md) on their local machines.
* User needs to install [**Laravel**](https://laravel.com/docs/5.6/installation) 5+ as Canonizer builds on [**Laravel**](https://laravel.com/docs/5.6/installation) framework.
* User needs to install [**git**](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) on their local machines.
* User needs to install [**MySQL**](https://dev.mysql.com/doc/refman/5.7/en/installing.html) Database on their local machines.

**Create Database:**
* Login to MySQL Instance either using the command line or any other tool like (MySQL Workbench or PHPMyAdmin).
* Create a new database as 'canonizer'.
* Create a new user for the **canonizer** database and assign all the grants of the new user to the canonizer database. This step is **optional** but it is always better not to use **root** user to access the application database.

**Installation:**

1. Clone the Canonizer Project
   - Command: _git clone https://github.com/the-canonizer/canonizer.2.0.git_
2. Run: _composer update_ 
   - **Note**: If you are using Unix based OS, do not use **sudo** to run the composer update command
3. Now, all the dependencies and the Laravel packages are installed.
   - The composer should have created a .env file.
   - If the File is not created then copy the .env.example under the root directory of the Project.
   - Open the .env file and:
     - Update DB_HOST as your local machine name.
     - Update DB_PORT as your local MySQL port number
     - Update DB_USERNAME as your local MySQL Username
     - Update DB_PASSWORD as your local MySQL Password.
     - Update DB_DATABASE=canonizer 
4. Run _php artisan serve_ and now you can access the database at http://localhost:8000

**Database Update:**
 Now, the application is accessible but it doesn't have any data show. To update the database:
* Go to the application root directory.
* Change current directory to the **database** directory.
* Run _mysql -u username -p canonizer < canonizer.sql_
* The above command will prompt for the password. Enter the password.

The application is installed **successfully**. 

!!!! **Happy Canonizing** !!!!