# Ex08 CAMU Schedule using Bootstrap
## Date: 05-12-2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
<html>
    <head>
        <title>TIME TABLE</title>
    </head>
    <body>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
         <center>
        <h2>SLOT TIME SCHEDULE - JANESH M (26017589)</h2>
        </center>
        <br><br>
        <center>
            <table class="table">
            <tr class="bg-primary">
                <th>Day/Time</th>
                <th>Monday</th>
                <th>Tuesday</th>
                <th>Wednesday</th>
                <th>Thursday</th>
                <th>Friday</th>
                <th>Saturday</th>
            </tr>
            <tr class="bg-warning">
                <td>08:00 - 09:30</td>
                <td>FREE SLOT</td>
                <td>FREE SLOT</td>
                <td>FREE SLOT</td>
                <td>COM</td>
                <td>COM</td>
                <td>PYT</td>
            </tr>
            <tr class="bg-success">
                <td>09:45 - 11:15</td>
                <td>FREE SLOT</td>
                <td>CMA</td>
                <td>FREE SLOT</td>
                <td>PYT</td>
                <td>FREE SLOT</td>
                <td>FWAD</td>
            </tr>
            <tr class="bg-secondary">
                <td>13:15 - 14:45</td>
                <td>FREE SLOT</td>
                <td>CMA</td>
                <td>FREE SLOT</td>
                <td>FREE SLOT</td>
                <td>FWAD</td>
                <td>FWAD</td>
            </tr>
            <tr class="danger">
                <td>15:00 - 16:30</td>
                <td>DE</td>
                <td>PYT</td>
                <td>BEEE</td>
                <td>DE</td>
                <td>EDM</td>
                <td>EDM</td>
            </tr>
            </table>
    </center>
    </body>
</html>
```

## OUTPUT:
![alt text](image.png)
<br>
Server side
![alt text](image-1.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
