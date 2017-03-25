Clone this software to your home directory first

```bash
git clone https://github.com/Proximity-Attendance-System/PAS-Backend.git
```
Change into the project directory and we will be installing the necessary dependencies for this software. Ensure you do this first before moving the project to web root. 

**NOTE**: DO NOT USE ROOT unless specified. 
```bash
cd PAS-Backend
composer update
```
Generate your own secret key for TOTP.
```bash
php GenSecret.php
```
Edit AttendanceAuth.php to suit your environment(username,password)

Editing HOST maybe necessary if you are running the server on a remote host.(For most users, unnecessary.)
```bash
vim auth/AttendanceAuth.php
```

Move the project to your web root directory.

```bash
sudo cp -r * /var/www/html/
```

