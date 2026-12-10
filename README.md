# Ex08 Event Registration Web Application
## Date:08/12/2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:

<!DOCTYPE html>
<html>
<head>
    <title>Event Registration</title>

    <meta name="viewport" content="width=device-width, initial-scale=1">

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
          rel="stylesheet">

    <style>
        body {
            background-color: #f0f2ff;
            font-family: Arial, sans-serif;
        }

        .header {
            background-color: #5b45c5;
            color: white;
            text-align: center;
            padding: 30px;
        }

        .registration {
            max-width: 550px;
            margin: 40px auto;
            padding: 30px;
            background-color: white;
            border-radius: 15px;
            box-shadow: 0 4px 15px #cccccc;
        }

        h2 {
            color: #5b45c5;
            text-align: center;
            margin-bottom: 25px;
        }

        .form-control {
            margin-bottom: 15px;
        }

        .btn-register {
            background-color: #5b45c5;
            color: white;
            width: 100%;
            padding: 12px;
            border: none;
            border-radius: 8px;
        }

        .btn-register:hover {
            background-color: #39258e;
            color: white;
        }

        footer {
            text-align: center;
            background-color: #5b45c5;
            color: white;
            padding: 15px;
        }
    </style>
</head>

<body>

<div class="header">
    <h1>Event Registration</h1>
    <p>Join Us and Make Memories!</p>
</div>

<div class="registration">

    <h2>Register Now</h2>

    <form id="eventForm">

        <label class="form-label">Full Name</label>
        <input type="text" class="form-control"
               placeholder="Enter your name" required>

        <label class="form-label">Email Address</label>
        <input type="email" class="form-control"
               placeholder="Enter your email" required>

        <label class="form-label">Phone Number</label>
        <input type="tel" class="form-control"
               placeholder="Enter phone number"
               pattern="[0-9]{10}" required>

        <label class="form-label">Select Event</label>
        <select class="form-control" required>
            <option value="">Choose an Event</option>
            <option>Technical Symposium</option>
            <option>Workshop</option>
            <option>Hackathon</option>
            <option>Cultural Fest</option>
        </select>

        <label class="form-label">Event Date</label>
        <input type="date" class="form-control" required>

        <label class="form-label">College Name</label>
        <input type="text" class="form-control"
               placeholder="Enter college name" required>

        <button type="submit" class="btn-register">
            Register Now
        </button>

    </form>

    <p id="message" class="text-success text-center mt-3"></p>

</div>

<footer>
    <p>&copy; 2026 Event Registration. All Rights Reserved.</p>
</footer>

<script>
    document.getElementById("eventForm")
    .addEventListener("submit", function(event) {

        event.preventDefault();

        document.getElementById("message").innerHTML =
            "Registration Successful!";

        this.reset();
    });
</script>

</body>
</html>



## OUTPUT:
<img width="1392" height="818" alt="Screenshot 2026-12-10 082304" src="https://github.com/user-attachments/assets/d7622dba-719c-4208-a493-3644ded46abb" />


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
