# soy-milk-ice-website
美軍豆乳冰官方介紹網站
<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>美軍豆乳冰 | 100% 台灣本土黃豆的純粹濃郁</title>
    <style>
        /* CSS Reset & Global Variables */
        :root {
            --primary-color: #6b4423;    /* 質感深木棕 */
            --secondary-color: #f7f2ea;  /* 柔和豆乳白 */
            --accent-color: #d97736;     /* 復古暖橘 */
            --text-main: #2b2b2b;        /* 深灰文字 */
            --text-light: #555555;       /* 次要文字 */
            --bg-light: #faf8f5;         /* 背景淺米色 */
            --card-bg: #ffffff;
            --max-width: 1100px;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, "Noto Sans TC", sans-serif;
            color: var(--text-main);
            background-color: var(--bg-light);
            line-height: 1.6;
        }

        a {
            text-decoration: none;
            color: inherit;
        }

        img {
            max-width: 100%;
            height: auto;
            display: block;
        }

        /* Header & Navigation */
        header {
            position: sticky;
            top: 0;
            background-color: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(8px);
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
            z-index: 1000;
        }

        .nav-container {
            max-width: var(--max-width);
            margin: 0 auto;
            padding: 1rem 1.5rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: bold;
            color: var(--primary-color);
            letter-spacing: 2px;
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 1.5rem;
        }

        .nav-links a {
            font-size: 0.95rem;
            font-weight: 500;
            color: var(--text-main);
            transition: color 0.3s ease;
        }

        .nav-links a:hover {
            color: var(--accent-color);
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(0, 0, 0, 0.45), rgba(0, 0, 0, 0.45)), 
                        url('input_file_3.png') center/cover no-repeat;
            color: #ffffff;
            text-align: center;
            padding: 9rem 1.5rem 7rem;
        }

        .hero-content {
            max-width: 800px;
            margin: 0 auto;
        }

        .hero h1 {
            font-size: 2.6rem;
            margin-bottom: 1.2rem;
            letter-spacing: 1px;
            line-height: 1.3;
            text-shadow: 0 2px 4px rgba(0,0,0,0.3);
        }

        .hero p {
            font-size: 1.2rem;
            margin-bottom: 2.5rem;
            opacity: 0.95;
            text-shadow: 0 1px 3px rgba(0,0,0,0.3);
        }

        .btn {
            display: inline-block;
            background-color: var(--accent-color);
            color: #ffffff;
            padding: 0.85rem 2.2rem;
            border-radius: 30px;
            font-weight: bold;
            transition: all 0.3s ease;
            box-shadow: 0 4px 10px rgba(0,0,0,0.15);
        }

        .btn:hover {
            background-color: #b85b1f;
            transform: translateY(-2px);
        }

        /* Layout Structure */
        section {
            padding: 5rem 1.5rem;
        }

        .section-container {
            max-width: var(--max-width);
            margin: 0 auto;
        }

        .section-title {
            text-align: center;
            font-size: 2rem;
            color: var(--primary-color);
            margin-bottom: 2.5rem;
            position: relative;
        }

        .section-title::after {
            content: '';
            display: block;
            width: 50px;
            height: 3px;
            background-color: var(--accent-color);
            margin: 0.6rem auto 0;
        }

        /* Brand Story Grid Layout */
        .story-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 3rem;
            align-items: center;
        }

        .story-img-wrap img {
            border-radius: 12px;
            box-shadow: 0 6px 18px rgba(0,0,0,0.08);
        }

        .story-text {
            font-size: 1.05rem;
            color: var(--text-light);
            line-height: 1.8;
        }

        /* Feature Cards */
        .features {
            background-color: var(--secondary-color);
        }

        .feature-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
        }

        .feature-card {
            background-color: #ffffff;
            padding: 2.5rem 1.5rem;
            border-radius: 12px;
            text-align: center;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.03);
        }

        .feature-card h3 {
            color: var(--primary-color);
            font-size: 1.25rem;
            margin-bottom: 1rem;
        }

        .feature-card p {
            color: var(--text-light);
            font-size: 0.95rem;
        }

        /* Menu Section */
        .menu-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
            gap: 2rem;
        }

        .menu-card {
            background: #ffffff;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.05);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            display: flex;
            flex-direction: column;
        }

        .menu-card:hover {
            transform: translateY(-6px);
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.1);
        }

        .menu-card-img {
            height: 220px;
            overflow: hidden;
        }

        .menu-card-img img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s ease;
        }

        .menu-card:hover .menu-card-img img {
            transform: scale(1.05);
        }

        .menu-card-info {
            padding: 1.5rem;
            display: flex;
            flex-direction: column;
            flex-grow: 1;
        }

        .menu-card-title {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 0.5rem;
        }

        .menu-card-title h3 {
            font-size: 1.2rem;
            color: var(--primary-color);
        }

        .price {
            color: var(--accent-color);
            font-weight: bold;
            font-size: 1.1rem;
        }

        .menu-card-desc {
            font-size: 0.9rem;
            color: var(--text-light);
            margin-top: 0.3rem;
        }

        /* Full Menu Gallery Section */
        .full-menu-section {
            background-color: var(--secondary-color);
        }

        .full-menu-wrapper {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 2rem;
            align-items: center;
        }

        .full-menu-img {
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 6px 18px rgba(0,0,0,0.08);
        }

        .full-menu-info h3 {
            font-size: 1.5rem;
            color: var(--primary-color);
            margin-bottom: 1rem;
        }

        .full-menu-info ul {
            list-style: none;
            line-height: 2;
            color: var(--text-light);
        }

        .full-menu-info ul li::before {
            content: "✓ ";
            color: var(--accent-color);
            font-weight: bold;
        }

        /* Info & Map Section */
        .info {
            background-color: #ffffff;
        }

        .info-content {
            display: grid;
            grid-template-columns: 1fr 1.2fr;
            gap: 2.5rem;
            align-items: center;
        }

        .info-text p {
            margin-bottom: 1.2rem;
            font-size: 1.05rem;
        }

        .info-text strong {
            color: var(--primary-color);
        }
        /* 社群連結按鈕樣式 */
        .social-links {
            display: flex;
            gap: 1rem;
            margin-top: 1.5rem;
            flex-wrap: wrap;
        }

        .social-btn {
            display: inline-flex;
            align-items: center;
            padding: 0.6rem 1.2rem;
            border-radius: 8px;
            font-weight: bold;
            font-size: 0.95rem;
            transition: all 0.3s ease;
            box-shadow: 0 2px 8px rgba(0,0,0,0.08);
        }

        .social-btn.ig {
            background: linear-gradient(45deg, #f09433 0%, #e6683c 25%, #dc2743 50%, #cc2366 75%, #bc1888 100%);
            color: #ffffff;
        }

        .social-btn.Threads {
            background-color: #000000;
            color: #ffffff;
        }

        .social-btn:hover {
            transform: translateY(-2px);
            opacity: 0.9;
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
        }

        .map-container {
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
            height: 350px;
        }

        .map-container iframe {
            width: 100%;
            height: 100%;
            border: 0;
        }

        /* Footer */
        footer {
            background-color: var(--primary-color);
            color: #ffffff;
            text-align: center;
            padding: 2.5rem 1.5rem;
            font-size: 0.9rem;
        }

        footer p {
            opacity: 0.9;
        }

        /* Responsive Design */
        @media (max-width: 850px) {
            .story-grid, .full-menu-wrapper, .info-content {
                grid-template-columns: 1fr;
            }

            .hero h1 {
                font-size: 2rem;
            }

            .nav-links {
                display: none;
            }
        }
    </style>
</head>
<body>

    <!-- 導覽列 -->
    <header>
        <div class="nav-container">
            <div class="logo">美軍豆乳冰</div>
            <ul class="nav-links">
                <li><a href="#story">品牌故事</a></li>
                <li><a href="#features">堅持與特色</a></li>
                <li><a href="#menu">招牌冰品</a></li>
                <li><a href="#full-menu">完整菜單</a></li>
                <li><a href="#info">門市資訊</a></li>
            </ul>
        </div>
    </header>

    <!-- 主頁 Hero （帶背景圖） -->
<section class="hero" style="
    background-image: linear-gradient(rgba(0, 0, 0, 0.5), rgba(0, 0, 0, 0.5)), url('https://cdn.phototourl.com/member/2026-09-22-574a72d1-f44d-48db-b5f2-3bac16edd9d5.png');
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    padding: 100px 20px;
    text-align: center;
    color: #ffffff;
">
    <div class="hero-content">
        <h1>100% 台灣本土黃豆的純粹濃郁<br>老宅眷村裡的香濃豆乳刨冰體驗</h1>
        <p>堅持每日現磨高濃度豆乳，不添加防腐劑與消泡劑。每一口，都是滿滿的大豆香氣與誠意。</p>
        <a href="#menu" class="btn">探索熱銷冰品</a>
    </div>
</section>
    </section>

    <!-- 品牌故事 -->
    <section id="story">
        <div class="section-container">
            <h2 class="section-title">品牌故事</h2>
            <div class="story-grid">
                <div class="story-img-wrap">
                    <img src="https://i.ibb.co/ZRsW7NWK/image.png" alt="台灣本土黃豆">
                </div>
                <div class="story-text">
                    <p>位在台中審計新村周邊老宅聚落的「美軍豆乳冰」，源於對台灣在地農業與健康飲食的堅持。</p>
                    <br>
                    <p>我們嚴選台灣契作非基因改造黃豆，以高於市面豆漿數倍濃度的「濃豆乳」為基底，結合台式傳統刨冰的清爽，打造出濃郁卻不甜膩的特色冰品。</p>
                    <br>
                    <p>在充滿歷史溫度的空間裡，獻上一碗充滿人情味與純粹豆香的誠意結晶。</p>
                </div>
            </div>
        </div>
    </section>

    <!-- 核心堅持 -->
    <section id="features" class="features">
        <div class="section-container">
            <h2 class="section-title">核心堅持</h2>
            <div class="feature-grid">
                <div class="feature-card">
                    <h3>100% 台灣本土黃豆</h3>
                    <p>支持在地農友契作，嚴選優質非基因改造大豆，口感香濃純淨。</p>
                </div>
                <div class="feature-card">
                    <h3>無添加純粹風味</h3>
                    <p>絕不使用消泡劑、防腐劑與人工香精，還原最自然的大豆原味。</p>
                </div>
                <div class="feature-card">
                    <h3>高濃度極致口感</h3>
                    <p>自家磨製高濃度豆乳製作冰磚與淋醬，入口綿密細緻。</p>
                </div>
            </div>
        </div>
    </section>

    <!-- 招牌冰品推薦 -->
    <section id="menu">
        <div class="section-container">
            <h2 class="section-title">熱銷招牌</h2>
            <div class="menu-grid">
                
                <div class="menu-card">
                    <div class="menu-card-img">
                        <img src="https://i.ibb.co/G4zVKK7Y/image.png" alt="抹茶豆乳冰">
                    </div>
                    <div class="menu-card-info">
                        <div class="menu-card-title">
                            <h3>抹茶豆乳冰</h3>
                            <span class="price">NT$ 145</span>
                        </div>
                        <p class="menu-card-desc">嚴選抹茶淋醬結合濃郁豆乳冰，搭配 Q 彈白玉與手煮紅豆。</p>
                    </div>
                </div>

                <div class="menu-card">
                    <div class="menu-card-img">
                        <img src="https://i.ibb.co/tpWJckm3/image.png" alt="芒果豆乳冰">
                    </div>
                    <div class="menu-card-info">
                        <div class="menu-card-title">
                            <h3>芒果豆乳冰</h3>
                            <span class="price">NT$ 190</span>
                        </div>
                        <p class="menu-card-desc">限定季節供應！鋪滿新鮮切塊芒果，搭配濃香豆乳淋醬與珍珠。</p>
                    </div>
                </div>

                <div class="menu-card">
                    <div class="menu-card-img">
                        <img src="https://i.ibb.co/MxnmnFyK/image.png" alt="草莓糖漿豆乳冰">
                    </div>
                    <div class="menu-card-info">
                        <div class="menu-card-title">
                            <h3>草莓糖漿豆乳冰</h3>
                            <span class="price">NT$ 120</span>
                        </div>
                        <p class="menu-card-desc">酸甜草莓淋醬結合細緻豆乳雪花，酸甜交織的誘人美味。</p>
                    </div>
                </div>

                <div class="menu-card">
                    <div class="menu-card-img">
                        <img src="https://i.ibb.co/4RWB2Jfx/image.png" alt="傳統手作豆花">
                    </div>
                    <div class="menu-card-info">
                        <div class="menu-card-title">
                            <h3>傳統手作豆花</h3>
                            <span class="price">NT$ 60 起</span>
                        </div>
                        <p class="menu-card-desc">滑順綿密豆花，可搭黑糖水、檸檬或香濃豆漿底，配料自由選。</p>
                    </div>
                </div>

               <div class="menu-card">
                    <div class="menu-card-img">
                        <img src="https://i.ibb.co/xKw3S40Z/image.png" alt="可可豆乳冰">
                    </div>
                    <div class="menu-card-info">
                        <div class="menu-card-title">
                            <h3>可可豆乳冰</h3>
                            <span class="price">NT$ 130</span>
                        </div>
                        <p class="menu-card-desc">淋上特調苦甜可可醬，甜而不膩，帶有濃郁可可香氣。</p>
                    </div>
                </div>

               <div class="menu-card">
                    <div class="menu-card-img">
                        <img src="https://i.ibb.co/1GmD4n7s/image.png" alt="原味豆乳冰">
                    </div>
                    <div class="menu-card-info">
                        <div class="menu-card-title">
                            <h3>原味豆乳冰</h3>
                            <span class="price">NT$ 85</span>
                        </div>
                        <p class="menu-card-desc">基底刨冰淋上自家熬煮的高濃度濃豆乳，入口即化，帶有溫和綿密的豆香，甜度適中且不鎖喉。</p>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- 完整菜單區塊 -->
    <section id="full-menu" class="full-menu-section">
        <div class="section-container">
            <h2 class="section-title">完整菜單價目</h2>
            <div class="full-menu-wrapper">
                <div class="full-menu-img">
                    <img src="https://i.ibb.co/NnjWYLq5/image.png" alt="美軍豆乳冰完整菜單">
                </div>
                <div class="full-menu-info">
                    <h3>多元豐富的豆乳甜品選擇</h3>
                    <ul>
                        <li><strong>招牌豆乳冰系列：</strong>原味、可可、抹茶、芒果（限定）、草莓糖漿</li>
                        <li><strong>享用杯系列：</strong>抹茶獨享杯、可可獨享杯，個人享用剛剛好</li>
                        <li><strong>手作豆花系列：</strong>豆漿豆花、檸檬豆花、黑糖水豆花、薑汁豆花、純紅豆湯豆花等</li>
                        <li><strong>豐富自由配料：</strong>紅豆、薏仁、地瓜、芋圓、珍珠、綠豆、抹茶凍、仙草等</li>
                        <li><strong>升級加價購：</strong>煉乳 (+10元)、冰淇淋 (+30元)、豆乳布丁 (+45元)</li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- 門市資訊與地圖 -->
    <section id="info" class="info">
        <div class="section-container">
            <h2 class="section-title">門市資訊</h2>
            <div class="info-content">
                <div class="info-text">
                    <p><strong>地址：</strong> 台中市西區昇平里民生路380-2號（審計新村周邊）</p>
                    <p><strong>營業時間：</strong>12:15 – 21:00（每週日公休，依現場或粉專公告為準）</p>
                    <p><strong>聯絡電話：</strong>0989-008-801</p>
                    <p><strong>貼心提醒：</strong>內用有低消限制，人潮眾多時請耐心等候。</p>

                  <!-- 新增社群連結欄位 -->
                    <p><strong>官方社群：</strong></p>
                    <div class="social-links">
                        <a href="https://www.instagram.com/twsoymilk/" target="_blank" class="social-btn ig">
                            追蹤 Instagram
                        </a>
                        <a href="https://www.threads.com/@twsoymilk?hl=zh-tw" target="_blank" class="social-btn fb">
                            追蹤 Threads
                        </a>
                    </div>
                </div>
                <div class="map-container">
                    <!-- 403臺中市西區昇平里民生路380-2號 地圖內嵌 -->
                    <iframe 
                        src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3640.852378393963!2d120.65882677610664!3d24.14182907840488!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x34693a23992b4507%3A0xb36a04bf58ed9e28!2zNDAzIHRhaWNodW5nIGNpdHksIHdlc3QgZGlzdHJpY3QsIG1pbnNoZW5nIHJkLCAzODAtMiBoc2lhbg!5e0!3m2!1szh-TW!2stw!4v1700000000000!5m2!1szh-TW!2stw" 
                        allowfullscreen="" 
                        loading="lazy" 
                        referrerpolicy="no-referrer-when-downgrade">
                    </iframe>
                </div>
            </div>
        </div>
    </section>

    <!-- 頁尾 -->
    <footer>
        <div class="section-container">
            <p>&copy; 美軍豆乳冰 All Rights Reserved.</p>
        </div>
    </footer>

</body>
</html>
