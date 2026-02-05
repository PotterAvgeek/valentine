# valentine
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Be My Valentine ❤️</title>
    <style>
        body {
            margin: 0;
            height: 100vh;
            background: linear-gradient(135deg, #ff758c, #ff7eb3);
            font-family: 'Segoe UI', sans-serif;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            text-align: center;
            overflow: hidden;
        }

        /* Floating Hearts */
        .heart {
            position: absolute;
            color: rgba(255, 255, 255, 0.8);
            font-size: 20px;
            animation: floatUp 6s linear infinite;
        }

        @keyframes floatUp {
            0% {
                transform: translateY(100vh) scale(0.5);
                opacity: 1;
            }
            100% {
                transform: translateY(-10vh) scale(1.2);
                opacity: 0;
            }
        }

        .container {
            background: rgba(255, 255, 255, 0.15);
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 0 30px rgba(0,0,0,0.2);
            width: 80%;
            max-width: 600px;
            z-index: 2;
        }

        h1 {
            font-size: 2.4em;
            margin-bottom: 30px;
        }

        button {
            padding: 15px 30px;
            font-size: 18px;
            border: none;
            border-radius: 30px;
            cursor: pointer;
            margin: 10px;
            transition: 0.3s;
        }

        #yesBtn {
            background: #ff2e63;
            color: white;
        }

        #yesBtn:hover {
            transform: scale(1.1);
        }

        #noBtn {
            background: white;
            color: #ff2e63;
            position: absolute;
        }

        .popup {
            display: none;
            margin-top: 30px;
            animation: fadeIn 1s ease-in;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: scale(0.8); }
            to { opacity: 1; transform: scale(1); }
        }

        table {
            width: 100%;
            margin-top: 20px;
            border-collapse: collapse;
            background: rgba(255,255,255,0.2);
            border-radius: 10px;
            overflow: hidden;
        }

        th, td {
            padding: 15px;
            border: 1px solid rgba(255,255,255,0.3);
        }

        .love {
            margin-top: 30px;
            font-size: 2em;
            font-weight: bold;
        }
    </style>
</head>
<body>

<!-- Floating Hearts Container -->
<div id="hearts"></div>

<div class="container">
    <h1>Ananya 💖<br>Will you be my Valentine?</h1>

    <button id="yesBtn" onclick="acceptLove()">Yes 💕</button>
    <button id="noBtn">No 💔</button>

    <div class="popup" id="popup">
        <h2>💘 You have accepted to go on a date with me as my Valentine 💘</h2>

        <table>
            <tr>
                <th>Date</th>
                <th>Time</th>
                <th>Will Include</th>
            </tr>
            <tr>
                <td>Tonight</td>
                <td>All Day</td>
                <td>
                    Infinite kisses 💋<br>
                    2 hot ppl 😘<br>
                    Indefinite steamy moments 🔥<br>
                    Multiple hugs 🤗
                </td>
            </tr>
        </table>

        <div class="love">I LOVE YOU ❤️</div>
    </div>
</div>

<script>
    /* No button runs away */
    const noBtn = document.getElementById("noBtn");

    noBtn.addEventListener("mouseover", () => {
        const x = Math.random() * (window.innerWidth - noBtn.offsetWidth);
        const y = Math.random() * (window.innerHeight - noBtn.offsetHeight);
        noBtn.style.left = x + "px";
        noBtn.style.top = y + "px";
    });

    /* Accept Love */
    function acceptLove() {
        document.getElementById("popup").style.display = "block";
    }

    /* Floating Hearts Generator */
    const heartsContainer = document.getElementById("hearts");

    setInterval(() => {
        const heart = document.createElement("div");
        heart.classList.add("heart");
        heart.innerHTML = "❤️";
        heart.style.left = Math.random() * 100 + "vw";
        heart.style.fontSize = (15 + Math.random() * 20) + "px";
        heart.style.animationDuration = (4 + Math.random() * 3) + "s";
        heartsContainer.appendChild(heart);

        setTimeout(() => {
            heart.remove();
        }, 7000);
    }, 300);
</script>

</body>
</html>

