<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>CÔNG TY TNHH MTV DỊCH VỤ QUẢNG CÁO TUẤN PHẠM | quangcaotuanpham.com</title>
    <meta name="description" content="CÔNG TY TNHH MTV DỊCH VỤ QUẢNG CÁO TUẤN PHẠM - Thiết kế, thi công bảng hiệu chữ nổi, hộp đèn, đèn LED, mặt dựng Alu chuyên nghiệp tại 163 Lê Thạch, An Khê, Đà Nẵng. Hotline: 0961.181.077">

    <!-- Open Graph / Social Share Thumbnail (Logo trang web khi gửi link) -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://quangcaotuanpham.com/">
    <meta property="og:site_name" content="Quảng Cáo Tuấn Phạm">
    <meta property="og:title" content="CÔNG TY TNHH MTV DỊCH VỤ QUẢNG CÁO TUẤN PHẠM - Đà Nẵng">
    <meta property="og:description" content="Chuyên thiết kế & thi công bảng hiệu chữ nổi, hộp đèn, LED ma trận, Neon Sign, mặt dựng Alu uy tín tại Đà Nẵng. Hotline: 0961.181.077">
    <meta property="og:image" content="https://drive.google.com/thumbnail?id=1ue1EJzlUC4oOvjHlK2gcdKVeTS6aoWGc&sz=w1000">
    <meta property="og:image:alt" content="Logo Công Ty TNHH MTV Dịch Vụ Quảng Cáo Tuấn Phạm">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="CÔNG TY TNHH MTV DỊCH VỤ QUẢNG CÁO TUẤN PHẠM">
    <meta name="twitter:description" content="Thiết kế, thi công bảng hiệu quảng cáo chuyên nghiệp tại Đà Nẵng - 0961.181.077">
    <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1ue1EJzlUC4oOvjHlK2gcdKVeTS6aoWGc&sz=w1000">
    <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1ue1EJzlUC4oOvjHlK2gcdKVeTS6aoWGc&sz=w256">

    <!-- Google Fonts: Inter chuẩn hiển thị Tiếng Việt rõ nét phong cách Flatsome -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            primary: '#0B2D5C',    /* Xanh navy đậm đồng bộ logo doanh nghiệp quảng cáo */
                            dark: '#071D3D',
                            accent: '#D92027',     /* Đỏ thương hiệu nổi bật chuẩn Flatsome */
                            accentHover: '#B5171D',
                            gold: '#E5A91F',
                            light: '#F6F8FB'
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* =========================================================
           1. THIẾT LẬP CHỐNG TRÀN VIỀN & KHUNG CHUẨN 98% DESKTOP
           ========================================================= */
        *, *::before, *::after {
            box-sizing: border-box;
        }

        html, body {
            width: 100%;
            max-width: 100%;
            margin: 0;
            padding: 0;
            overflow-x: hidden;
            font-family: 'Inter', sans-serif;
            color: #222222;
            background-color: #ffffff;
            scroll-behavior: smooth;
            -webkit-font-smoothing: antialiased;
        }

        /* Chiều ngang giao diện trên máy tính bằng 98% kích thước màn hình */
        .ux-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 10px;
            padding-right: 10px;
        }

        @media (min-width: 1024px) {
            .ux-container {
                width: 98%;
                max-width: 98%;
                padding-left: 12px;
                padding-right: 12px;
            }
        }

        /* =========================================================
           2. MENU DANH MỤC CHUẨN FLATSOME - KHÔNG XUỐNG DÒNG TÊN MỤC
           ========================================================= */
        .desktop-nav-list {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: center;
            gap: 2px 6px;
            list-style: none;
            margin: 0;
            padding: 0;
        }

        .desktop-nav-item {
            position: relative;
            flex-shrink: 0;
        }

        .desktop-nav-link {
            display: inline-flex;
            align-items: center;
            gap: 4px;
            white-space: nowrap; /* Đảm bảo tên danh mục không bao giờ tự xuống dòng */
            font-size: 12.5px;
            font-weight: 700;
            letter-spacing: 0.01em;
            text-transform: uppercase;
            padding: 11px 10px;
            color: #ffffff;
            transition: background-color 0.2s ease, color 0.2s ease;
            border-radius: 4px;
        }

        @media (min-width: 1280px) {
            .desktop-nav-link {
                font-size: 13px;
                padding: 12px 14px;
            }
        }

        .desktop-nav-link:hover,
        .desktop-nav-item:hover > .desktop-nav-link {
            background-color: rgba(255, 255, 255, 0.14);
            color: #FFD166;
        }

        /* Dropdown Flatsome */
        .nav-dropdown {
            position: absolute;
            top: 100%;
            left: 0;
            min-width: 250px;
            background: #ffffff;
            border: 1px solid #e5e7eb;
            border-top: 3px solid #D92027;
            border-radius: 0 0 8px 8px;
            box-shadow: 0 12px 28px rgba(11, 45, 92, 0.15);
            opacity: 0;
            visibility: hidden;
            transform: translateY(8px);
            transition: all 0.2s ease;
            z-index: 60;
            padding: 8px 0;
        }

        .desktop-nav-item:hover .nav-dropdown {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }

        /* Mega Menu cho Dịch vụ / Loại bảng hiệu */
        .nav-mega-dropdown {
            position: absolute;
            top: 100%;
            left: 50%;
            transform: translateX(-50%) translateY(8px);
            width: min(92vw, 960px);
            background: #ffffff;
            border: 1px solid #e5e7eb;
            border-top: 3px solid #D92027;
            border-radius: 0 0 10px 10px;
            box-shadow: 0 16px 36px rgba(11, 45, 92, 0.18);
            opacity: 0;
            visibility: hidden;
            transition: all 0.22s ease;
            z-index: 60;
            padding: 18px 20px;
        }

        .desktop-nav-item:hover .nav-mega-dropdown {
            opacity: 1;
            visibility: visible;
            transform: translateX(-50%) translateY(0);
        }

        /* =========================================================
           3. BANNER TỰ TRƯỢT 3 GIÂY (1920x1000 PC | 300x250 MOBILE)
           ========================================================= */
        .banner-outer-wrap {
            width: 100%;
            max-width: 100%;
            margin: 0 auto;
            display: flex;
            justify-content: center;
        }

        .hero-slider-box {
            position: relative;
            overflow: hidden;
            border-radius: 10px;
            background-color: #0B2D5C;
            box-shadow: 0 6px 20px rgba(11, 45, 92, 0.12);
            /* Mobile: chuẩn tỷ lệ 300 x 250 px, co giãn đẹp không tràn */
            width: 100%;
            max-width: 360px;
            aspect-ratio: 300 / 250;
        }

        @media (min-width: 640px) {
            .hero-slider-box {
                max-width: 100%;
                aspect-ratio: 1920 / 1000;
            }
        }

        @media (min-width: 1024px) {
            .hero-slider-box {
                width: 100%;
                max-width: 1920px;
                aspect-ratio: 1920 / 1000;
                border-radius: 12px;
            }
        }

        .hero-slides-track {
            display: flex;
            width: 100%;
            height: 100%;
            transition: transform 0.65s cubic-bezier(0.25, 0.8, 0.25, 1);
        }

        .hero-slide {
            position: relative;
            flex: 0 0 100%;
            width: 100%;
            height: 100%;
            overflow: hidden;
        }

        /* Vùng an toàn giúp toàn bộ chữ và hình nằm trọn trong banner, cách xa viền */
        .hero-safe-area {
            position: relative;
            z-index: 10;
            width: 100%;
            height: 100%;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 22px 30px; /* Mobile: cách xa 4 viền và nút mũi tên */
        }

        @media (min-width: 640px) {
            .hero-safe-area {
                padding: 36px 64px;
            }
        }

        @media (min-width: 1024px) {
            .hero-safe-area {
                padding: 48px 96px;
            }
        }

        /* =========================================================
           4. THẺ SẢN PHẨM CHUẨN THEME FLATSOME
           ========================================================= */
        .flatsome-section-title {
            position: relative;
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 2px solid #e5e7eb;
            margin-bottom: 16px;
            padding-bottom: 8px;
            gap: 10px;
        }

        .flatsome-section-title h2 {
            position: relative;
            margin: 0;
            font-size: 15px;
            font-weight: 800;
            text-transform: uppercase;
            color: #0B2D5C;
            line-height: 1.3;
        }

        @media (min-width: 768px) {
            .flatsome-section-title h2 {
                font-size: 17px;
            }
        }

        .flatsome-section-title h2::after {
            content: '';
            position: absolute;
            left: 0;
            bottom: -10px;
            width: 64px;
            height: 2px;
            background-color: #D92027;
        }

        .flatsome-product-card {
            background: #ffffff;
            border: 1px solid #eceef2;
            border-radius: 8px;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            transition: transform 0.22s ease, box-shadow 0.22s ease, border-color 0.22s ease;
            height: 100%;
        }

        .flatsome-product-card:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 24px rgba(11, 45, 92, 0.1);
            border-color: #cfd8e3;
        }

        .product-img-box {
            position: relative;
            width: 100%;
            aspect-ratio: 4 / 3;
            background-color: #f3f5f8;
            overflow: hidden;
        }

        .product-img-box img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.4s ease;
            display: block;
        }

        .flatsome-product-card:hover .product-img-box img {
            transform: scale(1.05);
        }

        /* % Giảm giá chuẩn Flatsome nằm góc trái bên trên */
        .flatsome-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 5;
            background-color: #D92027;
            color: #ffffff;
            font-size: 11px;
            font-weight: 700;
            line-height: 1;
            min-width: 38px;
            height: 38px;
            border-radius: 9999px;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 3px 8px rgba(217, 32, 39, 0.35);
            pointer-events: none;
        }

        @media (max-width: 639px) {
            .flatsome-sale-badge {
                min-width: 32px;
                height: 32px;
                font-size: 10px;
                top: 6px;
                left: 6px;
            }
        }

        /* Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn, không cắt mất chữ */
        .flatsome-product-title {
            font-size: 12.5px;
            font-weight: 600;
            color: #2c333a;
            line-height: 1.4;
            margin: 0 0 6px 0;
            word-wrap: break-word;
            overflow-wrap: break-word;
            transition: color 0.2s ease;
        }

        @media (min-width: 768px) {
            .flatsome-product-title {
                font-size: 13.5px;
            }
        }

        .flatsome-product-card:hover .flatsome-product-title {
            color: #0B2D5C;
        }

        /* Giá và giá gốc chuẩn Flatsome */
        .flatsome-price-wrap {
            display: flex;
            flex-wrap: wrap;
            align-items: baseline;
            gap: 4px 7px;
            margin-top: auto;
            padding-top: 4px;
        }

        .flatsome-price-old {
            font-size: 11px;
            color: #8c95a0;
            text-decoration: line-through;
            font-weight: 400;
        }

        .flatsome-price-sale {
            font-size: 13px;
            color: #D92027;
            font-weight: 700;
        }

        @media (min-width: 768px) {
            .flatsome-price-old {
                font-size: 12px;
            }
            .flatsome-price-sale {
                font-size: 14px;
            }
        }

        /* =========================================================
           5. NÚT LIÊN HỆ NỔI BẬT (ZALO - FACEBOOK - HOTLINE)
           ========================================================= */
        .floating-contact-bar {
            position: fixed;
            right: 12px;
            bottom: 18px;
            z-index: 90;
            display: flex;
            flex-direction: column;
            align-items: flex-end;
            gap: 10px;
        }

        @media (min-width: 768px) {
            .floating-contact-bar {
                right: 18px;
                bottom: 24px;
                gap: 12px;
            }
        }

        .float-btn {
            position: relative;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            border-radius: 9999px;
            color: #ffffff;
            text-decoration: none;
            box-shadow: 0 6px 16px rgba(0, 0, 0, 0.22);
            transition: transform 0.2s ease, box-shadow 0.2s ease;
        }

        .float-btn:hover {
            transform: scale(1.06);
        }

        .float-icon-circle {
            width: 44px;
            height: 44px;
            border-radius: 9999px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 19px;
            flex-shrink: 0;
        }

        @media (min-width: 768px) {
            .float-icon-circle {
                width: 48px;
                height: 48px;
                font-size: 21px;
            }
        }

        @keyframes pulseRing {
            0% {
                transform: scale(0.95);
                opacity: 0.75;
            }
            70% {
                transform: scale(1.38);
                opacity: 0;
            }
            100% {
                transform: scale(1.38);
                opacity: 0;
            }
        }

        .pulse-hotline::before {
            content: '';
            position: absolute;
            inset: 0;
            border-radius: 9999px;
            background-color: #D92027;
            z-index: -1;
            animation: pulseRing 1.8s infinite;
        }

        /* Thanh cuộn ngang danh mục trên mobile mượt mà */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="bg-white text-slate-800">

    <!-- =========================================================
         HEADER CHUẨN FLATSOME (2 HÀNG: TRÊN LOGO + TÌM KIẾM + GIỎ HÀNG | DƯỚI DANH MỤC)
         Không hiển thị thanh UX Builder & Không để nút Gọi ngay tránh tràn viền
         ========================================================= -->
    <header id="site-header" class="sticky top-0 z-50 bg-white shadow-sm border-b border-slate-200 w-full">

        <!-- HÀNG TRÊN: Menu mobile + Logo nhỏ gọn + Thanh tìm kiếm + Giỏ hàng -->
        <div class="ux-container py-2 md:py-2.5">
            <div class="flex items-center justify-between gap-2 md:gap-4 w-full">

                <!-- Nút mở danh mục trên điện thoại -->
                <button id="open-mobile-menu" type="button" aria-label="Mở danh mục"
                    class="lg:hidden flex items-center justify-center w-10 h-10 rounded-lg border border-slate-200 text-brand-primary hover:bg-slate-50 flex-shrink-0">
                    <i class="fa-solid fa-bars text-lg"></i>
                </button>

                <!-- Logo thu gọn nhỏ lại, giữ tỷ lệ sắc nét -->
                <a href="#trang-chu" class="flex items-center gap-2 flex-shrink-0 group" title="CÔNG TY TNHH MTV DỊCH VỤ QUẢNG CÁO TUẤN PHẠM">
                    <img
                        src="https://drive.google.com/thumbnail?id=1ue1EJzlUC4oOvjHlK2gcdKVeTS6aoWGc&sz=w400"
                        data-gdrive-id="1ue1EJzlUC4oOvjHlK2gcdKVeTS6aoWGc"
                        onerror="handleDriveImgError(this)"
                        alt="Logo Quảng Cáo Tuấn Phạm"
                        class="h-9 sm:h-10 md:h-11 w-auto max-w-[115px] sm:max-w-[140px] object-contain rounded"
                    >
                    <div class="hidden xl:flex flex-col leading-tight">
                        <span class="text-xs font-extrabold text-brand-primary tracking-tight uppercase">QUẢNG CÁO TUẤN PHẠM</span>
                        <span class="text-[11px] font-medium text-slate-500">quangcaotuanpham.com</span>
                    </div>
                </a>

                <!-- Ô tìm kiếm sản phẩm / dịch vụ -->
                <form id="header-search-form" class="flex-1 max-w-xl mx-1 sm:mx-2">
                    <div class="relative flex items-center w-full">
                        <input
                            id="search-input"
                            type="text"
                            placeholder="Tìm bảng hiệu, chữ nổi, hộp đèn, LED..."
                            class="w-full h-9 md:h-10 pl-3.5 pr-10 text-xs sm:text-sm bg-slate-50 border border-slate-300 rounded-full focus:outline-none focus:border-brand-primary focus:bg-white transition"
                        >
                        <button type="submit" aria-label="Tìm kiếm"
                            class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 md:w-8 md:h-8 rounded-full bg-brand-primary hover:bg-brand-accent text-white flex items-center justify-center transition">
                            <i class="fa-solid fa-magnifying-glass text-xs"></i>
                        </button>
                    </div>
                </form>

                <!-- Nút Giỏ hàng chuẩn Flatsome -->
                <button id="open-cart-btn" type="button" aria-label="Giỏ hàng"
                    class="relative inline-flex items-center gap-2 px-2.5 sm:px-3.5 h-9 md:h-10 rounded-full border border-slate-200 bg-slate-50 hover:border-brand-primary hover:bg-white text-brand-primary transition flex-shrink-0">
                    <span class="hidden sm:inline text-xs font-bold uppercase">Giỏ hàng</span>
                    <span class="relative inline-flex items-center justify-center">
                        <i class="fa-solid fa-bag-shopping text-base md:text-lg"></i>
                        <span id="cart-count-badge"
                            class="absolute -top-2 -right-2.5 min-w-[18px] h-[18px] px-1 rounded-full bg-brand-accent text-white text-[10px] font-bold flex items-center justify-center">
                            0
                        </span>
                    </span>
                </button>

            </div>
        </div>

        <!-- HÀNG DƯỚI: THANH DANH MỤC TRÊN MÁY TÍNH (Chữ nhỏ gọn, 1 hàng liền mạch, không xuống dòng tên danh mục) -->
        <nav class="hidden lg:block bg-brand-primary border-t border-brand-dark w-full" aria-label="Danh mục chính">
            <div class="ux-container">
                <ul class="desktop-nav-list">
                    <li class="desktop-nav-item">
                        <a href="#trang-chu" class="desktop-nav-link">TRANG CHỦ</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#gioi-thieu" class="desktop-nav-link">GIỚI THIỆU</a>
                    </li>

                    <!-- Mega Menu Dịch Vụ / Loại Bảng Hiệu -->
                    <li class="desktop-nav-item">
                        <a href="#dich-vu" class="desktop-nav-link">
                            <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
                            <i class="fa-solid fa-chevron-down text-[10px]"></i>
                        </a>
                        <div class="nav-mega-dropdown">
                            <div class="grid grid-cols-5 gap-4 text-left">
                                <div>
                                    <a href="#nhom-chu-noi" class="block text-xs font-extrabold uppercase text-brand-primary border-b border-slate-200 pb-1.5 mb-2 hover:text-brand-accent">Bảng hiệu chữ nổi</a>
                                    <ul class="space-y-1.5 text-xs text-slate-600">
                                        <li><a href="#nhom-chu-noi" class="hover:text-brand-accent block">Chữ nổi Mica (có đèn / không đèn)</a></li>
                                        <li><a href="#nhom-chu-noi" class="hover:text-brand-accent block">Chữ nổi Inox (vàng gương, trắng xước...)</a></li>
                                        <li><a href="#nhom-chu-noi" class="hover:text-brand-accent block">Chữ nổi Tôn sơn tĩnh điện</a></li>
                                        <li><a href="#nhom-chu-noi" class="hover:text-brand-accent block">Chữ nổi Alu</a></li>
                                    </ul>
                                </div>
                                <div>
                                    <a href="#nhom-hop-den" class="block text-xs font-extrabold uppercase text-brand-primary border-b border-slate-200 pb-1.5 mb-2 hover:text-brand-accent">Bảng hiệu hộp đèn</a>
                                    <ul class="space-y-1.5 text-xs text-slate-600">
                                        <li><a href="#nhom-hop-den" class="hover:text-brand-accent block">Hộp đèn bạt Hiflex / bạt 3M</a></li>
                                        <li><a href="#nhom-hop-den" class="hover:text-brand-accent block">Hộp đèn Mica hút nổi (tròn, vuông, elip)</a></li>
                                        <li><a href="#nhom-hop-den" class="hover:text-brand-accent block">Hộp đèn siêu mỏng (tranh điện)</a></li>
                                        <li><a href="#nhom-hop-den" class="hover:text-brand-accent block">Hộp đèn LED vẫy</a></li>
                                    </ul>
                                </div>
                                <div>
                                    <a href="#nhom-led" class="block text-xs font-extrabold uppercase text-brand-primary border-b border-slate-200 pb-1.5 mb-2 hover:text-brand-accent">Đèn LED &amp; Điện tử</a>
                                    <ul class="space-y-1.5 text-xs text-slate-600">
                                        <li><a href="#nhom-led" class="hover:text-brand-accent block">Bảng hiệu LED ma trận (chạy chữ)</a></li>
                                        <li><a href="#nhom-led" class="hover:text-brand-accent block">Đèn LED Neon Sign nghệ thuật</a></li>
                                        <li><a href="#nhom-led" class="hover:text-brand-accent block">Màn hình LED quảng cáo</a></li>
                                    </ul>
                                </div>
                                <div>
                                    <a href="#nhom-mat-dung" class="block text-xs font-extrabold uppercase text-brand-primary border-b border-slate-200 pb-1.5 mb-2 hover:text-brand-accent">Mặt dựng &amp; Nội ngoại thất</a>
                                    <ul class="space-y-1.5 text-xs text-slate-600">
                                        <li><a href="#nhom-mat-dung" class="hover:text-brand-accent block">Ốp mặt dựng Alu (Aluminium)</a></li>
                                        <li><a href="#nhom-mat-dung" class="hover:text-brand-accent block">Vách ngăn CNC / Cắt khắc Laser</a></li>
                                        <li><a href="#nhom-mat-dung" class="hover:text-brand-accent block">Tranh dán tường, decal kính</a></li>
                                    </ul>
                                </div>
                                <div>
                                    <a href="#nhom-nganh-nghe" class="block text-xs font-extrabold uppercase text-brand-primary border-b border-slate-200 pb-1.5 mb-2 hover:text-brand-accent">Dịch vụ theo ngành nghề</a>
                                    <ul class="space-y-1.5 text-xs text-slate-600">
                                        <li><a href="#nhom-nganh-nghe" class="hover:text-brand-accent block">Bảng hiệu Spa / Thẩm mỹ viện</a></li>
                                        <li><a href="#nhom-nganh-nghe" class="hover:text-brand-accent block">Bảng hiệu Quán Cafe / Nhà hàng</a></li>
                                        <li><a href="#nhom-nganh-nghe" class="hover:text-brand-accent block">Bảng hiệu Shop thời trang / Showroom</a></li>
                                        <li><a href="#nhom-nganh-nghe" class="hover:text-brand-accent block">Bảng hiệu Công ty / Nhà xưởng</a></li>
                                    </ul>
                                </div>
                            </div>
                        </div>
                    </li>

                    <!-- Dropdown Dự án đã làm -->
                    <li class="desktop-nav-item">
                        <a href="#du-an" class="desktop-nav-link">
                            <span>DỰ ÁN ĐÃ LÀM</span>
                            <i class="fa-solid fa-chevron-down text-[10px]"></i>
                        </a>
                        <ul class="nav-dropdown text-xs text-slate-700">
                            <li><a href="#du-an" class="block px-4 py-2 hover:bg-slate-50 hover:text-brand-accent font-medium">Bảng hiệu mặt tiền / Mặt dựng Alu</a></li>
                            <li><a href="#du-an" class="block px-4 py-2 hover:bg-slate-50 hover:text-brand-accent font-medium">Hộp đèn / LED vẫy</a></li>
                            <li><a href="#du-an" class="block px-4 py-2 hover:bg-slate-50 hover:text-brand-accent font-medium">Backdrop lễ tân / Văn phòng</a></li>
                            <li><a href="#du-an" class="block px-4 py-2 hover:bg-slate-50 hover:text-brand-accent font-medium">Chữ nổi nghệ thuật / Neon Sign</a></li>
                        </ul>
                    </li>

                    <li class="desktop-nav-item">
                        <a href="#bang-gia" class="desktop-nav-link">BẢNG GIÁ</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#tin-tuc" class="desktop-nav-link">TIN TỨC</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#lien-he" class="desktop-nav-link">LIÊN HỆ</a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Thanh truy cập danh mục nhanh gọn trên điện thoại (cuộn ngang mượt, không tràn trang) -->
        <div class="lg:hidden bg-brand-primary border-t border-brand-dark w-full">
            <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar px-2.5 py-2">
                <a href="#nhom-chu-noi" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-white/15 text-white text-[11px] font-semibold">Chữ nổi</a>
                <a href="#nhom-hop-den" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-white/15 text-white text-[11px] font-semibold">Hộp đèn</a>
                <a href="#nhom-led" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-white/15 text-white text-[11px] font-semibold">Đèn LED</a>
                <a href="#nhom-mat-dung" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-white/15 text-white text-[11px] font-semibold">Mặt dựng Alu</a>
                <a href="#nhom-nganh-nghe" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-white/15 text-white text-[11px] font-semibold">Theo ngành nghề</a>
                <a href="#du-an" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-white/15 text-white text-[11px] font-semibold">Dự án</a>
                <a href="#bang-gia" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-white/15 text-white text-[11px] font-semibold">Bảng giá</a>
                <a href="#tin-tuc" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-white/15 text-white text-[11px] font-semibold">Tin tức</a>
                <a href="#lien-he" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-brand-accent text-white text-[11px] font-semibold">Báo giá</a>
            </div>
        </div>
    </header>

    <!-- =========================================================
         MENU TRƯỢT OFF-CANVAS CHUẨN FLATSOME CHO ĐIỆN THOẠI
         ========================================================= -->
    <div id="mobile-menu-overlay" class="fixed inset-0 bg-black/50 z-[95] hidden transition-opacity"></div>
    <aside id="mobile-menu-drawer" class="fixed top-0 left-0 bottom-0 w-[85%] max-w-[320px] bg-white z-[100] transform -translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
        <div class="flex items-center justify-between px-4 py-3 bg-brand-primary text-white">
            <span class="text-xs font-extrabold uppercase tracking-wide">Danh mục trang web</span>
            <button id="close-mobile-menu" type="button" aria-label="Đóng menu" class="w-8 h-8 rounded-full bg-white/15 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>
        <div class="flex-1 overflow-y-auto py-2 px-3 divide-y divide-slate-100 text-sm">
            <a href="#trang-chu" class="mobile-nav-link block py-2.5 font-bold text-brand-primary">TRANG CHỦ</a>
            <a href="#gioi-thieu" class="mobile-nav-link block py-2.5 font-bold text-slate-700">GIỚI THIỆU</a>

            <!-- Accordion Dịch vụ -->
            <div class="py-1">
                <button type="button" class="accordion-toggle w-full flex items-center justify-between py-2 font-bold text-slate-700">
                    <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
                    <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
                </button>
                <div class="accordion-content hidden pl-3 pb-2 space-y-2 text-xs text-slate-600">
                    <div>
                        <a href="#nhom-chu-noi" class="mobile-nav-link font-bold text-brand-primary block py-1">Bảng hiệu chữ nổi</a>
                        <div class="pl-2 space-y-1 text-slate-500">
                            <a href="#nhom-chu-noi" class="mobile-nav-link block">- Chữ nổi Mica (có đèn / không đèn)</a>
                            <a href="#nhom-chu-noi" class="mobile-nav-link block">- Chữ nổi Inox (vàng gương, trắng xước...)</a>
                            <a href="#nhom-chu-noi" class="mobile-nav-link block">- Chữ nổi Tôn sơn tĩnh điện</a>
                            <a href="#nhom-chu-noi" class="mobile-nav-link block">- Chữ nổi Alu</a>
                        </div>
                    </div>
                    <div>
                        <a href="#nhom-hop-den" class="mobile-nav-link font-bold text-brand-primary block py-1">Bảng hiệu hộp đèn</a>
                        <div class="pl-2 space-y-1 text-slate-500">
                            <a href="#nhom-hop-den" class="mobile-nav-link block">- Hộp đèn bạt Hiflex / bạt 3M</a>
                            <a href="#nhom-hop-den" class="mobile-nav-link block">- Hộp đèn Mica hút nổi</a>
                            <a href="#nhom-hop-den" class="mobile-nav-link block">- Hộp đèn siêu mỏng (tranh điện)</a>
                            <a href="#nhom-hop-den" class="mobile-nav-link block">- Hộp đèn LED vẫy</a>
                        </div>
                    </div>
                    <div>
                        <a href="#nhom-led" class="mobile-nav-link font-bold text-brand-primary block py-1">Bảng hiệu đèn LED &amp; Điện tử</a>
                        <div class="pl-2 space-y-1 text-slate-500">
                            <a href="#nhom-led" class="mobile-nav-link block">- Bảng hiệu LED ma trận (chạy chữ)</a>
                            <a href="#nhom-led" class="mobile-nav-link block">- Đèn LED Neon Sign nghệ thuật</a>
                            <a href="#nhom-led" class="mobile-nav-link block">- Màn hình LED quảng cáo</a>
                        </div>
                    </div>
                    <div>
                        <a href="#nhom-mat-dung" class="mobile-nav-link font-bold text-brand-primary block py-1">Mặt dựng &amp; Trang trí nội ngoại thất</a>
                        <div class="pl-2 space-y-1 text-slate-500">
                            <a href="#nhom-mat-dung" class="mobile-nav-link block">- Ốp mặt dựng Alu (Aluminium)</a>
                            <a href="#nhom-mat-dung" class="mobile-nav-link block">- Vách ngăn CNC / Cắt khắc Laser</a>
                            <a href="#nhom-mat-dung" class="mobile-nav-link block">- Tranh dán tường, decal kính</a>
                        </div>
                    </div>
                    <div>
                        <a href="#nhom-nganh-nghe" class="mobile-nav-link font-bold text-brand-primary block py-1">Dịch vụ theo ngành nghề</a>
                        <div class="pl-2 space-y-1 text-slate-500">
                            <a href="#nhom-nganh-nghe" class="mobile-nav-link block">- Bảng hiệu Spa / Thẩm mỹ viện</a>
                            <a href="#nhom-nganh-nghe" class="mobile-nav-link block">- Bảng hiệu Quán Cafe / Nhà hàng</a>
                            <a href="#nhom-nganh-nghe" class="mobile-nav-link block">- Bảng hiệu Shop thời trang / Showroom</a>
                            <a href="#nhom-nganh-nghe" class="mobile-nav-link block">- Bảng hiệu Công ty / Nhà xưởng</a>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Accordion Dự án -->
            <div class="py-1">
                <button type="button" class="accordion-toggle w-full flex items-center justify-between py-2 font-bold text-slate-700">
                    <span>DỰ ÁN ĐÃ LÀM</span>
                    <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
                </button>
                <div class="accordion-content hidden pl-3 pb-2 space-y-1.5 text-xs text-slate-600">
                    <a href="#du-an" class="mobile-nav-link block py-0.5">- Bảng hiệu mặt tiền / Mặt dựng Alu</a>
                    <a href="#du-an" class="mobile-nav-link block py-0.5">- Hộp đèn / LED vẫy</a>
                    <a href="#du-an" class="mobile-nav-link block py-0.5">- Backdrop lễ tân / Văn phòng</a>
                    <a href="#du-an" class="mobile-nav-link block py-0.5">- Chữ nổi nghệ thuật / Neon Sign</a>
                </div>
            </div>

            <a href="#bang-gia" class="mobile-nav-link block py-2.5 font-bold text-slate-700">BẢNG GIÁ</a>
            <a href="#tin-tuc" class="mobile-nav-link block py-2.5 font-bold text-slate-700">TIN TỨC</a>
            <a href="#lien-he" class="mobile-nav-link block py-2.5 font-bold text-slate-700">LIÊN HỆ</a>
        </div>
        <div class="p-3 bg-slate-50 border-t border-slate-200 text-xs text-slate-600 space-y-1">
            <p class="font-bold text-brand-primary">QUẢNG CÁO TUẤN PHẠM</p>
            <p><i class="fa-solid fa-location-dot text-brand-accent mr-1.5"></i>163 Lê Thạch, An Khê, Đà Nẵng</p>
            <p><i class="fa-solid fa-phone text-brand-accent mr-1.5"></i>0961.181.077</p>
        </div>
    </aside>

    <!-- =========================================================
         NỘI DUNG CHÍNH TRANG CHỦ
         ========================================================= -->
    <main id="trang-chu" class="w-full">

        <!-- =====================================================
             UX SECTION 1: 2 ẢNH BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (3 GIÂY)
             Máy tính: tỷ lệ 1920 x 1000 px | Điện thoại: tỷ lệ 300 x 250 px
             Chữ nổi bật, cách xa 4 viền, không bị cắt hay thiếu chữ
             ===================================================== -->
        <section class="pt-3 pb-4 md:py-4 bg-slate-50 w-full">
            <div class="ux-container">
                <div class="banner-outer-wrap">
                    <div id="hero-slider" class="hero-slider-box">
                        <div id="hero-track" class="hero-slides-track">

                            <!-- BANNER 1 -->
                            <div class="hero-slide" style="background: linear-gradient(125deg, #071D3D 0%, #0B2D5C 52%, #8F151A 100%);">
                                <!-- Ảnh nền thực tế làm mờ nhẹ có lớp phủ tối để chữ luôn cực nổi bật -->
                                <img
                                    src="https://drive.google.com/thumbnail?id=1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN&sz=w1600"
                                    data-gdrive-id="1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN"
                                    onerror="handleDriveImgError(this)"
                                    alt="Thi công bảng hiệu quảng cáo Tuấn Phạm Đà Nẵng"
                                    class="absolute inset-0 w-full h-full object-cover opacity-25 mix-blend-luminosity"
                                >
                                <!-- Lớp phủ tăng tương phản -->
                                <div class="absolute inset-0" style="background: linear-gradient(95deg, rgba(7,29,61,0.92) 0%, rgba(11,45,92,0.80) 58%, rgba(7,29,61,0.68) 100%);"></div>

                                <!-- Khung nội dung an toàn cách xa viền banner -->
                                <div class="hero-safe-area">
                                    <div class="w-full max-w-6xl mx-auto grid grid-cols-1 md:grid-cols-12 gap-4 md:gap-8 items-center">
                                        <!-- Cột chữ chính nổi bật -->
                                        <div class="md:col-span-7 text-center md:text-left text-white space-y-2 sm:space-y-3 lg:space-y-5">
                                            <p class="text-[10px] sm:text-xs lg:text-sm font-bold tracking-widest uppercase text-amber-300">
                                                CÔNG TY TNHH MTV DỊCH VỤ QUẢNG CÁO TUẤN PHẠM
                                            </p>
                                            <h1 class="text-base sm:text-2xl md:text-3xl lg:text-5xl font-extrabold uppercase leading-snug lg:leading-tight drop-shadow">
                                                THIẾT KẾ &amp; THI CÔNG<br>
                                                <span class="text-amber-300">BẢNG HIỆU QUẢNG CÁO</span> ĐÀ NẴNG
                                            </h1>
                                            <p class="text-[11px] sm:text-sm lg:text-lg text-slate-100 leading-relaxed max-w-xl mx-auto md:mx-0">
                                                Chữ nổi Mica, Inox 304, Mặt dựng Alu, Hộp đèn &amp; LED điện tử. Gia công trực tiếp tại xưởng — bảo hành dài hạn.
                                            </p>
                                            <div class="pt-1 sm:pt-2 flex flex-wrap items-center justify-center md:justify-start gap-2 sm:gap-3">
                                                <a href="#form-bao-gia"
                                                   class="inline-flex items-center gap-1.5 px-4 sm:px-6 py-2 sm:py-3 rounded-full bg-brand-accent hover:bg-brand-accentHover text-white text-[11px] sm:text-sm lg:text-base font-bold shadow-lg transition">
                                                    <span>NHẬN BÁO GIÁ NGAY</span>
                                                    <i class="fa-solid fa-arrow-right text-xs"></i>
                                                </a>
                                                <a href="#dich-vu"
                                                   class="hidden sm:inline-flex items-center gap-1.5 px-5 py-2.5 lg:py-3 rounded-full bg-white/15 hover:bg-white/25 border border-white/40 text-white text-sm lg:text-base font-semibold transition">
                                                    XEM MẪU BẢNG HIỆU
                                                </a>
                                            </div>
                                        </div>

                                        <!-- Cột hình ảnh sản phẩm thực tế đặt gọn trong khung banner trên máy tính/tablet -->
                                        <div class="hidden md:grid md:col-span-5 grid-cols-2 gap-3 lg:gap-4">
                                            <div class="rounded-xl overflow-hidden border-2 border-white/25 shadow-xl aspect-[4/3] bg-slate-900">
                                                <img
                                                    src="https://drive.google.com/thumbnail?id=1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut&sz=w800"
                                                    data-gdrive-id="1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut"
                                                    onerror="handleDriveImgError(this)"
                                                    alt="Chữ nổi mica vàng viền inox"
                                                    class="w-full h-full object-cover"
                                                >
                                            </div>
                                            <div class="rounded-xl overflow-hidden border-2 border-white/25 shadow-xl aspect-[4/3] bg-slate-900 mt-4">
                                                <img
                                                    src="https://drive.google.com/thumbnail?id=1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy&sz=w800"
                                                    data-gdrive-id="1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy"
                                                    onerror="handleDriveImgError(this)"
                                                    alt="Chữ nổi inox vàng đồng 304"
                                                    class="w-full h-full object-cover"
                                                >
                                            </div>
                                            <div class="rounded-xl overflow-hidden border-2 border-white/25 shadow-xl aspect-[4/3] bg-slate-900 -mt-2">
                                                <img
                                                    src="https://drive.google.com/thumbnail?id=1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc&sz=w800"
                                                    data-gdrive-id="1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc"
                                                    onerror="handleDriveImgError(this)"
                                                    alt="Thi công mặt dựng Alu Đà Nẵng"
                                                    class="w-full h-full object-cover"
                                                >
                                            </div>
                                            <div class="rounded-xl overflow-hidden border-2 border-white/25 shadow-xl aspect-[4/3] bg-slate-900 mt-2">
                                                <img
                                                    src="https://drive.google.com/thumbnail?id=1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z&sz=w800"
                                                    data-gdrive-id="1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z"
                                                    onerror="handleDriveImgError(this)"
                                                    alt="Thi công đèn Neon Sign LED"
                                                    class="w-full h-full object-cover"
                                                >
                                            </div>
                                        </div>
                                    </div>
                                </div>
                            </div>

                            <!-- BANNER 2 -->
                            <div class="hero-slide" style="background: linear-gradient(125deg, #7A1116 0%, #B81920 42%, #0B2D5C 100%);">
                                <img
                                    src="https://drive.google.com/thumbnail?id=1USMMiH87hI6eHzomjhOg3mscwjYdpV3t&sz=w1600"
                                    data-gdrive-id="1USMMiH87hI6eHzomjhOg3mscwjYdpV3t"
                                    onerror="handleDriveImgError(this)"
                                    alt="Màn hình LED và Hộp đèn Tuấn Phạm"
                                    class="absolute inset-0 w-full h-full object-cover opacity-25 mix-blend-luminosity"
                                >
                                <div class="absolute inset-0" style="background: linear-gradient(95deg, rgba(11,45,92,0.92) 0%, rgba(145,20,26,0.82) 55%, rgba(7,29,61,0.78) 100%);"></div>

                                <!-- Khung nội dung an toàn cách xa viền banner -->
                                <div class="hero-safe-area">
                                    <div class="w-full max-w-6xl mx-auto grid grid-cols-1 md:grid-cols-12 gap-4 md:gap-8 items-center">
                                        <div class="md:col-span-7 text-center md:text-left text-white space-y-2 sm:space-y-3 lg:space-y-5">
                                            <p class="text-[10px] sm:text-xs lg:text-sm font-bold tracking-widest uppercase text-amber-300">
                                                XƯỞNG GIA CÔNG TRỰC TIẾP — 163 LÊ THẠCH, AN KHÊ, ĐÀ NẴNG
                                            </p>
                                            <h2 class="text-base sm:text-2xl md:text-3xl lg:text-5xl font-extrabold uppercase leading-snug lg:leading-tight drop-shadow">
                                                HỘP ĐÈN HÚT NỔI &amp;<br>
                                                <span class="text-amber-300">ĐÈN LED QUẢNG CÁO</span> TRỌN GÓI
                                            </h2>
                                            <p class="text-[11px] sm:text-sm lg:text-lg text-slate-100 leading-relaxed max-w-xl mx-auto md:mx-0">
                                                Khảo sát tận nơi miễn phí — Lên bản vẽ 3D nhanh chóng — Thi công đúng tiến độ cho Spa, Cafe, Shop &amp; Công ty.
                                            </p>
                                            <div class="pt-1 sm:pt-2 flex flex-wrap items-center justify-center md:justify-start gap-2 sm:gap-3">
                                                <a href="#du-an"
                                                   class="inline-flex items-center gap-1.5 px-4 sm:px-6 py-2 sm:py-3 rounded-full bg-amber-400 hover:bg-amber-300 text-brand-dark text-[11px] sm:text-sm lg:text-base font-extrabold shadow-lg transition">
                                                    <span>XEM DỰ ÁN ĐÃ LÀM</span>
                                                    <i class="fa-solid fa-arrow-right text-xs"></i>
                                                </a>
                                                <a href="tel:0961181077"
                                                   class="hidden sm:inline-flex items-center gap-1.5 px-5 py-2.5 lg:py-3 rounded-full bg-white/15 hover:bg-white/25 border border-white/40 text-white text-sm lg:text-base font-bold transition">
                                                    <i class="fa-solid fa-phone"></i> 0961.181.077
                                                </a>
                                            </div>
                                        </div>

                                        <div class="hidden md:grid md:col-span-5 grid-cols-2 gap-3 lg:gap-4">
                                            <div class="rounded-xl overflow-hidden border-2 border-white/25 shadow-xl aspect-[4/3] bg-slate-900">
                                                <img
                                                    src="https://drive.google.com/thumbnail?id=1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk&sz=w800"
                                                    data-gdrive-id="1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk"
                                                    onerror="handleDriveImgError(this)"
                                                    alt="Hộp đèn hút nổi mica"
                                                    class="w-full h-full object-cover"
                                                >
                                            </div>
                                            <div class="rounded-xl overflow-hidden border-2 border-white/25 shadow-xl aspect-[4/3] bg-slate-900 mt-4">
                                                <img
                                                    src="https://drive.google.com/thumbnail?id=1yrluJrYy9eBha9EyjVqXCHSfitifufGi&sz=w800"
                                                    data-gdrive-id="1yrluJrYy9eBha9EyjVqXCHSfitifufGi"
                                                    onerror="handleDriveImgError(this)"
                                                    alt="Bảng Quảng Cáo Spa"
                                                    class="w-full h-full object-cover"
                                                >
                                            </div>
                                            <div class="rounded-xl overflow-hidden border-2 border-white/25 shadow-xl aspect-[4/3] bg-slate-900 -mt-2">
                                                <img
                                                    src="https://drive.google.com/thumbnail?id=1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6&sz=w800"
                                                    data-gdrive-id="1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6"
                                                    onerror="handleDriveImgError(this)"
                                                    alt="Backdrop Quầy Lễ Tân"
                                                    class="w-full h-full object-cover"
                                                >
                                            </div>
                                            <div class="rounded-xl overflow-hidden border-2 border-white/25 shadow-xl aspect-[4/3] bg-slate-900 mt-2">
                                                <img
                                                    src="https://drive.google.com/thumbnail?id=1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8&sz=w800"
                                                    data-gdrive-id="1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8"
                                                    onerror="handleDriveImgError(this)"
                                                    alt="Hộp Đèn LED Vẫy"
                                                    class="w-full h-full object-cover"
                                                >
                                            </div>
                                        </div>
                                    </div>
                                </div>
                            </div>

                        </div>

                        <!-- Nút chuyển slide trái / phải đặt sát viền gọn gàng không che chữ -->
                        <button id="prev-slide" type="button" aria-label="Banner trước"
                            class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-black/65 text-white flex items-center justify-center transition">
                            <i class="fa-solid fa-chevron-left text-xs sm:text-sm"></i>
                        </button>
                        <button id="next-slide" type="button" aria-label="Banner tiếp theo"
                            class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-black/65 text-white flex items-center justify-center transition">
                            <i class="fa-solid fa-chevron-right text-xs sm:text-sm"></i>
                        </button>

                        <!-- Chấm chỉ báo slide -->
                        <div class="absolute bottom-2 sm:bottom-3.5 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                            <button type="button" class="slider-dot w-6 h-1.5 sm:h-2 rounded-full bg-amber-400 transition-all" data-index="0" aria-label="Slide 1"></button>
                            <button type="button" class="slider-dot w-2.5 h-1.5 sm:h-2 rounded-full bg-white/50 transition-all" data-index="1" aria-label="Slide 2"></button>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- =====================================================
             UX SECTION 2: GIỚI THIỆU NGẮN GỌN CHUẨN UX BUILDER
             ===================================================== -->
        <section id="gioi-thieu" class="py-6 md:py-8 bg-white border-b border-slate-100">
            <div class="ux-container">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-center bg-brand-light rounded-xl p-4 sm:p-6 border border-slate-200/80">
                    <div class="lg:col-span-8 space-y-2.5">
                        <h2 class="text-base sm:text-lg md:text-xl font-extrabold text-brand-primary uppercase">
                            CÔNG TY TNHH MTV DỊCH VỤ QUẢNG CÁO TUẤN PHẠM
                        </h2>
                        <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                            Với nhiều năm kinh nghiệm trong lĩnh vực thiết kế và thi công quảng cáo tại Đà Nẵng, <strong>Quảng Cáo Tuấn Phạm</strong> trực tiếp gia công tại xưởng với hệ thống máy cắt CNC, Laser hiện đại. Chúng tôi cam kết chất lượng vật tư chuẩn hãng (Mica Đài Loan, Inox 304, Alu Alcorest, LED Hàn Quốc), giá thành tối ưu và bảo hành tận tâm.
                        </p>
                    </div>
                    <div class="lg:col-span-4 grid grid-cols-3 gap-2 text-center">
                        <div class="bg-white rounded-lg p-3 border border-slate-200">
                            <div class="text-base sm:text-xl font-extrabold text-brand-accent">100%</div>
                            <div class="text-[11px] font-medium text-slate-600 mt-0.5">Gia công tại xưởng</div>
                        </div>
                        <div class="bg-white rounded-lg p-3 border border-slate-200">
                            <div class="text-base sm:text-xl font-extrabold text-brand-primary">500+</div>
                            <div class="text-[11px] font-medium text-slate-600 mt-0.5">Công trình Đà Nẵng</div>
                        </div>
                        <div class="bg-white rounded-lg p-3 border border-slate-200">
                            <div class="text-base sm:text-xl font-extrabold text-brand-accent">24T</div>
                            <div class="text-[11px] font-medium text-slate-600 mt-0.5">Bảo hành uy tín</div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- KHU VỰC HIỂN THỊ KẾT QUẢ TÌM KIẾM (ẩn khi chưa tìm kiếm) -->
        <section id="search-results-section" class="hidden py-6 bg-amber-50/60 border-b border-amber-200">
            <div class="ux-container">
                <div class="flex items-center justify-between gap-2 mb-4">
                    <h2 id="search-results-title" class="text-sm sm:text-base font-extrabold text-brand-primary uppercase">Kết quả tìm kiếm</h2>
                    <button id="clear-search-btn" type="button" class="text-xs font-semibold text-brand-accent hover:underline">
                        <i class="fa-solid fa-xmark mr-1"></i>Xóa tìm kiếm
                    </button>
                </div>
                <div id="search-results-grid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </div>
        </section>

        <!-- =====================================================
             UX SECTION 3: DANH MỤC DỊCH VỤ / LOẠI BẢNG HIỆU (5 NHÓM)
             Mỗi nhóm hiển thị dạng Flatsome Product Grid:
             - 2 cột trên điện thoại, 3-4 cột trên máy tính
             - Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn chữ
             - % giảm giá góc trái bên trên
             ===================================================== -->
        <div id="dich-vu">

            <!-- NHÓM 1: BẢNG HIỆU CHỮ NỔI -->
            <section id="nhom-chu-noi" class="py-6 md:py-8 bg-white">
                <div class="ux-container">
                    <div class="flatsome-section-title">
                        <h2>BẢNG HIỆU CHỮ NỔI</h2>
                        <a href="#form-bao-gia" class="text-xs font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap">
                            Tư vấn miễn phí <i class="fa-solid fa-angle-right ml-0.5"></i>
                        </a>
                    </div>
                    <div id="grid-chu-noi" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4"></div>
                </div>
            </section>

            <!-- NHÓM 2: BẢNG HIỆU HỘP ĐÈN -->
            <section id="nhom-hop-den" class="py-6 md:py-8 bg-brand-light">
                <div class="ux-container">
                    <div class="flatsome-section-title">
                        <h2>BẢNG HIỆU HỘP ĐÈN</h2>
                        <a href="#form-bao-gia" class="text-xs font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap">
                            Nhận báo giá <i class="fa-solid fa-angle-right ml-0.5"></i>
                        </a>
                    </div>
                    <div id="grid-hop-den" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4"></div>
                </div>
            </section>

            <!-- NHÓM 3: BẢNG HIỆU ĐÈN LED & ĐIỆN TỬ -->
            <section id="nhom-led" class="py-6 md:py-8 bg-white">
                <div class="ux-container">
                    <div class="flatsome-section-title">
                        <h2>BẢNG HIỆU ĐÈN LED &amp; ĐIỆN TỬ</h2>
                        <a href="#form-bao-gia" class="text-xs font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap">
                            Nhận báo giá <i class="fa-solid fa-angle-right ml-0.5"></i>
                        </a>
                    </div>
                    <div id="grid-led" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-3 gap-2.5 sm:gap-4"></div>
                </div>
            </section>

            <!-- NHÓM 4: MẶT DỰNG & TRANG TRÍ NỘI NGOẠI THẤT -->
            <section id="nhom-mat-dung" class="py-6 md:py-8 bg-brand-light">
                <div class="ux-container">
                    <div class="flatsome-section-title">
                        <h2>MẶT DỰNG &amp; TRANG TRÍ NỘI NGOẠI THẤT</h2>
                        <a href="#form-bao-gia" class="text-xs font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap">
                            Khảo sát tận nơi <i class="fa-solid fa-angle-right ml-0.5"></i>
                        </a>
                    </div>
                    <div id="grid-mat-dung" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-3 gap-2.5 sm:gap-4"></div>
                </div>
            </section>

            <!-- NHÓM 5: DỊCH VỤ THEO NGÀNH NGHỀ -->
            <section id="nhom-nganh-nghe" class="py-6 md:py-8 bg-white">
                <div class="ux-container">
                    <div class="flatsome-section-title">
                        <h2>DỊCH VỤ THEO NGÀNH NGHỀ</h2>
                        <a href="#form-bao-gia" class="text-xs font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap">
                            Thiết kế theo yêu cầu <i class="fa-solid fa-angle-right ml-0.5"></i>
                        </a>
                    </div>
                    <div id="grid-nganh-nghe" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4"></div>
                </div>
            </section>

        </div>

        <!-- =====================================================
             UX SECTION 4: DỰ ÁN ĐÃ LÀM
             ===================================================== -->
        <section id="du-an" class="py-6 md:py-9 bg-brand-light border-t border-slate-200/70">
            <div class="ux-container">
                <div class="flatsome-section-title">
                    <h2>DỰ ÁN ĐÃ LÀM</h2>
                    <span class="text-xs text-slate-500 hidden sm:inline">Hình ảnh công trình thực tế tại Đà Nẵng</span>
                </div>
                <div id="grid-du-an" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </div>
        </section>

        <!-- =====================================================
             UX SECTION 5: BẢNG GIÁ THAM KHẢO CHUẨN FLATSOME
             ===================================================== -->
        <section id="bang-gia" class="py-6 md:py-9 bg-white">
            <div class="ux-container">
                <div class="flatsome-section-title">
                    <h2>BẢNG GIÁ THI CÔNG THAM KHẢO</h2>
                    <a href="#form-bao-gia" class="text-xs font-semibold text-brand-accent hover:underline whitespace-nowrap">
                        Báo giá theo kích thước thực tế
                    </a>
                </div>
                <div class="overflow-x-auto rounded-lg border border-slate-200 shadow-sm">
                    <table class="w-full text-left border-collapse min-w-[560px]">
                        <thead>
                            <tr class="bg-brand-primary text-white text-xs sm:text-sm uppercase">
                                <th class="py-3 px-3.5 font-bold">Hạng mục thi công</th>
                                <th class="py-3 px-3.5 font-bold">Quy cách vật tư tiêu chuẩn</th>
                                <th class="py-3 px-3.5 font-bold text-right">Đơn giá tham khảo</th>
                                <th class="py-3 px-3.5 font-bold text-center">Bảo hành</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-slate-200 text-xs sm:text-sm text-slate-700">
                            <tr class="hover:bg-slate-50">
                                <td class="py-3 px-3.5 font-semibold text-brand-primary">Ốp mặt dựng Alu (Aluminium)</td>
                                <td class="py-3 px-3.5">Alu Alcorest/Trieuchen dày 3mm, khung sắt hộp mạ kẽm</td>
                                <td class="py-3 px-3.5 text-right font-bold text-brand-accent">520.000đ – 680.000đ / m²</td>
                                <td class="py-3 px-3.5 text-center">24 tháng</td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-3 px-3.5 font-semibold text-brand-primary">Chữ nổi Mica / Inox 304 có LED</td>
                                <td class="py-3 px-3.5">Mica Đài Loan 2-3mm, Inox 304 uốn nổi, LED module chống nước</td>
                                <td class="py-3 px-3.5 text-right font-bold text-brand-accent">1.150.000đ – 2.800.000đ / m²</td>
                                <td class="py-3 px-3.5 text-center">12 – 24 tháng</td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-3 px-3.5 font-semibold text-brand-primary">Hộp đèn bạt Hiflex / Bạt 3M</td>
                                <td class="py-3 px-3.5">Khung sắt kẽm, viền V nhôm, đèn LED tuýp siêu sáng</td>
                                <td class="py-3 px-3.5 text-right font-bold text-brand-accent">480.000đ – 1.250.000đ / m²</td>
                                <td class="py-3 px-3.5 text-center">12 tháng</td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-3 px-3.5 font-semibold text-brand-primary">Hộp đèn Mica hút nổi (40×60cm)</td>
                                <td class="py-3 px-3.5">Mica Đài Loan ép nổi 2 mặt, khung nhôm định hình, LED bên trong</td>
                                <td class="py-3 px-3.5 text-right font-bold text-brand-accent">950.000đ – 1.350.000đ / cái</td>
                                <td class="py-3 px-3.5 text-center">12 tháng</td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-3 px-3.5 font-semibold text-brand-primary">Biển LED ma trận / Neon Sign LED</td>
                                <td class="py-3 px-3.5">Module LED P10 Full Color hoặc dây Silicon LED 12V tiết kiệm điện</td>
                                <td class="py-3 px-3.5 text-right font-bold text-brand-accent">Theo kích thước thực tế</td>
                                <td class="py-3 px-3.5 text-center">12 tháng</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
                <p class="text-[11px] sm:text-xs text-slate-500 mt-2.5 italic">
                    * Giá thực tế phụ thuộc vào kích thước, vị trí lắp đặt và khối lượng công trình. Liên hệ <strong>0961.181.077</strong> để được khảo sát và báo giá trọn gói tốt nhất.
                </p>
            </div>
        </section>

        <!-- =====================================================
             UX SECTION 6: DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC)
             ===================================================== -->
        <section id="tin-tuc" class="py-6 md:py-9 bg-brand-light border-t border-slate-200/70">
            <div class="ux-container">
                <div class="flatsome-section-title flex-wrap">
                    <h2>TIN TỨC &amp; KINH NGHIỆM LÀM BẢNG HIỆU</h2>
                    <!-- Bộ lọc danh mục bài viết -->
                    <div class="flex items-center gap-1.5 flex-wrap">
                        <button type="button" class="blog-filter-btn active px-2.5 py-1 rounded text-[11px] sm:text-xs font-semibold bg-brand-primary text-white transition" data-cat="all">Tất cả</button>
                        <button type="button" class="blog-filter-btn px-2.5 py-1 rounded text-[11px] sm:text-xs font-semibold bg-white border border-slate-200 text-slate-700 hover:border-brand-primary transition" data-cat="tu-van">Tư vấn bảng hiệu</button>
                        <button type="button" class="blog-filter-btn px-2.5 py-1 rounded text-[11px] sm:text-xs font-semibold bg-white border border-slate-200 text-slate-700 hover:border-brand-primary transition" data-cat="thiet-ke">Thiết kế &amp; Vật liệu</button>
                        <button type="button" class="blog-filter-btn px-2.5 py-1 rounded text-[11px] sm:text-xs font-semibold bg-white border border-slate-200 text-slate-700 hover:border-brand-primary transition" data-cat="thi-cong">Thi công thực tế</button>
                    </div>
                </div>
                <div id="blog-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3.5 sm:gap-4"></div>
            </div>
        </section>

        <!-- =====================================================
             UX SECTION 7: FORM YÊU CẦU & BÁO GIÁ + FANPAGE + GOOGLE MAP TRÊN TRANG CHỦ
             ===================================================== -->
        <section id="lien-he" class="py-7 md:py-10 bg-white border-t border-slate-200">
            <div class="ux-container">
                <div class="flatsome-section-title">
                    <h2>LIÊN HỆ BÁO GIÁ &amp; BẢN ĐỒ ĐƯỜNG ĐI</h2>
                </div>

                <!-- Hàng 1: Form yêu cầu báo giá + Fanpage Facebook -->
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-stretch mb-6">

                    <!-- FORM YÊU CẦU VÀ BÁO GIÁ TRANG CHỦ -->
                    <div id="form-bao-gia" class="lg:col-span-7 bg-brand-light border border-slate-200 rounded-xl p-4 sm:p-6">
                        <h3 class="text-sm sm:text-base font-extrabold text-brand-primary uppercase mb-1">
                            GỬI YÊU CẦU TƯ VẤN &amp; BÁO GIÁ NHANH
                        </h3>
                        <p class="text-xs text-slate-600 mb-4">
                            Để lại thông tin bên dưới, kỹ thuật viên <strong>Quảng Cáo Tuấn Phạm</strong> sẽ liên hệ khảo sát và gửi báo giá chi tiết trong vòng 15 phút.
                        </p>

                        <form id="quote-form" class="space-y-3">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                <div>
                                    <label for="q-name" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
                                    <input id="q-name" type="text" required placeholder="Nhập họ tên của bạn"
                                        class="w-full px-3 py-2 text-xs sm:text-sm bg-white border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                                </div>
                                <div>
                                    <label for="q-phone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                                    <input id="q-phone" type="tel" required placeholder="Ví dụ: 0961 181 077"
                                        class="w-full px-3 py-2 text-xs sm:text-sm bg-white border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                                </div>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                <div>
                                    <label for="q-service" class="block text-xs font-semibold text-slate-700 mb-1">Loại bảng hiệu cần làm</label>
                                    <select id="q-service"
                                        class="w-full px-3 py-2 text-xs sm:text-sm bg-white border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                                        <option value="Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)">Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)</option>
                                        <option value="Bảng hiệu hộp đèn (Hiflex / Hút nổi / Siêu mỏng / LED vẫy)">Bảng hiệu hộp đèn (Hiflex / Hút nổi / LED vẫy)</option>
                                        <option value="Bảng hiệu đèn LED & Điện tử (Ma trận / Neon Sign / Màn hình LED)">Bảng hiệu đèn LED &amp; Điện tử</option>
                                        <option value="Ốp mặt dựng Alu / Vách ngăn CNC / Tranh dán tường">Ốp mặt dựng Alu / Vách ngăn CNC / Tranh 3D</option>
                                        <option value="Bảng hiệu trọn gói theo ngành nghề (Spa / Cafe / Shop / Công ty)">Bảng hiệu trọn gói (Spa / Cafe / Shop / Công ty)</option>
                                    </select>
                                </div>
                                <div>
                                    <label for="q-size" class="block text-xs font-semibold text-slate-700 mb-1">Kích thước dự kiến (nếu có)</label>
                                    <input id="q-size" type="text" placeholder="Ví dụ: Ngang 4m x Cao 1.2m"
                                        class="w-full px-3 py-2 text-xs sm:text-sm bg-white border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                                </div>
                            </div>

                            <div>
                                <label for="q-note" class="block text-xs font-semibold text-slate-700 mb-1">Nội dung yêu cầu chi tiết</label>
                                <textarea id="q-note" rows="3" placeholder="Mô tả địa điểm lắp đặt tại Đà Nẵng, yêu cầu thiết kế hoặc thời gian cần hoàn thiện..."
                                    class="w-full px-3 py-2 text-xs sm:text-sm bg-white border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary"></textarea>
                            </div>

                            <div class="pt-1 flex flex-wrap items-center gap-3">
                                <button type="submit"
                                    class="inline-flex items-center justify-center gap-2 px-6 py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white text-xs sm:text-sm font-bold uppercase shadow transition">
                                    <i class="fa-solid fa-paper-plane"></i>
                                    <span>Gửi yêu cầu báo giá</span>
                                </button>
                                <span class="text-xs text-slate-500">Hoặc gọi trực tiếp: <a href="tel:0961181077" class="font-bold text-brand-primary hover:text-brand-accent">0961.181.077</a></span>
                            </div>
                        </form>
                    </div>

                    <!-- FANPAGE FACEBOOK RA NGOÀI TRANG CHỦ -->
                    <div class="lg:col-span-5 flex flex-col bg-white border border-slate-200 rounded-xl overflow-hidden shadow-sm">
                        <div class="bg-[#1877F2] text-white px-4 py-2.5 flex items-center justify-between">
                            <span class="text-xs sm:text-sm font-bold flex items-center gap-2">
                                <i class="fa-brands fa-facebook text-base"></i>
                                FANPAGE CHÍNH THỨC
                            </span>
                            <span class="text-[11px] bg-white/20 px-2 py-0.5 rounded">Facebook</span>
                        </div>

                        <!-- Banner bìa Fanpage -->
                        <div class="relative h-36 sm:h-40 bg-brand-primary overflow-hidden">
                            <img
                                src="https://drive.google.com/thumbnail?id=1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc&sz=w800"
                                data-gdrive-id="1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc"
                                onerror="handleDriveImgError(this)"
                                alt="Bìa Fanpage Quảng Cáo Tuấn Phạm"
                                class="w-full h-full object-cover opacity-55"
                            >
                            <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/30 to-transparent"></div>
                            <div class="absolute bottom-3 left-3 right-3 flex items-end gap-3">
                                <div class="w-14 h-14 rounded-lg bg-white p-1 border-2 border-white shadow flex-shrink-0 flex items-center justify-center overflow-hidden">
                                    <img
                                        src="https://drive.google.com/thumbnail?id=1ue1EJzlUC4oOvjHlK2gcdKVeTS6aoWGc&sz=w300"
                                        data-gdrive-id="1ue1EJzlUC4oOvjHlK2gcdKVeTS6aoWGc"
                                        onerror="handleDriveImgError(this)"
                                        alt="Avatar Fanpage Quảng Cáo Tuấn Phạm"
                                        class="w-full h-full object-contain"
                                    >
                                </div>
                                <div class="text-white min-w-0">
                                    <h4 class="text-sm font-bold leading-tight truncate">Quảng Cáo Tuấn Phạm - Đà Nẵng</h4>
                                    <p class="text-[11px] text-slate-200 mt-0.5">Thiết kế &amp; Thi công Bảng hiệu Chuyên nghiệp</p>
                                </div>
                            </div>
                        </div>

                        <!-- Nội dung Fanpage -->
                        <div class="p-4 flex-1 flex flex-col justify-between space-y-3">
                            <div class="space-y-2 text-xs text-slate-600">
                                <p class="flex items-start gap-2">
                                    <i class="fa-solid fa-location-dot text-[#1877F2] mt-0.5"></i>
                                    <span>163 Lê Thạch, An Khê, Đà Nẵng</span>
                                </p>
                                <p class="flex items-center gap-2">
                                    <i class="fa-solid fa-phone text-[#1877F2]"></i>
                                    <span>Hotline / Zalo: <strong>0961.181.077</strong></span>
                                </p>
                                <p class="flex items-center gap-2">
                                    <i class="fa-solid fa-globe text-[#1877F2]"></i>
                                    <span>quangcaotuanpham.com</span>
                                </p>
                                <p class="text-slate-500 pt-1">
                                    Theo dõi Fanpage để cập nhật hàng trăm mẫu bảng hiệu chữ nổi, hộp đèn, mặt dựng Alu mới thi công mỗi ngày tại Đà Nẵng.
                                </p>
                            </div>

                            <div class="grid grid-cols-2 gap-2.5 pt-2 border-t border-slate-100">
                                <a href="https://www.facebook.com/search/top?q=Qu%E1%BA%A3ng%20C%C3%A1o%20Tu%E1%BA%A5n%20Ph%E1%BA%A1m%20%C4%90%C3%A0%20N%E1%BA%B5ng"
                                   target="_blank" rel="noopener noreferrer"
                                   class="inline-flex items-center justify-center gap-1.5 py-2 px-3 rounded-lg bg-[#1877F2] hover:bg-[#1464cc] text-white text-xs font-bold transition">
                                    <i class="fa-solid fa-thumbs-up"></i>
                                    <span>Thích Fanpage</span>
                                </a>
                                <a href="https://zalo.me/0961181077"
                                   target="_blank" rel="noopener noreferrer"
                                   class="inline-flex items-center justify-center gap-1.5 py-2 px-3 rounded-lg bg-slate-100 hover:bg-slate-200 text-brand-primary text-xs font-bold transition">
                                    <i class="fa-solid fa-comment-dots"></i>
                                    <span>Nhắn tin tư vấn</span>
                                </a>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Hàng 2: GOOGLE MAP ĐƯA RA NGOÀI TRANG CHỦ (163 Lê Thạch, An Khê, Đà Nẵng) -->
                <div class="rounded-xl overflow-hidden border border-slate-200 shadow-sm bg-slate-50">
                    <div class="px-4 py-2.5 bg-brand-primary text-white flex flex-wrap items-center justify-between gap-2">
                        <div class="text-xs sm:text-sm font-bold flex items-center gap-2">
                            <i class="fa-solid fa-map-location-dot text-amber-300"></i>
                            <span>BẢN ĐỒ ĐƯỜNG ĐI: 163 Lê Thạch, An Khê, Đà Nẵng</span>
                        </div>
                        <a href="https://www.google.com/maps/search/?api=1&query=163+L%C3%AA+Th%E1%BA%A1ch,+An+Kh%C3%AA,+%C4%90%C3%A0+N%E1%BA%B5ng"
                           target="_blank" rel="noopener noreferrer"
                           class="text-[11px] sm:text-xs font-semibold text-amber-300 hover:underline">
                            Mở trên Google Maps <i class="fa-solid fa-arrow-up-right-from-square ml-1"></i>
                        </a>
                    </div>
                    <div class="w-full h-[270px] sm:h-[340px] md:h-[380px]">
                        <iframe
                            title="Bản đồ Công ty TNHH MTV Dịch Vụ Quảng Cáo Tuấn Phạm - 163 Lê Thạch, An Khê, Đà Nẵng"
                            src="https://maps.google.com/maps?q=163+L%C3%AA+Th%E1%BA%A1ch,+An+Kh%C3%AA,+%C4%90%C3%A0+N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                            width="100%"
                            height="100%"
                            style="border:0; display:block;"
                            allowfullscreen=""
                            loading="lazy"
                            referrerpolicy="no-referrer-when-downgrade">
                        </iframe>
                    </div>
                </div>

            </div>
        </section>

    </main>

    <!-- =========================================================
         FOOTER CHUẨN FLATSOME
         ========================================================= -->
    <footer class="bg-brand-dark text-slate-200 pt-9 pb-6 border-t-4 border-brand-accent w-full">
        <div class="ux-container">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 pb-7 border-b border-white/10">

                <!-- Cột 1: Thông tin công ty -->
                <div class="space-y-3">
                    <div class="inline-flex items-center gap-2.5 bg-white rounded-lg px-2.5 py-1.5">
                        <img
                            src="https://drive.google.com/thumbnail?id=1ue1EJzlUC4oOvjHlK2gcdKVeTS6aoWGc&sz=w300"
                            data-gdrive-id="1ue1EJzlUC4oOvjHlK2gcdKVeTS6aoWGc"
                            onerror="handleDriveImgError(this)"
                            alt="Logo Quảng Cáo Tuấn Phạm"
                            class="h-8 w-auto object-contain"
                        >
                    </div>
                    <h4 class="text-xs sm:text-sm font-extrabold text-white uppercase leading-snug">
                        CÔNG TY TNHH MTV DỊCH VỤ QUẢNG CÁO TUẤN PHẠM
                    </h4>
                    <ul class="space-y-1.5 text-xs text-slate-300">
                        <li><i class="fa-solid fa-location-dot text-amber-400 w-4"></i> 163 Lê Thạch, An Khê, Đà Nẵng</li>
                        <li><i class="fa-solid fa-phone text-amber-400 w-4"></i> Hotline / Zalo: <a href="tel:0961181077" class="text-white font-bold hover:text-amber-300">0961.181.077</a></li>
                        <li><i class="fa-solid fa-globe text-amber-400 w-4"></i> Website: quangcaotuanpham.com</li>
                        <li><i class="fa-solid fa-file-invoice text-amber-400 w-4"></i> MST: 0401848439</li>
                    </ul>
                </div>

                <!-- Cột 2: Dịch vụ bảng hiệu -->
                <div>
                    <h4 class="text-xs sm:text-sm font-bold text-white uppercase mb-3 pb-1.5 border-b border-white/15">Dịch vụ / Loại bảng hiệu</h4>
                    <ul class="space-y-1.5 text-xs text-slate-300">
                        <li><a href="#nhom-chu-noi" class="hover:text-amber-300 transition">Bảng hiệu chữ nổi Mica, Inox, Alu</a></li>
                        <li><a href="#nhom-hop-den" class="hover:text-amber-300 transition">Bảng hiệu hộp đèn Hiflex, Hút nổi</a></li>
                        <li><a href="#nhom-led" class="hover:text-amber-300 transition">Bảng hiệu LED ma trận, Neon Sign</a></li>
                        <li><a href="#nhom-mat-dung" class="hover:text-amber-300 transition">Ốp mặt dựng Alu, Vách ngăn CNC</a></li>
                        <li><a href="#nhom-nganh-nghe" class="hover:text-amber-300 transition">Bảng hiệu Spa, Cafe, Shop, Công ty</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Hỗ trợ khách hàng -->
                <div>
                    <h4 class="text-xs sm:text-sm font-bold text-white uppercase mb-3 pb-1.5 border-b border-white/15">Chính sách &amp; Hỗ trợ</h4>
                    <ul class="space-y-1.5 text-xs text-slate-300">
                        <li><a href="#bang-gia" class="hover:text-amber-300 transition">Bảng giá thi công bảng hiệu</a></li>
                        <li><a href="#du-an" class="hover:text-amber-300 transition">Dự án đã thi công thực tế</a></li>
                        <li><a href="#tin-tuc" class="hover:text-amber-300 transition">Tin tức &amp; Tư vấn thiết kế</a></li>
                        <li><a href="#form-bao-gia" class="hover:text-amber-300 transition">Chính sách bảo hành &amp; bảo trì</a></li>
                        <li><a href="#lien-he" class="hover:text-amber-300 transition">Khảo sát &amp; Báo giá tận nơi</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Giờ làm việc -->
                <div>
                    <h4 class="text-xs sm:text-sm font-bold text-white uppercase mb-3 pb-1.5 border-b border-white/15">Thời gian làm việc</h4>
                    <p class="text-xs text-slate-300 leading-relaxed mb-3">
                        Thứ 2 – Thứ 7: 07:30 – 17:30<br>
                        Hỗ trợ tư vấn &amp; báo giá Zalo / Hotline 24/7.
                    </p>
                    <div class="flex items-center gap-2.5">
                        <a href="https://zalo.me/0961181077" target="_blank" rel="noopener noreferrer"
                           class="px-3 py-1.5 rounded bg-[#0068FF] hover:opacity-90 text-white text-xs font-bold transition">Zalo</a>
                        <a href="https://www.facebook.com/search/top?q=Qu%E1%BA%A3ng%20C%C3%A1o%20Tu%E1%BA%A5n%20Ph%E1%BA%A1m%20%C4%90%C3%A0%20N%E1%BA%B5ng" target="_blank" rel="noopener noreferrer"
                           class="px-3 py-1.5 rounded bg-[#1877F2] hover:opacity-90 text-white text-xs font-bold transition">Facebook</a>
                        <a href="tel:0961181077"
                           class="px-3 py-1.5 rounded bg-brand-accent hover:opacity-90 text-white text-xs font-bold transition">Gọi 0961.181.077</a>
                    </div>
                </div>
            </div>

            <div class="pt-4 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] sm:text-xs text-slate-400 text-center sm:text-left">
                <p>&copy; 2026 CÔNG TY TNHH MTV DỊCH VỤ QUẢNG CÁO TUẤN PHẠM (quangcaotuanpham.com).</p>
                <p>163 Lê Thạch, An Khê, Đà Nẵng — Hotline: 0961.181.077</p>
            </div>
        </div>
    </footer>

    <!-- =========================================================
         CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE
         Tương thích mượt mà trên máy tính và điện thoại
         ========================================================= -->
    <div class="floating-contact-bar" aria-label="Liên hệ nhanh">
        <!-- Nút Zalo -->
        <a href="https://zalo.me/0961181077" target="_blank" rel="noopener noreferrer" title="Chat Zalo: 0961.181.077"
           class="float-btn bg-[#0068FF] pr-0 md:pr-3.5">
            <span class="float-icon-circle bg-[#0068FF] font-extrabold text-xs md:text-sm tracking-tighter">Zalo</span>
            <span class="hidden md:inline text-xs font-bold pr-1">Chat Zalo</span>
        </a>

        <!-- Nút Facebook -->
        <a href="https://www.facebook.com/search/top?q=Qu%E1%BA%A3ng%20C%C3%A1o%20Tu%E1%BA%A5n%20Ph%E1%BA%A1m%20%C4%90%C3%A0%20N%E1%BA%B5ng" target="_blank" rel="noopener noreferrer" title="Fanpage Facebook Quảng Cáo Tuấn Phạm"
           class="float-btn bg-[#1877F2] pr-0 md:pr-3.5">
            <span class="float-icon-circle bg-[#1877F2]"><i class="fa-brands fa-facebook-f"></i></span>
            <span class="hidden md:inline text-xs font-bold pr-1">Facebook</span>
        </a>

        <!-- Nút Hotline -->
        <a href="tel:0961181077" title="Gọi Hotline 0961.181.077"
           class="float-btn pulse-hotline bg-brand-accent pr-0 md:pr-4">
            <span class="float-icon-circle bg-brand-accent"><i class="fa-solid fa-phone-volume"></i></span>
            <span class="hidden md:inline text-xs font-extrabold tracking-wide">0961.181.077</span>
        </a>
    </div>

    <!-- =========================================================
         GIỎ HÀNG TRƯỢT (FLATSOME OFF-CANVAS CART DRAWER)
         ========================================================= -->
    <div id="cart-overlay" class="fixed inset-0 bg-black/50 z-[95] hidden"></div>
    <aside id="cart-drawer" class="fixed top-0 right-0 bottom-0 w-[90%] max-w-[380px] bg-white z-[100] transform translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
        <div class="flex items-center justify-between px-4 py-3.5 bg-brand-primary text-white">
            <h3 class="text-sm font-extrabold uppercase flex items-center gap-2">
                <i class="fa-solid fa-bag-shopping"></i> Giỏ hàng của bạn
            </h3>
            <button id="close-cart-btn" type="button" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-full bg-white/15 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>
        <div id="cart-items-list" class="flex-1 overflow-y-auto p-4 space-y-3"></div>
        <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
            <div class="flex items-center justify-between text-sm">
                <span class="font-semibold text-slate-600">Tạm tính tham khảo:</span>
                <span id="cart-total-price" class="font-extrabold text-brand-accent text-base">0đ</span>
            </div>
            <button id="cart-quote-btn" type="button"
                class="w-full py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white text-xs sm:text-sm font-bold uppercase transition">
                Gửi yêu cầu báo giá các mục đã chọn
            </button>
        </div>
    </aside>

    <!-- =========================================================
         MODAL XEM NHANH SẢN PHẨM / DỰ ÁN / BÀI VIẾT
         ========================================================= -->
    <div id="detail-modal" class="fixed inset-0 z-[110] hidden items-center justify-center p-3 sm:p-4 bg-black/60">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
            <button id="close-detail-modal" type="button" aria-label="Đóng"
                class="sticky top-2 float-right mr-2 mt-2 z-10 w-8 h-8 rounded-full bg-slate-100 hover:bg-brand-accent hover:text-white text-slate-700 flex items-center justify-center transition">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="detail-modal-body" class="p-4 sm:p-6"></div>
        </div>
    </div>

    <!-- HỘP THÔNG BÁO TOAST (KHÔNG DÙNG alert()) -->
    <div id="toast-box" class="fixed bottom-20 left-1/2 -translate-x-1/2 z-[120] hidden bg-brand-primary text-white text-xs sm:text-sm font-medium px-4 py-2.5 rounded-full shadow-xl border border-white/20 max-w-[92vw] text-center"></div>

    <!-- =========================================================
         JAVASCRIPT ĐIỀU KHIỂN DỮ LIỆU, SLIDER, GIỎ HÀNG & TƯƠNG TÁC
         ========================================================= -->
    <script>
        /**
         * Xử lý fallback ảnh Google Drive tự động để luôn hiển thị mượt mà
         */
        function handleDriveImgError(img) {
            const fileId = img.getAttribute('data-gdrive-id');
            const step = Number(img.getAttribute('data-fallback-step') || '0');

            if (fileId && step === 0) {
                img.setAttribute('data-fallback-step', '1');
                img.src = 'https://lh3.googleusercontent.com/d/' + fileId;
            } else if (step === 1) {
                img.setAttribute('data-fallback-step', '2');
                const label = encodeURIComponent(img.alt || 'Quang Cao Tuan Pham');
                img.src = 'https://placehold.co/600x450/0B2D5C/FFFFFF?text=' + label;
            }
        }

        function driveThumb(id) {
            return 'https://drive.google.com/thumbnail?id=' + id + '&sz=w1000';
        }

        function formatVND(amount) {
            return amount.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + 'đ';
        }

        /**
         * DỮ LIỆU ĐẦY ĐỦ 18 SẢN PHẨM & DỊCH VỤ + 4 DỰ ÁN THỰC TẾ
         * Đúng từng danh mục, đúng tên sản phẩm và đường link ảnh Google Drive của bạn
         */
        const PRODUCTS = [
            // NHÓM 1: BẢNG HIỆU CHỮ NỔI
            {
                id: 'sp-1',
                group: 'chu-noi',
                categoryLabel: 'Chữ nổi Mica (có đèn / không đèn)',
                name: 'Chữ nổi mica vàng, viền inox vàng gương',
                driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                oldPrice: 2400000,
                salePrice: 1950000,
                unit: '/m²',
                discount: 19,
                desc: 'Chữ nổi mặt Mica Đài Loan màu vàng kết hợp viền Inox 304 vàng gương sáng bóng, tùy chọn gắn đèn LED hắt sáng mặt hoặc không đèn. Độ bền ngoài trời cao, sang trọng cho showroom, spa, công ty.'
            },
            {
                id: 'sp-2',
                group: 'chu-noi',
                categoryLabel: 'Chữ nổi Inox (vàng gương, trắng xước, đồng...)',
                name: 'Chữ nổi inox vàng đồng 304',
                driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
                oldPrice: 3200000,
                salePrice: 2650000,
                unit: '/m²',
                discount: 17,
                desc: 'Gia công từ tấm Inox 304 vàng đồng cao cấp chống rỉ sét tuyệt đối, cắt Laser Fiber sắc nét, uốn hông nổi 3D tinh xảo, có thể kết hợp LED hắt chân cực kỳ đẳng cấp.'
            },
            {
                id: 'sp-3',
                group: 'chu-noi',
                categoryLabel: 'Chữ nổi Tôn sơn tĩnh điện',
                name: 'Chữ Tôn Sơn Tĩnh Điện',
                driveId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
                oldPrice: 1650000,
                salePrice: 1350000,
                unit: '/m²',
                discount: 18,
                desc: 'Chữ nổi tôn mạ kẽm dày dặn, sơn tĩnh điện bền màu chịu mưa nắng tốt. Rất thích hợp làm bảng hiệu kích thước lớn cho nhà xưởng, tòa nhà, khu công nghiệp và dự án bất động sản.'
            },
            {
                id: 'sp-4',
                group: 'chu-noi',
                categoryLabel: 'Chữ nổi Alu',
                name: 'Chữ nổi Alu',
                driveId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
                oldPrice: 1450000,
                salePrice: 1180000,
                unit: '/m²',
                discount: 19,
                desc: 'Chữ nổi cắt CNC từ tấm hợp kim nhôm Aluminium nhẹ, bền, chống oxy hóa tốt, màu sắc phong phú. Giải pháp tiết kiệm chi phí nhưng vẫn đảm bảo thẩm mỹ hiện đại.'
            },

            // NHÓM 2: BẢNG HIỆU HỘP ĐÈN
            {
                id: 'sp-5',
                group: 'hop-den',
                categoryLabel: 'Hộp đèn bạt Hiflex / bạt 3M',
                name: 'Hộp đèn in bạt Hiflex',
                driveId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
                oldPrice: 680000,
                salePrice: 550000,
                unit: '/m²',
                discount: 19,
                desc: 'Hộp đèn in bạt Hiflex xuyên sáng (hoặc bạt 3M cao cấp), khung sắt hộp mạ kẽm chắc chắn, bo viền nhôm sáng đẹp, chiếu sáng đều vào ban đêm giúp thu hút khách hàng từ xa.'
            },
            {
                id: 'sp-6',
                group: 'hop-den',
                categoryLabel: 'Hộp đèn Mica hút nổi (tròn, vuông, elip)',
                name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
                driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
                oldPrice: 1250000,
                salePrice: 980000,
                unit: '/cái',
                discount: 22,
                desc: 'Hộp đèn mica hút nổi 2 mặt kích thước 40cm × 60cm (nhận làm tròn, vuông, elip theo yêu cầu), khung nhôm định hình sơn tĩnh điện, in UV sắc nét, đèn LED siêu sáng tiết kiệm điện.'
            },
            {
                id: 'sp-7',
                group: 'hop-den',
                categoryLabel: 'Hộp đèn siêu mỏng (tranh điện)',
                name: 'Hộp đèn siêu mỏng',
                driveId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
                oldPrice: 1850000,
                salePrice: 1490000,
                unit: '/bộ',
                discount: 19,
                desc: 'Hộp đèn siêu mỏng (tranh điện) nắp bật hoặc nắp hít nam châm tiện thay hình ảnh, ánh sáng đều mịn bằng tấm dẫn sáng chuyên dụng. Phù hợp làm menu trà sữa, nhà hàng, spa, trung tâm thương mại.'
            },
            {
                id: 'sp-8',
                group: 'hop-den',
                categoryLabel: 'Hộp đèn LED vẫy',
                name: 'Hộp Đèn LED Vẫy',
                driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
                oldPrice: 1950000,
                salePrice: 1590000,
                unit: '/bộ',
                discount: 18,
                desc: 'Biển LED vẫy 2 mặt hiệu ứng nhấp nháy nổi bật cả ngày lẫn đêm, góc nhìn trực diện với người đi đường, chống nước tốt, tiêu thụ điện năng thấp.'
            },

            // NHÓM 3: BẢNG HIỆU ĐÈN LED & ĐIỆN TỬ
            {
                id: 'sp-9',
                group: 'led',
                categoryLabel: 'Bảng hiệu LED ma trận (chạy chữ)',
                name: 'Biển LED ma trận',
                driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
                oldPrice: 6500000,
                salePrice: 5400000,
                unit: '/m²',
                discount: 17,
                desc: 'Bảng hiệu LED ma trận chạy chữ 1 màu, 3 màu hoặc Full Color. Dễ dàng thay đổi nội dung khuyến mãi trực tiếp qua điện thoại Wi-Fi, độ sáng cao ngoài trời.'
            },
            {
                id: 'sp-10',
                group: 'led',
                categoryLabel: 'Đèn LED Neon Sign (uốn chữ nghệ thuật)',
                name: 'Thi công đèn Neon Sign LED',
                driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
                oldPrice: 1800000,
                salePrice: 1450000,
                unit: '/bộ',
                discount: 19,
                desc: 'Uốn chữ nghệ thuật, logo bằng dây đèn LED Neon Silicon dẻo 12V an toàn, không tỏa nhiệt, màu sắc rực rỡ. Tạo điểm nhấn check-in ấn tượng cho quán cafe, bar, spa, studio.'
            },
            {
                id: 'sp-11',
                group: 'led',
                categoryLabel: 'Màn hình LED quảng cáo',
                name: 'Màn hình LED quảng cáo',
                driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
                oldPrice: 14500000,
                salePrice: 12200000,
                unit: '/m²',
                discount: 16,
                desc: 'Thi công lắp đặt màn hình LED quảng cáo trong nhà (Indoor) và ngoài trời (Outdoor P3, P4, P5) trình chiếu video sắc nét, độ sáng vượt trội, vận hành ổn định 24/7.'
            },

            // NHÓM 4: MẶT DỰNG & TRANG TRÍ NỘI NGOẠI THẤT
            {
                id: 'sp-12',
                group: 'mat-dung',
                categoryLabel: 'Ốp mặt dựng Alu (Aluminium)',
                name: 'Thi công tấm Alu',
                driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                oldPrice: 690000,
                salePrice: 560000,
                unit: '/m²',
                discount: 19,
                desc: 'Thi công ốp mặt dựng tấm Alu (Aluminium) mặt tiền cửa hàng, showroom, tòa nhà. Khung sắt chịu lực chuẩn kỹ thuật, đường ron sắc nét, chống thấm và cách nhiệt hiệu quả.'
            },
            {
                id: 'sp-13',
                group: 'mat-dung',
                categoryLabel: 'Vách ngăn CNC / Cắt khắc Laser',
                name: 'Vách ngăn CNC',
                driveId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
                oldPrice: 1350000,
                salePrice: 1090000,
                unit: '/m²',
                discount: 19,
                desc: 'Gia công cắt vách ngăn hoa văn CNC trên gỗ MDF, nhựa PVC Foam, Alu sắc sảo. Tạo không gian riêng tư tinh tế cho phòng khách, văn phòng, spa và nhà hàng.'
            },
            {
                id: 'sp-14',
                group: 'mat-dung',
                categoryLabel: 'Tranh dán tường, decal kính văn phòng',
                name: 'Tranh Dán Tường 3D',
                driveId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
                oldPrice: 380000,
                salePrice: 290000,
                unit: '/m²',
                discount: 24,
                desc: 'In và thi công tranh dán tường 3D vải lụa cao cấp, decal dán kính mờ cắt logo văn phòng. Hình ảnh sống động, không phai màu, thi công nhanh sạch trong ngày.'
            },

            // NHÓM 5: DỊCH VỤ THEO NGÀNH NGHỀ
            {
                id: 'sp-15',
                group: 'nganh-nghe',
                categoryLabel: 'Bảng hiệu Spa / Thẩm mỹ viện',
                name: 'Bảng Quảng Cáo Spa',
                driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
                oldPrice: 8500000,
                salePrice: 6900000,
                unit: '/trọn gói',
                discount: 19,
                desc: 'Thiết kế & thi công trọn gói bảng hiệu Spa, Thẩm mỹ viện phong cách sang trọng, tinh tế với nền Alu/lam sóng kết hợp chữ nổi Inox vàng gương hoặc Mica phát sáng.'
            },
            {
                id: 'sp-16',
                group: 'nganh-nghe',
                categoryLabel: 'Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng',
                name: 'Bảng hiệu Quán Cafe',
                driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
                oldPrice: 7200000,
                salePrice: 5800000,
                unit: '/trọn gói',
                discount: 19,
                desc: 'Thi công bảng hiệu Quán Cafe, Trà sữa, Nhà hàng ấn tượng, trẻ trung kết hợp chữ nổi LED, hộp đèn hút nổi và đèn Neon Sign thu hút khách hàng cả ban ngày lẫn buổi tối.'
            },
            {
                id: 'sp-17',
                group: 'nganh-nghe',
                categoryLabel: 'Bảng hiệu Shop thời trang / Showroom',
                name: 'Bảng hiệu Shop thời trang',
                driveId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
                oldPrice: 7800000,
                salePrice: 6350000,
                unit: '/trọn gói',
                discount: 19,
                desc: 'Thiết kế mặt tiền Shop thời trang, Showroom hiện đại, chuẩn nhận diện thương hiệu giúp nâng tầm sản phẩm trưng bày và tạo sức hút mạnh mẽ.'
            },
            {
                id: 'sp-18',
                group: 'nganh-nghe',
                categoryLabel: 'Bảng hiệu Công ty / Văn phòng / Nhà xưởng',
                name: 'Bảng hiệu Công ty',
                driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
                oldPrice: 4500000,
                salePrice: 3650000,
                unit: '/trọn gói',
                discount: 19,
                desc: 'Thi công bảng tên công ty Mica/Inox ăn mòn, bảng hiệu mặt tiền văn phòng và nhà xưởng chuyên nghiệp, đầy đủ quy chuẩn thông tin doanh nghiệp.'
            }
        ];

        const PROJECTS = [
            {
                id: 'da-1',
                categoryLabel: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
                name: 'Quán sữa chua cô Tây',
                driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
                location: 'Đà Nẵng',
                desc: 'Công trình thi công trọn gói ốp mặt dựng Alu kết hợp bộ chữ nổi phát sáng nổi bật cho Quán sữa chua cô Tây. Hoàn thiện đúng tiến độ, thẩm mỹ sắc nét.'
            },
            {
                id: 'da-2',
                categoryLabel: 'Hộp đèn / LED vẫy',
                name: 'Văn phòng bảo hiểm nhân thọ Hàn Quốc',
                driveId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
                location: 'Đà Nẵng',
                desc: 'Hạng mục hộp đèn quảng cáo và biển LED vẫy chuẩn nhận diện thương hiệu cho Văn phòng bảo hiểm nhân thọ Hàn Quốc. Ánh sáng đồng đều, bền bỉ.'
            },
            {
                id: 'da-3',
                categoryLabel: 'Backdrop lễ tân / Văn phòng',
                name: 'Backdrop Quầy Lễ Tân',
                driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
                location: 'Đà Nẵng',
                desc: 'Thiết kế và thi công Backdrop Quầy Lễ Tân văn phòng sang trọng với logo chữ nổi cao cấp, tạo ấn tượng chuyên nghiệp ngay từ cái nhìn đầu tiên.'
            },
            {
                id: 'da-4',
                categoryLabel: 'Chữ nổi nghệ thuật / Neon Sign',
                name: 'Chữ nổi nghệ thuật',
                driveId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
                location: 'Đà Nẵng',
                desc: 'Gia công bộ chữ nổi nghệ thuật kết hợp hiệu ứng ánh sáng LED tinh tế, làm bừng sáng không gian kinh doanh cả ngày lẫn đêm.'
            }
        ];

        const BLOG_POSTS = [
            {
                id: 'bv-1',
                cat: 'tu-van',
                catName: 'Tư vấn bảng hiệu',
                date: '18/12/2026',
                title: 'Nên chọn chữ nổi Mica hay chữ nổi Inox 304 cho bảng hiệu mặt tiền?',
                driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                excerpt: 'So sánh độ bền, hiệu ứng ánh sáng và chi phí đầu tư giữa chữ nổi Mica có đèn và chữ nổi Inox vàng gương để chủ cửa hàng dễ dàng lựa chọn.',
                content: 'Chữ nổi Mica Đài Loan nổi bật nhờ màu sắc đa dạng và khả năng xuyên sáng tuyệt vời vào ban đêm, rất phù hợp cho quán cafe, shop thời trang, nhà thuốc. Trong khi đó, chữ nổi Inox 304 vàng gương hoặc trắng xước mang lại sự sang trọng vượt trội, chống oxy hóa hoàn hảo dưới thời tiết miền Trung. Kết hợp mặt Mica + viền Inox là xu hướng được nhiều khách hàng tại Đà Nẵng ưa chuộng nhất hiện nay.'
            },
            {
                id: 'bv-2',
                cat: 'thiet-ke',
                catName: 'Thiết kế & Vật liệu',
                date: '12/12/2026',
                title: 'Kinh nghiệm làm bảng hiệu Spa & Quán Cafe thu hút khách ngay từ mặt tiền',
                driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
                excerpt: 'Bí quyết phối màu sắc thương hiệu, bố cục chữ nổi và ánh sáng đèn LED giúp cửa hàng nổi bật giữa phố đông tại Đà Nẵng.',
                content: 'Một bảng hiệu đẹp cần đảm bảo 3 yếu tố: Dễ đọc trong vòng 3 giây, tương phản tốt giữa màu nền và màu chữ, và chiếu sáng rõ ràng vào buổi tối. Với ngành Spa nên ưu tiên nền sáng hoặc xanh rêu/trắng kết hợp chữ vàng gương; còn với Quán Cafe nên bổ sung thêm hộp đèn hút nổi tròn/vuông và đèn Neon Sign tạo điểm nhấn check-in.'
            },
            {
                id: 'bv-3',
                cat: 'thi-cong',
                catName: 'Thi công thực tế',
                date: '05/12/2026',
                title: 'Quy trình thi công ốp mặt dựng Alu chuẩn kỹ thuật chịu gió bão miền Trung',
                driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                excerpt: 'Tìm hiểu kết cấu khung sắt mạ kẽm, độ dày tấm Aluminium và kỹ thuật bắn keo silicone chống thấm của đội ngũ Quảng Cáo Tuấn Phạm.',
                content: 'Đà Nẵng là khu vực thường xuyên chịu ảnh hưởng của nắng gắt và gió bão mùa mưa. Vì vậy Quảng Cáo Tuấn Phạm luôn sử dụng hệ khung sắt hộp mạ kẽm dày 1.2mm – 1.4mm hàn kết cấu chắc chắn, liên kết nở sắt sâu vào tường bê tông, ốp tấm Alu ngoài trời độ phủ nhôm tiêu chuẩn và đi đường keo chống thấm kỹ lưỡng.'
            },
            {
                id: 'bv-4',
                cat: 'tu-van',
                catName: 'Tư vấn bảng hiệu',
                date: '28/11/2026',
                title: 'Ưu điểm của hộp đèn Mica hút nổi & Biển LED vẫy tăng 200% độ nhận diện',
                driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
                excerpt: 'Tại sao hầu hết các cửa hàng mặt phố đều lắp thêm hộp đèn hút nổi 40x60cm hoặc đèn LED vẫy bên cạnh bảng hiệu chính?',
                content: 'Bảng hiệu chính thường nằm song song với mặt đường nên người đi xe máy rất dễ đi lướt qua. Việc lắp thêm hộp đèn hút nổi mica hoặc hộp đèn LED vẫy vuông góc với mặt tiền sẽ đón trực diện tầm nhìn từ cả hai chiều lưu thông, giúp tăng đáng kể lượng khách ghé vào cửa hàng với mức chi phí đầu tư rất hợp lý.'
            }
        ];

        // Trạng thái Giỏ hàng
        let cart = [];

        /**
         * Hiển thị thẻ sản phẩm chuẩn theme Flatsome
         */
        function createProductCardHTML(p) {
            return `
                <article class="flatsome-product-card">
                    <div class="product-img-box cursor-pointer" onclick="openProductModal('${p.id}')">
                        <span class="flatsome-sale-badge">-${p.discount}%</span>
                        <img
                            src="${driveThumb(p.driveId)}"
                            data-gdrive-id="${p.driveId}"
                            onerror="handleDriveImgError(this)"
                            alt="${p.name}"
                            loading="lazy"
                        >
                    </div>
                    <div class="p-2.5 sm:p-3 flex flex-col flex-1">
                        <p class="text-[10.5px] sm:text-[11px] text-slate-400 mb-1 leading-snug">${p.categoryLabel}</p>
                        <h3 class="flatsome-product-title cursor-pointer" onclick="openProductModal('${p.id}')">${p.name}</h3>
                        <div class="flatsome-price-wrap">
                            <span class="flatsome-price-old">${formatVND(p.oldPrice)}</span>
                            <span class="flatsome-price-sale">${formatVND(p.salePrice)}<span class="text-[10px] font-normal text-slate-500">${p.unit}</span></span>
                        </div>
                        <div class="mt-2.5 pt-2 border-t border-slate-100 flex items-center gap-1.5">
                            <button type="button" onclick="addToCart('${p.id}')"
                                class="flex-1 py-1.5 px-2 rounded bg-brand-primary hover:bg-brand-accent text-white text-[11px] font-semibold transition text-center">
                                <i class="fa-solid fa-cart-plus mr-1"></i>Thêm vào giỏ
                            </button>
                            <button type="button" onclick="openProductModal('${p.id}')" aria-label="Xem chi tiết"
                                class="py-1.5 px-2.5 rounded border border-slate-200 hover:border-brand-primary text-slate-600 hover:text-brand-primary text-[11px] transition">
                                <i class="fa-regular fa-eye"></i>
                            </button>
                        </div>
                    </div>
                </article>
            `;
        }

        /**
         * Hiển thị thẻ Dự án đã làm
         */
        function createProjectCardHTML(proj) {
            return `
                <article class="flatsome-product-card cursor-pointer" onclick="openProjectModal('${proj.id}')">
                    <div class="product-img-box">
                        <img
                            src="${driveThumb(proj.driveId)}"
                            data-gdrive-id="${proj.driveId}"
                            onerror="handleDriveImgError(this)"
                            alt="${proj.name}"
                            loading="lazy"
                        >
                    </div>
                    <div class="p-2.5 sm:p-3 flex flex-col flex-1">
                        <p class="text-[10.5px] sm:text-[11px] font-semibold text-brand-accent mb-1 leading-snug">${proj.categoryLabel}</p>
                        <h3 class="flatsome-product-title">${proj.name}</h3>
                        <div class="mt-auto pt-2 flex items-center justify-between text-[11px] text-slate-500 border-t border-slate-100">
                            <span><i class="fa-solid fa-location-dot text-brand-primary mr-1"></i>${proj.location}</span>
                            <span class="font-semibold text-brand-primary">Xem chi tiết</span>
                        </div>
                    </div>
                </article>
            `;
        }

        /**
         * Render toàn bộ các nhóm sản phẩm, dự án & bài viết
         */
        function renderAllSections() {
            const groups = {
                'chu-noi': 'grid-chu-noi',
                'hop-den': 'grid-hop-den',
                'led': 'grid-led',
                'mat-dung': 'grid-mat-dung',
                'nganh-nghe': 'grid-nganh-nghe'
            };

            Object.keys(groups).forEach(groupKey => {
                const container = document.getElementById(groups[groupKey]);
                if (!container) return;
                const items = PRODUCTS.filter(p => p.group === groupKey);
                container.innerHTML = items.map(createProductCardHTML).join('');
            });

            const projectContainer = document.getElementById('grid-du-an');
            if (projectContainer) {
                projectContainer.innerHTML = PROJECTS.map(createProjectCardHTML).join('');
            }

            renderBlogPosts('all');
        }

        function renderBlogPosts(category) {
            const container = document.getElementById('blog-grid');
            if (!container) return;
            const filtered = category === 'all' ? BLOG_POSTS : BLOG_POSTS.filter(b => b.cat === category);

            container.innerHTML = filtered.map(post => `
                <article class="flatsome-product-card cursor-pointer" onclick="openBlogModal('${post.id}')">
                    <div class="product-img-box">
                        <img
                            src="${driveThumb(post.driveId)}"
                            data-gdrive-id="${post.driveId}"
                            onerror="handleDriveImgError(this)"
                            alt="${post.title}"
                            loading="lazy"
                        >
                    </div>
                    <div class="p-3 sm:p-3.5 flex flex-col flex-1">
                        <div class="flex items-center justify-between text-[11px] text-slate-400 mb-1.5">
                            <span class="font-semibold text-brand-primary">${post.catName}</span>
                            <span>${post.date}</span>
                        </div>
                        <h3 class="text-[13px] sm:text-sm font-bold text-slate-800 leading-snug mb-1.5 hover:text-brand-accent transition">${post.title}</h3>
                        <p class="text-xs text-slate-600 leading-relaxed mb-2.5">${post.excerpt}</p>
                        <span class="mt-auto text-xs font-bold text-brand-accent inline-flex items-center gap-1">
                            Đọc tiếp <i class="fa-solid fa-arrow-right text-[10px]"></i>
                        </span>
                    </div>
                </article>
            `).join('');
        }

        /**
         * =========================================================
         * BANNER SLIDER TỰ TRƯỢT 3 GIÂY (2 ẢNH BẰNG NHAU)
         * =========================================================
         */
        let currentSlide = 0;
        const totalSlides = 2;
        let sliderTimer = null;

        function updateSlider() {
            const track = document.getElementById('hero-track');
            if (!track) return;
            track.style.transform = `translateX(-${currentSlide * 100}%)`;

            document.querySelectorAll('.slider-dot').forEach((dot, idx) => {
                if (idx === currentSlide) {
                    dot.classList.remove('w-2.5', 'bg-white/50');
                    dot.classList.add('w-6', 'bg-amber-400');
                } else {
                    dot.classList.remove('w-6', 'bg-amber-400');
                    dot.classList.add('w-2.5', 'bg-white/50');
                }
            });
        }

        function startSliderAutoPlay() {
            stopSliderAutoPlay();
            sliderTimer = setInterval(() => {
                currentSlide = (currentSlide + 1) % totalSlides;
                updateSlider();
            }, 3000); // Tự trượt đúng 3 giây
        }

        function stopSliderAutoPlay() {
            if (sliderTimer) clearInterval(sliderTimer);
        }

        /**
         * =========================================================
         * CHỨC NĂNG GIỎ HÀNG & THÔNG BÁO TOAST
         * =========================================================
         */
        function showToast(message) {
            const toast = document.getElementById('toast-box');
            if (!toast) return;
            toast.textContent = message;
            toast.classList.remove('hidden');
            clearTimeout(toast._timer);
            toast._timer = setTimeout(() => {
                toast.classList.add('hidden');
            }, 3000);
        }

        function addToCart(productId) {
            const product = PRODUCTS.find(p => p.id === productId);
            if (!product) return;

            const existing = cart.find(item => item.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...product, qty: 1 });
            }
            updateCartUI();
            showToast('Đã thêm "' + product.name + '" vào giỏ hàng!');
        }

        function changeCartQty(productId, delta) {
            const idx = cart.findIndex(item => item.id === productId);
            if (idx === -1) return;
            cart[idx].qty += delta;
            if (cart[idx].qty <= 0) {
                cart.splice(idx, 1);
            }
            updateCartUI();
        }

        function updateCartUI() {
            const badge = document.getElementById('cart-count-badge');
            const list = document.getElementById('cart-items-list');
            const totalEl = document.getElementById('cart-total-price');

            const totalItems = cart.reduce((sum, item) => sum + item.qty, 0);
            const totalPrice = cart.reduce((sum, item) => sum + item.salePrice * item.qty, 0);

            if (badge) badge.textContent = totalItems;
            if (totalEl) totalEl.textContent = formatVND(totalPrice);

            if (!list) return;
            if (cart.length === 0) {
                list.innerHTML = `
                    <div class="text-center py-10 text-slate-400 space-y-2">
                        <i class="fa-solid fa-bag-shopping text-4xl opacity-40"></i>
                        <p class="text-sm font-medium">Chưa có sản phẩm nào trong giỏ hàng.</p>
                        <p class="text-xs">Hãy chọn mẫu bảng hiệu bạn quan tâm để nhận báo giá nhanh.</p>
                    </div>
                `;
                return;
            }

            list.innerHTML = cart.map(item => `
                <div class="flex gap-3 p-2.5 rounded-lg border border-slate-200 bg-white">
                    <img
                        src="${driveThumb(item.driveId)}"
                        data-gdrive-id="${item.driveId}"
                        onerror="handleDriveImgError(this)"
                        alt="${item.name}"
                        class="w-16 h-14 object-cover rounded flex-shrink-0 bg-slate-100"
                    >
                    <div class="flex-1 min-w-0">
                        <h4 class="text-xs font-bold text-slate-800 leading-snug">${item.name}</h4>
                        <p class="text-xs font-bold text-brand-accent mt-0.5">${formatVND(item.salePrice)} <span class="text-[10px] text-slate-400 font-normal">${item.unit}</span></p>
                        <div class="flex items-center gap-2 mt-1.5">
                            <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">-</button>
                            <span class="text-xs font-bold w-5 text-center">${item.qty}</span>
                            <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        /**
         * =========================================================
         * MODAL XEM NHANH CHI TIẾT SẢN PHẨM, DỰ ÁN & BÀI VIẾT
         * =========================================================
         */
        function showDetailModal(html) {
            const modal = document.getElementById('detail-modal');
            const body = document.getElementById('detail-modal-body');
            if (!modal || !body) return;
            body.innerHTML = html;
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeDetailModal() {
            const modal = document.getElementById('detail-modal');
            if (!modal) return;
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function openProductModal(id) {
            const p = PRODUCTS.find(item => item.id === id);
            if (!p) return;
            showDetailModal(`
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 items-start">
                    <div class="relative rounded-lg overflow-hidden border border-slate-200 bg-slate-100 aspect-[4/3]">
                        <span class="flatsome-sale-badge">-${p.discount}%</span>
                        <img
                            src="${driveThumb(p.driveId)}"
                            data-gdrive-id="${p.driveId}"
                            onerror="handleDriveImgError(this)"
                            alt="${p.name}"
                            class="w-full h-full object-cover"
                        >
                    </div>
                    <div class="space-y-2.5">
                        <p class="text-xs font-semibold text-brand-primary">${p.categoryLabel}</p>
                        <h3 class="text-base sm:text-lg font-extrabold text-slate-900 leading-snug">${p.name}</h3>
                        <div class="flex items-baseline gap-2.5 py-1">
                            <span class="text-sm text-slate-400 line-through">${formatVND(p.oldPrice)}</span>
                            <span class="text-lg font-extrabold text-brand-accent">${formatVND(p.salePrice)} <span class="text-xs font-normal text-slate-500">${p.unit}</span></span>
                        </div>
                        <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">${p.desc}</p>
                        <div class="text-xs text-slate-600 bg-slate-50 p-3 rounded-lg border border-slate-200 space-y-1">
                            <p><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Khảo sát &amp; lên thiết kế 3D tại Đà Nẵng</p>
                            <p><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Gia công trực tiếp tại xưởng 163 Lê Thạch</p>
                            <p><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Bảo hành kỹ thuật &amp; ánh sáng dài hạn</p>
                        </div>
                        <div class="flex flex-wrap gap-2 pt-2">
                            <button type="button" onclick="addToCart('${p.id}'); closeDetailModal();"
                                class="flex-1 py-2.5 px-4 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-xs font-bold uppercase transition">
                                <i class="fa-solid fa-cart-plus mr-1"></i>Thêm vào giỏ
                            </button>
                            <a href="#form-bao-gia" onclick="prefillQuote('${p.name}'); closeDetailModal();"
                                class="flex-1 py-2.5 px-4 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white text-xs font-bold uppercase text-center transition">
                                Yêu cầu báo giá
                            </a>
                        </div>
                    </div>
                </div>
            `);
        }

        function openProjectModal(id) {
            const proj = PROJECTS.find(item => item.id === id);
            if (!proj) return;
            showDetailModal(`
                <div class="space-y-3.5">
                    <div class="rounded-lg overflow-hidden border border-slate-200 bg-slate-100 aspect-[16/10]">
                        <img
                            src="${driveThumb(proj.driveId)}"
                            data-gdrive-id="${proj.driveId}"
                            onerror="handleDriveImgError(this)"
                            alt="${proj.name}"
                            class="w-full h-full object-cover"
                        >
                    </div>
                    <div>
                        <p class="text-xs font-bold text-brand-accent uppercase">${proj.categoryLabel}</p>
                        <h3 class="text-lg font-extrabold text-brand-primary mt-0.5">${proj.name}</h3>
                        <p class="text-xs text-slate-500 mt-1"><i class="fa-solid fa-location-dot mr-1"></i>Địa điểm thi công: ${proj.location}</p>
                    </div>
                    <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">${proj.desc}</p>
                    <div class="pt-2 flex flex-wrap gap-2">
                        <a href="#form-bao-gia" onclick="prefillQuote('Thi công mẫu tương tự dự án: ${proj.name}'); closeDetailModal();"
                           class="px-5 py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white text-xs font-bold uppercase transition">
                           Tư vấn làm mẫu tương tự
                        </a>
                        <a href="tel:0961181077"
                           class="px-5 py-2.5 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-xs font-bold uppercase transition">
                           Gọi 0961.181.077
                        </a>
                    </div>
                </div>
            `);
        }

        function openBlogModal(id) {
            const post = BLOG_POSTS.find(item => item.id === id);
            if (!post) return;
            showDetailModal(`
                <div class="space-y-3.5">
                    <div class="flex items-center gap-2 text-xs text-slate-500">
                        <span class="font-bold text-brand-primary">${post.catName}</span>
                        <span>•</span>
                        <span>${post.date}</span>
                    </div>
                    <h3 class="text-base sm:text-xl font-extrabold text-slate-900 leading-snug">${post.title}</h3>
                    <div class="rounded-lg overflow-hidden border border-slate-200 aspect-[16/9]">
                        <img
                            src="${driveThumb(post.driveId)}"
                            data-gdrive-id="${post.driveId}"
                            onerror="handleDriveImgError(this)"
                            alt="${post.title}"
                            class="w-full h-full object-cover"
                        >
                    </div>
                    <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">${post.content}</p>
                    <div class="p-3.5 rounded-lg bg-brand-light border border-slate-200 text-xs text-slate-700">
                        Cần tư vấn chi tiết hơn cho mặt bằng của bạn? Liên hệ ngay <strong>CÔNG TY TNHH MTV DỊCH VỤ QUẢNG CÁO TUẤN PHẠM</strong> — Hotline/Zalo: <a href="tel:0961181077" class="font-bold text-brand-accent">0961.181.077</a>.
                    </div>
                </div>
            `);
        }

        function prefillQuote(text) {
            const noteEl = document.getElementById('q-note');
            if (noteEl) {
                noteEl.value = 'Tôi cần tư vấn và báo giá sản phẩm: ' + text;
                noteEl.focus();
            }
        }

        /**
         * =========================================================
         * KHỞI TẠO SỰ KIỆN KHI TẢI TRANG
         * =========================================================
         */
        document.addEventListener('DOMContentLoaded', () => {
            renderAllSections();
            updateCartUI();
            startSliderAutoPlay();

            // Nút điều khiển slider
            document.getElementById('prev-slide')?.addEventListener('click', () => {
                currentSlide = (currentSlide - 1 + totalSlides) % totalSlides;
                updateSlider();
                startSliderAutoPlay();
            });

            document.getElementById('next-slide')?.addEventListener('click', () => {
                currentSlide = (currentSlide + 1) % totalSlides;
                updateSlider();
                startSliderAutoPlay();
            });

            document.querySelectorAll('.slider-dot').forEach(dot => {
                dot.addEventListener('click', () => {
                    currentSlide = Number(dot.getAttribute('data-index') || '0');
                    updateSlider();
                    startSliderAutoPlay();
                });
            });

            // Hỗ trợ vuốt cảm ứng trên điện thoại cho banner slider
            const heroSlider = document.getElementById('hero-slider');
            let touchStartX = 0;
            if (heroSlider) {
                heroSlider.addEventListener('touchstart', (e) => {
                    touchStartX = e.changedTouches[0].screenX;
                    stopSliderAutoPlay();
                }, { passive: true });

                heroSlider.addEventListener('touchend', (e) => {
                    const diff = e.changedTouches[0].screenX - touchStartX;
                    if (Math.abs(diff) > 35) {
                        currentSlide = diff < 0
                            ? (currentSlide + 1) % totalSlides
                            : (currentSlide - 1 + totalSlides) % totalSlides;
                        updateSlider();
                    }
                    startSliderAutoPlay();
                }, { passive: true });
            }

            // Menu trượt trên điện thoại
            const mobileDrawer = document.getElementById('mobile-menu-drawer');
            const mobileOverlay = document.getElementById('mobile-menu-overlay');

            function toggleMobileMenu(open) {
                if (!mobileDrawer || !mobileOverlay) return;
                if (open) {
                    mobileOverlay.classList.remove('hidden');
                    mobileDrawer.classList.remove('-translate-x-full');
                } else {
                    mobileOverlay.classList.add('hidden');
                    mobileDrawer.classList.add('-translate-x-full');
                }
            }

            document.getElementById('open-mobile-menu')?.addEventListener('click', () => toggleMobileMenu(true));
            document.getElementById('close-mobile-menu')?.addEventListener('click', () => toggleMobileMenu(false));
            mobileOverlay?.addEventListener('click', () => toggleMobileMenu(false));

            document.querySelectorAll('.mobile-nav-link').forEach(link => {
                link.addEventListener('click', () => toggleMobileMenu(false));
            });

            document.querySelectorAll('.accordion-toggle').forEach(btn => {
                btn.addEventListener('click', () => {
                    const content = btn.nextElementSibling;
                    const icon = btn.querySelector('i');
                    if (content) content.classList.toggle('hidden');
                    if (icon) icon.classList.toggle('rotate-180');
                });
            });

            // Giỏ hàng trượt
            const cartDrawer = document.getElementById('cart-drawer');
            const cartOverlay = document.getElementById('cart-overlay');

            function toggleCart(open) {
                if (!cartDrawer || !cartOverlay) return;
                if (open) {
                    cartOverlay.classList.remove('hidden');
                    cartDrawer.classList.remove('translate-x-full');
                } else {
                    cartOverlay.classList.add('hidden');
                    cartDrawer.classList.add('translate-x-full');
                }
            }

            document.getElementById('open-cart-btn')?.addEventListener('click', () => toggleCart(true));
            document.getElementById('close-cart-btn')?.addEventListener('click', () => toggleCart(false));
            cartOverlay?.addEventListener('click', () => toggleCart(false));

            document.getElementById('cart-quote-btn')?.addEventListener('click', () => {
                if (cart.length === 0) {
                    showToast('Giỏ hàng đang trống. Vui lòng chọn sản phẩm trước!');
                    return;
                }
                const summary = cart.map(i => `${i.name} (SL: ${i.qty})`).join(', ');
                prefillQuote(summary);
                toggleCart(false);
                document.getElementById('form-bao-gia')?.scrollIntoView({ behavior: 'smooth' });
                showToast('Đã điền danh sách sản phẩm vào form báo giá!');
            });

            // Đóng modal chi tiết
            document.getElementById('close-detail-modal')?.addEventListener('click', closeDetailModal);
            document.getElementById('detail-modal')?.addEventListener('click', (e) => {
                if (e.target.id === 'detail-modal') closeDetailModal();
            });

            // Tìm kiếm sản phẩm
            const searchForm = document.getElementById('header-search-form');
            const searchInput = document.getElementById('search-input');
            const searchSection = document.getElementById('search-results-section');
            const searchGrid = document.getElementById('search-results-grid');
            const searchTitle = document.getElementById('search-results-title');

            searchForm?.addEventListener('submit', (e) => {
                e.preventDefault();
                const keyword = (searchInput?.value || '').trim().toLowerCase();
                if (!keyword) {
                    searchSection?.classList.add('hidden');
                    return;
                }
                const matches = PRODUCTS.filter(p =>
                    p.name.toLowerCase().includes(keyword) ||
                    p.categoryLabel.toLowerCase().includes(keyword) ||
                    p.desc.toLowerCase().includes(keyword)
                );

                if (searchTitle) {
                    searchTitle.textContent = `Kết quả tìm kiếm cho "${searchInput.value}" (${matches.length} sản phẩm)`;
                }
                if (searchGrid) {
                    searchGrid.innerHTML = matches.length > 0
                        ? matches.map(createProductCardHTML).join('')
                        : `<div class="col-span-full py-6 text-center text-sm text-slate-500">Không tìm thấy mẫu phù hợp. Vui lòng gọi <strong>0961.181.077</strong> để được tư vấn trực tiếp.</div>`;
                }
                searchSection?.classList.remove('hidden');
                searchSection?.scrollIntoView({ behavior: 'smooth', block: 'start' });
            });

            document.getElementById('clear-search-btn')?.addEventListener('click', () => {
                if (searchInput) searchInput.value = '';
                searchSection?.classList.add('hidden');
            });

            // Lọc danh mục bài viết trang chủ
            document.querySelectorAll('.blog-filter-btn').forEach(btn => {
                btn.addEventListener('click', () => {
                    document.querySelectorAll('.blog-filter-btn').forEach(b => {
                        b.classList.remove('bg-brand-primary', 'text-white');
                        b.classList.add('bg-white', 'border', 'border-slate-200', 'text-slate-700');
                    });
                    btn.classList.remove('bg-white', 'border', 'border-slate-200', 'text-slate-700');
                    btn.classList.add('bg-brand-primary', 'text-white');
                    renderBlogPosts(btn.getAttribute('data-cat') || 'all');
                });
            });

            // Xử lý gửi Form Yêu cầu & Báo giá
            document.getElementById('quote-form')?.addEventListener('submit', (e) => {
                e.preventDefault();
                const name = document.getElementById('q-name')?.value.trim();
                const phone = document.getElementById('q-phone')?.value.trim();
                if (!name || !phone) {
                    showToast('Vui lòng nhập đầy đủ Họ tên và Số điện thoại!');
                    return;
                }
                e.target.reset();
                showToast('Cảm ơn ' + name + '! Quảng Cáo Tuấn Phạm sẽ gọi lại tư vấn trong 15 phút.');
            });
        });
    </script>
</body>
</html>
