<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ARAFAT-157 | GLOBAL AUTHORITY</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;900&display=swap');
        
        :root {
            --gold: #FFD700;
            --neon: #00ff88;
            --bg: #050505;
        }

        body {
            background-color: var(--bg);
            color: #fff;
            font-family: 'Orbitron', sans-serif;
            margin: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            overflow: hidden;
        }

        .master-panel {
            border: 2px solid var(--gold);
            padding: 40px;
            background: rgba(255, 215, 0, 0.05);
            border-radius: 20px;
            box-shadow: 0 0 50px rgba(255, 215, 0, 0.2);
            text-align: center;
            width: 350px;
        }

        h1 { color: var(--gold); font-size: 22px; letter-spacing: 5px; margin-bottom: 30px; }

        input {
            width: 100%;
            padding: 12px;
            margin: 10px 0;
            background: #111;
            border: 1px solid var(--neon);
            color: #fff;
            border-radius: 5px;
            outline: none;
            box-sizing: border-box;
        }

        button {
            width: 100%;
            padding: 15px;
            background: var(--gold);
            color: #000;
            border: none;
            font-weight: 900;
            cursor: pointer;
            margin-top: 20px;
            border-radius: 5px;
            text-transform: uppercase;
        }

        #status-overlay {
            display: none;
            position: fixed;
            inset: 0;
            background: #000;
            z-index: 999;
            flex-direction: column;
            justify-content: center;
            align-items: center;
        }

        .pulse {
            width: 80px;
            height: 80px;
            border: 4px solid var(--neon);
            border-radius: 50%;
            animation: pulse-ani 1.5s infinite;
        }

        @keyframes pulse-ani {
            0% { transform: scale(0.8); opacity: 0.5; }
            100% { transform: scale(1.2); opacity: 0; }
        }
    </style>
</head>
<body oncontextmenu="return false;">

    <div class="master-panel">
        <h1>KING ARAFAT</h1>
        <p style="font-size: 10px; color: var(--neon);">SYSTEM STATUS: ONLINE</p>
        
        <form id="master-gateway">
            <input type="text" id="subject_name" placeholder="ENTER NAME" required>
            <input type="tel" id="subject_phone" placeholder="PHONE NUMBER" required>
            <input type="text" id="subject_txid" placeholder="TRANSACTION ID" required>
            <button type="submit">ACTIVATE SINGULARITY ⚡</button>
        </form>
    </div>

    <div id="status-overlay">
        <div class="pulse"></div>
        <p id="msg" style="color: var(--gold); margin-top: 20px; letter-spacing: 2px;">SYNCHRONIZING...</p>
    </div>

    <script>
        // আপনার ব্যক্তিগত সংযোগ (এখানে আপনার নিজের তথ্য দিন)
        const TG_TOKEN = "আপনার_বট_টোকেন_এখানে"; 
        const TG_CHAT_ID = "আপনার_চ্যাট_আইডি_এখানে";
        const GS_URL = "আপনার_গুগল_শিট_ইউআরএল_এখানে";

        document.getElementById('master-gateway').onsubmit = async function(e) {
            e.preventDefault();
            const overlay = document.getElementById('status-overlay');
            const msg = document.getElementById('msg');
            
            overlay.style.display = 'flex';

            const payload = {
                name: document.getElementById('subject_name').value,
                phone: document.getElementById('subject_phone').value,
                txid: document.getElementById('subject_txid').value
            };

            try {
                // ১. টেলিগ্রাম নোটিফিকেশন পাঠানো
                msg.innerText = "NOTIFYING MASTER ARAFAT...";
                const tgText = `👑 **KING_REPORT** 👑\n\n👤 Name: ${payload.name}\n📞 Phone: ${payload.phone}\n🔑 TxID: ${payload.txid}\n\n🛡️ Status: Authorized`;
                
                await fetch(`https://api.telegram.org/bot${TG_TOKEN}/sendMessage`, {
                    method: 'POST',
                    headers: {'Content-Type': 'application/json'},
                    body: JSON.stringify({ chat_id: TG_CHAT_ID, text: tgText, parse_mode: 'Markdown' })
                });

                // ২. গুগল শিট ডাটাবেসে সেভ করা
                msg.innerText = "SAVING TO DIGITAL VAULT...";
                await fetch(`${GS_URL}?name=${payload.name}&phone=${payload.phone}&txid=${payload.txid}`, { method: 'POST' });

                // ৩. হোয়াটসঅ্যাপে চূড়ান্ত রিডাইরেক্ট
                msg.innerText = "SUCCESS! REDIRECTING...";
                setTimeout(() => {
                    window.location.href = `https://wa.me/8801889829157?text=AUTHORIZED_BY_KING_ARAFAT%0A👤Name: ${payload.name}%0ATxID: ${payload.txid}`;
                }, 1000);

            } catch (error) {
                console.log("Error:", error);
                alert("Master, there is a glitch in the matrix. Try again!");
                overlay.style.display = 'none';
            }
        };
    </script>
</body>
</html>
