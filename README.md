# Ex04 Time Table
# Date: 01/12/2026
# AIM
To write a html webpage page to display your slot timetable.

# ALGORITHM
## STEP 1
Create a Django-admin Interface.

## STEP 2
Create a static folder and inert HTML code.

## STEP 3
Create a simple table using `<table>` tag in html.

## STEP 4
Add header row using `<th>` tag.

## STEP 5
Add your timetable using `<td>` tag.

## STEP 6
Execute the program using runserver command.

# PROGRAM
```
<html>
    <head>
        <title>student time table</title>
    </head>
    <body>
        <img align="center" src= "logo.png" width="600"
        <h1 align="center"><b>SLOT TIMETABLE-JAYAPRADAN M (212224240061) </b></h1>
<table border="1" align="center" cellpadding="8" cellspacing="2">
    <tr bgcolor="#4B0082" style="color:white;">
        <th>Day/Time</th>
        <th>8.00 to 9.30</th>
        <th>9.45 to 11.14</th>
        <th>11.30 to 12.14</th>
        <th>12.14 to 1.15</th>
        <th>1.15 to 2.45</th>
        <th>2.45 to 4.15</th>
        <th></th>
    </tr>

    <tr bgcolor="#DCEAF7">
        <td>Monday</td>
        <td>Introduction of Machine learning</td>
        <td>Fundamentals of Web Application and development</td>
        <td>Mentor Meet</td>
        <td rowspan="6">Lunch Break</td>
        <td>-</td>
        <td>-</td>
        <td></td>
    </tr>

    <tr bgcolor="#DCEAF7">
        <td>Tuesday</td>
        <td>Introduction of Machine learning</td>
        <td>Fundamentals of Web Application and development</td>
        <td>Mentor Meet</td>
        <td>Lunch Break</td>
        <td>Fundamentals of Web Application and development</td>
        <td>Advance C programming</td>
    </tr>

    <tr bgcolor="#DCEAF7">
        <td>Wednesday</td>
        <td>Introduction of Machine learning</td>
        <td>-</td>
        <td>Mentor Meet</td>
        <td>Lunch Break</td>
        <td>Advance C programming</td>
        <td>-</td>
    </tr>

    <tr bgcolor="#DCEAF7">
        <td>Thursday</td>
        <td>-</td>
        <td>-</td>
        <td>-</td>
        <td>Lunch Break</td>
        <td>Advance C programming</td>
        <td>-</td>
    </tr>

    <tr bgcolor="#DCEAF7">
        <td>Friday</td>
        <td>Introduction of Machine learning</td>
        <td>-</td>
        <td>Mentor Meet</td>
        <td>Lunch Break</td>
        <td>-</td>
        <td>-</td>
    </tr>

    <tr bgcolor="#DCEAF7">
        <td>Saturday</td>
        <td>Fundamentals of Web Application and development</td>
        <td>Advance C programming</td>
        <td>Mentor Meet</td>
        <td>-</td>
        <td>-</td>
        <td></td>
    </tr><br><br>


</table>
<table border="1" align="center" cellpadding="10" cellspacing="0">
    <tr>
        <th>S.No</th>
        <th>Subject Code</th>
        <th>Subject Name</th>
    </tr>
    <tr>
        <td>1</td>
        <td>—</td>
        <td>Introduction of Machine Learning</td>
    </tr>
    <tr>
        <td>2</td>
        <td>—</td>
        <td>Fundamentals of Web Application and Development</td>
    </tr>
    <tr>
        <td>3</td>
        <td>—</td>
        <td>Advance C Programming</td>
    </tr>
</table><br><br>
    
```
# OUTPUT
<img width="1532" height="776" alt="exp4" src="https://github.com/user-attachments/assets/cbb6546e-f85c-4640-a8df-460bcaf9ffc6" />


# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
