Welcome to the E-Patient-Manager wiki!

To set up E-Patient-Manager in the local machine you need to first clone the code from this repository and you need some software and confugrations.

### Required Softwares:
- Visual studio code [Download](https://code.visualstudio.com/download)
- Xampp server [Download](https://www.apachefriends.org/download.html)

After Installation of the above-mentioned software, clone code in Visual studio code and then open xampp server. 

![xampp](https://locallhost.me/assets/img/pages/xampp.jpg)

Start **Apache **and **MySQL** and click on admin to view the dashboard of Apache and have a go through to that page to get knowledge about versions and other info then open [http://localhost/phpmyadmin/](http://localhost/phpmyadmin/) and then pick `epm_data.sql` file from the repo and open it in MySQL and click on execute button to create the DB.

After successful creation of DB go to repo files and update the `config.php` file according to your database security and connection string.

After the update, you are ready to run E-patient Manager

Developed by [Dhruv Raval](https://rvldhruv.wordpress.com/)

