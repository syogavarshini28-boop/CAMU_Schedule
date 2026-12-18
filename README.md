# Ex08 CAMU Schedule using Bootstrap
## Date: 27-11-2026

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
<head>
    <title>Slot Time Table</title>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
</head>
<body>
    <div class="container">
        <h4 align="center">SLOT TIME TABLE - YOGAVARSHINI S (26017818)</h4>

        <table class="table table-hover table-bordered">
            <tr align="center" class="bg-info">
                <th>Day/Time</th>
                <th>Monday</th>
                <th>Tuesday</th>
                <th>Wednesday</th>
                <th>Thursday</th>
                <th>Friday</th>
                <th>Saturday</th>
            </tr>
            <tr align="center" class="bg-danger">
                <th>8-10</th>
                <td>SOFTWARE ENGINEERING</td>
                <td>EDM</td>
                <td>WEB</td>
                <td>FREE</td>
                <td>WEB</td>
                <td>CYBER</td>
            </tr>
            <tr align="center" class="bg-success">
                <th>10-11</th>
                <td>SOFTWARE ENGINEERING</td>
                <td>EDM</td>
                <td>FREE </td>
                <td>STATISTICS</td>
                <td>FREE</td>
                <td>DE</td>
            </tr>                                                                                                                                                                                                                          <tr class="bg-primary">
                <th>12-1</th>
                <td align="center" colspan="6">LUNCH</td>
            </tr>
            <tr align="center" class="bg-danger">
                <th>1-3</th>
                <td>FREE</td>
                <td>DE</td>
                <td>FREE </td>
                <td>CYBER</td>
                <td>FREE</td>
                <td>STATISTICS</td>
            </tr>
            <tr align="center" class="bg-success">
                <th>3-5</th>
                <td>WEB</td>
                <td>FREE</td>
                <td>PYTHON</td>                                                                                                                                                               <td>FREE</td>                                                                                                                                                               <td>PYTHON</td>                                                                                                                                                               <td>PYTHON</td>                                                                 
                </tr>
        </table>
    </div>
</body>
</html>
```

## OUTPUT:
<img width="1356" height="516" alt="Screenshot 2026-12-18 194507" src="https://github.com/user-attachments/assets/7113dccc-aed5-4800-bcba-c4d4dd0d8a27" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
