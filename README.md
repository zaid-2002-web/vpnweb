<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>VPN WORLD - العالم بين يديك</title>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;700;900&display=swap" rel="stylesheet">
    <!-- أيقونات FontAwesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    
    <style>
        :root {
            --primary: #4ade80; /* أخضر نيون يدل على المجانية والأمان */
            --secondary: #2563eb; /* أزرق يمثل الكرة الأرضية */
            --dark-bg: #020617;
            --card-bg: #1e293b;
            --text-light: #f8fafc;
            --text-gray: #94a3b8;
        }

        body {
            font-family: 'Cairo', sans-serif;
            margin: 0;
            padding: 0;
            background-color: var(--dark-bg);
            color: var(--text-light);
            line-height: 1.6;
            overflow-x: hidden;
        }

        /* Header */
        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 5%;
            background: rgba(2, 6, 23, 0.9);
            backdrop-filter: blur(10px);
            position: sticky;
            top: 0;
            z-index: 1000;
            border-bottom: 1px solid #1e293b;
        }

        .logo-container {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        /* محاكاة للشعار المطلوب (كرة أرضية) */
        .logo-img {
            font-size: 40px;
            color: var(--secondary);
            animation: spin 60s linear infinite;
        }
        
        @keyframes spin { 100% { transform: rotate(360deg); } }

        .logo-text {
            font-size: 24px;
            font-weight: 900;
            color: var(--text-light);
            text-transform: uppercase;
            line-height: 1;
        }
        
        .logo-text span { color: var(--secondary); }

        nav ul {
            list-style: none;
            display: flex;
            gap: 20px;
        }

        nav a {
            color: var(--text-light);
            text-decoration: none;
            font-weight: 700;
            font-size: 0.9rem;
            transition: 0.3s;
        }

        nav a:hover { color: var(--primary); }

        .btn-download {
            background: var(--primary);
            color: #000;
            padding: 10px 30px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 900;
            box-shadow: 0 0 15px rgba(74, 222, 128, 0.3);
            transition: 0.3s;
        }

        .btn-download:hover {
            transform: scale(1.05);
            background: #22c55e;
        }

        /* Hero Section */
        .hero {
            text-align: center;
            padding: 120px 20px 80px;
            background: radial-gradient(circle at center, #172554 0%, #020617 70%);
            position: relative;
        }

        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 20px;
            line-height: 1.2;
        }

        .hero span { color: var(--secondary); }
        .free-badge {
            background: var(--primary);
            color: #000;
            padding: 5px 15px;
            border-radius: 20px;
            font-size: 1rem;
            font-weight: bold;
            vertical-align: middle;
            margin-bottom: 20px;
            display: inline-block;
        }

        .hero p {
            font-size: 1.2rem;
            color: var(--text-gray);
            max-width: 700px;
            margin: 0 auto 40px;
        }

        /* Stats Section */
        .stats-bar {
            display: flex;
            justify-content: center;
            gap: 50px;
            flex-wrap: wrap;
            padding: 40px 5%;
            background: #0f172a;
            margin-top: -30px;
            position: relative;
            z-index: 2;
            border-top: 1px solid #334155;
            border-bottom: 1px solid #334155;
        }

        .stat-item {
            text-align: center;
        }
        .stat-number {
            font-size: 2.5rem;
            font-weight: 900;
            color: var(--text-light);
        }
        .stat-label { color: var(--text-gray); }

        /* Features */
        .features {
            padding: 80px 5%;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }

        .feature-card {
            background: var(--card-bg);
            padding: 40px;
            border-radius: 20px;
            border: 1px solid #334155;
            position: relative;
            overflow: hidden;
        }
        
        .feature-card h3 { color: var(--primary); font-size: 1.5rem; margin-top: 0;}

        /* Download Section */
        .download-area {
            text-align: center;
            padding: 100px 20px;
            background: linear-gradient(180deg, var(--dark-bg) 0%, #0f172a 100%);
        }

        /* Footer & Contact */
        footer {
            background: #000;
            padding: 60px 5% 20px;
            border-top: 2px solid var(--secondary);
        }

        .footer-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 40px;
            margin-bottom: 50px;
        }

        .contact-info p {
            display: flex;
            align-items: center;
            gap: 10px;
            margin: 15px 0;
            color: var(--text-gray);
        }
        
        .contact-info i { color: var(--secondary); width: 20px; }

        @media (max-width: 768px) {
            .hero h1 { font-size: 2.2rem; }
            nav ul { display: none; } 
            .stats-bar { gap: 30px; }
        }
    </style>
</head>
<body>

    <!-- القائمة العلوية -->
    <header>
        <div class="logo-container">
            <!-- هنا يتم وضع صورة الشعار الحقيقية -->
            <!-- <img src="logo.png" alt="VPN WORLD Logo" width="50"> -->
            <div class="logo-img"><i class="fas fa-globe-americas"></i></div>
            <div class="logo-text">VPN<br><span>WORLD</span></div>
        </div>
        <nav>
            <ul>
                <li><a href="#home">الرئيسية</a></li>
                <li><a href="#servers">الخوادم</a></li>
                <li><a href="#features">المميزات</a></li>
                <li><a href="#contact">اتصل بنا</a></li>
            </ul>
        </nav>
        <a href="#download" class="btn-download">تحميل مجاني</a>
    </header>

    <!-- الواجهة الرئيسية -->
    <section class="hero" id="home">
        <div class="free-badge">مجاني بالكامل 100%</div>
        <h1>افتح العالم بحرية مع<br><span>VPN WORLD</span></h1>
        <p>الخدمة الوحيدة التي تمنحك الوصول إلى 195 دولة مجاناً. تجاوز الحجب، احمِ خصوصيتك، وتصفح الإنترنت بلا قيود وبلا اشتراكات.</p>
        <a href="#download" class="btn-download" style="padding: 15px 50px; font-size: 1.2rem;">ابدأ الاتصال الآن <i class="fas fa-bolt"></i></a>
    </section>

    <!-- شريط الإحصائيات -->
    <section class="stats-bar">
        <div class="stat-item">
            <div class="stat-number" style="color: var(--secondary);">195</div>
            <div class="stat-label">دولة حول العالم</div>
        </div>
        <div class="stat-item">
            <div class="stat-number">195</div>
            <div class="stat-label">سيرفر سريع</div>
        </div>
        <div class="stat-item">
            <div class="stat-number" style="color: var(--primary);">مجاني</div>
            <div class="stat-label">بدون رسوم خفية</div>
        </div>
    </section>

    <!-- المميزات -->
    <section class="features" id="features">
        <div class="feature-card">
            <i class="fas fa-globe fa-3x" style="color: var(--secondary); margin-bottom: 20px;"></i>
            <h3>تغطية عالمية شاملة</h3>
            <p>نحن نغطي كل دولة في العالم تقريباً. 195 سيرفر في 195 دولة يضمن لك الحصول على عنوان IP من أي مكان تريده.</p>
        </div>
        <div class="feature-card">
            <i class="fas fa-mobile-alt fa-3x" style="color: var(--secondary); margin-bottom: 20px;"></i>
            <h3>جهازين لكل حساب</h3>
            <p>يمكنك حماية جهازين في وقت واحد بنفس الحساب (هاتف وكمبيوتر مثلاً) لضمان أمانك أينما ذهبت.</p>
        </div>
        <div class="feature-card">
            <i class="fas fa-shield-alt fa-3x" style="color: var(--secondary); margin-bottom: 20px;"></i>
            <h3>خصوصية وأمان</h3>
            <p>تشفير قوي لبياناتك، تصفح مجهول الهوية، وحماية تامة من التتبع، كل هذا مجاناً.</p>
        </div>
    </section>

    <!-- منطقة التحميل -->
    <section class="download-area" id="download">
        <h2 style="font-size: 2.5rem; margin-bottom: 30px;">جاهز للتصفح الآمن؟</h2>
        <p style="color: var(--text-gray); margin-bottom: 40px;">قم بتحميل VPN WORLD الآن واستمتع بإنترنت مفتوح.</p>
        
        <div style="display: flex; justify-content: center; gap: 20px; flex-wrap: wrap;">
            <a href="#" class="btn-download" style="background: #fff; color: #000;"><i class="fab fa-android"></i> تحميل للاندرويد</a>
            <a href="#" class="btn-download" style="background: #fff; color: #000;"><i class="fab fa-apple"></i> تحميل للايفون</a>
            <a href="#" class="btn-download" style="background: #fff; color: #000;"><i class="fab fa-windows"></i> تحميل للويندوز</a>
        </div>
    </section>

    <!-- الفوتر ومعلومات الاتصال -->
    <footer id="contact">
        <div class="footer-grid">
            <!-- معلومات الشركة -->
            <div>
                <div class="logo-container" style="margin-bottom: 20px;">
                    <div class="logo-text">VPN<br><span>WORLD</span></div>
                </div>
                <p style="color: var(--text-gray);">بوابتك الآمنة للعالم. خدمة VPN مجانية تهدف لربط العالم ببعضه البعض بضغطة زر.</p>
            </div>

            <!-- معلومات التواصل المضافة -->
            <div class="contact-info">
                <h3 style="color: #fff;">معلومات التواصل</h3>
                <p><i class="fas fa-map-marker-alt"></i> العراق - بغداد - أبو غريب</p>
                <p dir="ltr" style="justify-content: flex-end;"><i class="fas fa-phone"></i> +964 780 234 6926</p>
                <p><i class="fas fa-envelope"></i> othman.hussen2002@gmail.com</p>
            </div>

            <!-- روابط سريعة -->
            <div>
                <h3 style="color: #fff;">روابط هامة</h3>
                <ul style="list-style: none; padding: 0;">
                    <li style="margin-bottom: 10px;"><a href="#" style="color: var(--text-gray); text-decoration: none;">سياسة الخصوصية</a></li>
                    <li style="margin-bottom: 10px;"><a href="#" style="color: var(--text-gray); text-decoration: none;">شروط الاستخدام</a></li>
                    <li style="margin-bottom: 10px;"><a href="#" style="color: var(--text-gray); text-decoration: none;">الدعم الفني</a></li>
                </ul>
            </div>
        </div>
        
        <div style="text-align: center; border-top: 1px solid #333; padding-top: 20px; color: #555;">
            &copy; 2024 VPN WORLD. جميع الحقوق محفوظة.
        </div>
    </footer>

</body>
</html>
