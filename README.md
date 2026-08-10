```html
<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Dog World | โลกของสุนัข</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        body {
            font-family: Arial, "Tahoma", sans-serif;
            color: #3d2b1f;
            background: #fffaf4;
        }

        /* NAVBAR */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            padding: 18px 8%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: rgba(255,255,255,0.95);
            z-index: 1000;
            box-shadow: 0 2px 15px rgba(0,0,0,0.08);
        }

        .logo {
            font-size: 26px;
            font-weight: bold;
            color: #d87932;
        }

        nav ul {
            display: flex;
            gap: 30px;
            list-style: none;
        }

        nav a {
            text-decoration: none;
            color: #3d2b1f;
            font-weight: bold;
        }

        nav a:hover {
            color: #d87932;
        }

        /* HERO */
        .hero {
            min-height: 100vh;
            padding: 120px 8% 70px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 50px;
            background: linear-gradient(135deg, #fff4e5, #ffe0b8);
        }

        .hero-text {
            max-width: 600px;
        }

        .hero-text span {
            color: #d87932;
            font-weight: bold;
        }

        .hero h1 {
            font-size: clamp(45px, 6vw, 75px);
            line-height: 1.05;
            margin: 15px 0;
        }

        .hero p {
            font-size: 19px;
            line-height: 1.8;
            color: #6b5748;
            margin-bottom: 30px;
        }

        .btn {
            display: inline-block;
            padding: 15px 30px;
            background: #d87932;
            color: white;
            text-decoration: none;
            border-radius: 30px;
            font-weight: bold;
            transition: 0.3s;
        }

        .btn:hover {
            background: #b95f20;
            transform: translateY(-3px);
        }

        .hero-dog {
            width: 420px;
            height: 420px;
            border-radius: 50%;
            background: #f3b26d;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 220px;
            box-shadow: 0 20px 50px rgba(0,0,0,0.15);
        }

        /* ABOUT */
        section {
            padding: 90px 8%;
        }

        .section-title {
            text-align: center;
            margin-bottom: 50px;
        }

        .section-title h2 {
            font-size: 42px;
            margin-bottom: 10px;
        }

        .section-title p {
            color: #806d5d;
        }

        .about {
            display: flex;
            align-items: center;
            gap: 60px;
        }

        .about-image {
            flex: 1;
            min-height: 330px;
            border-radius: 25px;
            background: #f7d2a5;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 150px;
        }

        .about-text {
            flex: 1;
        }

        .about-text h3 {
            font-size: 32px;
            margin-bottom: 20px;
        }

        .about-text p {
            line-height: 1.9;
            color: #6b5748;
        }

        /* BREEDS */
        .breeds {
            background: #fff2e2;
        }

        .cards {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 25px;
        }

        .card {
            background: white;
            border-radius: 20px;
            padding: 30px;
            text-align: center;
            box-shadow: 0 8px 25px rgba(0,0,0,0.08);
            transition: 0.3s;
        }

        .card:hover {
            transform: translateY(-8px);
        }

        .card-icon {
            font-size: 75px;
            margin-bottom: 15px;
        }

        .card h3 {
            font-size: 24px;
            margin-bottom: 10px;
        }

        .card p {
            color: #766456;
            line-height: 1.7;
        }

        /* CARE */
        .care-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 20px;
        }

        .care-item {
            padding: 30px 20px;
            text-align: center;
            background: #fff;
            border: 1px solid #f1dfca;
            border-radius: 18px;
        }

        .care-item .icon {
            font-size: 45px;
            margin-bottom: 15px;
        }

        .care-item h3 {
            margin-bottom: 10px;
        }

        .care-item p {
            color: #806d5d;
            font-size: 14px;
            line-height: 1.6;
        }

        /* CTA */
        .cta {
            text-align: center;
            background: #d87932;
            color: white;
        }

        .cta h2 {
            font-size: 42px;
            margin-bottom: 15px;
        }

        .cta p {
            margin-bottom: 25px;
            font-size: 18px;
        }

        .cta .btn {
            background: white;
            color: #d87932;
        }

        /* FOOTER */
        footer {
            text-align: center;
            padding: 25px;
            background: #2f2118;
            color: #fff;
        }

        /* RESPONSIVE */
        @media (max-width: 900px) {
            .hero {
                flex-direction: column;
                text-align: center;
                padding-top: 140px;
            }

            .hero-dog {
                width: 300px;
                height: 300px;
                font-size: 150px;
            }

            .about {
                flex-direction: column;
            }

            .cards {
                grid-template-columns: 1fr;
            }

            .care-grid {
                grid-template-columns: repeat(2, 1fr);
            }

            nav ul {
                display: none;
            }
        }

        @media (max-width: 500px) {
            .care-grid {
                grid-template-columns: 1fr;
            }

            .hero h1 {
                font-size: 45px;
            }
        }
    </style>
</head>

<body>

    <!-- NAVBAR -->
    <nav>
        <div class="logo">🐾 DOG WORLD</div>

        <ul>
            <li><a href="#home">หน้าแรก</a></li>
            <li><a href="#about">เกี่ยวกับสุนัข</a></li>
            <li><a href="#breeds">สายพันธุ์</a></li>
            <li><a href="#care">การดูแล</a></li>
        </ul>
    </nav>


    <!-- HERO -->
    <section class="hero" id="home">

        <div class="hero-text">
            <span>WELCOME TO DOG WORLD 🐾</span>

            <h1>
                เพื่อนที่ดีที่สุด<br>
                ของมนุษย์
            </h1>

            <p>
                สุนัขไม่ใช่เพียงสัตว์เลี้ยง แต่เป็นเพื่อน
                สมาชิกในครอบครัว และหนึ่งในสิ่งมีชีวิตที่
                มอบความสุขให้กับเราในทุก ๆ วัน
            </p>

            <a href="#breeds" class="btn">
                🐶 สำรวจสายพันธุ์
            </a>
        </div>

        <div class="hero-dog">
            🐕
        </div>

    </section>


    <!-- ABOUT -->
    <section id="about">

        <div class="section-title">
            <h2>ทำไมเราถึงรักสุนัข?</h2>
            <p>สุนัขคือเพื่อนที่อยู่เคียงข้างเราเสมอ</p>
        </div>

        <div class="about">

            <div class="about-image">
                🐕‍🦺
            </div>

            <div class="about-text">

                <h3>มากกว่าแค่สัตว์เลี้ยง ❤️</h3>

                <p>
                    สุนัขเป็นสัตว์ที่มีความซื่อสัตย์ ฉลาด
                    และสามารถสร้างความผูกพันกับมนุษย์ได้เป็นอย่างดี
                    พวกมันสามารถช่วยลดความเครียด เพิ่มความสุข
                    และทำให้ชีวิตประจำวันของเรามีสีสันมากขึ้น
                </p>

                <br>

                <p>
                    ไม่ว่าจะเป็นสุนัขพันธุ์เล็กหรือพันธุ์ใหญ่
                    ทุกตัวต่างมีเอกลักษณ์และบุคลิกที่แตกต่างกัน
                    การเลือกสุนัขที่เหมาะสมและดูแลพวกมันอย่างถูกต้อง
                    จะทำให้เราและน้องหมาอยู่ร่วมกันอย่างมีความสุข
                </p>

            </div>

        </div>

    </section>


    <!-- BREEDS -->
    <section class="breeds" id="breeds">

        <div class="section-title">
            <h2>สายพันธุ์ยอดนิยม</h2>
            <p>พบกับน้องหมาที่ได้รับความนิยมทั่วโลก</p>
        </div>

        <div class="cards">

            <div class="card">
                <div class="card-icon">🐕</div>
                <h3>Golden Retriever</h3>
                <p>
                    เป็นมิตร ฉลาด และเข้ากับคนง่าย
                    เหมาะสำหรับครอบครัว
                </p>
            </div>

            <div class="card">
                <div class="card-icon">🐕‍🦺</div>
                <h3>German Shepherd</h3>
                <p>
                    ฉลาด กล้าหาญ และมีความสามารถ
                    ในการเรียนรู้สูง
                </p>
            </div>

            <div class="card">
                <div class="card-icon">🐩</div>
                <h3>Poodle</h3>
                <p>
                    ฉลาด ร่าเริง และมีขนที่เป็นเอกลักษณ์
                    มีหลายขนาดให้เลือก
                </p>
            </div>

        </div>

    </section>


    <!-- CARE -->
    <section id="care">

        <div class="section-title">
            <h2>ดูแลน้องหมาอย่างไร?</h2>
            <p>4 สิ่งสำคัญที่เจ้าของควรใส่ใจ</p>
        </div>

        <div class="care-grid">

            <div class="care-item">
                <div class="icon">🍖</div>
                <h3>อาหาร</h3>
                <p>
                    เลือกอาหารให้เหมาะกับอายุ
                    ขนาด และความต้องการของสุนัข
                </p>
            </div>

            <div class="care-item">
                <div class="icon">🏃</div>
                <h3>ออกกำลังกาย</h3>
                <p>
                    พาสุนัขเดินเล่นหรือออกกำลังกาย
                    เพื่อให้ร่างกายแข็งแรง
                </p>
            </div>

            <div class="care-item">
                <div class="icon">🩺</div>
                <h3>สุขภาพ</h3>
                <p>
                    พาไปตรวจสุขภาพ ฉีดวัคซีน
                    และป้องกันเห็บหมัดอย่างสม่ำเสมอ
                </p>
            </div>

            <div class="care-item">
                <div class="icon">❤️</div>
                <h3>ความรัก</h3>
                <p>
                    ใช้เวลาเล่นและอยู่กับน้องหมา
                    เพื่อสร้างความผูกพัน
                </p>
            </div>

        </div>

    </section>


    <!-- CTA -->
    <section class="cta">

        <h2>พร้อมเปิดโลกของน้องหมาหรือยัง? 🐶</h2>

        <p>
            เรียนรู้ เข้าใจ และมอบชีวิตที่ดีที่สุดให้กับเพื่อนสี่ขาของเรา
        </p>

        <a href="#home" class="btn">
            🐾 กลับไปด้านบน
        </a>

    </section>


    <!-- FOOTER -->
    <footer>
        <p>© 2026 DOG WORLD | เว็บไซต์เกี่ยวกับสุนัข 🐾</p>
    </footer>

</body>
</html>
```
