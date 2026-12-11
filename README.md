# Ex08 CAMU Schedule using Bootstrap
## Date:30/11/2026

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

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Slot Time Table</title>

    <!-- Bootstrap CDN -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
          rel="stylesheet">
</head>

<body>

<div class="container mt-5">

    <!-- College Header -->
    <div class="text-center mb-4">
       <img src="saveetha logo.png" class="img-fluid w-50">
    </div>

    <!-- Timetable Heading -->
    <h5 class="text-center mb-3">
        SLOT TIME TABLE - ROSUN B (26019283)
    </h5>

    <!-- Weekly Timetable -->
    <div class="table-responsive mb-4">
        <table class="table table-bordered border-dark text-center table-sm small w-auto mx-auto align-middle fw-bold">

            <thead>
                <tr class="bg-warning">
                    <th class="bg-warning">Day</th>
                    <th class="bg-warning">8:00-9:45</th>
                    <th class="bg-warning">10:00-11:15</th>
                    <th class="bg-warning">11:30-12:15</th>
                    <th class="bg-warning">12:15-1:15</th>
                    <th class="bg-warning">1:15-2:45</th>
                    <th class="bg-warning">3:00-4:30</th>
                </tr>
            </thead>

            <tbody>
                <tr>
                    <td class="bg-warning">Monday</td>
                    <td class="bg-info">FWAD</td>
                    <td class="bg-info">DE</td>
                    <td class="bg-info">mentor meet</td>
                    <td class="bg-info" rowspan="6">
                        <h3>L</h3>
                        <h3>U</h3>
                        <h3>N</h3>
                        <h3>C</h3>
                        <h3>H</h3>
                    </td>
                    <td class="bg-info">JAPANESE</td>
                    <td class="bg-info">FREE SLOT</td>
                </tr>

                <tr>
                    <td class="bg-warning">Tuesday</td>
                    <td class="bg-info">FWAD</td>
                    <td class="bg-info">FREE SLOT</td>
                    <td class="bg-info">mentor meet</td>
                    <td class="bg-info">EMPD</td>
                    <td class="bg-info">FREE SLOT</td>
                </tr>

                <tr>
                    <td class="bg-warning">Wednesday</td>
                    <td class="bg-info">FREE SLOT</td>
                    <td class="bg-info">FREE SLOT</td>
                    <td class="bg-info">mentor meet</td>
                    <td class="bg-info">FREE SLOT</td>
                    <td class="bg-info">PYTHON</td>
                </tr>

                <tr>
                    <td class="bg-warning">Thursday</td>
                    <td class="bg-info">DE</td>
                    <td class="bg-info">JAPANESE</td>
                    <td class="bg-info">mentor meet</td>
                    <td class="bg-info">EDM</td>
                    <td class="bg-info">EMPD</td>
                </tr>

                <tr>
                    <td class="bg-warning">Friday</td>
                    <td class="bg-info">EDM</td>
                    <td class="bg-info">FREE SLOT</td>
                    <td class="bg-info">mentor meet</td>
                    <td class="bg-info">FREE SLOT</td>
                    <td class="bg-info">PYTHON</td>
                </tr>

                <tr>
                    <td class="bg-warning">Saturday</td>
                    <td class="bg-info">PYTHON</td>
                    <td class="bg-info">FREE SLOT</td>
                    <td class="bg-info">mentor meet</td>
                    <td class="bg-info">FWAD</td>
                    <td class="bg-info">FREE SLOT</td>
                </tr>
            </tbody>

        </table>
    </div>

    <!-- Subject Details Table -->
    <div class="row justify-content-center">
        <div class="col-md-10">

            <table class="table table-bordered table-sm small border-dark align-middle">

                <thead>
                    <tr class="text-center">
                        <th>S. No.</th>
                        <th>Subject Code</th>
                        <th>Subject Name</th>
                    </tr>
                </thead>

                <tbody>
                    <tr>
                        <td class="text-center">1.</td>
                        <td class="text-center">19AI414</td>
                        <td>Fundamentals of Web Application Development (FWAD)</td>
                    </tr>

                    <tr>
                        <td class="text-center">2.</td>
                        <td class="text-center">19EE305</td>
                        <td>Digital Electronics (DE)</td>
                    </tr>

                    <tr>
                        <td class="text-center">3.</td>
                        <td class="text-center">19AI301</td>
                        <td>Python Programming (PYTHON)</td>
                    </tr>

                    <tr>
                        <td class="text-center">4.</td>
                        <td class="text-center">19AI302</td>
                        <td>Engineering Design and Modelling (EDM)</td>
                    </tr>

                    <tr>
                        <td class="text-center">5.</td>
                        <td class="text-center">19AI303</td>
                        <td>Engineering Mechanics and Product Development (EMPD)</td>
                    </tr>

                    <tr>
                        <td class="text-center">6.</td>
                        <td class="text-center">19EN615</td>
                        <td>Japanese (JAPANESE)</td>
                    </tr>
                </tbody>

            </table>

        </div>
    </div>

</div>

</body>
</html>


## OUTPUT:
<img width="1916" height="907" alt="bootscrap screenshot" src="https://github.com/user-attachments/assets/f6c0057a-35ac-458b-81c9-320c8d8fd883" />

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
