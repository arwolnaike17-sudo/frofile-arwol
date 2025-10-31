# frofile-arwol
frofile arwol
        <!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Profil Aris Wolom</title>
    <style>
        /* Reset dan base styles */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: 'Arial', sans-serif;
            line-height: 1.6;
            color: #333;
            background-color: #f4f4f4;
        }
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }
        /* Header */
        header {
            background-color: #007bff;
            color: white;
            text-align: center;
            padding: 50px 20px;
        }
        .profile-img {
            width: 150px;
            height: 150px;
            border-radius: 50%;
            object-fit: cover;
            margin-bottom: 20px;
            border: 5px solid white;
        }
        h1 {
            font-size: 2.5em;
            margin-bottom: 10px;
        }
        .subtitle {
            font-size: 1.2em;
            opacity: 0.9;
        }
        /* About Section */
        .about {
            background-color: white;
            padding: 40px 20px;
            margin: 20px 0;
            border-radius: 8px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }
        .about h2 {
            text-align: center;
            margin-bottom: 20px;
            color: #007bff;
        }
        .about p {
            max-width: 800px;
            margin: 0 auto;
            text-align: justify;
        }
        /* Contact Section */
        .contact {
            background-color: #f8f9fa;
            padding: 40px 20px;
            margin: 20px 0;
            border-radius: 8px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }
        .contact h2 {
            text-align: center;
            margin-bottom: 20px;
            color: #007bff;
        }
        .contact-list {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 20px;
        }
        .contact-item {
            text-align: center;
            flex: 1 1 200px;
        }
        .contact-item a {
            color: #007bff;
            text-decoration: none;
            font-weight: bold;
        }
        .contact-item a:hover {
            text-decoration: underline;
        }
        /* Footer */
        footer {
            text-align: center;
            padding: 20px;
            background-color: #007bff;
            color: white;
        }
        /* Responsive Design */
        @media (max-width: 768px) {
            h1 {
                font-size: 2em;
            }
            .profile-img {
                width: 120px;
                height: 120px;
            }
            .about, .contact {
                padding: 20px 10px;
            }
            .contact-list {
                flex-direction: column;
            }
        }
        /* Animasi sederhana */
        .fade-in {
            opacity: 0;
            animation: fadeIn 1s ease-in-out forwards;
        }
        @keyframes fadeIn {
            to {
                opacity: 1;
            }
        }
    </style>
</head>
<body>
    <header>
        <img src="https://via.placeholder.com/150" alt="Foto Profil Aris Wolom" class="profile-img">
        <h1>Aris Wolom</h1>
        <p class="subtitle">Pengembang Web & Desainer</p>
    </header>
    
    <div class="container">
        <section class="about fade-in">
            <h2>Tentang Saya</h2>
            <p>Halo! Saya Aris Wolom, seorang pengembang web yang passionate dengan teknologi dan desain. Saya memiliki pengalaman dalam membuat website responsif menggunakan HTML, CSS, dan JavaScript. Ada ingin belajar hal ini boleh berkolaborasi dengan saya dalam proyek-proyek menarik. Di luar coding, saya suka traveling dan desain.</p>
        </section>
        
        <section class="contact fade-in">
            <h2>Kontak</h2>
            <div class="contact-list">
                <div class="contact-item">
                    <p>Email</p>
                    <a href="mailto:arwolnaike17@gmail.com">arwolnaike17@gmail.com</a>
                </div>
                <div class="contact-item">
                    <p>LinkedIn</p>
                    <a href="https://linkedin.com/in/ariswol" target="_blank">linkedin.com/in/ariswol</a>
                </div>
                <div class="contact-item">
                    <p>GitHub</p>
                    <a href="https://github.com/ariswol" target="_blank">github.com/ariswol</a>
                </div>
                <div class="contact-item">
                    <p>Telepon</p>
                    <a href="tel:+6281385349186">+62 813-8534-9186</a>
                </div>
            </div>
        </section>
    </div>
    
    <footer>
        <p>&copy; 2023 Aris Wolom. Semua hak dilindungi.</p>
    </footer>
    
    <script>
        // JavaScript sederhana untuk animasi fade-in
        document.addEventListener('DOMContentLoaded', function() {
            const sections = document.querySelectorAll('.fade-in');
            sections.forEach(section => {
                section.style.opacity = '0';
                setTimeout(() => {
                    section.style.opacity = '1';
                }, 100);
            });
        });
        
        // Toggle untuk menu mobile (jika diperlukan, tapi sederhana saja)
        // Contoh: Klik header untuk toggle info
        const header = document.querySelector('header');
        header.addEventListener('click', function() {
            alert('Selamat datang di profil Aris Wolom!');
        });
    </script>
</body>
</html>
