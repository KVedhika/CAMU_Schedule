# Ex08 CAMU Schedule using Bootstrap
## Date:06-12-2026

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
....
<!DOCTYPE html>
<html>
<head>
    <title>Slot Time Table</title>

    <link rel="stylesheet"
    href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">

    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>

    <style>
        body {
            background-color: #f4f6f8;
            font-family: Arial, sans-serif;
        }

        .header {
            background-color: #0d6efd;
            color: white;
            text-align: center;
            padding: 15px;
        }

        .header h2 {
            margin: 0;
            font-weight: bold;
        }

        .logo {
            text-align: center;
            margin: 25px 0 15px 0;
        }

        .logo img {
            width: 350px;
            height: 90px;
        }

        table {
            text-align: center;
        }

        th {
            background-color: #212529;
            color: white;
            text-align: center;
        }

        .cream {
            background-color: #f6e8b8;
        }
        
        .purple{
            background-color: rgb(179, 131, 179);
        }
        .blue {
            background-color: #c8eef7;
        }

        .pink {
            background-color: #f4cccc;
            font-weight: bold;
        }

        .lightblue {
            background-color: #cfe2ff;
        }
    
        
        .footer {
            background-color: #212529;
            color: white;
            text-align: center;
            padding: 15px;
            margin-top: 30px;
        }
    </style>
</head>

<body>

<div class="header">
    <h2>SLOT TIME TABLE</h2>
    <p> K Vedhika (26017233)</p>
</div>

<div class="container">

    <div class="logo">
        <img src="image.jpeg">
    </div>

    <table class="table table-bordered">
        <tr>
           <th>DAY/TIME</th>
            <th>8.00-9.30</th>
            <th>9.45-11.15</th>
            <th>11.15-1.15</th>
            <th>1.15-2.45</th>
            <th>3.00-4.30</th>
        </tr>

        <tr class="cream">
            <td>MONDAY</td>
            <td>FWAD</td>
            <td>MATHS</td>
            <td rowspan="6" align="center"> B <br>
                 R <br>
                 E <br>
                 A <br>
                 K
            </td>
            <td>FREE SLOT</td>
            <td>EMPD</td>
       </tr>

        <tr class="blue">
            <td>TUESDAY</td>
            <td>FWAD</td>
            <td>PYTHON</td>
            <td>CYBER</td>
            <td>FREE SLOT</td>
        </tr>

        <tr class="pink">
           <td>WEDNESDAY</td>
            <td>CYBER</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>EDM</td>
        </tr>

        <tr class="lightblue">
             <td>THURSDAY</td>
            <td>CDS</td>
            <td>PYTHON</td>
            <td>EDM</td>
            <td>FREE SLOT</td>
        </tr>

        <tr class="cream">
           <td>FRIDAY</td>
            <td>MATHS</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
        </tr>
        <tr class="purple">
            <td>SATURDAY</td>
            <td>MATHS</td>
            <td>PYTHON</td>
            <td>FWAD</td>
            <td>EMPD</td>
        </tr>
    </table>

    <b>Weekly Schedule</b>

    <br><br>

    <table class="table table-bordered table-striped">
        <tr>
             <th>S.NO</th>
            <th>SUBJECT CODE</th>
            <th>SUBJECT NAME</th>
        </tr>
            <tr>
                <td>1.</td>
                <td>19AI414</td>
                <td>Fundamentals of Web Application Development (FWAD)</td>
            </tr>
            <tr>
                <td>2.</td>
                <td>19MA220</td>
                <td>Mathematics for Artificial Intelligence(MATHS)</td>
            </tr>
            <tr>
                <td>3.</td>
                <td>19AI301</td>
                <td>Python Programming (PYTHON)</td>
            </tr>
            <tr>
                <td>4.</td>
                <td>19AI303</td>
                <td>Engineering mechanics and product development (EMPD)</td>
            </tr>
            <tr>
                <td>5.</td>
                <td>19AI302</td>
                <td>Engineering design and modelling (EDM)</td>
            </tr>
            <tr>
                <td>6.</td>
                <td>19CS418</td>
                <td>Cyber law and compliance (CYBER)</td>
            </tr>    
    </table>

</div>

<div class="footer">
    © 2026 Designed by K Vedhika - (26017233)
</div>

</body>
</html>
....

## OUTPUT:
<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/0c2da27a-f3ef-45e6-bc93-e9798bf12688" />



## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
