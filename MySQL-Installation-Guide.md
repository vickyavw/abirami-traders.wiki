## Installation Guide!
* Download MySQL 8.0.21 from this link- https://dev.mysql.com/downloads/windows/installer/8.0.html  (download large file)

* Install MySQL on your machine

* Make sure the port of MySQL is 3306

* Open MySQL installed location > MySQL Server 8.0 > bin and copy the path (eg: Copy C:\Program Files\MySQL\MySQL Server 8.0\bin)

* Open This PC > Right Click > Properties > Advanced system settings > Environment Variables > Select "Path" and click Edit

* In the "Path" window, click Add and paste the copied MySQL path > Click Ok to save

* Open fresh command prompt > type "mysql -u root -p" > It will ask password > Type the password you set while installing MySQL setup

* Now MySQL is ready to go! Open init-setup.sql file in our project directory and execute all the MySQL commands in your current command prompt

* Done!


## FAQs for common issues
1. What to do if MySQL is installed in different port other than 3306?
   * Try changing the port.
   * If not able to change, update the HibernateConfig file with the customised port in https://github.com/vickyavw/abirami-traders/blob/1.0/src/main/java/com/abirami/dao/HibernateConfig.java#L21. All DB connection settings are here. database_name, port, username, password can be configured here.