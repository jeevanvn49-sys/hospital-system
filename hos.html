<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Hospital Management System</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      background: #f4f7fb;
    }

    header {
      background: linear-gradient(135deg, #0f9b8e, #2c3e50);
      color: white;
      padding: 20px;
      text-align: center;
      font-size: 24px;
      font-weight: bold;
      letter-spacing: 1px;
    }

    .container {
      display: grid;
      grid-template-columns: 250px 1fr;
      min-height: 100vh;
    }

    .sidebar {
      background: #2c3e50;
      color: white;
      padding: 20px;
    }

    .sidebar h2 {
      margin-bottom: 20px;
      font-size: 20px;
    }

    .sidebar ul {
      list-style: none;
    }

    .sidebar ul li {
      padding: 10px;
      margin: 8px 0;
      cursor: pointer;
      border-radius: 5px;
      transition: 0.3s;
    }

    .sidebar ul li:hover {
      background: #34495e;
    }

    .main {
      padding: 20px;
    }

    .cards {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 20px;
      margin-bottom: 30px;
    }

    .card {
      background: white;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
      transition: transform 0.2s;
    }

    .card:hover {
      transform: translateY(-5px);
    }

    .card h3 {
      margin-bottom: 10px;
      color: #2c3e50;
    }

    .card p {
      font-size: 20px;
      font-weight: bold;
      color: #0f9b8e;
    }

    .form-section {
      background: white;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
    }

    .form-section h2 {
      margin-bottom: 15px;
    }

    input, select, button {
      width: 100%;
      padding: 10px;
      margin: 8px 0;
      border-radius: 5px;
      border: 1px solid #ccc;
    }

    button {
      background: #0f9b8e;
      color: white;
      border: none;
      cursor: pointer;
      font-weight: bold;
    }

    button:hover {
      background: #0c7d73;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 20px;
    }

    th, td {
      padding: 10px;
      border-bottom: 1px solid #ddd;
      text-align: left;
    }

    th {
      background: #0f9b8e;
      color: white;
    }
  </style>
</head>
<body>

<header>Hospital Management System</header>

<div style="background:#e8f8f7;padding:10px;text-align:center;font-size:14px;color:#2c3e50;">
  📍 Address: 123 Health Street, City, India | ☎ Contact: +91 98765 43210 | ✉ Email: hospital@email.com
</div>

<div class="container">

  <div class="sidebar">
    <h2>Hospital Info</h2>
    <p style="font-size:13px;margin-bottom:15px;line-height:1.5;">
      📍 123 Health Street<br>
      ☎ +91 98765 43210<br>
      ✉ hospital@email.com
    </p>
    <h2>Menu</h2>
    <ul>
      <li onclick="showSection('dashboard')">Dashboard</li>
      <li onclick="showSection('patients')">Patients</li>
    </ul>
  </div>

  <div class="main">

    <div id="dashboard">
      <div class="cards">
        <div class="card">
          <h3>Total Patients</h3>
          <p id="patientCount">0</p>
        </div>
        <div class="card">
          <h3>Doctors</h3>
          <p>12</p>
        </div>
        <div class="card">
          <h3>Appointments</h3>
          <p>30</p>
        </div>
      </div>
    </div>

    <div id="patients" style="display:none">
      <div class="form-section">
        <h2>Add Patient</h2>
        <input type="text" id="name" placeholder="Patient Name">
        <input type="number" id="age" placeholder="Age">
        <select id="gender">
          <option value="">Select Gender</option>
          <option>Male</option>
          <option>Female</option>
        </select>
        <button onclick="addPatient()">Add Patient</button>

        <table>
          <thead>
            <tr>
              <th>Name</th>
              <th>Age</th>
              <th>Gender</th>
            </tr>
          </thead>
          <tbody id="patientTable"></tbody>
        </table>
      </div>
    </div>

  </div>
</div>

<script>
  let patients = [];

  function showSection(section) {
    document.getElementById('dashboard').style.display = 'none';
    document.getElementById('patients').style.display = 'none';
    document.getElementById(section).style.display = 'block';
  }

  function addPatient() {
    const name = document.getElementById('name').value;
    const age = document.getElementById('age').value;
    const gender = document.getElementById('gender').value;

    if (!name || !age || !gender) {
      alert('Please fill all fields');
      return;
    }

    patients.push({ name, age, gender });
    updateTable();
    updateCount();

    document.getElementById('name').value = '';
    document.getElementById('age').value = '';
    document.getElementById('gender').value = '';
  }

  function updateTable() {
    const table = document.getElementById('patientTable');
    table.innerHTML = '';

    patients.forEach(p => {
      table.innerHTML += `
        <tr>
          <td>${p.name}</td>
          <td>${p.age}</td>
          <td>${p.gender}</td>
        </tr>
      `;
    });
  }

  function updateCount() {
    document.getElementById('patientCount').innerText = patients.length;
  }
</script>

</body>
</html>
