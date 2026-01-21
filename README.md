<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Marwan Ahmed | MA Team Coaching</title>
    <style>
        :root {
            --main-color: #d4af37; 
            --bg-dark: #0a0a0a;
            --card-bg: #161616;
            --text-light: #ffffff;
            --accent-green: #25d366;
            --instapay-color: #8e44ad;
            --vodafone-color: #e60000;
        }
        * { box-sizing: border-box; }
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg-dark);
            color: var(--text-light);
            margin: 0; padding: 0; line-height: 1.6; text-align: center;
            overflow-x: hidden;
            scroll-behavior: smooth;
        }
        
        header { 
            padding: 80px 20px; 
            background: radial-gradient(circle at center, #1a1a1a 0%, #0a0a0a 100%);
            border-bottom: 3px solid var(--main-color);
        }

        .profile-img { 
            width: 180px; height: 180px; border-radius: 50%; 
            border: 4px solid var(--main-color); object-fit: cover; 
            margin-bottom: 20px; box-shadow: 0 0 30px rgba(212, 175, 55, 0.3);
            animation: float 4s ease-in-out infinite;
        }
        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-15px); }
        }

        .container { width: 95%; max-width: 900px; margin: auto; padding: 20px; }
        .section-title { font-size: 2.2rem; color: var(--main-color); margin: 60px 0 40px; display: inline-block; }

        .reveal {
            opacity: 0;
            transform: translateY(80px);
            transition: all 0.8s cubic-bezier(0.2, 0.8, 0.2, 1);
        }
        .reveal.active {
            opacity: 1;
            transform: translateY(0);
        }

        .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 25px; margin-bottom: 50px; }
        
        .feature-card { 
            background: var(--card-bg); padding: 30px; border-radius: 20px; 
            border-bottom: 4px solid transparent; transition: 0.5s; 
        }
        .feature-card:hover { 
            border-bottom-color: var(--main-color); background: #1f1f1f;
            transform: translateY(-10px) !important;
        }

        .transformation-section { display: flex; flex-direction: column; gap: 50px; }
        .transformation-card { background: #111; border-radius: 20px; overflow: hidden; border: 1px solid #222; }
        .transformation-card img { width: 100%; display: block; height: auto; }
        .transformation-info { padding: 30px; text-align: right; background: #161616; }
        
        .label-before { background: #333; color: #fff; padding: 12px; font-weight: bold; }
        .label-after { background: var(--main-color); color: #000; padding: 12px; font-weight: bold; }

        .price-section { 
            background: linear-gradient(145deg, #1a1a1a, #0d0d0d); 
            padding: 50px 20px; border-radius: 30px; border: 2px solid var(--main-color); 
            margin: 60px 0;
        }
        
        /* تصغير حجم السعر قليلاً */
        .price-tag { 
            background: #b22222; color: white; display: inline-block; 
            padding: 15px 35px; border-radius: 12px; font-size: 1.8rem; 
            font-weight: 900; margin-bottom: 25px; animation: pulse 2s infinite; 
        }
        @keyframes pulse { 0% { transform: scale(1); } 50% { transform: scale(1.05); } 100% { transform: scale(1); } }

        /* تأثير ألوان كلمة سعر كنزايه */
        .highlight-can {
            font-weight: 900;
            font-size: 1.3rem;
            background: linear-gradient(to right, #d4af37, #ffffff, #d4af37, #ff0000);
            background-size: 200% auto;
            color: #000;
            background-clip: text;
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            animation: shine 2s linear infinite;
            display: inline-block;
        }
        @keyframes shine {
            to { background-position: 200% center; }
        }

        .btn { 
            width: 100%; max-width: 350px; padding: 18px; border-radius: 50px; 
            text-decoration: none; font-weight: bold; display: inline-block; 
            margin-bottom: 15px; color: white; transition: 0.4s; font-size: 1.2rem;
        }
        .btn-instapay { background: var(--instapay-color); }
        .btn-vodafone { background: var(--vodafone-color); }
        .btn-whatsapp { background: var(--accent-green); }

        footer { background: #000; padding: 50px 0; border-top: 1px solid #222; }
        .social-links a { color: var(--main-color); margin: 0 15px; text-decoration: none; font-weight: bold; }
    </style>
</head>
<body>

<header>
    <img src="https://i.ibb.co/8DWFN1n5/Screenshot-20260121-024327-Gallery.jpg" alt="Marwan Ahmed" class="profile-img">
    <h1>MARWAN AHMED</h1>
    <p>Online Coaching | أونلاين كوتشينج</p>
</header>

<div class="container">
    <h2 class="section-title reveal">إيه اللي هتاخده في الاشتراك؟</h2>
    <div class="grid">
        <div class="feature-card reveal"><h3>🥗 نظام محسوب</h3><p>أكل على ذوقك محسوب السعرات والماكروز.</p></div>
        <div class="feature-card reveal"><h3>📹 متابعة فيديو</h3><p>تصحيح تكنيك التمرين لتفادي الإصابات وتطور أسرع.</p></div>
        <div class="feature-card reveal"><h3>👤 متابعة شخصية</h3><p>المتابعة شخصياً معايا وبشكل مباشر للإجابة على أسئلتك.</p></div>
        <div class="feature-card reveal"><h3>💪 تمرين مخصص</h3><p>جدول تمرين مصمم خصيصاً لهدفك ولطبيعة جسمك.</p></div>
        <div class="feature-card reveal"><h3>💡 بدائل واستشارات</h3><p>استشارات تغذية وتمرين وتوفير بدائل سواء كنت في البيت أو برا.</p></div>
    </div>

    <h2 class="section-title reveal">MA Team Success</h2>
    
    <div class="transformation-section">
        <div class="transformation-card reveal">
            <div class="label-before">قــــبل</div>
            <img src="https://i.ibb.co/Y4NV6kKZ/Screenshot-20260121-025344-Gallery.jpg" alt="قبل">
            <div class="label-after">بــــعد</div>
            <img src="https://i.ibb.co/rGdbfg4J/Screenshot-20260121-025420-Gallery.jpg" alt="بعد">
            <div class="transformation-info">
                <h3>تحول من الصفر</h3>
                <p>من شخص تائه ميعرفش حاجة في الجيم، لمستوى احترافي وتطور عضلي ملحوظ بفضل الالتزام.</p>
            </div>
        </div>

        <div class="transformation-card reveal">
            <div class="label-before">قــــبل</div>
            <img src="https://i.ibb.co/0pPZCL3P/Screenshot-20260121-025004-Gallery.jpg" alt="زياد قبل">
            <div class="label-after">بــــعد</div>
            <img src="https://i.ibb.co/xqy1cBkd/Screenshot-20260121-025030-Gallery.jpg" alt="زياد بعد">
            <img src="https://i.ibb.co/1fbQyRx2/Screenshot-20260121-025018-Gallery.jpg" alt="زياد بعد 2">
            <div class="transformation-info">
                <h3>البطل زياد</h3>
                <p>شاب ١٥ سنه قرر يغير من نفسه و روتين حياته ووصل للشيب ده وهو لسا ١٥ سنه ما شاء الله.</p>
            </div>
        </div>

        <div class="transformation-card reveal">
            <div class="label-after" style="background:#222; color:#fff;">MA Team Hero</div>
            <img src="https://i.ibb.co/q34WhBfm/Screenshot-20260121-024708-Gallery.jpg" alt="مازن">
            <div class="transformation-info">
                <h3>البطل مازن</h3>
                <p>مازن زيه زي اي شاب كان فاكر جسمه مستحيل يزيد بس لما مشي على خطه محسوبه ليه 100% عرف يوصل لاحسن شكل ف اقل وقت الفضل لله اولا ثم التزامه على خطتنا.</p>
            </div>
        </div>
    </div>

    <div class="price-section reveal">
        <h2 style="color: white; margin: 0;">جاهز تبدأ تحولك؟</h2>
        <div class="price-tag">500 جنيه بس!</div>
        <p style="font-size: 1.2rem; color: #ddd; margin-bottom: 30px;">
            الاشتراك ده يعتبر <span class="highlight-can">سعر كنزايه 🥤</span>، بدل ما تبوظ صحتك بيها يومياً.. <br>
            لا هساعدك توصل لأحسن شكل وطبيعي 100%.
        </p>
        <a href="https://ipn.eg/S/maroabdeldayem/instapay/8hmZE1" target="_blank" class="btn btn-instapay">ادفع عبر InstaPay 💸</a>
        <a href="tel:01009397579" class="btn btn-vodafone">فودافون كاش: 01009397579 🔴</a>
        <a href="https://wa.me/201009397569" class="btn btn-whatsapp">أكد اشتراكك وتواصل معايا واتساب 📲</a>
    </div>
</div>

<footer>
    <div class="social-links">
        <a href="https://www.instagram.com/marwan_ahmedllll" target="_blank">Instagram</a>
        <a href="https://youtu.be/PruKMoBb6mg?si=fu8jccJi" target="_blank">YouTube</a>
    </div>
    <p style="margin-top:25px; color: #555;">&copy; 2026 MA Team - Coach Marwan Ahmed</p>
</footer>

<script>
    const revealElements = () => {
        const reveals = document.querySelectorAll('.reveal');
        const windowHeight = window.innerHeight;
        reveals.forEach(el => {
            const elementTop = el.getBoundingClientRect().top;
            if (elementTop < windowHeight - 100) { el.classList.add('active'); }
            else { el.classList.remove('active'); }
        });
    };
    window.addEventListener('scroll', revealElements);
    window.onload = revealElements;
</script>

</body>
</html>
