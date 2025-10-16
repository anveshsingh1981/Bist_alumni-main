# BIST Alumento

The BIST Alumento is a PHP MySQL project designed to help a specific university/college school manage its alumni data effectively. This project features two user interfaces (UI):

1. **Admin Side/School Management:**
   - Maintain an updated list of alumni.
   - Organize and oversee events.
   - Moderate forum topics.
   - Curate the gallery.

2. **Alumnus/Alumna Side:**
   - Commit to participate in upcoming events like homecomings.
   - See Others alumni data 
   - Filter according to ther need

## Features
- Efficient alumni data management.
- Interactive forums for alumni networking.
- Event participation and organization.
- Searching functionality.
- Multimedia gallery to capture and showcase memories.

## Technologies Used
- **Backend:** PHP
- **Database:** MySQL
- **Frontend:** HTML, CSS, JavaScript

## How to Run
Above all, to run this project you must have installed a virtual server i.e., XAMPP on your PC. The BIST Alumento in PHP and MySQL.

### Follow these steps after starting Apache and MySQL in XAMPP:

1. **Firstly**, Clone the repository.
2. **Secondly**, Copy the main project folder.
3. **Thirdly**, Paste it into `xampp/htdocs/`.

### Connecting the Database

4. **Open a browser** and go to the URL: `http://localhost/phpmyadmin/`.
5. Click on the **Databases** tab.
6. Create a database named `alumni_db` and click on the **Import** tab.
7. Click on the **Browse file** button and select the `alumni_db.sql` file located inside the `db` folder.
8. Click the **Go** button.

### Running the Application

9. Open a web browser and browse the project:
   - For the alumni side: `http://localhost/alumni`
   - For the admin side: `http://localhost/alumni/admin`

## How to deploy on AWS
Take a AWS linux and follow the below steps:-

1. wget https://sourceforge.net/projects/xampp/files/XAMPP%20Linux/8.0.30/xampp-linux-x64-8.0.30-0-installer.run
2. chmod +x xampp-linux-x64-8.0.30-0-installer.run

3. sudo ./xampp-linux-x64-8.0.30-0-installer.run

4. sudo /opt/lampp/lampp start

5. sudo vi /opt/lampp/etc/extra/httpd-xampp.conf

    a. i
    
    b. replace with all granted

    c. :wq

    d. enter

6. sudo /opt/lampp/lampp stop

7. sudo /opt/lampp/lampp start
8. cd /opt/lampp/htdocs
9. ls
10. filezila install

11. sudo mkdir alumni

12. sudo chmod -R 777 alumni

13. upload all file to alumni then 
14. sudo chmod -R 777 alumni
15. cd ..
16. sudo chmod -R 777 htdocs 


## Contributions
Contributions are welcome! Please submit a pull request or raise an issue for any enhancements or bug fixes.

