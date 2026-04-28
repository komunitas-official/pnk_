<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PNK SYSTEM - OFFICIAL</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
    <style>
        :root {
            --neon-blue: #00f2ff;
            --neon-gold: #ffcc00;
            --dark-bg: #0a0a0a;
            --status-green: #00ff44;
        }

        body {
            background-color: var(--dark-bg);
            color: var(--neon-blue);
            font-family: 'Segoe UI', sans-serif;
            margin: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }

        #app { width: 100%; display: flex; justify-content: center; padding: 20px; }

        .page {
            display: none;
            width: 100%;
            max-width: 450px;
            animation: fadeIn 0.5s ease;
            text-align: center;
        }

        .active { display: block; }

        @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }

        .box {
            border: 2px solid var(--neon-blue);
            padding: 25px;
            background: rgba(0, 0, 0, 0.95);
            border-radius: 12px;
            box-shadow: 0 0 20px rgba(0, 242, 255, 0.2);
        }

        .clean-glow { 
            color: white !important; 
            text-shadow: 0 0 10px var(--neon-blue);
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        .owner-status {
            font-size: 0.7em;
            color: var(--status-green);
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 5px;
        }

        .dot { width: 8px; height: 8px; background: var(--status-green); border-radius: 50%; box-shadow: 0 0 10px var(--status-green); animation: pulse 1.5s infinite; }
        @keyframes pulse { 0% { opacity: 0.5; } 50% { opacity: 1; } 100% { opacity: 0.5; } }

        input, select, textarea {
            width: 100%;
            padding: 12px;
            margin: 8px 0;
            background: #111;
            border: 1px solid var(--neon-blue);
            color: white;
            border-radius: 5px;
            box-sizing: border-box;
            outline: none;
        }

        button {
            width: 100%;
            padding: 15px;
            margin-top: 10px;
            background: var(--neon-blue);
            color: #000;
            font-weight: bold;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            text-transform: uppercase;
        }

        /* MENU LINK OWNER & SALURAN */
        .btn-extra {
            display: block;
            text-decoration: none;
            background: transparent;
            border: 1px solid var(--neon-blue);
            color: var(--neon-blue);
            padding: 12px;
            margin: 10px 0;
            border-radius: 5px;
            font-size: 0.85em;
            transition: 0.3s;
        }

        .btn-extra:hover { background: var(--neon-blue); color: black; }

        .search-box {
            background: #1a1a1a;
            padding: 10px;
            margin-top: 15px;
            border-radius: 5px;
            border: 1px dashed var(--neon-blue);
        }

        .card-vip {
            background: linear-gradient(135deg, #000, #1a1a1a);
            border: 3px solid var(--neon-gold);
            color: var(--neon-gold);
            padding: 25px;
            border-radius: 15px;
            margin: 20px 0;
            text-align: left;
            box-shadow: 0 0 25px rgba(255, 204, 0, 0.3);
        }

        #member-list {
            max-height: 100px;
            overflow-y: auto;
            text-align: left;
            font-size: 0.8em;
            margin-top: 10px;
            color: #888;
        }
    </style>
</head>
<body>

<div id="app">
    <section id="login" class="page active">
        <div class="box">
            <h1 class="clean-glow">PNK SYSTEM</h1>
            <div class="owner-status"><div class="dot"></div> OWNER IS MONITORING</div>
            <input type="text" placeholder="Username">
            <input type="password" placeholder="Password">
            <button onclick="nav('menu')">ENTER SYSTEM</button>
        </div>
    </section>

    <section id="menu" class="page">
        <div class="box">
            <h2 class="clean-glow">DASHBOARD</h2>
            <button onclick="goIntro(1)">JOIN KOMUNITAS 1</button>
            <button onclick="goIntro(2)">JOIN KOMUNITAS 2</button>
            
            <a href="https://www.tiktok.com/@satriaofficial170?_r=1&_t=ZS-95XtmwCfUSG" target="_blank" class="btn-extra">TIKTOK OWNER</a>
            <a href="https://whatsapp.com/channel/0029VbCSJzPISTkPirtPBx1O" target="_blank" class="btn-extra">SALURAN WHATSAPP</a>

            <div class="search-box">
                <p style="font-size: 0.7em; margin: 0 0 5px 0;">VERIFIKASI ID ANGGOTA:</p>
                <input type="text" id="searchId" placeholder="Masukkan ID (Contoh: PNK-1234)" style="margin:0; padding: 8px;">
                <button onclick="checkID()" style="padding: 8px; margin-top: 5px; font-size: 0.7em;">CEK STATUS</button>
            </div>

            <div id="member-list">
                <p>DATABASE TERBARU:</p>
                <div id="display-members">Belum ada data...</div>
            </div>
        </div>
    </section>

    <section id="intro" class="page">
        <div class="box">
            <h2 class="clean-glow">REGISTRASI</h2>
            <input type="text" id="in-nama" placeholder="Nama Lengkap">
            <input type="number" id="in-umur" placeholder="Umur">
            <input type="text" id="in-tgl" placeholder="Tanggal Lahir">
            <select id="in-gender">
                <option value="Laki-laki">Laki-laki</option>
                <option value="Perempuan">Perempuan</option>
            </select>
            <input type="text" id="in-tiktok" placeholder="Username TikTok">
            <input type="text" id="in-asal" placeholder="Asal Daerah">
            <textarea id="in-alasan" placeholder="Alasan Join"></textarea>
            <button onclick="processKTA()">KONFIRMASI DATA</button>
        </div>
    </section>

    <section id="kta" class="page">
        <div class="box">
            <div id="card-area" class="card-vip">
                <h3 style="margin:0;">PNK ELITE MEMBER</h3>
                <hr border="1" color="#ffcc00">
                <p>NAMA: <span id="v-nama" style="color:white;"></span></p>
                <p>STATUS: <span style="color:white;">VERIFIED</span></p>
                <p>MEMBER ID: <span id="v-id" style="color:white;"></span></p>
            </div>
            <button onclick="downloadKTA()" style="background:var(--neon-gold)">SAVE KTA (PNG)</button>
            <button onclick="autoRedirect()">MASUK KE GRUP</button>
        </div>
    </section>
</div>

<script>
    let activeKom = 0;
    let database = JSON.parse(localStorage.getItem('pnk_data')) || [];

    function nav(id) {
        document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
        document.getElementById(id).classList.add('active');
        renderDB();
    }

    function goIntro(k) { activeKom = k; nav('intro'); }

    function processKTA() {
        const n = document.getElementById('in-nama').value;
        if(!n) return alert("Nama wajib diisi!");
        
        const idBaru = "PNK-" + Math.floor(1000 + Math.random() * 9000);
        database.push({ nama: n, id: idBaru, k: activeKom });
        localStorage.setItem('pnk_data', JSON.stringify(database));

        document.getElementById('v-nama').innerText = n;
        document.getElementById('v-id').innerText = idBaru;
        nav('kta');
    }

    function renderDB() {
        const div = document.getElementById('display-members');
        if(database.length === 0) return;
        div.innerHTML = database.slice(-5).map(m => `<div>> ${m.nama} (K${m.k})</div>`).join('');
    }

    function checkID() {
        const search = document.getElementById('searchId').value.toUpperCase();
        const found = database.find(m => m.id === search);
        if(found) {
            alert("SISTEM: Anggota Ditemukan!\nNama: " + found.nama + "\nStatus: Aktif di K" + found.k);
        } else {
            alert("SISTEM: ID Tidak Terdaftar atau Ilegal!");
        }
    }

    function downloadKTA() {
        html2canvas(document.getElementById('card-area')).then(canvas => {
            const a = document.createElement('a');
            a.download = 'KTA-PNK.png';
            a.href = canvas.toDataURL();
            a.click();
        });
    }

    function autoRedirect() {
        // Redirect otomatis ke link komunitas agar muncul tulisan "bergabung dari komunitas"
        const link1 = "https://chat.whatsapp.com/KJQGOzP9OazAF3MbyUFx65";
        const link2 = "https://chat.whatsapp.com/L0tUvAFxcw75l6oasLUjHL";
        window.location.replace(activeKom === 1 ? link1 : link2);
    }
</script>
</body>
</html>
