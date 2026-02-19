# password-strength-check-
Password strength checker tool
<!DOCTYPE html>
<html>
<head>
    <title>Password Strength Checker</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #0f172a;
            color: yellow;
            text-align: center;
            padding: 50px;
        }

        .container {
            background: #1e293b;
            padding: 30px;
            border-radius: 10px;
            width: 400px;
            margin: auto;
            box-shadow: 0px 0px 15px cyan;
        }

        input {
            width: 90%;
            padding: 10px;
            margin-top: 10px;
            border-radius: 5px;
            border: none;
            font-size: 16px;
        }

        #strength {
            margin-top: 15px;
            font-weight: bold;
            font-size: 18px;
        }

        .tips {
            margin-top: 20px;
            text-align: left;
            font-size: 14px;
            background: #334155;
            padding: 10px;
            border-radius: 5px;
        }

        .weak { color: red; }
        .medium { color: orange; }
        .strong { color: lime; }
    </style>
</head>
<body>

    <div class="container">
        <h2>🔐 Password Strength Checker</h2>

        <input type="password" id="password" placeholder="Enter your password" onkeyup="checkStrength()">

        <div id="strength"></div>

        <div class="tips">
            <h4>🛡 Cyber Security Tips:</h4>
            <ul>
                <li>Use at least 8-12 characters</li>
                <li>Include uppercase and lowercase letters</li>
                <li>Add numbers and special symbols</li>
                <li>Do not use your name or birthdate</li>
                <li>Never share your password with anyone</li>
            </ul>
        </div>
    </div>

<script>
function checkStrength() {
    var password = document.getElementById("password").value;
    var strengthText = document.getElementById("strength");
    var strength = 0;

    if (password.length >= 8) strength++;
    if (/[A-Z]/.test(password)) strength++;
    if (/[a-z]/.test(password)) strength++;
    if (/[0-9]/.test(password)) strength++;
    if (/[@#$%^&*!]/.test(password)) strength++;

    if (strength <= 2) {
        strengthText.innerHTML = "Weak Password";
        strengthText.className = "weak";
    } 
    else if (strength == 3 || strength == 4) {
        strengthText.innerHTML = "Medium Password";
        strengthText.className = "medium";
    } 
    else {
        strengthText.innerHTML = "Strong Password";
        strengthText.className = "strong";
    }
}
</script>

</body>
</html>
