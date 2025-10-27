<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Blood Donation Management</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f4f4f9;
            margin: 0;
            padding: 20px;
        }
        header {
            text-align: center;
            padding: 50px;
            background-color: #ff6347;
            color: white;
        }
        h1 {
            font-size: 2.5em;
        }
        .container {
            display: flex;
            justify-content: center;
            gap: 20px;
        }
        .button {
            background-color: #28a745;
            color: white;
            padding: 15px 30px;
            border: none;
            border-radius: 5px;
            font-size: 1.2em;
            cursor: pointer;
        }
        .button:hover {
            background-color: #218838;
        }
        .form-container {
            max-width: 600px;
            margin: auto;
            padding: 20px;
            background-color: white;
            border-radius: 8px;
            box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
        }
        label {
            font-size: 1.2em;
            color: #555;
        }
        input, select {
            width: 100%;
            padding: 10px;
            margin: 10px 0;
            border-radius: 5px;
            border: 1px solid #ccc;
        }
        .submit-button {
            width: 100%;
            padding: 15px;
            background-color: #28a745;
            color: white;
            font-size: 1.2em;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }
        .submit-button:hover {
            background-color: #218838;
        }
        .thank-you {
            text-align: center;
        }
        .hidden {
            display: none;
        }
    </style>
</head>
<body>

<header>
    <h1>Welcome to the Online Blood Donation System</h1>
    <p>Find nearby blood banks or register to donate blood!</p>
</header>

<div class="container">
    <button class="button" onclick="showSection('register')">Register as Donor</button>
    <button class="button" onclick="showSection('find-blood-bank')">Find Blood Bank</button>
</div>

<!-- Home Page -->
<div id="home">
    <h2>Welcome to the Blood Donation System</h2>
    <p>Choose an option above to either register or find a nearby blood bank.</p>
</div>

<!-- Donor Registration Section -->
<div id="register" class="hidden form-container">
    <h1>Register as a Donor</h1>
    <form id="donor-form">
        <label for="name">Full Name</label>
        <input type="text" id="name" name="name" required>

        <label for="blood-type">Blood Type</label>
        <select id="blood-type" name="blood-type" required>
            <option value="A+">A+</option>
            <option value="A-">A-</option>
            <option value="B+">B+</option>
            <option value="B-">B-</option>
            <option value="AB+">AB+</option>
            <option value="AB-">AB-</option>
            <option value="O+">O+</option>
            <option value="O-">O-</option>
        </select>

        <label for="contact">Contact Number</label>
        <input type="tel" id="contact" name="contact" required>

        <input type="button" value="Register" class="submit-button" onclick="submitForm()">
    </form>
</div>

<!-- Thank You Section -->
<div id="thank-you" class="hidden thank-you">
    <h1>Thank You for Registering!</h1>
    <p>Your donation registration is complete. We will notify you about upcoming donation drives.</p>
    <button class="button" onclick="showSection('home')">Go Back to Home</button>
</div>

<!-- Find Blood Bank Section -->
<div id="find-blood-bank" class="hidden form-container">
    <h1>Find Nearby Blood Banks</h1>
    <form>
        <label for="location">Enter Your Location (City/Zip Code)</label>
        <input type="text" id="location" name="location" required>
        <input type="submit" value="Search" class="submit-button">
    </form>
</div>

<script>
    // Function to show and hide sections
    function showSection(section) {
        console.log("showing section:", section); // Debugging line
        // Hide all sections
        const sections = document.querySelectorAll('div');
        sections.forEach(function(sec) {
            sec.classList.add('hidden');
        });
        
        // Show the selected section
        const selectedSection = document.getElementById(section);
        if (selectedSection) {
            selectedSection.classList.remove('hidden');
        }
    }

    // Function to handle form submission and show Thank You page
    function submitForm() {
        const name = document.getElementById('name').value;
        const bloodType = document.getElementById('blood-type').value;
        const contact = document.getElementById('contact').value;

        // Only proceed if all fields are filled
        if (name && bloodType && contact) {
            // Optionally: Store or process this data, but here we just show the Thank You page
            showSection('thank-you');
        } else {
            alert("Please fill out all fields.");
        }
    }

    // Show home section on initial load
    showSection('home');
</script>

</body>
</html>
