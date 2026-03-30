<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title id="pageTitle">Premium Secure Grid - User</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-4445585715665594" crossorigin="anonymous"></script>

    <style>
        :root {
            --premium-gold: linear-gradient(45deg, #f59e0b, #fbbf24);
            --bg-dark: #020617;
            --card-bg: #1e293b;
            --text-gold: #fbbf24;
        }

        body { 
            font-family: 'Inter', sans-serif; 
            background: var(--bg-dark); 
            color: white;
            margin: 0; padding: 10px;
            display: flex; flex-direction: column; justify-content: center; align-items: center; min-height: 100vh;
        }

        .card { 
            background: var(--card-bg); 
            padding: 20px; border-radius: 20px; 
            width: 100%; max-width: 500px; 
            box-shadow: 0 10px 30px rgba(0,0,0,0.5);
            border: 1px solid #334155;
            box-sizing: border-box;
        }

        /* Ad Container Styling */
        .ad-container {
            margin-top: 20px;
            width: 100%;
            max-width: 450px;
            text-align: center;
            overflow: hidden;
        }

        .btn-premium { 
            background: var(--premium-gold); 
            color: #000; font-weight: 800; border: none;
            padding: 14px; border-radius: 12px; width: 100%;
            cursor: pointer; text-transform: uppercase; letter-spacing: 1px;
            transition: 0.3s; margin-top: 10px;
        }
        .btn-premium:hover { transform: scale(1.02); box-shadow: 0 0 15px rgba(245, 158, 11, 0.4); }

        .get-key-link {
            display: block; text-align: center; margin-top: 15px;
            color: #fbbf24; text-decoration: none; font-size: 13px; font-weight: bold;
        }

        .stats { background: #334155; padding: 10px; border-radius: 10px; display: flex; justify-content: space-between; font-size: 12px; margin-bottom: 10px;}
        
        input { 
            width: 100%; padding: 12px; margin: 5px 0; border-radius: 8px; 
            border: 1px solid #475569; background: #0f172a; color: white; box-sizing: border-box;
        }

        .hidden { display: none; }
        .chip { background: #475569; padding: 4px 8px; border-radius: 10px; font-size: 10px; cursor: pointer; margin-right: 5px; display: inline-block; margin-top: 5px;}
        
        #loginMsg { font-size: 11px; text-align: center; margin-top: 5px; color: #94a3b8; }
    </style>
</head>
<body>

    <div id="loginPage" class="card">
        <h2 style="text-align:center; color:var(--text-gold)">FF Custom Giveaway 🤑</h2>
        <p id="loginMsg">Password expires in 30s after generation!</p>
        <input type="password" id="passInput" placeholder="Enter Password">
        <button id="loginBtn" class="btn-premium" onclick="login()">LOGIN</button>
        <a id="tgLink" class="get-key-link" href="#" target="_blank">GET PASSWORD</a>
    </div>

    <div id="dashboard" class="card hidden">
         <h2 style="text-align:center; color:var(--text-gold)">FF Custom Giveaway 🤑🤑</h2>
        
        <div class="stats">
            <span>USER: <b id="myUID" style="color:var(--text-gold)"></b></span>
            <span>LIMIT: <b id="sentCount">0</b>/<b id="maxLimitText">0</b></span>
        </div>

        <div style="margin-top: 15px; font-size: 13px; color: #94a3b8;">
           👇 Custom Owner Suggestions:
           <div id="uidSuggestions" style="margin-bottom: 10px;"></div>
        </div>

        <input type="text" id="targetUID" placeholder="Enter Custom Owner Username">
        <input type="text" id="msgText" placeholder="Enter Your Free Fire UID">
        <button class="btn-premium" onclick="sendMessage()">SEND FF UID TO CUSTOM OWNER</button>
    </div>

    <div class="ad-container">
        <ins class="adsbygoogle"
             style="display:inline-block;width:100%;height:250px"
             data-ad-client="ca-pub-4445585715665594"
             data-ad-slot="3568901497"></ins>
        <script>
             (adsbygoogle = window.adsbygoogle || []).push({});
        </script>
    </div>

    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/10.7.1/firebase-app.js";
        import { getDatabase, ref, push, onValue, serverTimestamp, get, remove } from "https://www.gstatic.com/firebasejs/10.7.1/firebase-database.js";

        const firebaseConfig = {
            apiKey: "AIzaSyDnM9ry5JreqjRXqQVUSiaBzudXuaAF-QI",
            databaseURL: "https://send-message-b178e-default-rtdb.asia-southeast1.firebasedatabase.app",
        };

        const app = initializeApp(firebaseConfig);
        const db = getDatabase(app);
        let settings = {};
        let sessionSent = 0;

        if(!localStorage.getItem("permanentUID")) {
            localStorage.setItem("permanentUID", "USER" + Math.floor(100000 + Math.random() * 900000));
        }
        const MY_ID = localStorage.getItem("permanentUID");

        onValue(ref(db, 'settings'), (snap) => {
            settings = snap.val() || {};
            document.getElementById('maxLimitText').innerText = settings.maxMsgs || 0;
            document.getElementById('tgLink').href = settings.tgLink || "#";
            
            const lastGlobalLogout = settings.logoutTrigger || 0;
            const myLoginTime = localStorage.getItem("loginTime") || 0;
            if(localStorage.getItem("isLoggedIn") === "true" && lastGlobalLogout > myLoginTime) {
                userLogout("Session Expired by Admin!");
            }

            const suggestDiv = document.getElementById('uidSuggestions');
            suggestDiv.innerHTML = "";
            if(settings.uidSuggests) {
                settings.uidSuggests.split(',').forEach(uid => {
                    const span = document.createElement('span');
                    span.className = "chip";
                    span.innerText = uid.trim();
                    span.onclick = () => document.getElementById('targetUID').value = uid.trim();
                    suggestDiv.appendChild(span);
                });
            }
        });

        window.login = async function() {
            const userInput = document.getElementById('passInput').value.trim();
            const loginBtn = document.getElementById('loginBtn');

            if(!userInput) return alert("Enter Password!");

            loginBtn.innerText = "VERIFYING...";
            loginBtn.disabled = true;

            try {
                const snapshot = await get(ref(db, 'allPasswords'));
                const allPasswords = snapshot.val();
                let isValid = false;
                let passwordKey = null;

                if (allPasswords) {
                    for (let key in allPasswords) {
                        if (allPasswords[key].code === userInput) {
                            isValid = true;
                            passwordKey = key;
                            break;
                        }
                    }
                }

                if (isValid) {
                    await remove(ref(db, `allPasswords/${passwordKey}`));
                    localStorage.setItem("isLoggedIn", "true");
                    localStorage.setItem("loginTime", Date.now());
                    location.reload();
                } else {
                    alert("Incorrect, Expired or Already Used Password!");
                    loginBtn.innerText = "LOGIN";
                    loginBtn.disabled = false;
                }
            } catch (error) {
                alert("Login Error: " + error.message);
                loginBtn.disabled = false;
            }
        };

        window.sendMessage = function() {
            const target = document.getElementById('targetUID').value.trim();
            const text = document.getElementById('msgText').value.trim();
            
            if(!/^\d{5,15}$/.test(text)) { alert("Enter valid FF UID!"); return; }
            if(sessionSent >= settings.maxMsgs) { alert("Daily Limit Reached!"); return; }

            if(target && text) {
                push(ref(db, 'chats'), {
                    sender: MY_ID,
                    receiver: target,
                    message: text,
                    timestamp: serverTimestamp()
                }).then(() => {
                    sessionSent++;
                    document.getElementById('sentCount').innerText = sessionSent;
                    document.getElementById('msgText').value = "";
                    alert("UID Sent Successfully!");
                });
            }
        };

        if(localStorage.getItem("isLoggedIn") === "true") {
            document.getElementById('loginPage').classList.add('hidden');
            document.getElementById('dashboard').classList.remove('hidden');
            document.getElementById('myUID').innerText = MY_ID;
        }
    </script>
</body>
</html>
