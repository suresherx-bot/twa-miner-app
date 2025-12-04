# twa-miner-app
The World Asset  Miner Telegram  Mini App
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>The World Asset Miner</title>

    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;700;900&family=Lato:wght@300;400;700&display=swap" rel="stylesheet">

    <style>
        :root {
            --void: #020204;
            --silver: #e0e0e0;
            --core: #ffffff; 
            --glow: rgba(255, 255, 255, 0.4);
            --alert: #ff3333;
        }

        * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }

        body {
            margin: 0;
            background-color: var(--void);
            color: var(--silver);
            font-family: 'Lato', sans-serif;
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            overflow: hidden;
            user-select: none;
        }

        .nebula {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: radial-gradient(circle at 50% 120%, rgba(255,255,255,0.05) 0%, transparent 60%);
            z-index: 0; pointer-events: none;
        }

        /* LOADING */
        .loading-overlay {
            position: absolute; top: 0; left: 0; right: 0; bottom: 0;
            background: var(--void);
            z-index: 100;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            transition: opacity 0.5s;
        }
        .loading-text {
            color: #777; font-size: 14px; letter-spacing: 2px; animation: pulse 1.5s infinite;
        }
        @keyframes pulse { 0% { opacity: 0.5; } 50% { opacity: 1; } 100% { opacity: 0.5; } }
        
        .main-content {
            flex-grow: 1; display: none; flex-direction: column; justify-content: space-between;
        }
        .main-content.ready { display: flex; }

        /* HEADER */
        .header { z-index: 10; padding: 50px 20px 20px 20px; text-align: center; position: relative; }
        
        .user-id-badge, .wallet-badge {
            font-size: 9px; font-weight: 700; letter-spacing: 2px;
            color: #555; text-transform: uppercase;
            border: 1px solid rgba(255,255,255,0.05); padding: 6px 12px; border-radius: 20px;
            position: absolute; top: 20px; transition: all 0.3s;
            background: rgba(0,0,0,0.5); backdrop-filter: blur(5px);
        }

        .wallet-badge { left: 20px; cursor: pointer; }
        .wallet-badge:hover { border-color: var(--core); color: var(--core); box-shadow: 0 0 10px var(--glow); }
        .user-id-badge { right: 20px; cursor: default; }
        
        .app-name { font-family: 'Cinzel', serif; font-size: 11px; letter-spacing: 4px; color: #555; text-transform: uppercase; margin-bottom: 5px; }
        .level-display { font-family: 'Cinzel', serif; font-size: 18px; color: var(--core); text-shadow: 0 0 20px var(--glow); letter-spacing: 2px; font-weight: 700; }
        .brand-subtitle { font-family: 'Lato', sans-serif; font-size: 9px; color: #444; letter-spacing: 3px; text-transform: uppercase; margin-top: 8px; font-weight: 700; }

        /* COSMOS ANIMATION */
        .cosmos { flex-grow: 1; position: relative; display: flex; justify-content: center; align-items: center; z-index: 1; }
        .stargate { position: relative; width: 280px; height: 280px; border-radius: 50%; display: flex; justify-content: center; align-items: center; transition: transform 0.3s; }
        
        .orbit { position: absolute; border-radius: 50%; border: 1px solid transparent; border-top: 1px solid var(--core); box-shadow: 0 0 20px var(--glow); opacity: 0.6; }
        .o1 { width: 100%; height: 100%; animation: spin 60s linear infinite; }
        .o2 { width: 85%; height: 85%; animation: spin 60s linear infinite reverse; border-top: none; border-left: 1px solid var(--core); }
        .o3 { width: 70%; height: 70%; animation: spin 30s linear infinite; border-top: none; border-bottom: 2px solid var(--core); opacity: 0.3; }

        .void-core {
            width: 120px; height: 120px; border-radius: 50%; background: #000;
            box-shadow: inset 0 0 30px var(--glow), 0 0 50px rgba(0,0,0,1);
            position: relative; z-index: 2; display: flex; justify-content: center; align-items: center;
        }
        .singularity { width: 4px; height: 4px; background: #fff; border-radius: 50%; box-shadow: 0 0 20px #fff; transition: all 0.5s; }

        .idle .void-core { transform: scale(1); }
        .mining .orbit { border-width: 2px; opacity: 1; filter: drop-shadow(0 0 10px var(--core)); animation-duration: 5s; }
        .mining .void-core { animation: breathe 2s infinite alternate; box-shadow: inset 0 0 50px var(--core); }
        .mining .singularity { width: 40px; height: 40px; opacity: 0.2; }
        .claim .void-core { background: var(--core); box-shadow: 0 0 100px var(--core); }
        .claim .orbit { border-color: transparent; }

        @keyframes spin { 100% { transform: rotate(360deg); } }
        @keyframes breathe { 0% { transform: scale(0.95); } 100% { transform: scale(1.05); } }

        /* DASHBOARD */
        .dashboard { z-index: 10; padding: 30px 30px 40px 30px; background: linear-gradient(0deg, #050505 0%, transparent 100%); }

        .wallet-area { text-align: center; margin-bottom: 30px; }
        .wallet-val { font-family: 'Cinzel', serif; font-size: 56px; color: #fff; text-shadow: 0 0 20px rgba(0,0,0,0.8); letter-spacing: -1px; }
        .wallet-sub { font-size: 10px; letter-spacing: 4px; text-transform: uppercase; color: #666; margin-top: 5px; }

        .live-counter-box {
            background: rgba(255,255,255,0.03); border: 1px solid rgba(255,255,255,0.05);
            padding: 15px; border-radius: 10px; text-align: center; margin-bottom: 25px; display: none; 
        }
        .live-label { font-size: 9px; text-transform: uppercase; color: var(--core); letter-spacing: 2px; margin-bottom: 5px; }
        .live-val { font-family: 'Lato', monospace; font-size: 14px; font-weight: 400; color: #888; } 
        .timer-display { font-size: 11px; color: #555; margin-top: 5px; letter-spacing: 1px; font-family: monospace; }

        .prime-btn {
            width: 100%; padding: 24px; background: transparent;
            border: 1px solid rgba(255,255,255,0.1); color: #fff;
            font-family: 'Cinzel', serif; font-size: 16px; letter-spacing: 3px;
            cursor: pointer; transition: all 0.4s; text-transform: uppercase;
        }
        .prime-btn:hover { border-color: var(--core); box-shadow: 0 0 30px var(--glow); letter-spacing: 5px; }
        .prime-btn.mining { border-color: var(--core); color: var(--core); cursor: default; letter-spacing: 3px; }
        .prime-btn.claim { background: var(--core); color: #000; font-weight: 700; animation: shimmer 2s infinite; }
        @keyframes shimmer { 0% { opacity: 0.8; } 50% { opacity: 1; } 100% { opacity: 0.8; } }

        /* TOAST NOTIFICATION */
        .toast {
            position: fixed; bottom: 30px; left: 50%; transform: translateX(-50%);
            background: rgba(20, 20, 20, 0.95); border: 1px solid #333;
            color: #fff; padding: 10px 20px; border-radius: 30px; font-size: 12px;
            z-index: 200; opacity: 0; pointer-events: none; transition: opacity 0.3s;
            text-transform: uppercase; letter-spacing: 1px; width: max-content;
        }
        .toast.show { opacity: 1; }

    </style>
</head>
<body>

    <div class="nebula"></div>
    <div id="toast" class="toast">Notification</div>

    <div id="loadingOverlay" class="loading-overlay">
        <div class="loading-text">INITIALIZING PROTOCOL...</div>
    </div>

    <div id="app-container" class="main-content">
        <div class="header">
            <div class="wallet-badge" id="walletBtn">Connect Wallet</div>
            <div class="user-id-badge" id="userIdBadge">ID: ...</div>
            
            <div class="app-name">Sovereign Protocol</div>
            <div class="level-display" id="lvlTxt">Tier I // Starlight</div>
            <div class="brand-subtitle">The World Asset</div>
        </div>

        <div class="cosmos">
            <div class="stargate idle" id="gate">
                <div class="orbit o1"></div>
                <div class="orbit o2"></div>
                <div class="orbit o3"></div>
                <div class="void-core">
                    <div class="singularity"></div>
                </div>
            </div>
        </div>

        <div class="dashboard">
            <div class="wallet-area">
                <div class="wallet-val" id="balTxt">0.0</div>
                <div class="wallet-sub">Wallet Balance</div>
            </div>

            <div class="live-counter-box" id="liveBox">
                <div class="live-label">Mining Session</div>
                <div class="live-val" id="liveTxt">+ 0.00000 TWA</div>
                <div class="timer-display" id="timerTxt">06:00:00</div>
            </div>

            <button class="prime-btn" id="mainBtn" style="display:none;">Ignite Core (6H)</button>
        </div>
    </div>

    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, setDoc, onSnapshot, updateDoc, serverTimestamp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // =========================================================
        // 1. CONFIGURATION (REPLACE WITH YOUR KEYS)
        // =========================================================
        const firebaseConfig = {
            apiKey: "YOUR_API_KEY_HERE",
            authDomain: "YOUR_PROJECT.firebaseapp.com",
            projectId: "YOUR_PROJECT_ID",
            storageBucket: "YOUR_PROJECT.appspot.com",
            messagingSenderId: "123456789",
            appId: "1:123456789:web:abcdef"
        };
        
        const APP_NAMESPACE = "sovereign_v1"; // Used in Firestore path
        const CYCLE_SECONDS = 21600; // 6 Hours
        const REWARD_TOTAL = 6.0;    // 6 TWA

        // =========================================================
        // 2. STATE & UI REFS
        // =========================================================
        let db, auth;
        let currentUserId = null;
        let storedBalance = 0;
        let endTime = 0;
        let ticker = null;
        let walletAddress = null;

        const ui = {
            app: document.getElementById('app-container'),
            bal: document.getElementById('balTxt'),
            lvl: document.getElementById('lvlTxt'),
            gate: document.getElementById('gate'),
            userIdBadge: document.getElementById('userIdBadge'),
            liveBox: document.getElementById('liveBox'),
            liveTxt: document.getElementById('liveTxt'),
            timer: document.getElementById('timerTxt'),
            mainBtn: document.getElementById('mainBtn'),
            walletBtn: document.getElementById('walletBtn'),
            loading: document.getElementById('loadingOverlay'),
            toast: document.getElementById('toast'),
            root: document.documentElement
        };

        // =========================================================
        // 3. CORE FUNCTIONS
        // =========================================================
        
        function showToast(msg) {
            ui.toast.innerText = msg;
            ui.toast.classList.add('show');
            setTimeout(() => ui.toast.classList.remove('show'), 3000);
        }

        // Mock Wallet Connection
        ui.walletBtn.onclick = () => {
            if(walletAddress) {
                showToast("Wallet already connected");
            } else {
                walletAddress = "0x" + Math.random().toString(16).substr(2, 4) + "..." + Math.random().toString(16).substr(2, 4);
                ui.walletBtn.innerText = walletAddress;
                ui.walletBtn.style.borderColor = "var(--core)";
                showToast("Wallet Connected");
            }
        };

        function getUserDocRef(userId) {
            return doc(db, 'artifacts', APP_NAMESPACE, 'users', userId);
        }

        // Generates an ID if one doesn't exist
        async function createInitialProfile(userId) {
            const displayId = String(Math.floor(10000000 + Math.random() * 90000000));
            const initialData = {
                balance: 0,
                endTime: 0,
                displayId: displayId,
                createdAt: serverTimestamp()
            };
            try {
                await setDoc(getUserDocRef(userId), initialData);
                console.log("Profile created");
            } catch (e) {
                console.error("Profile creation error", e);
            }
        }

        // Handles real-time data from Firestore
        function updateUIFromSnapshot(docSnapshot) {
            // Hide loading
            ui.loading.style.opacity = '0';
            setTimeout(() => { ui.loading.style.display = 'none'; ui.app.classList.add('ready'); }, 500);

            if (docSnapshot.exists()) {
                const data = docSnapshot.data();
                storedBalance = parseFloat(data.balance) || 0;
                endTime = data.endTime || 0;
                
                ui.userIdBadge.innerText = `ID: ${data.displayId || 'UNKNOWN'}`;
                ui.mainBtn.style.display = 'block';

                updateTheme();
                checkState();
            } else {
                createInitialProfile(currentUserId);
            }
        }

        async function init() {
            try {
                // Initialize Firebase
                const app = initializeApp(firebaseConfig);
                db = getFirestore(app);
                auth = getAuth(app);

                // Auth Listener
                onAuthStateChanged(auth, (user) => {
                    if (user) {
                        currentUserId = user.uid;
                        onSnapshot(getUserDocRef(currentUserId), updateUIFromSnapshot);
                    } else {
                        signInAnonymously(auth).catch(e => console.error(e));
                    }
                });
            } catch (e) {
                console.error("Setup Error:", e);
                ui.loading.innerHTML = `<div class="loading-text" style="color:#ff3333">CONFIG MISSING</div>`;
            }
        }

        // =========================================================
        // 4. GAME LOOP & LOGIC
        // =========================================================

        function formatFloor(num) { return (Math.floor(num * 10) / 10).toFixed(1); }
        function formatTime(s) {
            let h = Math.floor(s / 3600).toString().padStart(2,'0');
            let m = Math.floor((s % 3600) / 60).toString().padStart(2,'0');
            let s_ = Math.floor(s % 60).toString().padStart(2,'0');
            return `${h}:${m}:${s_}`;
        }

        function checkState() {
            if (!currentUserId) return;
            if (ticker) clearInterval(ticker);

            const now = Date.now();
            
            if (endTime === 0) {
                // STATE: IDLE
                setUIState("idle");
                ui.bal.innerText = formatFloor(storedBalance);
            } else if (now < endTime) {
                // STATE: MINING
                setUIState("mining");
                ticker = setInterval(tick, 100);
                tick();
            } else {
                // STATE: CLAIM
                setUIState("claim");
                ui.bal.innerText = formatFloor(storedBalance + REWARD_TOTAL); // Visual preview
                ui.liveTxt.innerText = "Cycle Complete";
            }
        }

        function tick() {
            const now = Date.now();
            const left = (endTime - now) / 1000;
            
            if (left <= 0) {
                checkState();
            } else {
                const elapsed = CYCLE_SECONDS - left;
                const earned = (elapsed / CYCLE_SECONDS) * REWARD_TOTAL;
                ui.liveTxt.innerText = `+ ${earned.toFixed(5)} TWA`;
                ui.timer.innerText = formatTime(Math.ceil(left));
                
                // Visual only - actual balance is storedBalance
                ui.bal.innerText = formatFloor(storedBalance + earned);
            }
        }

        function setUIState(state) {
            ui.gate.className = `stargate ${state}`;
            
            if (state === "idle") {
                ui.mainBtn.className = "prime-btn";
                ui.mainBtn.innerText = "Ignite Core (6H)";
                ui.mainBtn.onclick = startMining;
                ui.liveBox.style.display = "none";
            } else if (state === "mining") {
                ui.mainBtn.className = "prime-btn mining";
                ui.mainBtn.innerText = "Protocol Active";
                ui.mainBtn.onclick = null;
                ui.liveBox.style.display = "block";
            } else if (state === "claim") {
                ui.mainBtn.className = "prime-btn claim";
                ui.mainBtn.innerText = `Harvest ${REWARD_TOTAL.toFixed(1)} TWA`;
                ui.mainBtn.onclick = claimReward;
                ui.liveBox.style.display = "block";
            }
        }

        // =========================================================
        // 5. ACTIONS (DB WRITES)
        // =========================================================

        async function startMining() {
            if (!currentUserId) return;
            
            // Server-side timestamp would be safer here (Cloud Functions)
            // But for frontend-only, we calculate locally:
            const newEnd = Date.now() + (CYCLE_SECONDS * 1000);
            
            ui.mainBtn.innerText = "Igniting...";
            try {
                await updateDoc(getUserDocRef(currentUserId), { endTime: newEnd });
                // Listener will handle UI update
            } catch (e) {
                console.error(e);
                showToast("Network Error");
            }
        }

        async function claimReward() {
            if (!currentUserId) return;

            // CRITICAL: In production, this calculation should happen via 
            // a Cloud Function or enforced via Security Rules to prevent cheating.
            const newBal = storedBalance + REWARD_TOTAL;

            ui.mainBtn.innerText = "Harvesting...";
            try {
                await updateDoc(getUserDocRef(currentUserId), {
                    balance: newBal,
                    endTime: 0
                });
                showToast(`Harvested ${REWARD_TOTAL} TWA`);
                // Listener will handle UI update
            } catch (e) {
                console.error(e);
                showToast("Claim Failed");
            }
        }

        function updateTheme() {
            let color = '#ffffff'; 
            let glow = 'rgba(255, 255, 255, 0.3)';
            let title = "Tier I // Starlight";

            if (storedBalance >= 50) { color = '#ff3333'; glow = 'rgba(255, 51, 51, 0.4)'; title = "Tier II // Red Giant"; }
            if (storedBalance >= 500) { color = '#ffcc00'; glow = 'rgba(255, 204, 0, 0.5)'; title = "Tier III // Supernova"; }

            ui.root.style.setProperty('--core', color);
            ui.root.style.setProperty('--glow', glow);
            ui.lvl.innerText = title;
        }

        // Start
        init();

    </script>
</body>
</html>
