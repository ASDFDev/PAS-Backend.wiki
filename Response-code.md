When accessing http://localhost/AttendanceDatabase.php using http _GET_, an error would occur since you are not using the correct protocol.

`{"Operation":"Database connection","Result":"Unable to connect to database.","Reason":"You are using: GET.Please use POST instead."}`

You could either read _json values_ **OR** _http response code_ passed from the server and respond accordingly. 

The following are the http response code passed from the server. 

---

Code: Error 400(Bad Request)

Reason: Your POST request had insufficient values.(Server required 3 values, you gave only 1)

---

Code: Error 429(Too Many Requests)

Reason: You had already submitted your attendance code and attempting to submit again.

---

Code: Error 405

Reason: You are using the wrong http call to access the server.

---
Code: Success 200

Reason: You have successfully submitted your attendance code.

