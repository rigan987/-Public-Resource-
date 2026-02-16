# -Public-Resource-
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Public Resource Misuse Reporting</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f4f6f8;
      margin: 0;
      padding: 0;
    }
    header {
      background: #1f6feb;
      color: #fff;
      padding: 15px;
      text-align: center;
    }
    .container {
      max-width: 700px;
      margin: 20px auto;
      background: #fff;
      padding: 20px;
      border-radius: 8px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
    }
    h2 {
      margin-top: 0;
    }
    label {
      display: block;
      margin-top: 10px;
      font-weight: bold;
    }
    input, textarea, button {
      width: 100%;
      padding: 10px;
      margin-top: 5px;
    }
    button {
      background: #1f6feb;
      color: white;
      border: none;
      margin-top: 15px;
      cursor: pointer;
      border-radius: 5px;
    }
    button:hover {
      background: #155ab6;
    }
    .success {
      display: none;
      margin-top: 15px;
      padding: 10px;
      background: #e6fffa;
      border: 1px solid #2dd4bf;
      color: #065f46;
      border-radius: 5px;
    }
    footer {
      text-align: center;
      padding: 10px;
      color: #666;
      font-size: 14px;
    }
  </style>
</head>
<body>

  <header>
    <h1>Public Resource Misuse Reporting System</h1>
    <p>Report misuse of public resources with proof</p>
  </header>

  <div class="container">
    <h2>Submit a Complaint</h2>
    <form id="reportForm">
      <label>Name</label>
      <input type="text" required />

      <label>Resource Type</label>
      <input type="text" required />

      <label>Description</label>
      <textarea rows="4" required></textarea>

      <label>Upload Proof</label>
      <input type="file" required />

      <button type="submit">Submit Report</button>
    </form>

    <div class="success" id="successMsg">
      ✅ Complaint submitted successfully (Demo only)
    </div>
  </div>

  <footer>
    © 2026 Public Resource Misuse Reporting with Proof Trail
  </footer>

  <script>
    document.getElementById("reportForm").addEventListener("submit", function(e) {
      e.preventDefault();
      document.getElementById("successMsg").style.display = "block";
      this.reset();
    });
  </script>

</body>
</html>
