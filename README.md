# Ex08 CAMU Schedule using Bootstrap
## Date:9.12.2026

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
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Bootstrap CAMU Schedule</title>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body>

<div class="container mt-5">

    <h2 class="text-center text-primary mb-4">
        CAMU CLASS SCHEDULE
    </h2>

    <table class="table table-bordered table-striped table-hover text-center align-middle">

        <thead class="table-dark">
            <tr>
                <th>DAY</th>
                <th>8:00 - 9:30</th>
                <th>9:45 - 11:15</th>
                <th>11:15 - 1:15</th>
                <th>1:15 - 2:45</th>
                <th>3:00 - 4:30</th>
            </tr>
        </thead>

        <tbody>
            <tr>
                <th>Monday</th>
                <td>Python</td>
                <td>Cyber Security</td>
                <td rowspan="6" class="table-warning fw-bold">LUNCH BREAK</td>
                <td>CA</td>
                <td class="table-success">FREE</td>
            </tr>

            <tr>
                <th>Tuesday</th>
                <td>Statistics</td>
                <td>DE</td>
                <td>Python</td>
                <td>BEEE</td>
            </tr>

            <tr>
                <th>Wednesday</th>
                <td>Cyber Security</td>
                <td class="table-success">FREE</td>
                <td>Statistics</td>
                <td>DE</td>
            </tr>

            <tr>
                <th>Thursday</th>
                <td>BEEE</td>
                <td>Python</td>
                <td>Web Application</td>
                <td class="table-success">FREE</td>
            </tr>

            <tr>
                <th>Friday</th>
                <td>DE</td>
                <td>Statistics</td>
                <td>BEEE</td>
                <td>CA</td>
            </tr>

            <tr>
                <th>Saturday</th>
                <td class="table-success">FREE</td>
                <td>BEEE</td>
                <td class="table-success">FREE</td>
                <td>Python</td>
            </tr>
        </tbody>

    </table>

    <h5 class="text-center text-success">
        Have a Great Day!
    </h5>

</div>

</body>
</html>
```
## OUTPUT:
![alt text](<Screenshot 2026-12-09 122112.png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
