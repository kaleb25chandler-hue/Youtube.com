<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<title>Hello</title>  
<style>  
    body {  
        margin: 0;  
        height: 100vh;  
        background: linear-gradient(135deg, #ff9a9e, #fad0c4);  
        display: flex;  
        align-items: center;  
        justify-content: center;  
        font-family: 'Arial', sans-serif;  
        overflow: hidden;  
    }  
  
    .card {  
        background: white;  
        padding: 30px 40px;  
        border-radius: 20px;  
        text-align: center;  
        box-shadow: 0 20px 40px rgba(0,0,0,0.2);  
        max-width: 320px;  
    }  
  
    h1 {  
        color: #ff4d6d;  
        margin-bottom: 10px;  
    }  
  
    p {  
        color: #444;  
        font-size: 18px;  
    }  
  
    .buttons {  
        margin-top: 20px;  
        position: relative;  
        height: 80px;  
    }  
  
    button {  
        padding: 12px 22px;  
        border: none;  
        border-radius: 30px;  
        font-size: 16px;  
        cursor: pointer;  
        position: absolute;  
        transition: 0.2s;  
    }  
  
    #yes {  
        background: #ff4d6d;  
        color: white;  
        left: 50%;  
        transform: translateX(-50%);  
    }  
  
    #no {  
        background: #ddd;  
        color: #555;  
        left: 10%;  
    }  
  
    .celebrate {  
        display: none;  
        font-size: 22px;  
        color: #ff4d6d;  
        margin-top: 15px;  
    }  
</style>  
</head>  
<body>  
  
<div class="card">  
    <h1>Hey you ❤️</h1>  
    <p>I was wondering…</p>  
    <p><strong>Will you be my Valentine?</strong></p>  
  
    <div class="buttons">  
        <button id="yes">Yes 💖</button>  
        <button id="no">No 🙄</button>  
    </div>  
  
    <div class="celebrate" id="celebrate">  
        Yay!! 💕🥰<br>  
        I can’t wait ❤️  
    </div>  
</div>  
  
<script>  
    const noBtn = document.getElementById("no");  
    const yesBtn = document.getElementById("yes");  
    const celebrate = document.getElementById("celebrate");  
  
    noBtn.addEventListener("mouseover", () => {  
        const x = Math.random() * 200 - 100;  
        const y = Math.random() * 60 - 30;  
        noBtn.style.transform = `translate(${x}px, ${y}px)`;  
    });  
  
    yesBtn.addEventListener("click", () => {  
        celebrate.style.display = "block";  
        yesBtn.style.display = "none";  
        noBtn.style.display = "none";  
    });  
</script>  
  
</body>  
</html>  
