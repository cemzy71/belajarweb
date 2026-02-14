<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ruang Kenangan Cinta - Hadiah Valentine Khusus</title>
    <style>
        body {
            font-family: 'Poppins', sans-serif; /* Tipografi modern, nyaman */
            margin: 0;
            padding: 0;
            background: linear-gradient(to bottom, #FFFDD0, #FFB6C1); /* Krem ke pink pastel */
            color: #800020; /* Merah marun */
            overflow-x: hidden;
        }
        .container {
            max-width: 800px;
            margin: 0 auto;
            padding: 20px;
        }
        .section {
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            opacity: 0;
            transform: translateY(50px);
            transition: opacity 1s ease, transform 1s ease;
        }
        .section.visible {
            opacity: 1;
            transform: translateY(0);
        }
        h1, h2 {
            font-weight: 300;
            margin-bottom: 20px;
        }
        p {
            font-size: 18px;
            line-height: 1.6;
            max-width: 600px;
        }
        .heart {
            font-size: 50px;
            color: #FFB6C1;
            animation: pulse 2s infinite;
        }
        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.1); }
        }
        .moment {
            background: rgba(255, 255, 255, 0.8);
            border-radius: 10px;
            padding: 20px;
            margin: 10px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
            transition: transform 0.3s ease;
        }
        .moment:hover {
            transform: scale(1.05);
        }
        .surprise {
            display: none;
            background: #800020;
            color: #FFFDD0;
            padding: 40px;
            border-radius: 20px;
            margin-top: 50px;
        }
        .surprise.visible {
            display: block;
        }
        button {
            background: #FFB6C1;
            border: none;
            padding: 10px 20px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 16px;
            transition: background 0.3s;
        }
        button:hover {
            background: #800020;
            color: #FFFDD0;
        }
        /* Ilustrasi sederhana (SVG heart) */
        .illustration {
            width: 100px;
            height: 100px;
            fill: #FFB6C1;
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- Landing Page -->
        <section id="landing" class="section visible">
            <div class="heart">❤️</div>
            <h1>Ada Sesuatu yang Misterius di Sini...</h1>
            <p>Hai, [OLIPIA]. VALENTINE'S DAY 🎀</p>
            <button onclick="scrollToNext()">Mulai Membuka Hadiah</button>
        </section>

        <!-- Section 1: Cerita Cinta -->
        <section id="story" class="section">
            <svg class="illustration" viewBox="0 0 24 24"><path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/></svg>
            <h2>lopyuuuu🎈💌💕</h2>
            <p>she💕</p>
        </section>

        <!-- Section 2: Momen-Momen -->
        <section id="moments" class="section">
            <h2>olip gengster kece abis ketua </h2>
            <div class="moment">
                <p>lopppyuuuu🤭😛</p>
            </div>
            <div class="moment">
                <p>youu❤️‍🔥❤️‍🔥❤️‍🔥❤️‍🔥❤️‍🔥</p>
            </div>
            <div class="moment">
                <p>lopyuu.</p>
            </div>
        </section>

        <!-- Section 3: Hal-Hal yang Disukai -->
        <section id="likes" class="section">
            <h2>hai imut</h2>
            <p>♥️♥️♥️♥️♥️♥️❤️‍🔥🌸</p>
        </section>

        <!-- Surprise Section -->
        <section id="surprise" class="section surprise">
            <h2>Surprise! Ini Pesan Terakhir dari Hatiku</h2>
            <p>ini lagunya gabisa di putar soalnya servernya pake ios cuy maybe kalo pake android bisa di putar
						<p>
  <audio controls=>
    <source src="olipi.mp3" type="audio/mpeg">
  </audio>
						</p>
            <p> kamu mau hadiah apa? katakan cepat!!</p>
        </section>
    </div>

    <script>
        // Animasi scroll untuk reveal section
        const sections = document.querySelectorAll('.section');
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible');
                }
            });
        }, { threshold: 0.5 });

        sections.forEach(section => observer.observe(section));

        // Fungsi scroll ke section berikutnya
        function scrollToNext() {
            const nextSection = document.getElementById('story');
            nextSection.scrollIntoView({ behavior: 'smooth' });
        }

        // Tombol rahasia: Klik di landing untuk reveal surprise (atau scroll otomatis)
        let surpriseRevealed = false;
        window.addEventListener('scroll', () => {
            if (window.scrollY > document.body.scrollHeight - window.innerHeight - 100 && !surpriseRevealed) {
                document.getElementById('surprise').classList.add('visible');
                surpriseRevealed = true;
            }
        });
    </script>
</body>
</html>
