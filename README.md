<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>عيد ميلاد سعيد!</title>
    <style>
        body {
            font-family: 'Arial', sans-serif;
            background: rgba(255, 255, 255, 0.9);
            backdrop-filter: blur(10px);
            direction: rtl;
            margin: 0;
            padding: 20px;
            text-align: center;
        }
        h1 {
            color: #ff6347;
            transition: color 0.3s ease;
        }
        h1:hover {
            color: #ff4500;
        }
        button {
            background-color: #ff6347;
            color: white;
            border: none;
            padding: 10px 20px;
            cursor: pointer;
            border-radius: 5px;
            transition: transform 0.2s;
        }
        button:hover {
            transform: scale(1.1);
        }
        .error {
            color: red;
            animation: shake 0.5s;
        }
        @keyframes shake {
            0% { transform: translateX(0); }
            25% { transform: translateX(-5px); }
            50% { transform: translateX(5px); }
            75% { transform: translateX(-5px); }
            100% { transform: translateX(0); }
        }
    </style>
</head>
<body>
    <h1>عيد ميلاد سعيد!</h1>
    <input type="text" id="wishInput" placeholder="اكتب أمنيتك هنا..." onkeypress="checkEnter(event)">
    <button onclick="submitWish()">إرسال</button>
    <p id="message" class="error"></p>

    <script>
        function checkEnter(event) {
            if (event.key === 'Enter') {
                submitWish();
            }
        }
        function submitWish() {
            const wishInput = document.getElementById('wishInput');
            const message = document.getElementById('message');
            if (wishInput.value.trim() === '') {
                message.textContent = 'يرجى إدخال أمنية!';
                message.classList.add('error');
                setTimeout(() => message.classList.remove('error'), 1000);
                return;
            }
            message.textContent = 'أمنيتك: ' + wishInput.value;
            wishInput.value = '';
        }
    </script>
</body>
</html># Ahmed