# Akbarrajasyah.github.io
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Akbar Rajasa | Engineering Administration & Field Engineering Technician</title>
  <meta name="description" content="Portofolio daring Akbar Rajasa - Profesional Administrasi Engineering dan Teknisi Engineering lapangan di Palembang, Sumatera Selatan." />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #0b1120;
      --surface: #111827;
      --surface-elevated: #0f172a;
      --primary: #f8fafc;
      --accent: #38bdf8;
      --accent-hover: #0284c7;
      --text: #cbd5e1;
      --muted: #94a3b8;
      --border: #1e293b;
      --wa: #16a34a;
      --wa-hover: #15803d;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.65;
    }

    /* Navbar */
    header {
      position: sticky;
      top: 0;
      z-index: 100;
      background: rgba(11, 17, 32, 0.88);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid var(--border);
    }

    .nav-container {
      max-width: 1020px;
      margin: 0 auto;
      padding: 1rem 1.25rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .brand {
      font-weight: 800;
      font-size: 1.1rem;
      color: var(--primary);
      text-decoration: none;
      letter-spacing: -0.02em;
    }

    .nav-links {
      display: flex;
      gap: 1.25rem;
      list-style: none;
    }

    .nav-links a {
      text-decoration: none;
      color: var(--muted);
      font-size: 0.9rem;
      font-weight: 500;
      transition: color 0.2s;
    }

    .nav-links a:hover {
      color: var(--accent);
    }

    /* Layout */
    main {
      max-width: 1020px;
      margin: 0 auto;
      padding: 0 1.25rem 4rem;
    }

    section {
      padding: 3rem 0 0;
    }

    /* Hero */
    .hero {
      padding: 3.5rem 0 2.75rem;
      border-bottom: 1px solid var(--border);
      display: grid;
      grid-template-columns: 1fr 230px;
      gap: 2.25rem;
      align-items: center;
    }

    .badge {
      display: inline-block;
      background: rgba(56, 189, 248, 0.14);
      color: var(--accent);
      border: 1px solid rgba(56, 189, 248, 0.3);
      font-size: 0.8rem;
      font-weight: 600;
      padding: 0.35rem 0.75rem;
      border-radius: 999px;
      margin-bottom: 1rem;
    }

    .hero h1 {
      font-size: clamp(2rem, 5vw, 2.75rem);
      font-weight: 800;
      color: var(--primary);
      line-height: 1.15;
      letter-spacing: -0.03em;
      margin-bottom: 0.5rem;
    }

    .hero-subtitle {
      font-size: 1.08rem;
      font-weight: 600;
      color: var(--accent);
      margin-bottom: 0.25rem;
    }

    .hero-location {
      font-size: 0.95rem;
      color: var(--muted);
      margin-bottom: 1.25rem;
    }

    .hero p {
      max-width: 680px;
      font-size: 1rem;
      color: var(--text);
      margin-bottom: 1.75rem;
    }

    .avatar-wrap {
      width: 220px;
      height: 220px;
      border-radius: 20px;
      padding: 4px;
      background: linear-gradient(135deg, rgba(56, 189, 248, 0.6), rgba(30, 41, 59, 0.9));
      box-shadow: 0 20px 45px rgba(2, 6, 23, 0.65);
      justify-self: center;
    }

    .avatar-wrap img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      border-radius: 17px;
      display: block;
    }

    .contact-pills {
      display: flex;
      flex-wrap: wrap;
      gap: 0.75rem;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      gap: 0.45rem;
      padding: 0.65rem 1.15rem;
      border-radius: 8px;
      font-size: 0.9rem;
      font-weight: 600;
      text-decoration: none;
      transition: all 0.2s ease;
    }

    .btn-wa {
      background: var(--wa);
      color: #fff;
    }

    .btn-wa:hover {
      background: var(--wa-hover);
    }

    .btn-outline {
      background: var(--surface);
      color: var(--primary);
      border: 1px solid var(--border);
    }

    .btn-outline:hover {
      border-color: var(--accent);
      color: var(--accent);
    }

    /* Section Headings */
    h2 {
      font-size: 1.45rem;
      font-weight: 700;
      color: var(--primary);
      margin-bottom: 1.25rem;
      letter-spacing: -0.02em;
    }

    /* Cards & Grids */
    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 1.5rem;
      margin-bottom: 1rem;
    }

    .grid-3 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 1rem;
    }

    .card h3 {
      font-size: 1.05rem;
      font-weight: 700;
      color: var(--primary);
      margin-bottom: 0.75rem;
    }

    .meta {
      font-size: 0.875rem;
      font-weight: 600;
      color: var(--accent);
      margin-bottom: 0.75rem;
    }

    ul.clean-list {
      padding-left: 1.2rem;
    }

    ul.clean-list li {
      margin-bottom: 0.5rem;
      font-size: 0.95rem;
    }

    /* CTA Footer */
    .cta-box {
      background: linear-gradient(145deg, #0f172a, #172554);
      border: 1px solid rgba(56, 189, 248, 0.25);
      color: var(--primary);
      border-radius: 14px;
      padding: 2.25rem 1.5rem;
      text-align: center;
      margin-top: 2rem;
    }

    .cta-box h2 {
      color: #ffffff;
      margin-bottom: 0.5rem;
    }

    .cta-box p {
      color: #cbd5e1;
      max-width: 600px;
      margin: 0 auto 1.5rem;
      font-size: 0.95rem;
    }

    .cta-box .contact-pills {
      justify-content: center;
    }

    .cta-box .btn-outline {
      background: rgba(15, 23, 42, 0.7);
      color: #ffffff;
      border-color: rgba(148, 163, 184, 0.35);
    }

    .cta-box .btn-outline:hover {
      background: rgba(56, 189, 248, 0.16);
      border-color: var(--accent);
    }

    footer {
      text-align: center;
      padding: 2rem 1rem 1rem;
      font-size: 0.85rem;
      color: var(--muted);
    }

    @media (max-width: 780px) {
      .hero {
        grid-template-columns: 1fr;
        text-align: center;
        padding: 2.5rem 0 2rem;
      }
      .avatar-wrap {
        order: -1;
        width: 185px;
        height: 185px;
      }
      .hero p {
        margin-left: auto;
        margin-right: auto;
      }
      .contact-pills {
        justify-content: center;
      }
    }

    @media (max-width: 640px) {
      .nav-links {
        display: none;
      }
    }
  </style>
</head>
<body>

  <header>
    <div class="nav-container">
      <a href="#profil" class="brand">Akbar Rajasa</a>
      <ul class="nav-links">
        <li><a href="#tentang">Tentang</a></li>
        <li><a href="#keahlian">Keahlian</a></li>
        <li><a href="#pengalaman">Pengalaman</a></li>
        <li><a href="#pendidikan">Pendidikan</a></li>
        <li><a href="#kontak">Kontak</a></li>
      </ul>
    </div>
  </header>

  <main>
    <!-- Hero Section -->
    <section id="profil" class="hero">
      <div>
        <span class="badge">Siap Kerja • Palembang &amp; Sekitarnya</span>
        <h1>Akbar Rajasa</h1>
        <div class="hero-subtitle">Engineering Administration &amp; Field Engineering Technician</div>
        <div class="hero-location">Palembang, Sumatera Selatan</div>
        <p>
          Profesional di bidang Administrasi Engineering dan Teknisi Engineering lapangan dengan perpaduan latar belakang Teknik Jaringan Komputer &amp; Telekomunikasi (TJKT) serta S1 Manajemen. Berpengalaman mengelola dokumentasi operasional dan pelaporan teknis sekaligus terjun langsung menangani inspeksi fasilitas, kelistrikan dasar, mekanik pompa air, dan penerapan standar keselamatan kerja (K3).
        </p>
        <div class="contact-pills">
          <a href="https://wa.me/6283184715295" target="_blank" rel="noopener" class="btn btn-wa">WhatsApp: +62 831-8471-5295</a>
          <a href="https://linkedin.com/in/akbar-rajasa" target="_blank" rel="noopener" class="btn btn-outline">LinkedIn</a>
          <a href="https://instagram.com/akbarrajasyah" target="_blank" rel="noopener" class="btn btn-outline">Instagram: @akbarrajasyah</a>
          <a href="https://tiktok.com/@akbarrajasyah" target="_blank" rel="noopener" class="btn btn-outline">TikTok: @akbarrajasyah</a>
        </div>
      </div>

      <div class="avatar-wrap">
        <img src="profile.jpg" alt="Foto profil Akbar Rajasa" />
      </div>
    </section>

    <!-- Tentang Saya -->
    <section id="tentang">
      <h2>Tentang Saya</h2>
      <div class="card">
        <p>
          Sebagai <strong>Lulusan Terbaik TJKT SMK Negeri 1 Palembang (2024/2025)</strong> yang memegang <strong>Lisensi Kompetensi Nasional BNSP</strong>, saat ini saya melanjutkan studi S1 Manajemen di STIE Mulia Darma Pratama. Kombinasi pendidikan teknis dan manajemen menjadikan saya terbiasa bekerja sistematis: rapi dalam administrasi engineering (pencatatan, jadwal <em>preventive maintenance</em>, laporan inspeksi, koordinasi tim/klien) dan sigap terjun langsung di lapangan untuk <em>troubleshooting</em> perangkat, kelistrikan, maupun sistem utilitas gedung.
        </p>
      </div>
    </section>

    <!-- Keahlian Utama -->
    <section id="keahlian">
      <h2>Keahlian Utama (Engineering Fokus)</h2>
      <div class="grid-3">
        <div class="card">
          <h3>1. Administrasi Engineering</h3>
          <ul class="clean-list">
            <li>Pengelolaan dokumen operasional, <em>work order</em>, dan laporan inspeksi fasilitas rutin</li>
            <li>Penyusunan jadwal pemeliharaan berkala (<em>preventive maintenance</em>) &amp; pencatatan inventaris teknis</li>
            <li>Koordinasi rapat klien/internal dan rekap data menggunakan Microsoft Office (Word, Excel, PowerPoint) &amp; Google Workspace</li>
          </ul>
        </div>
        <div class="card">
          <h3>2. Teknisi Engineering (Lapangan)</h3>
          <ul class="clean-list">
            <li>Inspeksi &amp; pemeliharaan fasilitas gedung secara langsung</li>
            <li>Mekanik Listrik Dasar &amp; Mekanik Pompa Air (pengecekan, perawatan, dan penanganan gangguan dasar)</li>
            <li>Penerapan prosedur Keselamatan dan Kesehatan Kerja (K3) di area operasional</li>
            <li><em>Troubleshooting</em> Hardware, Software &amp; Jaringan Komputer</li>
          </ul>
        </div>
        <div class="card">
          <h3>3. Pendukung &amp; Kreatif</h3>
          <ul class="clean-list">
            <li>Desain grafis &amp; penyajian materi/laporan visual profesional (Canva)</li>
            <li>Pelayanan pelanggan (F&amp;B Service) &amp; kedisiplinan standar kebersihan/operasional</li>
          </ul>
        </div>
      </div>
    </section>

    <!-- Pengalaman -->
    <section id="pengalaman">
      <h2>Pengalaman Profesional</h2>
      <div class="card">
        <h3>Engineering &amp; F&amp;B Service Intern (Admin Engineering &amp; Teknisi Lapangan)</h3>
        <div class="meta">Azza Hotel Group by Horison Palembang | 2024 – 2025 (1 Tahun)</div>
        <ul class="clean-list">
          <li><strong>Administrasi Engineering:</strong> Bertanggung jawab atas pencatatan administrasi departemen, rekap jadwal pengecekan, laporan inspeksi fasilitas, serta mendukung kebutuhan rapat klien.</li>
          <li><strong>Teknisi Lapangan:</strong> Terjun langsung membantu inspeksi fasilitas rutin, perawatan mekanik listrik dasar dan mekanik pompa air, serta memastikan penerapan standar K3 di lingkungan kerja.</li>
          <li>Mendukung operasional Food &amp; Beverage (F&amp;B) Service dengan standar pelayanan profesional.</li>
        </ul>
      </div>

      <h2>Pengalaman Operasional &amp; Kewirausahaan</h2>
      <div class="card">
        <ul class="clean-list">
          <li><strong>Cook (Kitchen Department) – PT. Kopi Loer Jaya:</strong> Menjaga alur kerja operasional, ketelitian standar prosedur, serta kedisiplinan K3 dan sanitasi peralatan.</li>
          <li><strong>Pengelola Usaha Mandiri – Chikroll (Palembang):</strong> Mengelola operasional harian, kontrol stok, pemasaran visual, dan pencatatan arus kas digital berbasis QRIS secara rapi dan terukur.</li>
        </ul>
      </div>
    </section>

    <!-- Pendidikan & Sertifikasi -->
    <section id="pendidikan">
      <h2>Pendidikan &amp; Sertifikasi</h2>
      <div class="card">
        <ul class="clean-list">
          <li><strong>S1 Manajemen</strong> – STIE Mulia Darma Pratama (Sedang Berjalan)</li>
          <li><strong>Lulusan Terbaik TJKT</strong> – SMK Negeri 1 Palembang (2024/2025)</li>
          <li><strong>Lisensi BNSP</strong> – Teknik Jaringan Komputer</li>
          <li><strong>Sertifikat Kompetensi Engineering &amp; F&amp;B Service</strong> – Azza Hotel Group by Horison Palembang</li>
          <li><strong>Piagam Penghargaan Pramuka</strong> (2023)</li>
        </ul>
      </div>
    </section>

    <!-- Kontak / CTA -->
    <section id="kontak">
      <div class="cta-box">
        <h2>Mari Terhubung</h2>
        <p>Terbuka untuk peluang kerja di posisi Admin Engineering, Engineering Technician, atau Technical Support / Maintenance di wilayah Palembang dan sekitarnya.</p>
        <div class="contact-pills">
          <a href="https://wa.me/6283184715295" target="_blank" rel="noopener" class="btn btn-wa">WhatsApp: +62 831-8471-5295</a>
          <a href="https://linkedin.com/in/akbar-rajasa" target="_blank" rel="noopener" class="btn btn-outline">LinkedIn</a>
          <a href="https://instagram.com/akbarrajasyah" target="_blank" rel="noopener" class="btn btn-outline">Instagram</a>
          <a href="https://tiktok.com/@akbarrajasyah" target="_blank" rel="noopener" class="btn btn-outline">TikTok</a>
        </div>
      </div>
    </section>
  </main>

  <footer>
    &copy; 2026 Akbar Rajasa. Palembang, Sumatera Selatan.
  </footer>

</body>
</html>
