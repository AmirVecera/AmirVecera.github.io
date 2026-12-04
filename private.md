---
layout: default
title: Private Area
---

# Private Area

<!-- 1. The Login Form (Visible by default) -->
<div id="login-box">
  <p>Please enter the password to view this page:</p>
  <input type="password" id="password-input" placeholder="Enter password..." />
  <button onclick="checkPassword()">Unlock</button>
  <p id="error-msg" style="color: red; display: none;">Incorrect password. Try again.</p>
</div>

<!-- 2. The Secret Content (Hidden by default using display: none) -->
<div id="secret-content" style="display: none;">
  <h2>Welcome back!</h2>
  <p>This is your private content. Only people with the password can see this on the screen.</p>
  <button onclick="logout()">Lock Page</button>
</div>

<br>
<a href="./">← Back to Home</a>

<!-- 3. The JavaScript Logic -->
<script>
  // Change this to whatever password you want
  const SECRET_PASS = "mysecret123";

  function checkPassword() {
    const userInput = document.getElementById("password-input").value;
    
    if (userInput === SECRET_PASS) {
      document.getElementById("login-box").style.display = "none";
      document.getElementById("secret-content").style.display = "block";
      document.getElementById("error-msg").style.display = "none";
    } else {
      document.getElementById("error-msg").style.display = "block";
    }
  }

  function logout() {
    document.getElementById("login-box").style.display = "block";
    document.getElementById("secret-content").style.display = "none";
    document.getElementById("password-input").value = "";
  }
</script>
