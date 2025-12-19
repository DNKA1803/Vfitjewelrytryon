# Vfitjewelrytryon
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>VFIT - Giải Pháp AR Thử Trang Sức Trực Tuyến</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            overflow-x: hidden;
            background: #0a0a0a;
            color: #fff;
        }

        /* Header & Navigation */
        header {
            position: fixed;
            top: 0;
            width: 100%;
            padding: 20px 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 1000;
            background: rgba(10, 10, 10, 0.95);
            backdrop-filter: blur(10px);
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }

        .logo {
            font-size: 32px;
            font-weight: bold;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            letter-spacing: 2px;
        }

        nav ul {
            display: flex;
            gap: 40px;
            list-style: none;
        }

        nav a {
            color: #fff;
            text-decoration: none;
            font-weight: 500;
            transition: all 0.3s;
            position: relative;
        }

        nav a:hover {
            color: #667eea;
        }

        nav a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            transition: width 0.3s;
        }

        nav a:hover::after {
            width: 100%;
        }

        /* Hero Section */
        .hero {
            height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            overflow: hidden;
            background: linear-gradient(135deg, #0a0a0a 0%, #1a1a2e 100%);
        }

        .hero::before {
            content: '';
            position: absolute;
            width: 500px;
            height: 500px;
            background: radial-gradient(circle, rgba(102, 126, 234, 0.3) 0%, transparent 70%);
            border-radius: 50%;
            top: -250px;
            right: -250px;
            animation: float 6s ease-in-out infinite;
        }

        .hero::after {
            content: '';
            position: absolute;
            width: 400px;
            height: 400px;
            background: radial-gradient(circle, rgba(118, 75, 162, 0.3) 0%, transparent 70%);
            border-radius: 50%;
            bottom: -200px;
            left: -200px;
            animation: float 8s ease-in-out infinite;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0) scale(1); }
            50% { transform: translateY(-30px) scale(1.1); }
        }

        .hero-content {
            text-align: center;
            z-index: 1;
            max-width: 900px;
            padding: 0 20px;
        }

        .hero h1 {
            font-size: 72px;
            margin-bottom: 20px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            animation: fadeInUp 1s ease-out;
        }

        .hero p {
            font-size: 24px;
            margin-bottom: 40px;
            color: #b8b8b8;
            animation: fadeInUp 1s ease-out 0.2s both;
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .cta-button {
            display: inline-block;
            padding: 18px 45px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: #fff;
            text-decoration: none;
            border-radius: 50px;
            font-weight: 600;
            font-size: 18px;
            transition: all 0.3s;
            box-shadow: 0 10px 30px rgba(102, 126, 234, 0.4);
            animation: fadeInUp 1s ease-out 0.4s both;
        }

        .cta-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 40px rgba(102, 126, 234, 0.6);
        }

        /* Section Styles */
        section {
            padding: 100px 5%;
            position: relative;
        }

        .section-title {
            text-align: center;
            font-size: 48px;
            margin-bottom: 60px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        /* About Section */
        .about-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            align-items: center;
            max-width: 1200px;
            margin: 0 auto;
        }

        .about-text h3 {
            font-size: 32px;
            margin-bottom: 20px;
            color: #667eea;
        }

        .about-text p {
            font-size: 18px;
            line-height: 1.8;
            color: #b8b8b8;
            margin-bottom: 15px;
        }

        .about-image {
            width: 100%;
            height: 400px;
            background: linear-gradient(135deg, rgba(102, 126, 234, 0.2) 0%, rgba(118, 75, 162, 0.2) 100%);
            border-radius: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 120px;
            position: relative;
            overflow: hidden;
        }

        .about-image::before {
            content: '💎';
            animation: rotate 10s linear infinite;
        }

        @keyframes rotate {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }

        /* Products Section */
        .products {
            background: linear-gradient(135deg, #1a1a2e 0%, #0a0a0a 100%);
        }

        .product-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 40px;
            max-width: 1200px;
            margin: 0 auto;
        }

        .product-card {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 20px;
            padding: 40px;
            text-align: center;
            transition: all 0.4s;
            border: 1px solid rgba(255, 255, 255, 0.1);
            position: relative;
            overflow: hidden;
        }

        .product-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(102, 126, 234, 0.2), transparent);
            transition: left 0.5s;
        }

        .product-card:hover::before {
            left: 100%;
        }

        .product-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 50px rgba(102, 126, 234, 0.3);
            border-color: rgba(102, 126, 234, 0.5);
        }

        .product-icon {
            font-size: 80px;
            margin-bottom: 20px;
        }

        .product-card h3 {
            font-size: 28px;
            margin-bottom: 15px;
            color: #667eea;
        }

        .product-card p {
            font-size: 16px;
            color: #b8b8b8;
            line-height: 1.6;
        }

        /* Try On Section */
        .tryon {
            background: #0a0a0a;
        }

        .tryon-container {
            max-width: 1000px;
            margin: 0 auto;
            text-align: center;
        }

        .tryon-demo {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 30px;
            padding: 60px;
            margin-top: 40px;
            border: 2px solid rgba(102, 126, 234, 0.3);
            position: relative;
        }

        .camera-placeholder {
            width: 100%;
            height: 500px;
            background: linear-gradient(135deg, rgba(102, 126, 234, 0.1) 0%, rgba(118, 75, 162, 0.1) 100%);
            border-radius: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 100px;
            margin-bottom: 30px;
            border: 2px dashed rgba(102, 126, 234, 0.5);
        }

        .tryon-controls {
            display: flex;
            gap: 20px;
            justify-content: center;
            flex-wrap: wrap;
        }

        .control-btn {
            padding: 15px 35px;
            background: rgba(102, 126, 234, 0.2);
            border: 2px solid #667eea;
            color: #fff;
            border-radius: 50px;
            font-size: 16px;
            cursor: pointer;
            transition: all 0.3s;
            font-weight: 600;
        }

        .control-btn:hover {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            transform: scale(1.05);
        }

        /* Features Section */
        .features {
            background: linear-gradient(135deg, #1a1a2e 0%, #0a0a0a 100%);
        }

        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
            max-width: 1200px;
            margin: 0 auto;
        }

        .feature-item {
            padding: 30px;
            text-align: center;
        }

        .feature-item .icon {
            font-size: 60px;
            margin-bottom: 20px;
            display: inline-block;
            animation: bounce 2s infinite;
        }

        @keyframes bounce {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }

        .feature-item h4 {
            font-size: 22px;
            margin-bottom: 10px;
            color: #667eea;
        }

        .feature-item p {
            color: #b8b8b8;
            line-height: 1.6;
        }

        /* Footer */
        footer {
            background: #000;
            padding: 40px 5%;
            text-align: center;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
        }

        footer p {
            color: #666;
            font-size: 14px;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .hero h1 { font-size: 48px; }
            .hero p { font-size: 18px; }
            .about-content { grid-template-columns: 1fr; }
            nav ul { flex-direction: column; gap: 20px; }
            header { flex-direction: column; gap: 20px; }
            .section-title { font-size: 36px; }
        }
    </style>
</head>
<body>
    <header>
        <div class="logo">VFIT</div>
        <nav>
            <ul>
                <li><a href="#home">Trang chủ</a></li>
                <li><a href="#about">Giới thiệu</a></li>
                <li><a href="#products">Sản phẩm</a></li>
                <li><a href="#tryon">Thử ngay</a></li>
                <li><a href="#features">Tính năng</a></li>
            </ul>
        </nav>
    </header>

    <section id="home" class="hero">
        <div class="hero-content">
            <h1>VFIT AR</h1>
            <p>Công nghệ AR hiện đại cho phép bạn thử trang sức trực tuyến một cách chân thực nhất</p>
            <a href="#tryon" class="cta-button">Trải nghiệm ngay</a>
        </div>
    </section>

    <section id="about">
        <h2 class="section-title">Giới thiệu về VFIT</h2>
        <div class="about-content">
            <div class="about-text">
                <h3>Giải pháp AR tiên phong</h3>
                <p>VFIT là nền tảng công nghệ AR hàng đầu trong lĩnh vực thời trang và trang sức, mang đến trải nghiệm mua sắm trực tuyến hoàn toàn mới.</p>
                <p>Với công nghệ nhận diện khuôn mặt 3D tiên tiến và thuật toán AI, chúng tôi giúp bạn thử đeo trang sức một cách chân thực ngay trên điện thoại hoặc máy tính.</p>
                <p>Không cần đến cửa hàng, bạn vẫn có thể tự tin lựa chọn món trang sức hoàn hảo cho mình.</p>
            </div>
            <div class="about-image"></div>
        </div>
    </section>

    <section id="products" class="products">
        <h2 class="section-title">Sản phẩm của chúng tôi</h2>
        <div class="product-grid">
            <div class="product-card">
                <div class="product-icon">💍</div>
                <h3>Nhẫn</h3>
                <p>Thử đeo nhẫn với công nghệ AR chính xác, xem sản phẩm trên tay bạn một cách chân thực nhất</p>
            </div>
            <div class="product-card">
                <div class="product-icon">👑</div>
                <h3>Dây chuyền</h3>
                <p>Trải nghiệm các mẫu dây chuyền đa dạng, từ sang trọng đến năng động, phù hợp với mọi phong cách</p>
            </div>
            <div class="product-card">
                <div class="product-icon">👂</div>
                <h3>Hoa tai</h3>
                <p>Khám phá bộ sưu tập hoa tai phong phú và tìm kiếm mẫu mã hoàn hảo cho khuôn mặt của bạn</p>
            </div>
            <div class="product-card">
                <div class="product-icon">⌚</div>
                <h3>Đồng hồ</h3>
                <p>Thử đồng hồ cao cấp trên cổ tay với độ chính xác tuyệt đối về kích thước và thiết kế</p>
            </div>
            <div class="product-card">
                <div class="product-icon">📿</div>
                <h3>Vòng tay</h3>
                <p>Xem trước vòng tay trên cổ tay của bạn với công nghệ 3D mapping chân thực</p>
            </div>
            <div class="product-card">
                <div class="product-icon">👓</div>
                <h3>Kính mắt</h3>
                <p>Thử kính mắt và kính râm để tìm kiếm kiểu dáng phù hợp nhất với gương mặt của bạn</p>
            </div>
        </div>
    </section>

    <section id="tryon" class="tryon">
        <h2 class="section-title">Thử trang sức ngay</h2>
        <div class="tryon-container">
            <p style="font-size: 18px; color: #b8b8b8; margin-bottom: 30px;">
                Sử dụng camera của bạn để trải nghiệm công nghệ AR thử trang sức trực tuyến
            </p>
            <div class="tryon-demo">
                <div class="camera-placeholder">📸</div>
                <div class="tryon-controls">
                    <button class="control-btn">Bật Camera</button>
                    <button class="control-btn">Chọn trang sức</button>
                    <button class="control-btn">Chụp ảnh</button>
                    <button class="control-btn">Chia sẻ</button>
                </div>
            </div>
        </div>
    </section>

    <section id="features" class="features">
        <h2 class="section-title">Tính năng nổi bật</h2>
        <div class="features-grid">
            <div class="feature-item">
                <div class="icon">🎯</div>
                <h4>Chính xác cao</h4>
                <p>Công nghệ AI và 3D mapping đảm bảo độ chính xác tuyệt đối</p>
            </div>
            <div class="feature-item">
                <div class="icon">⚡</div>
                <h4>Nhanh chóng</h4>
                <p>Trải nghiệm tức thì không cần chờ đợi hay cài đặt phức tạp</p>
            </div>
            <div class="feature-item">
                <div class="icon">🌐</div>
                <h4>Đa nền tảng</h4>
                <p>Hoạt động mượt mà trên mọi thiết bị và trình duyệt</p>
            </div>
            <div class="feature-item">
                <div class="icon">🎨</div>
                <h4>Thư viện đa dạng</h4>
                <p>Hàng nghìn mẫu trang sức từ các thương hiệu uy tín</p>
            </div>
            <div class="feature-item">
                <div class="icon">🔒</div>
                <h4>Bảo mật</h4>
                <p>Dữ liệu cá nhân được bảo vệ tuyệt đối</p>
            </div>
            <div class="feature-item">
                <div class="icon">💝</div>
                <h4>Miễn phí</h4>
                <p>Trải nghiệm công nghệ AR hoàn toàn miễn phí</p>
            </div>
        </div>
    </section>

    <footer>
        <p>&copy; 2024 VFIT - Giải pháp AR thử trang sức trực tuyến. All rights reserved.</p>
    </footer>

    <script>
        // Smooth scrolling
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({ behavior: 'smooth', block: 'start' });
                }
            });
        });

        // Add scroll effect to header
        window.addEventListener('scroll', () => {
            const header = document.querySelector('header');
            if (window.scrollY > 100) {
                header.style.padding = '15px 5%';
            } else {
                header.style.padding = '20px 5%';
            }
        });

        // Interactive try-on buttons
        const controlBtns = document.querySelectorAll('.control-btn');
        controlBtns.forEach(btn => {
            btn.addEventListener('click', function() {
                this.style.transform = 'scale(0.95)';
                setTimeout(() => {
                    this.style.transform = 'scale(1)';
                }, 100);
            });
        });
    </script>
</body>
</html>
