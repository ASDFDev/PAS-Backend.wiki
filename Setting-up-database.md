To be honest, I am not familiar with mysql syntax. I will be using phpmyadmin for this guide.

Go to http://localhost/phpmyadmin/ and enter your credentials.

Click on _New_ -> Database name: `pas` -> _create_ -> Name: `attendance` -> 4 columns -> _Go_

Under _Name_, insert `device_id`, `username`, `attendance_code` and `timestamp`. 

Under _Type_, select `varchar`

Under _Length/Values_, insert `999`

Under _Collation_, select `utf8mb4_general_ci`

Save and we are done