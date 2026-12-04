# Ex08 CAMU Schedule using Bootstrap
## Date:04-12-2026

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
boot.html
<html>
<head>
    <title>Weekly Time Table</title>
    <link <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>">
</head>
<body>
    <h1 align="center"><b>SHAMINI B - (26016698)</b></h1>
    <h2 align="center"><b>WEEKLY TIME TABLE</b></h2>
    <table class="table">
        <tr class="bg-primary text-white">
            <td>Day/Time</td>
            <td>Monday</td>
            <td>Tuesday</td>
            <td>Wednesday</td>
            <td>Thursday</td>
            <td>Friday</td>
            <td>Saturday</td>
        </tr>
        <tr class="bg-success">
            <td>08:00-09:30</td>
            <td>FWAD</td>
            <td>Math</td>
            <td>FWAD</td>
            <td>CDS</td>
            <td>Cyber</td>
            <td>Python</td>
        </tr>
        <tr class="bg-warning">
            <td>09:30-11:15</td>
            <td>Free Slot</td>
            <td>Math</td>
            <td>Free Slot</td>
            <td>Python</td>
            <td>Free Slot</td>
            <td>Cyber</td>
        </tr>
        <tr class="bg-danger">
            <td>11:30-12:15</td>
            <td colspan="6" align="center">Mentor Meet / Event</td>
        </tr>
        <tr class="bg-warning">
            <td>12:15-01:15</td>
            <td colspan="6" align="center">Lunch Break</td>
        </tr>
        <tr class="bg-success">
            <td>01:15-02:45</td>
            <td>Free Slot</td>
            <td>Free Slot</td>
            <td>Free Slot</td>
            <td>Free Slot</td>
            <td>Free Slot</td>
            <td>Digital</td>
        </tr>
        <tr class="bg-warning">
            <td>03:00-04:30</td>
            <td>Free Slot</td>
            <td>Python</td>
            <td>Free Slot</td>
            <td>Digital</td>
            <td>EDM</td>
            <td>EDM</td>
        </tr>
    </table>
    <h2 align="center"><b>SUBJECTS</b></h2>
    <table class="table">
        <tr class="bg-primary">
            <td>S.No</td>
            <td>Subject Name</td>
        </tr>
        <tr class="bg-success">
            <td>1</td>
            <td>Fundamentals of Web Application Development (FWAD)</td>
        </tr>
        <tr class="bg-warning">
            <td>2</td>
            <td>Mathematics</td>
        </tr>
        <tr class="bg-danger">
            <td>3</td>
            <td>Python Programming</td>
        </tr>
        <tr class="bg-success">
            <td>4</td>
            <td>Career Development and Skills (CDS)</td>
        </tr>
        <tr class="bg-warning">
            <td>5</td>
            <td>Digital Electronics</td>
        </tr>
        <tr class="bg-danger">
            <td>6</td>
            <td>Cyber Law and Compliance</td>
        </tr>
        <tr class="bg-success">
            <td>7</td>
            <td>Engineering Design and Modelling (EDM)</td>
        </tr>
    </table>
</body>
</html>
```

## OUTPUT:

![alt text](<Screenshot (236).png>)
![alt text](<Screenshot (237).png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
