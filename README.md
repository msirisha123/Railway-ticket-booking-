
Html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Railway Ticket Booking</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<div class="container">
    <h2>Railway Ticket Booking</h2>

    <label>Passenger Name</label>
    <input type="text" id="name" placeholder="Enter passenger name">

    <label>From</label>
    <input type="text" id="from" placeholder="Source station">

    <label>To</label>
    <input type="text" id="to" placeholder="Destination station">

    <label>Number of Tickets</label>
    <input type="number" id="tickets" placeholder="Enter tickets">

    <label>Class</label>
    <select id="class">
        <option value="">Select</option>
        <option value="Sleeper">Sleeper</option>
        <option value="AC">AC</option>
    </select>

    <button onclick="bookTicket()">Book Ticket</button>

    <div id="result"></div>
</div>

<script src="script.js"></script>
</body>
</html>

Css
body {
    font-family: Arial, sans-serif;
    background-color: #eaf2f8;
}

.container {
    width: 400px;
    margin: 80px auto;
    background: white;
    padding: 20px;
    border-radius: 10px;
    box-shadow: 0 0 10px gray;
}

h2 {
    text-align: center;
    color: #2c3e50;
}

label {
    display: block;
    margin-top: 10px;
    font-weight: bold;
}

input, select {
    width: 100%;
    padding: 8px;
    margin-top: 5px;
}

button {
    margin-top: 15px;
    width: 100%;
    padding: 10px;
    background-color: #1abc9c;
    color: white;
    border: none;
    font-size: 16px;
    cursor: pointer;
}

button:hover {
    background-color: #16a085;
}

#result {
    margin-top: 15px;
    font-weight: bold;
    color: #2c3e50;
}

Javascript
function bookTicket() {
    var name = document.getElementById("name").value;
    var from = document.getElementById("from").value;
    var to = document.getElementById("to").value;
    var tickets = parseInt(document.getElementById("tickets").value);
    var travelClass = document.getElementById("class").value;

    if (name === "" || from === "" || to === "" || isNaN(tickets) || travelClass === "") {
        document.getElementById("result").innerHTML =
            "Please fill all details correctly";
        return;
    }

    var pricePerTicket = (travelClass === "Sleeper") ? 300 : 800;
    var totalFare = tickets * pricePerTicket;

    document.getElementById("result").innerHTML =
        "Ticket Booked Successfully ✔<br><br>" +
        "Passenger: " + name + "<br>" +
        "From: " + from + "<br>" +
        "To: " + to + "<br>" +
        "Class: " + travelClass + "<br>" +
        "Tickets: " + tickets + "<br>" +
        "Total Fare: ₹" + totalFare;
}
