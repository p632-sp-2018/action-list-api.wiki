For setting up the database you need to follow the below mentioned steps sequentially.

##### Step 1

* Download MySQL Installer using this [link](http://dev.mysql.com/downloads/installer/).
* Follow the step by step procedure mentioned [here](http://www.mysqltutorial.org/install-mysql/) (alternatively you can also visit the official [documentation](https://dev.mysql.com/doc/refman/5.7/en/windows-installation.html) for the installation procedure).

##### Step 2

* Once the installation is completed, execute the [schema script](../db_files/schema.sql) of the database to create the required table structure for the project. 
* Also execute the [data script](../db_files/data.sql) to have a sample set of data in your database.

##### Step 3

* Finally update the *application.properties* file of the project with appropriate database credentials.
* For example
   spring.datasource.url = <Hostname>  
   spring.datasource.username = <Username>
   spring.datasource.password = <Password>
