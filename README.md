<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SultanArtist | Live Portfolio</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;700&family=Syncopate:wght@400;700&display=swap" rel="stylesheet">
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        :root { --electric-blue: #2563eb; --pure-black: #000000; }
        body { background-color: var(--pure-black); color: white; font-family: 'Inter', sans-serif; overflow-x: hidden; }
        .heading-sync { font-family: 'Syncopate', sans-serif; text-transform: uppercase; font-style: italic; letter-spacing: 2px; }
        .glass { background: rgba(255, 255, 255, 0.02); backdrop-filter: blur(25px); border: 1px solid rgba(255, 255, 255, 0.1); }
        
        .slot-card { 
            aspect-ratio: 16/9; 
            border-radius: 1.2rem; 
            transition: all 0.5s cubic-bezier(0.2, 1, 0.3, 1); 
            position: relative; 
            overflow: hidden; 
            background: #0a0a0a; 
            border: 1px solid rgba(255, 255, 255, 0.05); 
        }
        .slot-card:hover { transform: scale(1.03); border-color: var(--electric-blue); z-index: 10; }
        
        #admin-controls { display: none; }
        .admin-visible #admin-controls { display: block; animation: fadeIn 0.5s ease; }
        
        .live-dot { width: 8px; height: 8px; background: #10b981; border-radius: 50%; display: inline-block; margin-right: 8px; box-shadow: 0 0 10px #10b981; animation: pulse 2s infinite; }
        @keyframes pulse { 0% { opacity: 1; } 50% { opacity: 0.3; } 100% { opacity: 1; } }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(-10px); } to { opacity: 1; transform: translateY(0); } }

        .loader { width: 20px; height: 20px; border: 2px solid white; border-top-color: transparent; border-radius: 50%; animation: spin 0.6s linear infinite; }
        @keyframes spin { to { transform: rotate(360deg); } }
        
        #intro-screen { transition: opacity 0.8s ease, visibility 0.8s; }
        .hidden-intro { opacity: 0; visibility: hidden; }
    </style>
</head>
<body>

    <!-- Intro -->
    <div id="intro-screen" class="fixed inset-0 z-[1000] bg-black flex items-center justify-center">
        <div class="text-center px-6">
            <h1 class="heading-sync text-2xl md:text-5xl mb-12">"Visuals that <span class="text-blue-600">Command</span> Attention."</h1>
            <button onclick="closeIntro()" class="glass px-12 py-5 rounded-full heading-sync text-sm tracking-widest hover:bg-blue-600 transition-all">Enter Vault</button>
        </div>
    </div>

    <!-- Nav -->
    <nav class="fixed top-0 left-0 right-0 z-50 p-4 md:p-6">
        <div class="max-w-6xl mx-auto flex justify-between items-center glass rounded-full px-6 py-3">
            <div class="heading-sync text-lg font-bold">SULTAN<span class="text-blue-600">ARTIST</span></div>
            <div class="flex items-center gap-4">
                <div class="hidden md:flex items-center glass px-4 py-1.5 rounded-full text-[10px] heading-sync">
                    <span class="live-dot"></span> Live Sync
                </div>
                <button id="admin-toggle" onclick="openAdmin()" class="w-10 h-10 flex items-center justify-center rounded-full glass hover:bg-blue-600 transition-all">
                    <i data-lucide="shield-check" class="w-5 h-5"></i>
                </button>
            </div>
        </div>
    </nav>

    <main class="pt-32 pb-24 px-4 max-w-7xl mx-auto">
        <!-- Header -->
        <div class="flex flex-col md:flex-row justify-between items-start md:items-end mb-12 gap-6">
            <div>
                <h2 class="heading-sync text-4xl md:text-6xl mb-4">The <span class="text-blue-600">Vault</span></h2>
                <div class="flex gap-4">
                    <button onclick="openAbout()" class="text-xs text-blue-500 font-bold uppercase tracking-widest hover:text-white transition-colors">About Creator</button>
                </div>
            </div>
            <div class="glass px-8 py-4 rounded-2xl border-l-4 border-blue-600">
                <span id="counter" class="text-2xl font-bold heading-sync">0 / 80</span>
            </div>
        </div>

        <!-- Admin Bunch Upload -->
        <div id="admin-controls" class="mb-12">
            <button onclick="triggerBulk()" class="w-full py-10 glass border-2 border-dashed border-blue-600/30 rounded-3xl flex flex-col items-center justify-center gap-3 hover:bg-blue-600/10 transition-all group">
                <i data-lucide="plus-circle" class="w-10 h-10 text-blue-600 group-hover:scale-110 transition-transform"></i>
                <span class="heading-sync text-sm">Bunch Upload</span>
                <span class="text-[10px] opacity-50 uppercase">Owner Only Access</span>
            </button>
        </div>

        <!-- Grid -->
        <div id="grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6"></div>
    </main>

    <!-- Admin Modal -->
    <div id="admin-modal" class="fixed inset-0 z-[110] bg-black/95 hidden flex items-center justify-center p-6">
        <div class="glass p-8 rounded-[2rem] w-full max-w-sm text-center">
            <h3 class="heading-sync mb-6">Security Key</h3>
            <input type="password" id="pass" class="w-full bg-white/5 border border-white/10 rounded-xl px-4 py-3 mb-6 text-center outline-none focus:border-blue-600">
            <div class="flex gap-2">
                <button onclick="this.parentElement.parentElement.parentElement.classList.add('hidden')" class="w-1/3 py-4 glass rounded-xl text-xs uppercase tracking-widest">Exit</button>
                <button onclick="login()" class="w-2/3 py-4 bg-blue-600 rounded-xl heading-sync text-sm">Login</button>
            </div>
        </div>
    </div>

    <!-- About Modal -->
    <div id="about-modal" class="fixed inset-0 z-[110] bg-black/98 hidden flex items-center justify-center p-6 backdrop-blur-xl">
        <div class="glass p-10 rounded-[2.5rem] w-full max-w-lg text-center relative border-blue-600/20 border-2">
            <button onclick="closeAbout()" class="absolute top-6 right-6 opacity-40 hover:opacity-100 transition-opacity">
                <i data-lucide="x" class="w-6 h-6"></i>
            </button>
            <div class="mb-8">
                <div class="w-20 h-20 bg-blue-600 rounded-2xl mx-auto flex items-center justify-center mb-6 rotate-3">
                    <i data-lucide="user" class="w-10 h-10 text-white"></i>
                </div>
                <h3 class="heading-sync text-3xl mb-2">Sultan <span class="text-blue-600">Artist</span></h3>
                <p class="text-gray-400 text-sm italic">Visual Architect & Strategy Lead</p>
            </div>
            
            <p class="text-gray-300 mb-10 leading-relaxed">
                Specializing in high-conversion YouTube thumbnails and visual branding. My work is engineered to stop the scroll and drive clicks.
            </p>

            <div class="grid grid-cols-1 gap-4 mb-6">
                <a href="https://www.instagram.com/ray_sultanyt?igsh=MWZva3U4MjlwdXZldg==" target="_blank" class="flex items-center justify-between glass p-4 rounded-xl hover:border-pink-500/50 transition-all group">
                    <div class="flex items-center gap-3">
                        <i data-lucide="instagram" class="text-pink-500"></i>
                        <span class="text-xs heading-sync">Instagram</span>
                    </div>
                    <i data-lucide="external-link" class="w-4 h-4 opacity-30 group-hover:opacity-100"></i>
                </a>
                <div class="flex items-center justify-between glass p-4 rounded-xl">
                    <div class="flex items-center gap-3">
                        <i data-lucide="message-square" class="text-indigo-400"></i>
                        <span class="text-xs heading-sync">Discord</span>
                    </div>
                    <span class="text-[10px] text-indigo-400 font-bold">sultanthumbnail</span>
                </div>
            </div>
            
            <button onclick="closeAbout()" class="text-[10px] heading-sync opacity-40 hover:opacity-100 transition-opacity">Back to Vault</button>
        </div>
    </div>

    <!-- Image Preview -->
    <div id="preview" class="fixed inset-0 z-[200] bg-black/98 hidden items-center justify-center p-4 cursor-zoom-out" onclick="this.classList.replace('flex','hidden')">
        <img id="preview-img" class="max-w-full max-h-full rounded-lg shadow-2xl transition-all duration-300">
    </div>

    <!-- Hidden Inputs -->
    <input type="file" id="single-up" class="hidden" accept="image/*">
    <input type="file" id="multi-up" class="hidden" accept="image/*" multiple>

    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, collection, doc, onSnapshot, setDoc } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        const firebaseConfig = JSON.parse(__firebase_config);
        const app = initializeApp(firebaseConfig);
        const auth = getAuth(app);
        const db = getFirestore(app);
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'sultan-artist-live-final-v2';

        let isAdmin = false;
        let data = {};
        let loadingSlots = new Set();

        onAuthStateChanged(auth, user => {
            if(user) {
                onSnapshot(collection(db, 'artifacts', appId, 'public', 'data', 'vault'), (snap) => {
                    data = {};
                    snap.forEach(d => data[d.id] = d.data());
                    render();
                }, (err) => console.log("DB sync paused..."));
            } else {
                signInAnonymously(auth);
            }
        });

        function render() {
            const container = document.getElementById('grid');
            if(!container) return;
            container.innerHTML = '';
            let count = 0;
            for(let i=1; i<=80; i++) {
                const id = `slot_${i}`;
                const item = data[id];
                if(item) count++;

                const card = document.createElement('div');
                card.className = 'slot-card group cursor-pointer';
                card.onclick = () => handleAction(id, item);

                if(loadingSlots.has(id)) {
                    card.innerHTML = `<div class="absolute inset-0 flex flex-col items-center justify-center bg-black/80 z-10"><div class="loader mb-2"></div><span class="text-[8px] heading-sync">Syncing</span></div>`;
                } else if(item) {
                    card.innerHTML = `<img src="${item.img}" class="w-full h-full object-cover"><div class="absolute inset-0 bg-blue-600/20 opacity-0 group-hover:opacity-100 flex items-center justify-center transition-all"><i data-lucide="${isAdmin?'refresh-cw':'maximize'}" class="text-white"></i></div>`;
                } else {
                    card.innerHTML = `<div class="w-full h-full flex flex-col items-center justify-center opacity-20 group-hover:opacity-100 group-hover:text-blue-500 transition-all"><span class="heading-sync text-xs">${i}</span><i data-lucide="${isAdmin?'plus':'lock'}" class="w-4 h-4 mt-2"></i></div>`;
                }
                container.appendChild(card);
            }
            document.getElementById('counter').innerText = `${count} / 80`;
            lucide.createIcons();
        }

        const compress = (file) => new Promise(res => {
            const r = new FileReader(); r.readAsDataURL(file);
            r.onload = e => {
                const img = new Image(); img.src = e.target.result;
                img.onload = () => {
                    const canvas = document.createElement('canvas'); const s = 1280/img.width;
                    canvas.width = 1280; canvas.height = img.height*s;
                    canvas.getContext('2d').drawImage(img, 0, 0, canvas.width, canvas.height);
                    res(canvas.toDataURL('image/jpeg', 0.8));
                };
            };
        });

        async function upload(file, id) {
            loadingSlots.add(id); render();
            try {
                const b64 = await compress(file);
                await setDoc(doc(db, 'artifacts', appId, 'public', 'data', 'vault', id), { img: b64, time: Date.now() });
            } catch (e) { console.error("Cloud full or disconnected."); }
            loadingSlots.delete(id); render();
        }

        window.handleAction = (id, item) => {
            if(isAdmin) {
                const input = document.getElementById('single-up');
                input.onchange = (e) => { if(e.target.files[0]) upload(e.target.files[0], id); };
                input.click();
            } else if(item) {
                document.getElementById('preview-img').src = item.img;
                document.getElementById('preview').classList.replace('hidden','flex');
            }
        };

        window.triggerBulk = () => document.getElementById('multi-up').click();
        document.getElementById('multi-up').onchange = async (e) => {
            const files = Array.from(e.target.files);
            let empty = []; for(let i=1; i<=80; i++) if(!data[`slot_${i}`]) empty.push(`slot_${i}`);
            for(let i=0; i < Math.min(files.length, empty.length); i++) {
                await upload(files[i], empty[i]);
            }
            e.target.value = '';
        };

        window.openAdmin = () => {
            if(isAdmin) { isAdmin=false; document.body.classList.remove('admin-visible'); render(); }
            else document.getElementById('admin-modal').classList.remove('hidden');
        };
        
        window.login = () => {
            if(document.getElementById('pass').value === 'kashaf1211') {
                isAdmin=true; document.body.classList.add('admin-visible');
                document.getElementById('admin-modal').classList.add('hidden');
                render();
            }
        };

        window.openAbout = () => document.getElementById('about-modal').classList.remove('hidden');
        window.closeAbout = () => document.getElementById('about-modal').classList.add('hidden');
        window.closeIntro = () => {
            const screen = document.getElementById('intro-screen');
            screen.classList.add('hidden-intro');
            setTimeout(() => screen.remove(), 800);
        };
        
        lucide.createIcons();
    </script>
</body>
</html>



This is a websire where i showcase my thumbnails
