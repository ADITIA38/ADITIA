# ADITIA
tugas coding
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Website Saya - Dicoding Submission</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
        }

        /* HEADER */
        header {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            padding: 20px 40px;
            box-shadow: 0 4px 20px rgba(0,0,0,0.1);
        }

        header h1 {
            color: #333;
            font-size: 1.8rem;
            margin-bottom: 5px;
        }

        header p {
            color: #666;
            font-size: 0.9rem;
        }

        /* NAVIGATION */
        nav {
            background: #2d3748;
            padding: 15px 40px;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 30px;
        }

        nav a {
            color: #fff;
            text-decoration: none;
            font-weight: 500;
            padding: 8px 16px;
            border-radius: 6px;
            transition: all 0.3s ease;
        }

        nav a:hover {
            background: #4a5568;
            transform: translateY(-2px);
        }

        /* MAIN CONTENT dengan FLEXBOX */
        main {
            flex: 1;
            display: flex;
            padding: 30px 40px;
            gap: 30px;
            max-width: 1400px;
            margin: 0 auto;
            width: 100%;
        }

        /* ARTICLE */
        article {
            flex: 2;
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            padding: 30px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.1);
        }

        article h2 {
            color: #2d3748;
            margin-bottom: 20px;
            font-size: 1.5rem;
            border-bottom: 3px solid #667eea;
            padding-bottom: 10px;
        }

        article p {
            color: #4a5568;
            line-height: 1.8;
            margin-bottom: 15px;
        }

        /* ASIDE */
        aside {
            flex: 1;
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            padding: 25px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.1);
            height: fit-content;
        }

        aside h3 {
            color: #2d3748;
            margin-bottom: 20px;
            font-size: 1.2rem;
        }

        aside img {
            width: 100%;
            height: auto;
            border-radius: 15px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.15);
            transition: transform 0.3s ease;
        }

        aside img:hover {
            transform: scale(1.05);
        }

        aside p {
            color: #4a5568;
            margin-top: 15px;
            font-size: 0.9rem;
            text-align: center;
        }

        /* FOOTER */
        footer {
            background: #2d3748;
            color: #fff;
            text-align: center;
            padding: 25px 40px;
            margin-top: auto;
        }

        footer p {
            font-size: 0.9rem;
            opacity: 0.9;
        }

        /* RESPONSIVE */
        @media (max-width: 768px) {
            main {
                flex-direction: column;
                padding: 20px;
            }

            nav ul {
                flex-direction: column;
                gap: 10px;
            }

            header, nav, footer {
                padding: 15px 20px;
            }
        }
    </style>
</head>
<body>
    <!-- HEADER -->
    <header>
        <h1>Website Submission Saya</h1>
        <p>Proyek Akhir Dicoding - Belajar Dasar Pemrograman Web</p>
    </header>

    <!-- NAVIGATION dengan link ke profil Dicoding -->
    <nav>
        <ul>
            <li><a href="https://www.dicoding.com/users/USERNAME_ANDA/academies" target="_blank">Profil Dicoding Saya</a></li>
            <li><a href="#beranda">Beranda</a></li>
            <li><a href="#tentang">Tentang</a></li>
            <li><a href="#kontak">Kontak</a></li>
        </ul>
    </nav>

    <!-- MAIN CONTENT -->
    <main>
        <!-- ARTICLE -->
        <article>
            <h2>Selamat Datang di Website Saya</h2>
            <p>
                Ini adalah website submission untuk tugas akhir kursus Belajar Dasar Pemrograman Web 
                di Dicoding. Website ini dibuat dengan menggunakan HTML5 semantic elements dan 
                layouting menggunakan CSS Flexbox.
            </p>
            <p>
                Dalam proyek ini, saya menerapkan berbagai elemen semantic HTML seperti 
                <code>&lt;header&gt;</code>, <code>&lt;nav&gt;</code>, <code>&lt;main&gt;</code>, 
                <code>&lt;article&gt;</code>, <code>&lt;aside&gt;</code>, dan <code>&lt;footer&gt;</code> 
                untuk memastikan struktur HTML yang baik dan accessible.
            </p>
            <p>
                Layout pada website ini menggunakan teknik Flexbox yang modern, sehingga 
                tampilan menjadi responsif dan mudah untuk dikelola. Tidak menggunakan 
                teknik float yang sudah kuno.
            </p>
            <p>
                Semoga submission ini dapat memenuhi semua kriteria yang telah ditetapkan 
                dan mendapatkan hasil yang memuaskan. Terima kasih telah mengunjungi website ini!
            </p>
        </article>

        <!-- ASIDE dengan gambar -->
        <aside>
            <h3>Profil Saya</h3>
            <img src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=400&h=400&fit=crop" 
                 alt="Foto Profil">
            <p>Pengembang Web Pemula</p>
        </aside>
    </main>

    <!-- FOOTER -->
    <footer>
        <p>&copy; 2026 Website Submission Dicoding. Dibuat dengan ❤️ untuk tugas akhir.</p>
    </footer>
</body>
</html>
