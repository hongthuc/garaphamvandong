<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>GARAGE Ô Tô PHẠM VĂN ĐỒNG | Sửa Chữa & Bảo Dưỡng Ô Tô Uy Tín Đà Nẵng</title>
  <meta name="description" content="GARAGE Ô Tô PHẠM VĂN ĐỒNG - Địa chỉ: Lô A5 Phạm Văn Đồng, Sơn Trà, Đà Nẵng. Hotline: 0339.228.438. Chuyên bảo dưỡng định kỳ, sửa chữa động cơ - hộp số, gầm - lái - phanh, điện lạnh ô tô và cứu hộ 24/7." />
  <meta name="keywords" content="Garage ô tô Phạm Văn Đồng, gara ô tô Đà Nẵng, sửa chữa ô tô Sơn Trà, bảo dưỡng ô tô Đà Nẵng, cứu hộ ô tô 24/7 Đà Nẵng, garaphamvandong.com" />

  <!-- Meta Open Graph & Thumbnail Logo khi chia sẻ link trang web -->
  <meta property="og:type" content="website" />
  <meta property="og:site_name" content="GARAGE Ô Tô PHẠM VĂN ĐỒNG" />
  <meta property="og:title" content="GARAGE Ô Tô PHẠM VĂN ĐỒNG - Sửa Chữa & Bảo Dưỡng Ô Tô Đà Nẵng" />
  <meta property="og:description" content="Trung tâm bảo dưỡng, sửa chữa ô tô chuyên nghiệp tại Lô A5 Phạm Văn Đồng, Sơn Trà, Đà Nẵng. Hotline/Zalo: 0339.228.438." />
  <meta property="og:url" content="https://garaphamvandong.com" />
  <meta property="og:image" content="https://lh3.googleusercontent.com/d/1F2WugAfy4_bgfL7aZ7QiaTd_IIMCQWzx" />
  <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1F2WugAfy4_bgfL7aZ7QiaTd_IIMCQWzx" />
  <meta property="og:image:alt" content="Logo GARAGE Ô Tô PHẠM VĂN ĐỒNG" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="GARAGE Ô Tô PHẠM VĂN ĐỒNG - garaphamvandong.com" />
  <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1F2WugAfy4_bgfL7aZ7QiaTd_IIMCQWzx" />
  <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1F2WugAfy4_bgfL7aZ7QiaTd_IIMCQWzx" />

  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            brandNavy: '#0B1F3A',
            brandNavyDark: '#071426',
            brandRed: '#D9232E',
            brandRedDark: '#B31922',
            brandGold: '#F59E0B',
            surfaceGray: '#F4F6F9',
          }
        }
      }
    }
  </script>

  <style>
    /* Reset chống tràn viền ngang trên mọi thiết bị */
    *, *::before, *::after {
      box-sizing: border-box;
    }
    html, body {
      max-width: 100%;
      overflow-x: hidden;
      scroll-behavior: smooth;
      font-family: 'Inter', sans-serif;
      background-color: #FFFFFF;
      color: #1E293B;
      margin: 0;
      padding: 0;
    }

    /* Chiều ngang giao diện trên máy tính bằng 98% kích thước màn hình */
    .flatsome-container {
      width: 96%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
    }
    @media (min-width: 1024px) {
      .flatsome-container {
        width: 98%;
        max-width: 1920px;
      }
    }

    /* Tỷ lệ khung hình Banner chuẩn 300x250 trên điện thoại và 1920x1000 trên máy tính */
    .hero-banner-frame {
      position: relative;
      width: 100%;
      aspect-ratio: 300 / 250;
      overflow: hidden;
      background-color: #0B1F3A;
    }
    @media (min-width: 768px) {
      .hero-banner-frame {
        aspect-ratio: 1920 / 1000;
        max-height: 760px;
      }
    }

    /* Hiệu ứng chuyển slide mượt mà */
    .hero-slide {
      position: absolute;
      inset: 0;
      opacity: 0;
      visibility: hidden;
      transition: opacity 0.65s ease-in-out, visibility 0.65s ease-in-out;
    }
    .hero-slide.active {
      opacity: 1;
      visibility: visible;
      z-index: 10;
    }

    /* Menu danh mục trên máy tính viết liền trên 1 hàng, chữ gọn không xuống dòng */
    .nav-menu-item {
      white-space: nowrap;
      font-size: 13px;
      font-weight: 600;
      letter-spacing: 0.01em;
    }
    @media (min-width: 1280px) {
      .nav-menu-item {
        font-size: 14px;
      }
    }

    /* Dropdown Flatsome style */
    .has-dropdown:hover .nav-dropdown {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }
    .nav-dropdown {
      opacity: 0;
      visibility: hidden;
      transform: translateY(8px);
      transition: all 0.2s ease;
    }

    /* Hiệu ứng rung nhẹ cho nút Hotline nổi */
    @keyframes pulseRing {
      0% { transform: scale(0.95); opacity: 0.75; }
      70% { transform: scale(1.35); opacity: 0; }
      100% { transform: scale(1.35); opacity: 0; }
    }
    .pulse-ring::before {
      content: '';
      position: absolute;
      inset: -4px;
      border-radius: 9999px;
      background-color: inherit;
      z-index: -1;
      animation: pulseRing 1.8s infinite;
    }

    /* Ẩn thanh cuộn ngang cho dải danh mục gọn */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>
<body class="antialiased selection:bg-brandRed selection:text-white">

  <!-- =====================================================================
       FLATSOME HEADER: HÀNG TRÊN (LOGO GỌN + TÌM KIẾM) & DANH MỤC 1 HÀNG
       (Không đặt nút Gọi ngay trên Header để tránh tràn viền giao diện)
       ===================================================================== -->
  <header id="masthead" class="sticky top-0 z-40 bg-white border-b border-slate-200 shadow-sm w-full">
    <!-- Top Info Bar gọn nhẹ -->
    <div class="bg-brandNavy text-white text-[11px] sm:text-xs py-1.5">
      <div class="flatsome-container flex items-center justify-between gap-2">
        <p class="truncate">
          <span class="font-semibold text-amber-400">GARAGE Ô Tô PHẠM VĂN ĐỒNG</span> — Lô A5 Phạm Văn Đồng, Sơn Trà, Đà Nẵng
        </p>
        <p class="hidden sm:block whitespace-nowrap text-slate-200">
          Mở cửa: 07:30 – 18:00 (Hỗ trợ cứu hộ 24/7)
        </p>
      </div>
    </div>

    <!-- Main Header Row: Logo gọn nhỏ + Thanh tìm kiếm + Menu điều hướng -->
    <div class="flatsome-container py-2 md:py-2.5">
      <div class="flex items-center justify-between gap-2 md:gap-4">
        
        <!-- Logo chỉnh gọn nhỏ lại -->
        <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group" title="GARAGE Ô Tô PHẠM VĂN ĐỒNG">
          <div class="w-10 h-10 sm:w-11 sm:h-11 md:w-12 md:h-12 rounded-lg overflow-hidden border border-slate-200 bg-white flex items-center justify-center p-0.5 shadow-xs">
            <img
              src="https://lh3.googleusercontent.com/d/1F2WugAfy4_bgfL7aZ7QiaTd_IIMCQWzx"
              onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1F2WugAfy4_bgfL7aZ7QiaTd_IIMCQWzx&sz=w400';"
              alt="Logo Garage Ô Tô Phạm Văn Đồng"
              class="w-full h-full object-contain"
            />
          </div>
          <div class="leading-tight">
            <span class="block text-xs sm:text-sm md:text-[15px] font-extrabold text-brandNavy tracking-tight uppercase group-hover:text-brandRed transition-colors">
              GARAGE PHẠM VĂN ĐỒNG
            </span>
            <span class="block text-[10px] sm:text-[11px] font-medium text-slate-500">
              garaphamvandong.com
            </span>
          </div>
        </a>

        <!-- Thanh tìm kiếm dịch vụ / phụ tùng ở hàng trên -->
        <div class="flex-1 max-w-xs sm:max-w-sm md:max-w-md mx-1">
          <form onsubmit="handleSearchSubmit(event)" class="relative flex items-center w-full">
            <input
              id="headerSearchInput"
              type="text"
              placeholder="Tìm dịch vụ, bảo dưỡng, phụ tùng..."
              aria-label="Tìm kiếm dịch vụ"
              class="w-full pl-3 pr-9 py-1.5 sm:py-2 text-xs sm:text-sm bg-slate-100 border border-slate-200 rounded-lg text-slate-800 placeholder-slate-400 focus:outline-none focus:bg-white focus:border-brandRed transition-colors"
            />
            <button
              type="submit"
              aria-label="Tìm kiếm"
              class="absolute right-1.5 p-1.5 text-slate-500 hover:text-brandRed transition-colors"
            >
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 1010.5 18a7.5 7.5 0 006.15-3.35z" />
              </svg>
            </button>
          </form>
        </div>

        <!-- Danh mục trang web trên máy tính (Viết liền trên 1 hàng, chữ gọn không xuống dòng) -->
        <nav aria-label="Danh mục chính" class="hidden lg:flex items-center gap-4 xl:gap-6 shrink-0">
          <a href="#trang-chu" class="nav-menu-item text-brandRed border-b-2 border-brandRed py-1.5">
            Trang chủ
          </a>
          <a href="#gioi-thieu" class="nav-menu-item text-brandNavy hover:text-brandRed transition-colors py-1.5">
            Giới thiệu
          </a>

          <!-- Dropdown Dịch vụ sửa chữa -->
          <div class="relative has-dropdown py-1.5">
            <a href="#dich-vu" class="nav-menu-item text-brandNavy hover:text-brandRed transition-colors inline-flex items-center gap-1">
              <span>Dịch vụ sửa chữa</span>
              <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
              </svg>
            </a>
            <div class="nav-dropdown absolute left-0 top-full w-72 bg-white rounded-xl shadow-xl border border-slate-100 py-2 z-50">
              <a href="#dich-vu" onclick="filterServices('bao-duong')" class="block px-4 py-2 text-[13px] font-medium text-slate-700 hover:bg-slate-50 hover:text-brandRed">
                Bảo dưỡng định kỳ
              </a>
              <a href="#dich-vu" onclick="filterServices('dong-co')" class="block px-4 py-2 text-[13px] font-medium text-slate-700 hover:bg-slate-50 hover:text-brandRed">
                Sửa chữa Động cơ – Hộp số
              </a>
              <a href="#dich-vu" onclick="filterServices('gam-lai')" class="block px-4 py-2 text-[13px] font-medium text-slate-700 hover:bg-slate-50 hover:text-brandRed">
                Sửa chữa Hệ thống Gầm – Lái – Phanh
              </a>
              <a href="#dich-vu" onclick="filterServices('dien-lanh')" class="block px-4 py-2 text-[13px] font-medium text-slate-700 hover:bg-slate-50 hover:text-brandRed">
                Điện – Điện lạnh ô tô
              </a>
              <a href="#dich-vu" onclick="filterServices('cuu-ho')" class="block px-4 py-2 text-[13px] font-medium text-slate-700 hover:bg-slate-50 hover:text-brandRed">
                Cứu hộ ô tô 24/7
              </a>
            </div>
          </div>

          <a href="#bang-gia" class="nav-menu-item text-brandNavy hover:text-brandRed transition-colors py-1.5">
            Bảng giá
          </a>
          <a href="#tin-tuc" class="nav-menu-item text-brandNavy hover:text-brandRed transition-colors py-1.5">
            Tin tức
          </a>
          <a href="#lien-he" class="nav-menu-item text-brandNavy hover:text-brandRed transition-colors py-1.5">
            Liên hệ
          </a>
        </nav>

        <!-- Nút mở Menu Mobile -->
        <button
          id="mobileMenuToggle"
          type="button"
          onclick="toggleMobileMenu()"
          aria-label="Mở danh mục"
          class="lg:hidden p-2 rounded-lg border border-slate-200 text-brandNavy hover:bg-slate-100 shrink-0"
        >
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
        </button>
      </div>

      <!-- Menu Mobile Drawer (Thu gọn gọn gàng trên điện thoại) -->
      <div id="mobileMenuDrawer" class="hidden lg:hidden mt-2 pt-2 border-t border-slate-100">
        <ul class="flex flex-col space-y-1 text-sm font-semibold text-brandNavy">
          <li>
            <a href="#trang-chu" onclick="closeMobileMenu()" class="block px-3 py-2 rounded-lg bg-slate-50 text-brandRed">
              Trang chủ
            </a>
          </li>
          <li>
            <a href="#gioi-thieu" onclick="closeMobileMenu()" class="block px-3 py-2 rounded-lg hover:bg-slate-50">
              Giới thiệu
            </a>
          </li>
          <li>
            <button
              type="button"
              onclick="toggleMobileSubmenu()"
              class="w-full flex items-center justify-between px-3 py-2 rounded-lg hover:bg-slate-50 text-left"
            >
              <span>Dịch vụ sửa chữa</span>
              <svg id="mobileSubmenuIcon" class="w-4 h-4 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
              </svg>
            </button>
            <ul id="mobileSubmenuList" class="hidden pl-4 pr-2 py-1 space-y-1 text-xs font-medium text-slate-600 bg-slate-50/70 rounded-lg mt-1">
              <li><a href="#dich-vu" onclick="filterServices('bao-duong'); closeMobileMenu();" class="block py-1.5 px-2 hover:text-brandRed">• Bảo dưỡng định kỳ</a></li>
              <li><a href="#dich-vu" onclick="filterServices('dong-co'); closeMobileMenu();" class="block py-1.5 px-2 hover:text-brandRed">• Sửa chữa Động cơ – Hộp số</a></li>
              <li><a href="#dich-vu" onclick="filterServices('gam-lai'); closeMobileMenu();" class="block py-1.5 px-2 hover:text-brandRed">• Sửa chữa Hệ thống Gầm – Lái – Phanh</a></li>
              <li><a href="#dich-vu" onclick="filterServices('dien-lanh'); closeMobileMenu();" class="block py-1.5 px-2 hover:text-brandRed">• Điện – Điện lạnh ô tô</a></li>
              <li><a href="#dich-vu" onclick="filterServices('cuu-ho'); closeMobileMenu();" class="block py-1.5 px-2 hover:text-brandRed">• Cứu hộ ô tô 24/7</a></li>
            </ul>
          </li>
          <li>
            <a href="#bang-gia" onclick="closeMobileMenu()" class="block px-3 py-2 rounded-lg hover:bg-slate-50">
              Bảng giá
            </a>
          </li>
          <li>
            <a href="#tin-tuc" onclick="closeMobileMenu()" class="block px-3 py-2 rounded-lg hover:bg-slate-50">
              Tin tức
            </a>
          </li>
          <li>
            <a href="#lien-he" onclick="closeMobileMenu()" class="block px-3 py-2 rounded-lg hover:bg-slate-50">
              Liên hệ
            </a>
          </li>
        </ul>
      </div>
    </div>
  </header>

  <!-- =====================================================================
       SECTION 1: BANNER TỰ TRƯỢT 3 GIÂY (1920x1000 PC / 300x250 MOBILE)
       Chữ và hình ảnh nằm trọn trong banner, cách xa viền, không thiếu chữ
       ===================================================================== -->
  <section id="trang-chu" class="w-full pt-2 pb-4 bg-white">
    <div class="flatsome-container">
      <div class="hero-banner-frame rounded-xl md:rounded-2xl shadow-md border border-slate-200 select-none">

        <!-- SLIDE 1 -->
        <div class="hero-slide active" data-slide="0">
          <img
            src="https://lh3.googleusercontent.com/d/1ak8Hk1Akl-EO24b9aCjmJ9-Y93mjfsLz"
            onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1ak8Hk1Akl-EO24b9aCjmJ9-Y93mjfsLz&sz=w1920';"
            alt="Garage Ô Tô Phạm Văn Đồng Đà Nẵng"
            class="w-full h-full object-cover object-center"
          />
          <!-- Lớp phủ tối dịu đảm bảo chữ nổi bật rõ nét -->
          <div class="absolute inset-0 bg-gradient-to-r from-brandNavyDark/90 via-brandNavy/75 to-brandNavy/35"></div>
          
          <!-- Nội dung nằm trọn bên trong vùng an toàn cách xa viền banner -->
          <div class="absolute inset-0 flex items-center">
            <div class="w-full px-7 sm:px-12 md:px-20 lg:px-28">
              <div class="max-w-[230px] sm:max-w-md md:max-w-2xl">
                <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-wider text-amber-400 mb-1 md:mb-2">
                  GARAGE Ô TÔ PHẠM VĂN ĐỒNG
                </p>
                <h1 class="text-sm sm:text-xl md:text-4xl lg:text-5xl font-extrabold text-white leading-snug md:leading-tight mb-1.5 md:mb-4">
                  BẢO DƯỠNG &amp; SỬA CHỮA Ô TÔ CHUYÊN NGHIỆP ĐÀ NẴNG
                </h1>
                <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-slate-100 leading-relaxed mb-2.5 md:mb-6">
                  Động cơ • Hộp số • Gầm lái phanh • Điện lạnh • Cứu hộ 24/7 tại Lô A5 Phạm Văn Đồng, Sơn Trà.
                </p>
                <div class="flex flex-wrap items-center gap-2 md:gap-3">
                  <a href="#bao-gia-form" class="inline-block px-3 py-1.5 sm:px-4 sm:py-2 md:px-6 md:py-3 rounded-lg bg-brandRed hover:bg-brandRedDark text-white text-[11px] sm:text-xs md:text-sm font-bold shadow transition-colors">
                    Đặt Lịch &amp; Nhận Báo Giá
                  </a>
                  <a href="#dich-vu" class="hidden sm:inline-block px-4 py-2 md:px-6 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/30 text-xs md:text-sm font-semibold backdrop-blur-xs transition-colors">
                    Xem Dịch Vụ
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- SLIDE 2 -->
        <div class="hero-slide" data-slide="1">
          <img
            src="https://lh3.googleusercontent.com/d/1v_asieDTzqpybKMj1DhTd0Op-_BzmAj6"
            onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1v_asieDTzqpybKMj1DhTd0Op-_BzmAj6&sz=w1920';"
            alt="Trang thiết bị hiện đại tại Garage Ô Tô Phạm Văn Đồng"
            class="w-full h-full object-cover object-center"
          />
          <div class="absolute inset-0 bg-gradient-to-r from-brandNavyDark/90 via-brandNavy/75 to-brandNavy/35"></div>

          <!-- Nội dung nằm trọn bên trong vùng an toàn cách xa viền banner -->
          <div class="absolute inset-0 flex items-center">
            <div class="w-full px-7 sm:px-12 md:px-20 lg:px-28">
              <div class="max-w-[230px] sm:max-w-md md:max-w-2xl">
                <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-wider text-amber-400 mb-1 md:mb-2">
                  PHỤ TÙNG CHÍNH HÃNG • MINH BẠCH
                </p>
                <h2 class="text-sm sm:text-xl md:text-4xl lg:text-5xl font-extrabold text-white leading-snug md:leading-tight mb-1.5 md:mb-4">
                  CHẨN ĐOÁN CHÍNH XÁC – BÁO GIÁ RÕ RÀNG TRƯỚC KHI LÀM
                </h2>
                <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-slate-100 leading-relaxed mb-2.5 md:mb-6">
                  Đội ngũ kỹ thuật viên giàu kinh nghiệm, cầu nâng &amp; máy đọc lỗi hiện đại. Hotline: 0339.228.438.
                </p>
                <div class="flex flex-wrap items-center gap-2 md:gap-3">
                  <a href="#bang-gia" class="inline-block px-3 py-1.5 sm:px-4 sm:py-2 md:px-6 md:py-3 rounded-lg bg-brandRed hover:bg-brandRedDark text-white text-[11px] sm:text-xs md:text-sm font-bold shadow transition-colors">
                    Xem Bảng Giá Dịch Vụ
                  </a>
                  <a href="#lien-he" class="hidden sm:inline-block px-4 py-2 md:px-6 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/30 text-xs md:text-sm font-semibold backdrop-blur-xs transition-colors">
                    Chỉ Đường Tới Gara
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Nút điều hướng trái / phải -->
        <button
          type="button"
          onclick="prevHeroSlide()"
          aria-label="Banner trước"
          class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-9 sm:h-9 rounded-full bg-black/35 hover:bg-brandRed text-white flex items-center justify-center transition-colors"
        >
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
          </svg>
        </button>
        <button
          type="button"
          onclick="nextHeroSlide()"
          aria-label="Banner tiếp theo"
          class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-9 sm:h-9 rounded-full bg-black/35 hover:bg-brandRed text-white flex items-center justify-center transition-colors"
        >
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
          </svg>
        </button>

        <!-- Chấm chỉ báo Slide -->
        <div class="absolute bottom-2 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
          <button type="button" onclick="goToHeroSlide(0)" id="dot-0" aria-label="Slide 1" class="w-5 sm:w-7 h-1.5 rounded-full bg-brandRed transition-all"></button>
          <button type="button" onclick="goToHeroSlide(1)" id="dot-1" aria-label="Slide 2" class="w-2.5 sm:w-3.5 h-1.5 rounded-full bg-white/60 transition-all"></button>
        </div>
      </div>
    </div>
  </section>

  <!-- =====================================================================
       DẢI CAM KẾT & LOGO THƯƠNG HIỆU TỰ TRƯỢT 3 GIÂY (FLATSOME ICON BOXES)
       ===================================================================== -->
  <section class="py-4 bg-surfaceGray border-y border-slate-200">
    <div class="flatsome-container">
      <!-- 4 Tiêu chí cốt lõi -->
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-2.5 sm:gap-4 mb-4">
        <div class="bg-white p-3 sm:p-4 rounded-xl border border-slate-200/80 flex items-center gap-2.5 sm:gap-3">
          <div class="w-9 h-9 sm:w-10 sm:h-10 rounded-lg bg-red-50 text-brandRed flex items-center justify-center shrink-0">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />
            </svg>
          </div>
          <div>
            <h3 class="text-xs sm:text-sm font-bold text-brandNavy">Phụ Tùng Chính Hãng</h3>
            <p class="text-[11px] text-slate-500">Nguồn gốc rõ ràng, bảo hành dài hạn</p>
          </div>
        </div>

        <div class="bg-white p-3 sm:p-4 rounded-xl border border-slate-200/80 flex items-center gap-2.5 sm:gap-3">
          <div class="w-9 h-9 sm:w-10 sm:h-10 rounded-lg bg-blue-50 text-brandNavy flex items-center justify-center shrink-0">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z" />
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
            </svg>
          </div>
          <div>
            <h3 class="text-xs sm:text-sm font-bold text-brandNavy">Kỹ Thuật Viên Giỏi</h3>
            <p class="text-[11px] text-slate-500">Chẩn đoán đúng bệnh, sửa triệt để</p>
          </div>
        </div>

        <div class="bg-white p-3 sm:p-4 rounded-xl border border-slate-200/80 flex items-center gap-2.5 sm:gap-3">
          <div class="w-9 h-9 sm:w-10 sm:h-10 rounded-lg bg-amber-50 text-amber-600 flex items-center justify-center shrink-0">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
            </svg>
          </div>
          <div>
            <h3 class="text-xs sm:text-sm font-bold text-brandNavy">Báo Giá Minh Bạch</h3>
            <p class="text-[11px] text-slate-500">Báo giá chi tiết trước khi thực hiện</p>
          </div>
        </div>

        <div class="bg-white p-3 sm:p-4 rounded-xl border border-slate-200/80 flex items-center gap-2.5 sm:gap-3">
          <div class="w-9 h-9 sm:w-10 sm:h-10 rounded-lg bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M13 10V3L4 14h7v7l9-11h-7z" />
            </svg>
          </div>
          <div>
            <h3 class="text-xs sm:text-sm font-bold text-brandNavy">Cứu Hộ Ô Tô 24/7</h3>
            <p class="text-[11px] text-slate-500">Kích bình, thay lốp, cẩu kéo tận nơi</p>
          </div>
        </div>
      </div>

      <!-- Dải Logo đối tác & phụ tùng tự trượt 3 giây -->
      <div class="bg-white rounded-xl border border-slate-200/80 px-3 py-2.5 flex items-center justify-between gap-3 overflow-hidden">
        <span class="text-[11px] sm:text-xs font-bold text-brandNavy uppercase whitespace-nowrap shrink-0 border-r border-slate-200 pr-3">
          Đối tác phụ tùng
        </span>
        <div id="partnerLogoTrack" class="flex-1 grid grid-cols-3 sm:grid-cols-6 gap-2 items-center text-center transition-all duration-500">
          <!-- Render động qua JS tự trượt mỗi 3 giây -->
        </div>
      </div>
    </div>
  </section>

  <!-- =====================================================================
       SECTION 2: DANH MỤC DỊCH VỤ SỬA CHỮA CHÍNH (5 HẠNG MỤC CHUYÊN SÂU)
       Không dùng nhãn dán, chữ danh mục gọn gàng, 2 cột trên điện thoại
       ===================================================================== -->
  <section id="dich-vu" class="py-8 md:py-12 bg-white">
    <div class="flatsome-container">
      <!-- Tiêu đề Section Flatsome -->
      <div class="text-center max-w-2xl mx-auto mb-5 md:mb-7">
        <h2 class="text-lg sm:text-xl md:text-2xl font-extrabold text-brandNavy uppercase tracking-tight">
          Dịch Vụ Sửa Chữa &amp; Bảo Dưỡng Ô Tô
        </h2>
        <div class="w-14 h-1 bg-brandRed mx-auto my-2 rounded-full"></div>
        <p class="text-xs sm:text-sm text-slate-600">
          Giải pháp chăm sóc, bảo dưỡng và sửa chữa toàn diện cho mọi dòng xe du lịch 4 – 16 chỗ tại Đà Nẵng
        </p>
      </div>

      <!-- Thanh lọc danh mục trang chủ chữ nhỏ gọn, viết liền trên 1 hàng -->
      <div class="flex items-center justify-start md:justify-center gap-1.5 sm:gap-2 overflow-x-auto no-scrollbar pb-2 mb-5">
        <button type="button" onclick="filterServices('all')" data-cat="all" class="cat-pill active px-3 py-1.5 rounded-lg text-[11px] sm:text-xs font-semibold whitespace-nowrap bg-brandNavy text-white border border-brandNavy transition-colors">
          Tất cả dịch vụ
        </button>
        <button type="button" onclick="filterServices('bao-duong')" data-cat="bao-duong" class="cat-pill px-3 py-1.5 rounded-lg text-[11px] sm:text-xs font-semibold whitespace-nowrap bg-slate-100 text-slate-700 hover:bg-slate-200 border border-slate-200 transition-colors">
          Bảo dưỡng định kỳ
        </button>
        <button type="button" onclick="filterServices('dong-co')" data-cat="dong-co" class="cat-pill px-3 py-1.5 rounded-lg text-[11px] sm:text-xs font-semibold whitespace-nowrap bg-slate-100 text-slate-700 hover:bg-slate-200 border border-slate-200 transition-colors">
          Động cơ – Hộp số
        </button>
        <button type="button" onclick="filterServices('gam-lai')" data-cat="gam-lai" class="cat-pill px-3 py-1.5 rounded-lg text-[11px] sm:text-xs font-semibold whitespace-nowrap bg-slate-100 text-slate-700 hover:bg-slate-200 border border-slate-200 transition-colors">
          Gầm – Lái – Phanh
        </button>
        <button type="button" onclick="filterServices('dien-lanh')" data-cat="dien-lanh" class="cat-pill px-3 py-1.5 rounded-lg text-[11px] sm:text-xs font-semibold whitespace-nowrap bg-slate-100 text-slate-700 hover:bg-slate-200 border border-slate-200 transition-colors">
          Điện – Điện lạnh
        </button>
        <button type="button" onclick="filterServices('cuu-ho')" data-cat="cuu-ho" class="cat-pill px-3 py-1.5 rounded-lg text-[11px] sm:text-xs font-semibold whitespace-nowrap bg-slate-100 text-slate-700 hover:bg-slate-200 border border-slate-200 transition-colors">
          Cứu hộ 24/7
        </button>
      </div>

      <!-- Lưới 5 Dịch vụ chính (Chia 2 cột trên điện thoại, 3-5 cột trên máy tính) -->
      <div id="servicesGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-3 sm:gap-4">
        
        <!-- Dịch vụ 1: Bảo dưỡng định kỳ -->
        <article data-category="bao-duong" class="service-card bg-white rounded-xl border border-slate-200 overflow-hidden shadow-xs hover:shadow-md transition-all flex flex-col">
          <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
            <img
              src="https://lh3.googleusercontent.com/d/1a3CRD0OD18IqYnifu1aszKoBytwDypd0"
              onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1a3CRD0OD18IqYnifu1aszKoBytwDypd0&sz=w800';"
              alt="Bảo dưỡng định kỳ ô tô"
              class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
            />
          </div>
          <div class="p-3 sm:p-4 flex-1 flex flex-col justify-between">
            <div>
              <h3 class="text-xs sm:text-sm md:text-[15px] font-bold text-brandNavy leading-snug mb-1.5">
                Bảo dưỡng định kỳ
              </h3>
              <p class="text-[11px] sm:text-xs text-slate-600 leading-relaxed mb-3">
                Thay nhớt, lọc nhớt, lọc gió, bảo dưỡng theo cấp (5.000km, 10.000km, 40.000km...).
              </p>
            </div>
            <button
              type="button"
              onclick="selectServiceForQuote('Bảo dưỡng định kỳ (5.000km - 40.000km)')"
              class="w-full py-1.5 px-2.5 rounded-lg bg-brandNavy hover:bg-brandRed text-white text-[11px] sm:text-xs font-semibold transition-colors"
            >
              Đặt lịch tư vấn
            </button>
          </div>
        </article>

        <!-- Dịch vụ 2: Sửa chữa Động cơ – Hộp số -->
        <article data-category="dong-co" class="service-card bg-white rounded-xl border border-slate-200 overflow-hidden shadow-xs hover:shadow-md transition-all flex flex-col">
          <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
            <img
              src="https://lh3.googleusercontent.com/d/1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX"
              onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX&sz=w800';"
              alt="Sửa chữa Động cơ - Hộp số ô tô"
              class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
            />
          </div>
          <div class="p-3 sm:p-4 flex-1 flex flex-col justify-between">
            <div>
              <h3 class="text-xs sm:text-sm md:text-[15px] font-bold text-brandNavy leading-snug mb-1.5">
                Sửa chữa Động cơ – Hộp số
              </h3>
              <p class="text-[11px] sm:text-xs text-slate-600 leading-relaxed mb-3">
                Đại tu máy, sửa chữa hộp số tự động/số sàn, xử lý chảy nhớt, máy yếu, hao xăng.
              </p>
            </div>
            <button
              type="button"
              onclick="selectServiceForQuote('Sửa chữa Động cơ – Hộp số')"
              class="w-full py-1.5 px-2.5 rounded-lg bg-brandNavy hover:bg-brandRed text-white text-[11px] sm:text-xs font-semibold transition-colors"
            >
              Đặt lịch tư vấn
            </button>
          </div>
        </article>

        <!-- Dịch vụ 3: Sửa chữa Hệ thống Gầm – Lái – Phanh -->
        <article data-category="gam-lai" class="service-card bg-white rounded-xl border border-slate-200 overflow-hidden shadow-xs hover:shadow-md transition-all flex flex-col">
          <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
            <img
              src="https://lh3.googleusercontent.com/d/1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0"
              onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0&sz=w800';"
              alt="Sửa chữa Hệ thống Gầm - Lái - Phanh"
              class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
            />
          </div>
          <div class="p-3 sm:p-4 flex-1 flex flex-col justify-between">
            <div>
              <h3 class="text-xs sm:text-sm md:text-[15px] font-bold text-brandNavy leading-snug mb-1.5">
                Sửa chữa Hệ thống Gầm – Lái – Phanh
              </h3>
              <p class="text-[11px] sm:text-xs text-slate-600 leading-relaxed mb-3">
                Cân chỉnh thước lái, thay phuộc giảm xóc, bảo dưỡng hệ thống phanh (thắng), thay rô-tuyn.
              </p>
            </div>
            <button
              type="button"
              onclick="selectServiceForQuote('Sửa chữa Hệ thống Gầm – Lái – Phanh')"
              class="w-full py-1.5 px-2.5 rounded-lg bg-brandNavy hover:bg-brandRed text-white text-[11px] sm:text-xs font-semibold transition-colors"
            >
              Đặt lịch tư vấn
            </button>
          </div>
        </article>

        <!-- Dịch vụ 4: Điện – Điện lạnh ô tô -->
        <article data-category="dien-lanh" class="service-card bg-white rounded-xl border border-slate-200 overflow-hidden shadow-xs hover:shadow-md transition-all flex flex-col">
          <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
            <img
              src="https://lh3.googleusercontent.com/d/1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ"
              onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ&sz=w800';"
              alt="Điện - Điện lạnh ô tô"
              class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
            />
          </div>
          <div class="p-3 sm:p-4 flex-1 flex flex-col justify-between">
            <div>
              <h3 class="text-xs sm:text-sm md:text-[15px] font-bold text-brandNavy leading-snug mb-1.5">
                Điện – Điện lạnh ô tô
              </h3>
              <p class="text-[11px] sm:text-xs text-slate-600 leading-relaxed mb-3">
                Sửa chữa hệ thống điều hòa (bơm gas, vệ sinh dàn lạnh), chẩn đoán lỗi bằng máy đọc lỗi chuyên dụng, sửa hệ thống khởi động/máy phát.
              </p>
            </div>
            <button
              type="button"
              onclick="selectServiceForQuote('Điện – Điện lạnh ô tô')"
              class="w-full py-1.5 px-2.5 rounded-lg bg-brandNavy hover:bg-brandRed text-white text-[11px] sm:text-xs font-semibold transition-colors"
            >
              Đặt lịch tư vấn
            </button>
          </div>
        </article>

        <!-- Dịch vụ 5: Cứu hộ ô tô 24/7 -->
        <article data-category="cuu-ho" class="service-card col-span-2 md:col-span-1 bg-white rounded-xl border border-slate-200 overflow-hidden shadow-xs hover:shadow-md transition-all flex flex-col">
          <div class="aspect-[16/9] md:aspect-[4/3] w-full overflow-hidden bg-slate-100">
            <img
              src="https://lh3.googleusercontent.com/d/1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514"
              onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514&sz=w800';"
              alt="Cứu hộ ô tô 24/7 Đà Nẵng"
              class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
            />
          </div>
          <div class="p-3 sm:p-4 flex-1 flex flex-col justify-between">
            <div>
              <h3 class="text-xs sm:text-sm md:text-[15px] font-bold text-brandNavy leading-snug mb-1.5">
                Cứu hộ ô tô 24/7
              </h3>
              <p class="text-[11px] sm:text-xs text-slate-600 leading-relaxed mb-3">
                Kích bình ắc quy, thay lốp dự phòng, cẩu kéo xe gặp sự cố nhanh chóng tại Đà Nẵng.
              </p>
            </div>
            <button
              type="button"
              onclick="selectServiceForQuote('Cứu hộ ô tô 24/7')"
              class="w-full py-1.5 px-2.5 rounded-lg bg-brandRed hover:bg-brandRedDark text-white text-[11px] sm:text-xs font-semibold transition-colors"
            >
              Gọi cứu hộ: 0339.228.438
            </button>
          </div>
        </article>

      </div>
    </div>
  </section>

  <!-- =====================================================================
       SECTION 3: GÓI BẢO DƯỠNG & PHỤ TÙNG THỰC TẾ (CHIA 2 CỘT TRÊN ĐIỆN THOẠI)
       Tên sản phẩm hiển thị đầy đủ, không thiếu chữ, không nhãn dán
       ===================================================================== -->
  <section id="san-pham" class="py-8 md:py-12 bg-surfaceGray border-t border-slate-200/80">
    <div class="flatsome-container">
      <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-2 mb-5 md:mb-7">
        <div>
          <h2 class="text-lg sm:text-xl md:text-2xl font-extrabold text-brandNavy uppercase tracking-tight">
            Gói Bảo Dưỡng &amp; Hạng Mục Phụ Tùng Tiêu Biểu
          </h2>
          <p class="text-xs sm:text-sm text-slate-600 mt-1">
            Sản phẩm dầu nhớt, lọc chính hãng và các gói kỹ thuật thực tế tại Garage Ô Tô Phạm Văn Đồng
          </p>
        </div>
        <a href="#bao-gia-form" class="text-xs sm:text-sm font-bold text-brandRed hover:underline whitespace-nowrap">
          Nhận báo giá theo dòng xe →
        </a>
      </div>

      <!-- Lưới sản phẩm: 2 cột trên điện thoại (grid-cols-2), 4 cột trên máy tính (lg:grid-cols-4) -->
      <div id="productGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-4">
        
        <!-- Sản phẩm 1 -->
        <div class="product-item bg-white rounded-xl border border-slate-200 overflow-hidden flex flex-col justify-between hover:shadow-md transition-shadow">
          <div>
            <div class="aspect-square w-full overflow-hidden bg-slate-100">
              <img
                src="https://lh3.googleusercontent.com/d/1a3CRD0OD18IqYnifu1aszKoBytwDypd0"
                onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1a3CRD0OD18IqYnifu1aszKoBytwDypd0&sz=w600';"
                alt="Gói thay nhớt động cơ tổng hợp và lọc nhớt chính hãng"
                class="w-full h-full object-cover"
              />
            </div>
            <div class="p-2.5 sm:p-3.5">
              <p class="text-[10px] sm:text-[11px] font-semibold text-slate-400 uppercase mb-0.5">Bảo dưỡng định kỳ</p>
              <h3 class="text-xs sm:text-sm font-bold text-brandNavy leading-snug break-words">
                Gói Thay Nhớt Động Cơ Tổng Hợp &amp; Lọc Nhớt Chính Hãng
              </h3>
            </div>
          </div>
          <div class="px-2.5 pb-3 sm:px-3.5 sm:pb-3.5 pt-1 border-t border-slate-100 flex flex-col gap-1.5">
            <span class="text-xs sm:text-sm font-extrabold text-brandRed">Từ 650.000đ</span>
            <button type="button" onclick="selectServiceForQuote('Gói Thay Nhớt Động Cơ & Lọc Nhớt Chính Hãng')" class="w-full py-1.5 rounded-lg bg-slate-100 hover:bg-brandNavy text-brandNavy hover:text-white text-[11px] sm:text-xs font-semibold transition-colors">
              Yêu cầu báo giá
            </button>
          </div>
        </div>

        <!-- Sản phẩm 2 -->
        <div class="product-item bg-white rounded-xl border border-slate-200 overflow-hidden flex flex-col justify-between hover:shadow-md transition-shadow">
          <div>
            <div class="aspect-square w-full overflow-hidden bg-slate-100">
              <img
                src="https://lh3.googleusercontent.com/d/1jExzF72wBtUtRnMLuPbChR_xIO2amiqy"
                onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1jExzF72wBtUtRnMLuPbChR_xIO2amiqy&sz=w600';"
                alt="Combo lọc gió động cơ và lọc gió điều hòa than hoạt tính"
                class="w-full h-full object-cover"
              />
            </div>
            <div class="p-2.5 sm:p-3.5">
              <p class="text-[10px] sm:text-[11px] font-semibold text-slate-400 uppercase mb-0.5">Bảo dưỡng định kỳ</p>
              <h3 class="text-xs sm:text-sm font-bold text-brandNavy leading-snug break-words">
                Bộ Lọc Gió Động Cơ &amp; Lọc Gió Điều Hòa Than Hoạt Tính
              </h3>
            </div>
          </div>
          <div class="px-2.5 pb-3 sm:px-3.5 sm:pb-3.5 pt-1 border-t border-slate-100 flex flex-col gap-1.5">
            <span class="text-xs sm:text-sm font-extrabold text-brandRed">Từ 350.000đ</span>
            <button type="button" onclick="selectServiceForQuote('Bộ Lọc Gió Động Cơ & Lọc Gió Điều Hòa')" class="w-full py-1.5 rounded-lg bg-slate-100 hover:bg-brandNavy text-brandNavy hover:text-white text-[11px] sm:text-xs font-semibold transition-colors">
              Yêu cầu báo giá
            </button>
          </div>
        </div>

        <!-- Sản phẩm 3 -->
        <div class="product-item bg-white rounded-xl border border-slate-200 overflow-hidden flex flex-col justify-between hover:shadow-md transition-shadow">
          <div>
            <div class="aspect-square w-full overflow-hidden bg-slate-100">
              <img
                src="https://lh3.googleusercontent.com/d/1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0"
                onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0&sz=w600';"
                alt="Má phanh đĩa ô tô trước sau và bảo dưỡng cụm phanh 4 bánh"
                class="w-full h-full object-cover"
              />
            </div>
            <div class="p-2.5 sm:p-3.5">
              <p class="text-[10px] sm:text-[11px] font-semibold text-slate-400 uppercase mb-0.5">Gầm – Lái – Phanh</p>
              <h3 class="text-xs sm:text-sm font-bold text-brandNavy leading-snug break-words">
                Má Phanh Đĩa Ô Tô &amp; Gói Vệ Sinh Bảo Dưỡng Phanh 4 Bánh
              </h3>
            </div>
          </div>
          <div class="px-2.5 pb-3 sm:px-3.5 sm:pb-3.5 pt-1 border-t border-slate-100 flex flex-col gap-1.5">
            <span class="text-xs sm:text-sm font-extrabold text-brandRed">Từ 400.000đ</span>
            <button type="button" onclick="selectServiceForQuote('Má Phanh Đĩa & Bảo Dưỡng Phanh 4 Bánh')" class="w-full py-1.5 rounded-lg bg-slate-100 hover:bg-brandNavy text-brandNavy hover:text-white text-[11px] sm:text-xs font-semibold transition-colors">
              Yêu cầu báo giá
            </button>
          </div>
        </div>

        <!-- Sản phẩm 4 -->
        <div class="product-item bg-white rounded-xl border border-slate-200 overflow-hidden flex flex-col justify-between hover:shadow-md transition-shadow">
          <div>
            <div class="aspect-square w-full overflow-hidden bg-slate-100">
              <img
                src="https://lh3.googleusercontent.com/d/1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu"
                onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu&sz=w600';"
                alt="Phuộc giảm xóc ô tô và rô-tuyn cân bằng hệ thống treo"
                class="w-full h-full object-cover"
              />
            </div>
            <div class="p-2.5 sm:p-3.5">
              <p class="text-[10px] sm:text-[11px] font-semibold text-slate-400 uppercase mb-0.5">Gầm – Lái – Phanh</p>
              <h3 class="text-xs sm:text-sm font-bold text-brandNavy leading-snug break-words">
                Phuộc Giảm Xóc Ô Tô, Rô-Tuyn Lái &amp; Cân Chỉnh Thước Lái
              </h3>
            </div>
          </div>
          <div class="px-2.5 pb-3 sm:px-3.5 sm:pb-3.5 pt-1 border-t border-slate-100 flex flex-col gap-1.5">
            <span class="text-xs sm:text-sm font-extrabold text-brandRed">Từ 500.000đ</span>
            <button type="button" onclick="selectServiceForQuote('Phuộc Giảm Xóc, Rô-Tuyn & Cân Chỉnh Thước Lái')" class="w-full py-1.5 rounded-lg bg-slate-100 hover:bg-brandNavy text-brandNavy hover:text-white text-[11px] sm:text-xs font-semibold transition-colors">
              Yêu cầu báo giá
            </button>
          </div>
        </div>

        <!-- Sản phẩm 5 -->
        <div class="product-item bg-white rounded-xl border border-slate-200 overflow-hidden flex flex-col justify-between hover:shadow-md transition-shadow">
          <div>
            <div class="aspect-square w-full overflow-hidden bg-slate-100">
              <img
                src="https://lh3.googleusercontent.com/d/1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX"
                onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX&sz=w600';"
                alt="Thay nhớt hộp số tự động ATF tuần hoàn và lọc dầu hộp số"
                class="w-full h-full object-cover"
              />
            </div>
            <div class="p-2.5 sm:p-3.5">
              <p class="text-[10px] sm:text-[11px] font-semibold text-slate-400 uppercase mb-0.5">Động cơ – Hộp số</p>
              <h3 class="text-xs sm:text-sm font-bold text-brandNavy leading-snug break-words">
                Thay Nhớt Hộp Số Tự Động ATF Tuần Hoàn &amp; Lọc Hộp Số
              </h3>
            </div>
          </div>
          <div class="px-2.5 pb-3 sm:px-3.5 sm:pb-3.5 pt-1 border-t border-slate-100 flex flex-col gap-1.5">
            <span class="text-xs sm:text-sm font-extrabold text-brandRed">Từ 1.450.000đ</span>
            <button type="button" onclick="selectServiceForQuote('Thay Nhớt Hộp Số Tự Động ATF Tuần Hoàn')" class="w-full py-1.5 rounded-lg bg-slate-100 hover:bg-brandNavy text-brandNavy hover:text-white text-[11px] sm:text-xs font-semibold transition-colors">
              Yêu cầu báo giá
            </button>
          </div>
        </div>

        <!-- Sản phẩm 6 -->
        <div class="product-item bg-white rounded-xl border border-slate-200 overflow-hidden flex flex-col justify-between hover:shadow-md transition-shadow">
          <div>
            <div class="aspect-square w-full overflow-hidden bg-slate-100">
              <img
                src="https://lh3.googleusercontent.com/d/19FKSSFk_7mhto7FhTzZSajWCLP2X7oby"
                onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=19FKSSFk_7mhto7FhTzZSajWCLP2X7oby&sz=w600';"
                alt="Vệ sinh kim phun buồng đốt và họng ga điện tử"
                class="w-full h-full object-cover"
              />
            </div>
            <div class="p-2.5 sm:p-3.5">
              <p class="text-[10px] sm:text-[11px] font-semibold text-slate-400 uppercase mb-0.5">Động cơ – Hộp số</p>
              <h3 class="text-xs sm:text-sm font-bold text-brandNavy leading-snug break-words">
                Vệ Sinh Kim Phun, Họng Ga &amp; Buồng Đốt Khắc Phục Hao Xăng
              </h3>
            </div>
          </div>
          <div class="px-2.5 pb-3 sm:px-3.5 sm:pb-3.5 pt-1 border-t border-slate-100 flex flex-col gap-1.5">
            <span class="text-xs sm:text-sm font-extrabold text-brandRed">Từ 550.000đ</span>
            <button type="button" onclick="selectServiceForQuote('Vệ Sinh Kim Phun, Họng Ga & Buồng Đốt')" class="w-full py-1.5 rounded-lg bg-slate-100 hover:bg-brandNavy text-brandNavy hover:text-white text-[11px] sm:text-xs font-semibold transition-colors">
              Yêu cầu báo giá
            </button>
          </div>
        </div>

        <!-- Sản phẩm 7 -->
        <div class="product-item bg-white rounded-xl border border-slate-200 overflow-hidden flex flex-col justify-between hover:shadow-md transition-shadow">
          <div>
            <div class="aspect-square w-full overflow-hidden bg-slate-100">
              <img
                src="https://lh3.googleusercontent.com/d/1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ"
                onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ&sz=w600';"
                alt="Vệ sinh dàn lạnh nội soi và nạp gas điều hòa ô tô R134a"
                class="w-full h-full object-cover"
              />
            </div>
            <div class="p-2.5 sm:p-3.5">
              <p class="text-[10px] sm:text-[11px] font-semibold text-slate-400 uppercase mb-0.5">Điện – Điện lạnh</p>
              <h3 class="text-xs sm:text-sm font-bold text-brandNavy leading-snug break-words">
                Vệ Sinh Dàn Lạnh Nội Soi &amp; Bơm Gas Điều Hòa Ô Tô R134a
              </h3>
            </div>
          </div>
          <div class="px-2.5 pb-3 sm:px-3.5 sm:pb-3.5 pt-1 border-t border-slate-100 flex flex-col gap-1.5">
            <span class="text-xs sm:text-sm font-extrabold text-brandRed">Từ 600.000đ</span>
            <button type="button" onclick="selectServiceForQuote('Vệ Sinh Dàn Lạnh Nội Soi & Bơm Gas Điều Hòa')" class="w-full py-1.5 rounded-lg bg-slate-100 hover:bg-brandNavy text-brandNavy hover:text-white text-[11px] sm:text-xs font-semibold transition-colors">
              Yêu cầu báo giá
            </button>
          </div>
        </div>

        <!-- Sản phẩm 8 -->
        <div class="product-item bg-white rounded-xl border border-slate-200 overflow-hidden flex flex-col justify-between hover:shadow-md transition-shadow">
          <div>
            <div class="aspect-square w-full overflow-hidden bg-slate-100">
              <img
                src="https://lh3.googleusercontent.com/d/1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB"
                onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB&sz=w600';"
                alt="Bình ắc quy ô tô khô miễn bảo dưỡng GS Varta Đồng Nai"
                class="w-full h-full object-cover"
              />
            </div>
            <div class="p-2.5 sm:p-3.5">
              <p class="text-[10px] sm:text-[11px] font-semibold text-slate-400 uppercase mb-0.5">Điện – Cứu hộ 24/7</p>
              <h3 class="text-xs sm:text-sm font-bold text-brandNavy leading-snug break-words">
                Bình Ắc Quy Ô Tô Chính Hãng &amp; Thay Tận Nơi 24/7 Đà Nẵng
              </h3>
            </div>
          </div>
          <div class="px-2.5 pb-3 sm:px-3.5 sm:pb-3.5 pt-1 border-t border-slate-100 flex flex-col gap-1.5">
            <span class="text-xs sm:text-sm font-extrabold text-brandRed">Từ 1.150.000đ</span>
            <button type="button" onclick="selectServiceForQuote('Bình Ắc Quy Ô Tô Chính Hãng & Cứu Hộ Tận Nơi')" class="w-full py-1.5 rounded-lg bg-slate-100 hover:bg-brandNavy text-brandNavy hover:text-white text-[11px] sm:text-xs font-semibold transition-colors">
              Yêu cầu báo giá
            </button>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- =====================================================================
       SECTION 4: GIỚI THIỆU GARAGE Ô TÔ PHẠM VĂN ĐỒNG
       ===================================================================== -->
  <section id="gioi-thieu" class="py-8 md:py-12 bg-white">
    <div class="flatsome-container">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-8 items-center">
        
        <!-- Cột hình ảnh cơ sở vật chất thực tế -->
        <div class="lg:col-span-6">
          <div class="grid grid-cols-2 gap-2.5 sm:gap-3">
            <div class="col-span-2 aspect-[16/9] rounded-xl overflow-hidden border border-slate-200 shadow-xs">
              <img
                src="https://lh3.googleusercontent.com/d/1BdxlAC9W4G8ERVIebv1PvYbP-UKayKgB"
                onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1BdxlAC9W4G8ERVIebv1PvYbP-UKayKgB&sz=w1000';"
                alt="Không gian xưởng dịch vụ Garage Ô Tô Phạm Văn Đồng"
                class="w-full h-full object-cover"
              />
            </div>
            <div class="aspect-[4/3] rounded-xl overflow-hidden border border-slate-200 shadow-xs">
              <img
                src="https://lh3.googleusercontent.com/d/1ak8Hk1Akl-EO24b9aCjmJ9-Y93mjfsLz"
                onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1ak8Hk1Akl-EO24b9aCjmJ9-Y93mjfsLz&sz=w600';"
                alt="Khu vực sửa chữa cầu nâng"
                class="w-full h-full object-cover"
              />
            </div>
            <div class="aspect-[4/3] rounded-xl overflow-hidden border border-slate-200 shadow-xs">
              <img
                src="https://lh3.googleusercontent.com/d/1v_asieDTzqpybKMj1DhTd0Op-_BzmAj6"
                onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1v_asieDTzqpybKMj1DhTd0Op-_BzmAj6&sz=w600';"
                alt="Đội ngũ kỹ thuật viên Garage Phạm Văn Đồng"
                class="w-full h-full object-cover"
              />
            </div>
          </div>
        </div>

        <!-- Cột nội dung giới thiệu -->
        <div class="lg:col-span-6">
          <p class="text-xs font-bold uppercase tracking-wider text-brandRed mb-1">
            VỀ CHÚNG TÔI
          </p>
          <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brandNavy leading-tight mb-3">
            GARAGE Ô Tô PHẠM VĂN ĐỒNG – Trung Tâm Sửa Chữa &amp; Chăm Sóc Xe Uy Tín Tại Đà Nẵng
          </h2>
          <p class="text-xs sm:text-sm md:text-base text-slate-600 leading-relaxed mb-4">
            Tọa lạc tại vị trí thuận tiện ngay <strong>Lô A5 Phạm Văn Đồng, Sơn Trà, Đà Nẵng</strong>, <strong>GARAGE Ô Tô PHẠM VĂN ĐỒNG</strong> sở hữu mặt bằng xưởng rộng rãi, hệ thống cầu nâng tiêu chuẩn, máy chẩn đoán lỗi ECU đa năng cùng đội ngũ kỹ thuật viên tận tâm, lành nghề.
          </p>
          <p class="text-xs sm:text-sm md:text-base text-slate-600 leading-relaxed mb-5">
            Chúng tôi luôn đặt sự an toàn và hài lòng của khách hàng lên hàng đầu: kiểm tra kỹ lưỡng, tư vấn đúng hạng mục cần làm, báo giá công khai minh bạch trước khi sửa chữa và bảo hành chu đáo sau dịch vụ.
          </p>

          <!-- Chỉ số nổi bật -->
          <div class="grid grid-cols-3 gap-2.5 sm:gap-4 mb-6">
            <div class="p-3 rounded-xl bg-surfaceGray border border-slate-200 text-center">
              <span class="block text-lg sm:text-2xl font-extrabold text-brandRed">100%</span>
              <span class="block text-[11px] sm:text-xs font-semibold text-brandNavy mt-0.5">Phụ tùng chuẩn</span>
            </div>
            <div class="p-3 rounded-xl bg-surfaceGray border border-slate-200 text-center">
              <span class="block text-lg sm:text-2xl font-extrabold text-brandNavy">24/7</span>
              <span class="block text-[11px] sm:text-xs font-semibold text-brandNavy mt-0.5">Cứu hộ tận nơi</span>
            </div>
            <div class="p-3 rounded-xl bg-surfaceGray border border-slate-200 text-center">
              <span class="block text-lg sm:text-2xl font-extrabold text-brandRed">98%</span>
              <span class="block text-[11px] sm:text-xs font-semibold text-brandNavy mt-0.5">Khách hài lòng</span>
            </div>
          </div>

          <div class="flex flex-wrap items-center gap-3">
            <a href="#bao-gia-form" class="px-5 py-2.5 rounded-lg bg-brandRed hover:bg-brandRedDark text-white text-xs sm:text-sm font-bold shadow-xs transition-colors">
              Đặt Lịch Bảo Dưỡng Ngay
            </a>
            <a href="https://www.facebook.com/profile.php?id=61562716966488" target="_blank" rel="noopener noreferrer" class="px-5 py-2.5 rounded-lg bg-brandNavy hover:bg-brandNavyDark text-white text-xs sm:text-sm font-bold transition-colors">
              Theo Dõi Fanpage
            </a>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- =====================================================================
       SECTION 5: BẢNG GIÁ DỊCH VỤ THAM KHẢO MINH BẠCH
       ===================================================================== -->
  <section id="bang-gia" class="py-8 md:py-12 bg-surfaceGray border-t border-slate-200/80">
    <div class="flatsome-container">
      <div class="text-center max-w-2xl mx-auto mb-6">
        <h2 class="text-lg sm:text-xl md:text-2xl font-extrabold text-brandNavy uppercase tracking-tight">
          Bảng Giá Dịch Vụ Tham Khảo
        </h2>
        <div class="w-14 h-1 bg-brandRed mx-auto my-2 rounded-full"></div>
        <p class="text-xs sm:text-sm text-slate-600">
          Chi phí minh bạch, cạnh tranh. Miễn phí kiểm tra tổng quát và đọc lỗi ECU bằng máy chuyên dụng tại xưởng
        </p>
      </div>

      <div class="bg-white rounded-2xl border border-slate-200 shadow-xs overflow-hidden">
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse">
            <thead>
              <tr class="bg-brandNavy text-white text-xs sm:text-sm">
                <th class="py-3 px-3 sm:px-5 font-bold">Hạng mục dịch vụ</th>
                <th class="py-3 px-3 sm:px-5 font-bold hidden md:table-cell">Nội dung thực hiện</th>
                <th class="py-3 px-3 sm:px-5 font-bold whitespace-nowrap">Chi phí tham khảo</th>
                <th class="py-3 px-3 sm:px-5 font-bold text-right whitespace-nowrap">Đặt lịch</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-200 text-xs sm:text-sm">
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-3 sm:px-5 font-bold text-brandNavy">Kiểm tra tổng quát &amp; Đọc lỗi ECU</td>
                <td class="py-3 px-3 sm:px-5 text-slate-600 hidden md:table-cell">Quét mã lỗi hộp đen bằng máy chẩn đoán, kiểm tra gầm, phanh, ắc quy, nước làm mát</td>
                <td class="py-3 px-3 sm:px-5 font-bold text-emerald-600 whitespace-nowrap">Miễn phí</td>
                <td class="py-3 px-3 sm:px-5 text-right whitespace-nowrap">
                  <button type="button" onclick="selectServiceForQuote('Kiểm tra tổng quát & Đọc lỗi ECU')" class="px-3 py-1 rounded-md bg-brandNavy text-white text-xs font-semibold hover:bg-brandRed">Chọn</button>
                </td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-3 sm:px-5 font-bold text-brandNavy">Bảo dưỡng định kỳ cấp 5.000km – 10.000km</td>
                <td class="py-3 px-3 sm:px-5 text-slate-600 hidden md:table-cell">Thay nhớt động cơ, thay lọc nhớt, vệ sinh lọc gió động cơ &amp; điều hòa, kiểm tra 19 hạng mục</td>
                <td class="py-3 px-3 sm:px-5 font-bold text-brandRed whitespace-nowrap">650.000đ – 1.450.000đ</td>
                <td class="py-3 px-3 sm:px-5 text-right whitespace-nowrap">
                  <button type="button" onclick="selectServiceForQuote('Bảo dưỡng định kỳ 5.000km - 10.000km')" class="px-3 py-1 rounded-md bg-brandNavy text-white text-xs font-semibold hover:bg-brandRed">Chọn</button>
                </td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-3 sm:px-5 font-bold text-brandNavy">Bảo dưỡng lớn cấp 40.000km – 80.000km</td>
                <td class="py-3 px-3 sm:px-5 text-slate-600 hidden md:table-cell">Thay nhớt máy, nhớt hộp số, dầu phanh, nước làm mát, bugi, lọc nhiên liệu, vệ sinh kim phun</td>
                <td class="py-3 px-3 sm:px-5 font-bold text-brandRed whitespace-nowrap">Từ 2.800.000đ</td>
                <td class="py-3 px-3 sm:px-5 text-right whitespace-nowrap">
                  <button type="button" onclick="selectServiceForQuote('Bảo dưỡng lớn cấp 40.000km - 80.000km')" class="px-3 py-1 rounded-md bg-brandNavy text-white text-xs font-semibold hover:bg-brandRed">Chọn</button>
                </td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-3 sm:px-5 font-bold text-brandNavy">Bảo dưỡng phanh 4 bánh &amp; Cân chỉnh thước lái</td>
                <td class="py-3 px-3 sm:px-5 text-slate-600 hidden md:table-cell">Vệ sinh cùm phanh, tra mỡ chịu nhiệt ắc phanh, kiểm tra rô-tuyn, phuộc, cân chỉnh độ chụm</td>
                <td class="py-3 px-3 sm:px-5 font-bold text-brandRed whitespace-nowrap">400.000đ – 850.000đ</td>
                <td class="py-3 px-3 sm:px-5 text-right whitespace-nowrap">
                  <button type="button" onclick="selectServiceForQuote('Bảo dưỡng phanh 4 bánh & Cân chỉnh thước lái')" class="px-3 py-1 rounded-md bg-brandNavy text-white text-xs font-semibold hover:bg-brandRed">Chọn</button>
                </td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-3 sm:px-5 font-bold text-brandNavy">Bảo dưỡng điều hòa, vệ sinh dàn lạnh &amp; Bơm gas</td>
                <td class="py-3 px-3 sm:px-5 text-slate-600 hidden md:table-cell">Nội soi vệ sinh dàn lạnh không tháo taplo, hút chân không, nạp gas lạnh R134a chuẩn áp suất</td>
                <td class="py-3 px-3 sm:px-5 font-bold text-brandRed whitespace-nowrap">600.000đ – 1.200.000đ</td>
                <td class="py-3 px-3 sm:px-5 text-right whitespace-nowrap">
                  <button type="button" onclick="selectServiceForQuote('Bảo dưỡng điều hòa, vệ sinh dàn lạnh & Bơm gas')" class="px-3 py-1 rounded-md bg-brandNavy text-white text-xs font-semibold hover:bg-brandRed">Chọn</button>
                </td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-3 sm:px-5 font-bold text-brandNavy">Cứu hộ ô tô 24/7 (Kích bình, thay lốp, cẩu kéo)</td>
                <td class="py-3 px-3 sm:px-5 text-slate-600 hidden md:table-cell">Hỗ trợ lưu động nhanh khu vực Sơn Trà, Phạm Văn Đồng và toàn thành phố Đà Nẵng</td>
                <td class="py-3 px-3 sm:px-5 font-bold text-brandRed whitespace-nowrap">Từ 200.000đ</td>
                <td class="py-3 px-3 sm:px-5 text-right whitespace-nowrap">
                  <button type="button" onclick="selectServiceForQuote('Cứu hộ ô tô 24/7')" class="px-3 py-1 rounded-md bg-brandRed text-white text-xs font-semibold hover:bg-brandRedDark">Chọn</button>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </section>

  <!-- =====================================================================
       SECTION 6: HÌNH ẢNH HOẠT ĐỘNG THỰC TẾ TẠI GARA (9 ẢNH THỰC TẾ)
       ===================================================================== -->
  <section id="hinh-anh-thuc-te" class="py-8 md:py-12 bg-white">
    <div class="flatsome-container">
      <div class="text-center max-w-2xl mx-auto mb-6">
        <h2 class="text-lg sm:text-xl md:text-2xl font-extrabold text-brandNavy uppercase tracking-tight">
          Hình Ảnh Hoạt Động Thực Tế Tại Gara
        </h2>
        <div class="w-14 h-1 bg-brandRed mx-auto my-2 rounded-full"></div>
        <p class="text-xs sm:text-sm text-slate-600">
          Ghi nhận quy trình tiếp nhận, kiểm tra và sửa chữa xe thực tế tại GARAGE Ô Tô PHẠM VĂN ĐỒNG
        </p>
      </div>

      <!-- Lưới 9 ảnh thực tế tại gara -->
      <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-3 gap-2.5 sm:gap-4">
        <button type="button" onclick="openImageModal('https://lh3.googleusercontent.com/d/1jExzF72wBtUtRnMLuPbChR_xIO2amiqy', 'Bảo dưỡng định kỳ và kiểm tra khoang động cơ')" class="group relative aspect-[4/3] rounded-xl overflow-hidden border border-slate-200 bg-slate-100">
          <img src="https://lh3.googleusercontent.com/d/1jExzF72wBtUtRnMLuPbChR_xIO2amiqy" onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1jExzF72wBtUtRnMLuPbChR_xIO2amiqy&sz=w800';" alt="Hình ảnh thực tế tại gara 1" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" />
        </button>

        <button type="button" onclick="openImageModal('https://lh3.googleusercontent.com/d/1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu', 'Kiểm tra và sửa chữa hệ thống gầm, lái, phanh trên cầu nâng')" class="group relative aspect-[4/3] rounded-xl overflow-hidden border border-slate-200 bg-slate-100">
          <img src="https://lh3.googleusercontent.com/d/1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu" onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu&sz=w800';" alt="Hình ảnh thực tế tại gara 2" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" />
        </button>

        <button type="button" onclick="openImageModal('https://lh3.googleusercontent.com/d/19FKSSFk_7mhto7FhTzZSajWCLP2X7oby', 'Chẩn đoán lỗi chuyên sâu bằng thiết bị hiện đại')" class="group relative aspect-[4/3] rounded-xl overflow-hidden border border-slate-200 bg-slate-100">
          <img src="https://lh3.googleusercontent.com/d/19FKSSFk_7mhto7FhTzZSajWCLP2X7oby" onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=19FKSSFk_7mhto7FhTzZSajWCLP2X7oby&sz=w800';" alt="Hình ảnh thực tế tại gara 3" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" />
        </button>

        <button type="button" onclick="openImageModal('https://lh3.googleusercontent.com/d/1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB', 'Thay thế phụ tùng và kiểm tra hệ thống điện ô tô')" class="group relative aspect-[4/3] rounded-xl overflow-hidden border border-slate-200 bg-slate-100">
          <img src="https://lh3.googleusercontent.com/d/1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB" onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB&sz=w800';" alt="Hình ảnh thực tế tại gara 4" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" />
        </button>

        <button type="button" onclick="openImageModal('https://lh3.googleusercontent.com/d/1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r', 'Sửa chữa động cơ và đại tu chi tiết máy')" class="group relative aspect-[4/3] rounded-xl overflow-hidden border border-slate-200 bg-slate-100">
          <img src="https://lh3.googleusercontent.com/d/1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r" onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r&sz=w800';" alt="Hình ảnh thực tế tại gara 5" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" />
        </button>

        <button type="button" onclick="openImageModal('https://lh3.googleusercontent.com/d/1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY', 'Kỹ thuật viên kiểm tra hệ thống treo và giảm xóc')" class="group relative aspect-[4/3] rounded-xl overflow-hidden border border-slate-200 bg-slate-100">
          <img src="https://lh3.googleusercontent.com/d/1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY" onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY&sz=w800';" alt="Hình ảnh thực tế tại gara 6" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" />
        </button>

        <button type="button" onclick="openImageModal('https://lh3.googleusercontent.com/d/1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr', 'Bảo dưỡng hệ thống điều hòa và làm mát động cơ')" class="group relative aspect-[4/3] rounded-xl overflow-hidden border border-slate-200 bg-slate-100">
          <img src="https://lh3.googleusercontent.com/d/1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr" onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr&sz=w800';" alt="Hình ảnh thực tế tại gara 7" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" />
        </button>

        <button type="button" onclick="openImageModal('https://lh3.googleusercontent.com/d/1ao5xVECmAkAeT1EviHnuARrHJY5Kq3AN', 'Kiểm tra tổng thể trước khi bàn giao xe cho khách hàng')" class="group relative aspect-[4/3] rounded-xl overflow-hidden border border-slate-200 bg-slate-100">
          <img src="https://lh3.googleusercontent.com/d/1ao5xVECmAkAeT1EviHnuARrHJY5Kq3AN" onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1ao5xVECmAkAeT1EviHnuARrHJY5Kq3AN&sz=w800';" alt="Hình ảnh thực tế tại gara 8" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" />
        </button>

        <button type="button" onclick="openImageModal('https://lh3.googleusercontent.com/d/1ExYuc2uQhI-YWtkyaXWa3-fpebEUr42Z', 'Xưởng dịch vụ Garage Ô Tô Phạm Văn Đồng phục vụ khách hàng')" class="col-span-2 sm:col-span-1 group relative aspect-[16/9] sm:aspect-[4/3] rounded-xl overflow-hidden border border-slate-200 bg-slate-100">
          <img src="https://lh3.googleusercontent.com/d/1ExYuc2uQhI-YWtkyaXWa3-fpebEUr42Z" onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1ExYuc2uQhI-YWtkyaXWa3-fpebEUr42Z&sz=w800';" alt="Hình ảnh thực tế tại gara 9" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" />
        </button>
      </div>
    </div>
  </section>

  <!-- =====================================================================
       SECTION 7: DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC & CẨM NANG Ô TÔ)
       Sử dụng đúng 3 ảnh Tin tức khách hàng cung cấp
       ===================================================================== -->
  <section id="tin-tuc" class="py-8 md:py-12 bg-surfaceGray border-t border-slate-200/80">
    <div class="flatsome-container">
      <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-2 mb-6">
        <div>
          <h2 class="text-lg sm:text-xl md:text-2xl font-extrabold text-brandNavy uppercase tracking-tight">
            Tin Tức &amp; Cẩm Nang Chăm Sóc Xe
          </h2>
          <p class="text-xs sm:text-sm text-slate-600 mt-1">
            Kiến thức bảo dưỡng, kinh nghiệm vận hành ô tô an toàn từ đội ngũ kỹ thuật Garage Phạm Văn Đồng
          </p>
        </div>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-4 sm:gap-5">
        <!-- Bài viết 1 -->
        <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between">
          <div>
            <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
              <img
                src="https://lh3.googleusercontent.com/d/1Q-SrJKiINXm4dsXyn8XqGn3lCTm2h7O1"
                onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1Q-SrJKiINXm4dsXyn8XqGn3lCTm2h7O1&sz=w800';"
                alt="Lịch bảo dưỡng ô tô định kỳ các mốc quan trọng"
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
              />
            </div>
            <div class="p-4">
              <p class="text-[11px] font-semibold text-brandRed mb-1">Bảo dưỡng định kỳ</p>
              <h3 class="text-sm sm:text-base font-bold text-brandNavy leading-snug mb-2">
                Lịch Bảo Dưỡng Ô Tô Định Kỳ Các Mốc 5.000km – 40.000km Chủ Xe Cần Nhớ
              </h3>
              <p class="text-xs text-slate-600 leading-relaxed">
                Tuân thủ đúng lịch thay nhớt, lọc nhớt, lọc gió và kiểm tra tổng quát giúp động cơ luôn êm ái, tiết kiệm nhiên liệu và kéo dài tuổi thọ xe.
              </p>
            </div>
          </div>
          <div class="px-4 pb-4">
            <button type="button" onclick="openArticleModal(0)" class="text-xs font-bold text-brandNavy hover:text-brandRed inline-flex items-center gap-1">
              <span>Đọc chi tiết bài viết</span>
              <span>→</span>
            </button>
          </div>
        </article>

        <!-- Bài viết 2 -->
        <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between">
          <div>
            <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
              <img
                src="https://lh3.googleusercontent.com/d/1tGP-z_UF1Of5n-yrcZ8xQcMy8I0Dcii1"
                onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1tGP-z_UF1Of5n-yrcZ8xQcMy8I0Dcii1&sz=w800';"
                alt="Dấu hiệu hệ thống gầm lái phanh ô tô cần kiểm tra"
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
              />
            </div>
            <div class="p-4">
              <p class="text-[11px] font-semibold text-brandRed mb-1">Kỹ thuật gầm – phanh</p>
              <h3 class="text-sm sm:text-base font-bold text-brandNavy leading-snug mb-2">
                5 Dấu Hiệu Cảnh Báo Hệ Thống Gầm, Thước Lái Và Phanh Cần Kiểm Tra Ngay
              </h3>
              <p class="text-xs text-slate-600 leading-relaxed">
                Xe bị lệch lái, vô lăng rung lắc, tiếng kêu lục cục qua gờ giảm tốc hay phanh có tiếng rít là những dấu hiệu không thể bỏ qua.
              </p>
            </div>
          </div>
          <div class="px-4 pb-4">
            <button type="button" onclick="openArticleModal(1)" class="text-xs font-bold text-brandNavy hover:text-brandRed inline-flex items-center gap-1">
              <span>Đọc chi tiết bài viết</span>
              <span>→</span>
            </button>
          </div>
        </article>

        <!-- Bài viết 3 -->
        <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between">
          <div>
            <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
              <img
                src="https://lh3.googleusercontent.com/d/1xGMnyh1VJU2aUqWkzhdEE8DQ5VtI4weI"
                onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1xGMnyh1VJU2aUqWkzhdEE8DQ5VtI4weI&sz=w800';"
                alt="Cách chăm sóc điều hòa ô tô luôn mát sâu mùa nắng nóng"
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
              />
            </div>
            <div class="p-4">
              <p class="text-[11px] font-semibold text-brandRed mb-1">Điện – Điện lạnh ô tô</p>
              <h3 class="text-sm sm:text-base font-bold text-brandNavy leading-snug mb-2">
                Bí Quyết Bảo Dưỡng Điều Hòa Ô Tô Luôn Mát Sâu &amp; Khử Mùi Khoang Lái
              </h3>
              <p class="text-xs text-slate-600 leading-relaxed">
                Vệ sinh dàn lạnh định kỳ, thay lọc gió điều hòa và kiểm tra áp suất gas lạnh giúp hệ thống làm mát vận hành bền bỉ dưới nắng nóng miền Trung.
              </p>
            </div>
          </div>
          <div class="px-4 pb-4">
            <button type="button" onclick="openArticleModal(2)" class="text-xs font-bold text-brandNavy hover:text-brandRed inline-flex items-center gap-1">
              <span>Đọc chi tiết bài viết</span>
              <span>→</span>
            </button>
          </div>
        </article>
      </div>
    </div>
  </section>

  <!-- =====================================================================
       SECTION 8: FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ + FANPAGE FACEBOOK TRANG CHỦ
       ===================================================================== -->
  <section id="bao-gia-form" class="py-8 md:py-12 bg-white">
    <div class="flatsome-container">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
        
        <!-- Cột 1: Form Yêu Cầu & Báo Giá Trang Chủ (7 cột) -->
        <div class="lg:col-span-7 bg-surfaceGray p-4 sm:p-6 md:p-8 rounded-2xl border border-slate-200">
          <div class="mb-4">
            <p class="text-xs font-bold uppercase tracking-wider text-brandRed mb-1">
              ĐẶT LỊCH &amp; BÁO GIÁ NHANH
            </p>
            <h2 class="text-lg sm:text-xl md:text-2xl font-extrabold text-brandNavy">
              Gửi Yêu Cầu Tư Vấn &amp; Báo Giá Sửa Chữa Ô Tô
            </h2>
            <p class="text-xs sm:text-sm text-slate-600 mt-1">
              Điền thông tin xe bên dưới, kỹ thuật viên <strong>GARAGE Ô Tô PHẠM VĂN ĐỒNG</strong> sẽ liên hệ tư vấn và gửi bảng báo giá chi tiết trong 5 phút.
            </p>
          </div>

          <form id="quoteRequestForm" onsubmit="submitQuoteForm(event)" class="space-y-3.5">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
              <div>
                <label for="customerName" class="block text-xs font-semibold text-brandNavy mb-1">
                  Họ và tên khách hàng <span class="text-brandRed">*</span>
                </label>
                <input
                  id="customerName"
                  type="text"
                  required
                  placeholder="Nhập họ tên của bạn"
                  class="w-full px-3.5 py-2.5 rounded-lg bg-white border border-slate-300 text-xs sm:text-sm focus:outline-none focus:border-brandRed"
                />
              </div>
              <div>
                <label for="customerPhone" class="block text-xs font-semibold text-brandNavy mb-1">
                  Số điện thoại / Zalo <span class="text-brandRed">*</span>
                </label>
                <input
                  id="customerPhone"
                  type="tel"
                  required
                  placeholder="Ví dụ: 0905 xxx xxx"
                  class="w-full px-3.5 py-2.5 rounded-lg bg-white border border-slate-300 text-xs sm:text-sm focus:outline-none focus:border-brandRed"
                />
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
              <div>
                <label for="carModel" class="block text-xs font-semibold text-brandNavy mb-1">
                  Dòng xe / Đời xe
                </label>
                <input
                  id="carModel"
                  type="text"
                  placeholder="Ví dụ: Mazda 3, Fortuner, Accent..."
                  class="w-full px-3.5 py-2.5 rounded-lg bg-white border border-slate-300 text-xs sm:text-sm focus:outline-none focus:border-brandRed"
                />
              </div>
              <div>
                <label for="serviceSelect" class="block text-xs font-semibold text-brandNavy mb-1">
                  Dịch vụ cần hỗ trợ
                </label>
                <select
                  id="serviceSelect"
                  class="w-full px-3.5 py-2.5 rounded-lg bg-white border border-slate-300 text-xs sm:text-sm focus:outline-none focus:border-brandRed"
                >
                  <option value="Bảo dưỡng định kỳ (5.000km - 40.000km)">Bảo dưỡng định kỳ (5.000km - 40.000km)</option>
                  <option value="Sửa chữa Động cơ – Hộp số">Sửa chữa Động cơ – Hộp số</option>
                  <option value="Sửa chữa Hệ thống Gầm – Lái – Phanh">Sửa chữa Hệ thống Gầm – Lái – Phanh</option>
                  <option value="Điện – Điện lạnh ô tô">Điện – Điện lạnh ô tô</option>
                  <option value="Cứu hộ ô tô 24/7">Cứu hộ ô tô 24/7</option>
                  <option value="Tư vấn báo giá hạng mục khác">Tư vấn báo giá hạng mục khác</option>
                </select>
              </div>
            </div>

            <div>
              <label for="carIssue" class="block text-xs font-semibold text-brandNavy mb-1">
                Mô tả tình trạng xe hoặc yêu cầu báo giá
              </label>
              <textarea
                id="carIssue"
                rows="3"
                placeholder="Nhập triệu chứng xe (ví dụ: đến kỳ bảo dưỡng 20.000km, điều hòa kém lạnh, phanh kêu...)"
                class="w-full px-3.5 py-2.5 rounded-lg bg-white border border-slate-300 text-xs sm:text-sm focus:outline-none focus:border-brandRed"
              ></textarea>
            </div>

            <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-2.5 pt-1">
              <button
                type="submit"
                class="flex-1 py-3 px-5 rounded-lg bg-brandRed hover:bg-brandRedDark text-white text-xs sm:text-sm font-bold shadow transition-colors"
              >
                Gửi Yêu Cầu Báo Giá Ngay
              </button>
              <a
                href="https://zalo.me/0339228438"
                target="_blank"
                rel="noopener noreferrer"
                class="py-3 px-5 rounded-lg bg-[#0068FF] hover:bg-[#0055D4] text-white text-xs sm:text-sm font-bold text-center transition-colors"
              >
                Chat Zalo: 0339.228.438
              </a>
            </div>
          </form>
        </div>

        <!-- Cột 2: Đưa Fanpage Facebook ra ngoài trang chủ (5 cột) -->
        <div class="lg:col-span-5 bg-white p-4 sm:p-6 rounded-2xl border border-slate-200 flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between gap-2 mb-3">
              <h3 class="text-base sm:text-lg font-extrabold text-brandNavy">
                Fanpage Chính Thức
              </h3>
              <a
                href="https://www.facebook.com/profile.php?id=61562716966488"
                target="_blank"
                rel="noopener noreferrer"
                class="text-xs font-bold text-[#1877F2] hover:underline"
              >
                Mở trên Facebook ↗
              </a>
            </div>

            <!-- Card hiển thị trực quan Fanpage + Nhúng Facebook Page Plugin -->
            <div class="rounded-xl overflow-hidden border border-slate-200 bg-slate-50 mb-3">
              <div class="relative h-32 sm:h-36 w-full overflow-hidden">
                <img
                  src="https://lh3.googleusercontent.com/d/1BdxlAC9W4G8ERVIebv1PvYbP-UKayKgB"
                  onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1BdxlAC9W4G8ERVIebv1PvYbP-UKayKgB&sz=w800';"
                  alt="Ảnh bìa Fanpage Garage Ô Tô Phạm Văn Đồng"
                  class="w-full h-full object-cover"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/35 to-transparent"></div>
                <div class="absolute bottom-2.5 left-3 right-3 flex items-center gap-2.5">
                  <img
                    src="https://lh3.googleusercontent.com/d/1F2WugAfy4_bgfL7aZ7QiaTd_IIMCQWzx"
                    onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1F2WugAfy4_bgfL7aZ7QiaTd_IIMCQWzx&sz=w200';"
                    alt="Avatar Fanpage"
                    class="w-11 h-11 rounded-lg bg-white p-0.5 object-contain border border-white shadow"
                  />
                  <div class="min-w-0">
                    <p class="text-xs sm:text-sm font-bold text-white truncate">
                      GARAGE Ô Tô PHẠM VĂN ĐỒNG
                    </p>
                    <p class="text-[11px] text-slate-200 truncate">
                      Dịch vụ sửa chữa &amp; bảo dưỡng ô tô Đà Nẵng
                    </p>
                  </div>
                </div>
              </div>

              <!-- Facebook Page Plugin Iframe -->
              <div class="w-full bg-white flex justify-center overflow-hidden">
                <iframe
                  title="Fanpage GARAGE Ô Tô PHẠM VĂN ĐỒNG"
                  src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D61562716966488&tabs=timeline&width=420&height=230&small_header=true&adapt_container_width=true&hide_cover=true&show_facepile=true"
                  width="100%"
                  height="230"
                  style="border:none;overflow:hidden"
                  scrolling="no"
                  frameborder="0"
                  allowfullscreen="true"
                  allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                ></iframe>
              </div>
            </div>
          </div>

          <a
            href="https://www.facebook.com/profile.php?id=61562716966488"
            target="_blank"
            rel="noopener noreferrer"
            class="w-full py-2.5 px-4 rounded-lg bg-[#1877F2] hover:bg-[#166FE5] text-white text-xs sm:text-sm font-bold flex items-center justify-center gap-2 transition-colors"
          >
            <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24">
              <path d="M22.675 0h-21.35c-.732 0-1.325.593-1.325 1.325v21.351c0 .731.593 1.324 1.325 1.324h11.495v-9.294h-3.128v-3.622h3.128v-2.671c0-3.1 1.893-4.788 4.659-4.788 1.325 0 2.463.099 2.795.143v3.24l-1.918.001c-1.504 0-1.795.715-1.795 1.763v2.313h3.587l-.467 3.622h-3.12v9.293h6.116c.73 0 1.323-.593 1.323-1.325v-21.35c0-.732-.593-1.325-1.325-1.325z" />
            </svg>
            <span>Nhắn Tin &amp; Xem Bài Viết Mới Trên Fanpage</span>
          </a>
        </div>

      </div>
    </div>
  </section>

  <!-- =====================================================================
       SECTION 9: ĐƯA GOOGLE MAP RA NGOÀI TRANG CHỦ & THÔNG TIN LIÊN HỆ
       Địa chỉ: Lô A5 Phạm Văn Đồng, Sơn Trà, Đà Nẵng | SĐT: 0339.228.438
       ===================================================================== -->
  <section id="lien-he" class="py-8 md:py-12 bg-surfaceGray border-t border-slate-200">
    <div class="flatsome-container">
      <div class="text-center max-w-2xl mx-auto mb-6">
        <h2 class="text-lg sm:text-xl md:text-2xl font-extrabold text-brandNavy uppercase tracking-tight">
          Vị Trí &amp; Bản Đồ Đường Đi Tới Gara
        </h2>
        <div class="w-14 h-1 bg-brandRed mx-auto my-2 rounded-full"></div>
        <p class="text-xs sm:text-sm text-slate-600">
          Địa chỉ: <strong>Lô A5 Phạm Văn Đồng, Sơn Trà, Đà Nẵng</strong> — Hotline/Zalo: <strong>0339.228.438</strong>
        </p>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-stretch">
        <!-- Thông tin liên hệ trực tiếp -->
        <div class="lg:col-span-4 bg-white p-5 sm:p-6 rounded-2xl border border-slate-200 flex flex-col justify-between">
          <div class="space-y-4">
            <div class="flex items-center gap-3 pb-3 border-b border-slate-100">
              <img
                src="https://lh3.googleusercontent.com/d/1F2WugAfy4_bgfL7aZ7QiaTd_IIMCQWzx"
                onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1F2WugAfy4_bgfL7aZ7QiaTd_IIMCQWzx&sz=w200';"
                alt="Logo Garage Phạm Văn Đồng"
                class="w-12 h-12 rounded-lg object-contain border border-slate-200 p-0.5"
              />
              <div>
                <h3 class="text-sm sm:text-base font-extrabold text-brandNavy">
                  GARAGE Ô Tô PHẠM VĂN ĐỒNG
                </h3>
                <p class="text-xs text-slate-500">garaphamvandong.com</p>
              </div>
            </div>

            <div class="space-y-3 text-xs sm:text-sm">
              <div class="flex items-start gap-2.5">
                <span class="text-brandRed font-bold mt-0.5">📍</span>
                <div>
                  <span class="font-bold text-brandNavy block">Địa chỉ xưởng dịch vụ:</span>
                  <span class="text-slate-600">Lô A5 Phạm Văn Đồng, Sơn Trà, Đà Nẵng</span>
                </div>
              </div>

              <div class="flex items-start gap-2.5">
                <span class="text-brandRed font-bold mt-0.5">📞</span>
                <div>
                  <span class="font-bold text-brandNavy block">Hotline / Cứu hộ 24/7:</span>
                  <a href="tel:0339228438" class="text-brandRed font-extrabold text-base hover:underline">
                    0339.228.438
                  </a>
                </div>
              </div>

              <div class="flex items-start gap-2.5">
                <span class="text-brandRed font-bold mt-0.5">💬</span>
                <div>
                  <span class="font-bold text-brandNavy block">Zalo tư vấn kỹ thuật:</span>
                  <a href="https://zalo.me/0339228438" target="_blank" rel="noopener noreferrer" class="text-[#0068FF] font-semibold hover:underline">
                    zalo.me/0339228438
                  </a>
                </div>
              </div>

              <div class="flex items-start gap-2.5">
                <span class="text-brandRed font-bold mt-0.5">⏰</span>
                <div>
                  <span class="font-bold text-brandNavy block">Giờ làm việc:</span>
                  <span class="text-slate-600">07:30 – 18:00 (Tất cả các ngày trong tuần)</span>
                </div>
              </div>
            </div>
          </div>

          <div class="pt-5 mt-4 border-t border-slate-100">
            <a
              href="https://www.google.com/maps/search/?api=1&query=L%C3%B4+A5+Ph%E1%BA%A1m+V%C4%83n+%C4%90%E1%BB%93ng,+S%C6%A1n+Tr%C3%A0,+%C4%90%C3%A0+N%E1%BA%B5ng"
              target="_blank"
              rel="noopener noreferrer"
              class="w-full py-2.5 px-4 rounded-lg bg-brandNavy hover:bg-brandRed text-white text-xs sm:text-sm font-bold text-center block transition-colors"
            >
              Mở Chỉ Đường Trên Google Maps
            </a>
          </div>
        </div>

        <!-- Bản đồ Google Map trực tiếp trên trang chủ -->
        <div class="lg:col-span-8 rounded-2xl overflow-hidden border border-slate-200 shadow-xs bg-white min-h-[300px] sm:min-h-[380px]">
          <iframe
            title="Bản đồ GARAGE Ô Tô PHẠM VĂN ĐỒNG - Lô A5 Phạm Văn Đồng, Sơn Trà, Đà Nẵng"
            src="https://maps.google.com/maps?q=L%C3%B4%20A5%20Ph%E1%BA%A1m%20V%C4%83n%20%C4%90%E1%BB%93ng,%20S%C6%A1n%20Tr%C3%A0,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
            width="100%"
            height="100%"
            style="border:0; min-height: 340px;"
            allowfullscreen=""
            loading="lazy"
            referrerpolicy="no-referrer-when-downgrade"
          ></iframe>
        </div>
      </div>
    </div>
  </section>

  <!-- =====================================================================
       FOOTER FLATSOME CHUYÊN NGHIỆP
       ===================================================================== -->
  <footer class="bg-brandNavyDark text-slate-300 pt-10 pb-20 md:pb-10 border-t border-slate-800">
    <div class="flatsome-container">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 pb-8 border-b border-slate-800 text-xs sm:text-sm">
        
        <div>
          <div class="flex items-center gap-2.5 mb-3">
            <img
              src="https://lh3.googleusercontent.com/d/1F2WugAfy4_bgfL7aZ7QiaTd_IIMCQWzx"
              onerror="this.onerror=null;this.src='https://drive.google.com/thumbnail?id=1F2WugAfy4_bgfL7aZ7QiaTd_IIMCQWzx&sz=w200';"
              alt="Logo Footer"
              class="w-10 h-10 rounded-lg bg-white p-0.5 object-contain"
            />
            <span class="font-extrabold text-white text-sm uppercase">
              GARAGE Ô Tô PHẠM VĂN ĐỒNG
            </span>
          </div>
          <p class="text-xs text-slate-400 leading-relaxed mb-3">
            Chuyên bảo dưỡng định kỳ, sửa chữa động cơ – hộp số, gầm – lái – phanh, điện lạnh ô tô và cứu hộ 24/7 uy tín tại Đà Nẵng.
          </p>
          <p class="text-xs text-slate-400">Website: <span class="text-white font-semibold">garaphamvandong.com</span></p>
        </div>

        <div>
          <h4 class="text-white font-bold uppercase text-xs sm:text-sm mb-3">Danh Mục Trang Web</h4>
          <ul class="space-y-2 text-xs">
            <li><a href="#trang-chu" class="hover:text-white transition-colors">Trang chủ</a></li>
            <li><a href="#gioi-thieu" class="hover:text-white transition-colors">Giới thiệu</a></li>
            <li><a href="#dich-vu" class="hover:text-white transition-colors">Dịch vụ sửa chữa</a></li>
            <li><a href="#bang-gia" class="hover:text-white transition-colors">Bảng giá</a></li>
            <li><a href="#tin-tuc" class="hover:text-white transition-colors">Tin tức</a></li>
            <li><a href="#lien-he" class="hover:text-white transition-colors">Liên hệ</a></li>
          </ul>
        </div>

        <div>
          <h4 class="text-white font-bold uppercase text-xs sm:text-sm mb-3">Dịch Vụ Trọng Tâm</h4>
          <ul class="space-y-2 text-xs">
            <li><a href="#dich-vu" onclick="filterServices('bao-duong')" class="hover:text-white transition-colors">Bảo dưỡng định kỳ 5.000km – 40.000km</a></li>
            <li><a href="#dich-vu" onclick="filterServices('dong-co')" class="hover:text-white transition-colors">Sửa chữa Động cơ – Hộp số</a></li>
            <li><a href="#dich-vu" onclick="filterServices('gam-lai')" class="hover:text-white transition-colors">Sửa chữa Hệ thống Gầm – Lái – Phanh</a></li>
            <li><a href="#dich-vu" onclick="filterServices('dien-lanh')" class="hover:text-white transition-colors">Điện – Điện lạnh ô tô</a></li>
            <li><a href="#dich-vu" onclick="filterServices('cuu-ho')" class="hover:text-white transition-colors">Cứu hộ ô tô 24/7 Đà Nẵng</a></li>
          </ul>
        </div>

        <div>
          <h4 class="text-white font-bold uppercase text-xs sm:text-sm mb-3">Thông Tin Liên Hệ</h4>
          <ul class="space-y-2 text-xs">
            <li>Địa chỉ: <span class="text-white">Lô A5 Phạm Văn Đồng, Sơn Trà, Đà Nẵng</span></li>
            <li>Hotline / Zalo: <a href="tel:0339228438" class="text-amber-400 font-bold hover:underline">0339.228.438</a></li>
            <li>Fanpage: <a href="https://www.facebook.com/profile.php?id=61562716966488" target="_blank" rel="noopener noreferrer" class="text-blue-400 hover:underline">GARAGE Ô Tô PHẠM VĂN ĐỒNG</a></li>
          </ul>
        </div>

      </div>

      <div class="pt-5 text-center text-[11px] sm:text-xs text-slate-400">
        © 2026 GARAGE Ô Tô PHẠM VĂN ĐỒNG (garaphamvandong.com) – Lô A5 Phạm Văn Đồng, Sơn Trà, Đà Nẵng.
      </div>
    </div>
  </footer>

  <!-- =====================================================================
       CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE
       Tương thích hoàn hảo trên máy tính và điện thoại, không che khuất nội dung
       ===================================================================== -->
  <div class="fixed bottom-3 right-3 sm:bottom-5 sm:right-5 z-50 flex flex-col items-end gap-2.5">
    
    <!-- Nút Facebook Fanpage -->
    <a
      href="https://www.facebook.com/profile.php?id=61562716966488"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Facebook Fanpage Garage Phạm Văn Đồng"
      class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#1565D8] text-white px-3 py-2 sm:px-3.5 sm:py-2.5 rounded-full shadow-lg transition-transform hover:scale-105"
    >
      <svg class="w-5 h-5 fill-current shrink-0" viewBox="0 0 24 24">
        <path d="M22.675 0h-21.35c-.732 0-1.325.593-1.325 1.325v21.351c0 .731.593 1.324 1.325 1.324h11.495v-9.294h-3.128v-3.622h3.128v-2.671c0-3.1 1.893-4.788 4.659-4.788 1.325 0 2.463.099 2.795.143v3.24l-1.918.001c-1.504 0-1.795.715-1.795 1.763v2.313h3.587l-.467 3.622h-3.12v9.293h6.116c.73 0 1.323-.593 1.323-1.325v-21.35c0-.732-.593-1.325-1.325-1.325z" />
      </svg>
      <span class="text-xs font-bold pr-0.5">Facebook</span>
    </a>

    <!-- Nút Zalo -->
    <a
      href="https://zalo.me/0339228438"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Chat Zalo 0339.228.438"
      class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0055D4] text-white px-3 py-2 sm:px-3.5 sm:py-2.5 rounded-full shadow-lg transition-transform hover:scale-105"
    >
      <span class="w-5 h-5 rounded-full bg-white text-[#0068FF] font-extrabold text-[10px] flex items-center justify-center shrink-0">
        Zalo
      </span>
      <span class="text-xs font-bold pr-0.5">Zalo Tư Vấn</span>
    </a>

    <!-- Nút Hotline -->
    <a
      href="tel:0339228438"
      aria-label="Gọi Hotline 0339.228.438"
      class="relative pulse-ring flex items-center gap-2 bg-brandRed hover:bg-brandRedDark text-white px-3.5 py-2.5 sm:px-4 sm:py-3 rounded-full shadow-xl transition-transform hover:scale-105"
    >
      <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" stroke-width="2.3" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
      </svg>
      <span class="text-xs sm:text-sm font-extrabold tracking-tight">0339.228.438</span>
    </a>
  </div>

  <!-- =====================================================================
       MODAL XEM ẢNH THỰC TẾ, ĐỌC TIN TỨC & THÔNG BÁO GỬI BÁO GIÁ (KHÔNG DÙNG ALERT)
       ===================================================================== -->
  <div id="customModal" class="fixed inset-0 z-50 hidden bg-black/75 backdrop-blur-xs items-center justify-center p-4" onclick="closeCustomModal(event)">
    <div class="bg-white rounded-2xl max-w-xl w-full overflow-hidden shadow-2xl border border-slate-200" onclick="event.stopPropagation()">
      <div class="flex items-center justify-between px-4 py-3 border-b border-slate-200 bg-slate-50">
        <h4 id="modalTitle" class="text-sm sm:text-base font-extrabold text-brandNavy pr-4">
          Chi tiết
        </h4>
        <button type="button" onclick="hideCustomModal()" class="p-1.5 rounded-lg text-slate-500 hover:bg-slate-200 hover:text-slate-800">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
      <div id="modalBody" class="p-4 sm:p-5 max-h-[78vh] overflow-y-auto text-xs sm:text-sm text-slate-700 leading-relaxed">
        <!-- Nội dung động -->
      </div>
    </div>
  </div>

  <!-- =====================================================================
       JAVASCRIPT ĐIỀU KHIỂN SLIDER 3 GIÂY, LỌC DANH MỤC, FORM BÁO GIÁ & MODAL
       ===================================================================== -->
  <script>
    // 1. BANNER TỰ TRƯỢT 3 GIÂY (1920x1000 PC / 300x250 MOBILE)
    let currentHeroIndex = 0;
    const heroSlides = document.querySelectorAll('.hero-slide');
    const totalHeroSlides = heroSlides.length;
    let heroAutoInterval = null;

    function updateHeroSlide(index) {
      heroSlides.forEach((slide, i) => {
        if (i === index) {
          slide.classList.add('active');
        } else {
          slide.classList.remove('active');
        }
      });
      const dot0 = document.getElementById('dot-0');
      const dot1 = document.getElementById('dot-1');
      if (dot0 && dot1) {
        dot0.className = index === 0
          ? 'w-5 sm:w-7 h-1.5 rounded-full bg-brandRed transition-all'
          : 'w-2.5 sm:w-3.5 h-1.5 rounded-full bg-white/60 transition-all';
        dot1.className = index === 1
          ? 'w-5 sm:w-7 h-1.5 rounded-full bg-brandRed transition-all'
          : 'w-2.5 sm:w-3.5 h-1.5 rounded-full bg-white/60 transition-all';
      }
    }

    function nextHeroSlide() {
      currentHeroIndex = (currentHeroIndex + 1) % totalHeroSlides;
      updateHeroSlide(currentHeroIndex);
      resetHeroTimer();
    }

    function prevHeroSlide() {
      currentHeroIndex = (currentHeroIndex - 1 + totalHeroSlides) % totalHeroSlides;
      updateHeroSlide(currentHeroIndex);
      resetHeroTimer();
    }

    function goToHeroSlide(index) {
      currentHeroIndex = index;
      updateHeroSlide(currentHeroIndex);
      resetHeroTimer();
    }

    function resetHeroTimer() {
      if (heroAutoInterval) clearInterval(heroAutoInterval);
      heroAutoInterval = setInterval(() => {
        currentHeroIndex = (currentHeroIndex + 1) % totalHeroSlides;
        updateHeroSlide(currentHeroIndex);
      }, 3000); // Tự trượt đúng 3 giây
    }

    // 2. DẢI LOGO THƯƠNG HIỆU PHỤ TÙNG TỰ TRƯỢT 3 GIÂY
    const partnerSets = [
      ['CASTROL', 'MOBIL 1', 'BOSCH', 'DENSO', 'MICHELIN', 'BRIDGESTONE'],
      ['TOTAL QUARTZ', 'NGK SPARK', 'AISIN', 'KAYABA (KYB)', 'GS BATTERY', 'VARTA']
    ];
    let partnerSetIndex = 0;

    function renderPartnerLogos() {
      const track = document.getElementById('partnerLogoTrack');
      if (!track) return;
      const list = partnerSets[partnerSetIndex];
      track.innerHTML = list.map(name => `
        <div class="py-1 px-2 rounded-md bg-slate-50 border border-slate-100 text-[11px] sm:text-xs font-extrabold tracking-wide text-slate-600">
          ${name}
        </div>
      `).join('');
    }

    // 3. ĐIỀU KHIỂN MENU MOBILE
    function toggleMobileMenu() {
      const drawer = document.getElementById('mobileMenuDrawer');
      if (drawer) drawer.classList.toggle('hidden');
    }

    function closeMobileMenu() {
      const drawer = document.getElementById('mobileMenuDrawer');
      if (drawer) drawer.classList.add('hidden');
    }

    function toggleMobileSubmenu() {
      const list = document.getElementById('mobileSubmenuList');
      const icon = document.getElementById('mobileSubmenuIcon');
      if (list) list.classList.toggle('hidden');
      if (icon) icon.classList.toggle('rotate-180');
    }

    // 4. LỌC DANH MỤC DỊCH VỤ SỬA CHỮA
    function filterServices(category) {
      const cards = document.querySelectorAll('.service-card');
      const pills = document.querySelectorAll('.cat-pill');

      pills.forEach(pill => {
        if (pill.getAttribute('data-cat') === category) {
          pill.classList.remove('bg-slate-100', 'text-slate-700', 'border-slate-200');
          pill.classList.add('bg-brandNavy', 'text-white', 'border-brandNavy');
        } else {
          pill.classList.remove('bg-brandNavy', 'text-white', 'border-brandNavy');
          pill.classList.add('bg-slate-100', 'text-slate-700', 'border-slate-200');
        }
      });

      cards.forEach(card => {
        const cardCat = card.getAttribute('data-category');
        if (category === 'all' || cardCat === category) {
          card.style.display = 'flex';
        } else {
          card.style.display = 'none';
        }
      });
    }

    // 5. TÌM KIẾM DỊCH VỤ & SẢN PHẨM TRÊN HEADER
    function handleSearchSubmit(e) {
      e.preventDefault();
      const input = document.getElementById('headerSearchInput');
      const keyword = (input ? input.value : '').trim().toLowerCase();
      if (!keyword) {
        filterServices('all');
        document.getElementById('dich-vu').scrollIntoView({ behavior: 'smooth' });
        return;
      }

      const allCards = document.querySelectorAll('.service-card, .product-item');
      let matchCount = 0;
      allCards.forEach(card => {
        const text = card.textContent.toLowerCase();
        if (text.includes(keyword)) {
          card.style.display = 'flex';
          matchCount++;
        } else {
          card.style.display = 'none';
        }
      });

      document.getElementById('dich-vu').scrollIntoView({ behavior: 'smooth' });

      if (matchCount === 0) {
        showCustomModal(
          'Kết quả tìm kiếm',
          `<p class="mb-3">Không tìm thấy dịch vụ khớp chính xác với từ khóa <strong>"${escapeHtml(keyword)}"</strong>.</p>
           <p class="mb-4">Quý khách vui lòng gọi trực tiếp Hotline/Zalo <strong>0339.228.438</strong> hoặc nhấn nút bên dưới để hiển thị lại toàn bộ danh mục.</p>
           <button type="button" onclick="resetSearchAndFilter()" class="px-4 py-2 rounded-lg bg-brandNavy text-white text-xs font-bold">Hiển thị tất cả dịch vụ</button>`
        );
      }
    }

    function resetSearchAndFilter() {
      const input = document.getElementById('headerSearchInput');
      if (input) input.value = '';
      document.querySelectorAll('.service-card, .product-item').forEach(el => {
        el.style.display = 'flex';
      });
      filterServices('all');
      hideCustomModal();
    }

    // 6. CHỌN DỊCH VỤ ĐỂ ĐIỀN NHANH VÀO FORM BÁO GIÁ
    function selectServiceForQuote(serviceName) {
      const select = document.getElementById('serviceSelect');
      const issueBox = document.getElementById('carIssue');
      if (select) {
        let found = false;
        for (let i = 0; i < select.options.length; i++) {
          if (select.options[i].value === serviceName) {
            select.selectedIndex = i;
            found = true;
            break;
          }
        }
        if (!found) {
          select.value = 'Tư vấn báo giá hạng mục khác';
        }
      }
      if (issueBox) {
        issueBox.value = `Tôi cần tư vấn & báo giá hạng mục: ${serviceName}`;
      }
      const formSection = document.getElementById('bao-gia-form');
      if (formSection) {
        formSection.scrollIntoView({ behavior: 'smooth' });
      }
    }

    // 7. XỬ LÝ GỬI FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ
    function submitQuoteForm(e) {
      e.preventDefault();
      const name = document.getElementById('customerName').value.trim();
      const phone = document.getElementById('customerPhone').value.trim();
      const car = document.getElementById('carModel').value.trim() || 'Chưa cung cấp dòng xe';
      const service = document.getElementById('serviceSelect').value;
      const note = document.getElementById('carIssue').value.trim() || 'Yêu cầu tư vấn chi tiết';

      const zaloMsg = encodeURIComponent(
        `Chào Garage Ô Tô Phạm Văn Đồng, tôi là ${name} (${phone}). Xe: ${car}. Cần tư vấn dịch vụ: ${service}. Ghi chú: ${note}`
      );

      showCustomModal(
        'Đã Tiếp Nhận Yêu Cầu Báo Giá',
        `<div class="space-y-3">
          <div class="p-3 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-800 font-semibold">
            Cảm ơn anh/chị <strong>${escapeHtml(name)}</strong>! Yêu cầu báo giá của quý khách đã được ghi nhận.
          </div>
          <ul class="space-y-1.5 text-xs bg-slate-50 p-3 rounded-xl border border-slate-200">
            <li><strong>Số điện thoại:</strong> ${escapeHtml(phone)}</li>
            <li><strong>Dòng xe:</strong> ${escapeHtml(car)}</li>
            <li><strong>Dịch vụ:</strong> ${escapeHtml(service)}</li>
            <li><strong>Ghi chú:</strong> ${escapeHtml(note)}</li>
          </ul>
          <p class="text-xs text-slate-600">
            Kỹ thuật viên <strong>GARAGE Ô Tô PHẠM VĂN ĐỒNG</strong> sẽ liên hệ lại ngay qua số <strong>${escapeHtml(phone)}</strong>. Quý khách cũng có thể gửi nhanh nội dung này qua Zalo của xưởng:
          </p>
          <div class="flex flex-wrap gap-2 pt-1">
            <a href="https://zalo.me/0339228438?text=${zaloMsg}" target="_blank" rel="noopener noreferrer" class="px-4 py-2 rounded-lg bg-[#0068FF] text-white text-xs font-bold">
              Gửi Qua Zalo Ngay
            </a>
            <a href="tel:0339228438" class="px-4 py-2 rounded-lg bg-brandRed text-white text-xs font-bold">
              Gọi Hotline: 0339.228.438
            </a>
          </div>
        </div>`
      );

      e.target.reset();
    }

    // 8. MODAL XEM ẢNH THỰC TẾ & ĐỌC BÀI VIẾT TIN TỨC
    const articlesData = [
      {
        title: 'Lịch Bảo Dưỡng Ô Tô Định Kỳ Các Mốc 5.000km – 40.000km Chủ Xe Cần Nhớ',
        img: 'https://lh3.googleusercontent.com/d/1Q-SrJKiINXm4dsXyn8XqGn3lCTm2h7O1',
        content: `
          <p class="mb-2.5">Bảo dưỡng ô tô định kỳ đúng mốc km khuyến cáo giúp phát hiện sớm các hao mòn chi tiết, đảm bảo an toàn vận hành và tiết kiệm đáng kể chi phí sửa chữa lớn về sau.</p>
          <p class="font-bold text-brandNavy mb-1">1. Mốc 5.000km (Bảo dưỡng cấp nhỏ):</p>
          <p class="mb-2.5">Thay nhớt động cơ, vệ sinh lọc gió động cơ và lọc gió điều hòa, kiểm tra mức nước làm mát, nước rửa kính, áp suất lốp và hệ thống đèn chiếu sáng.</p>
          <p class="font-bold text-brandNavy mb-1">2. Mốc 10.000km – 20.000km (Bảo dưỡng cấp trung bình):</p>
          <p class="mb-2.5">Thay nhớt máy và lọc nhớt, đảo lốp cân bằng động, kiểm tra vệ sinh hệ thống phanh 4 bánh, kiểm tra rô-tuyn và thước lái.</p>
          <p class="font-bold text-brandNavy mb-1">3. Mốc 40.000km (Bảo dưỡng cấp lớn):</p>
          <p>Thay lọc nhiên liệu, thay lọc gió động cơ &amp; điều hòa, thay dầu phanh, dầu trợ lực lái, nước làm mát, kiểm tra bugi và vệ sinh kim phun buồng đốt.</p>
        `
      },
      {
        title: '5 Dấu Hiệu Cảnh Báo Hệ Thống Gầm, Thước Lái Và Phanh Cần Kiểm Tra Ngay',
        img: 'https://lh3.googleusercontent.com/d/1tGP-z_UF1Of5n-yrcZ8xQcMy8I0Dcii1',
        content: `
          <p class="mb-2.5">Hệ thống gầm – lái – phanh ảnh hưởng trực tiếp tới sự ổn định và an toàn của chiếc xe trên mọi cung đường.</p>
          <ul class="list-disc pl-5 space-y-1.5 mb-3">
            <li><strong>Xe bị nhao lái sang một bên:</strong> Lệch góc đặt bánh xe hoặc mòn rô-tuyn, cao su càng A.</li>
            <li><strong>Tiếng kêu lục cục dưới gầm khi đi qua ổ gà:</strong> Phuộc giảm xóc yếu, chảy dầu hoặc lỏng thanh cân bằng.</li>
            <li><strong>Phanh có tiếng rít kim loại hoặc đạp phanh sâu:</strong> Má phanh đã mòn tới giới hạn, cần kiểm tra đĩa phanh và dầu phanh ngay.</li>
            <li><strong>Vô lăng rung lắc ở tốc độ cao:</strong> Cần kiểm tra cân bằng động mâm lốp và độ rơ thước lái.</li>
          </ul>
          <p>Hãy ghé <strong>GARAGE Ô Tô PHẠM VĂN ĐỒNG (Lô A5 Phạm Văn Đồng, Sơn Trà, Đà Nẵng)</strong> để được nâng cầu kiểm tra miễn phí!</p>
        `
      },
      {
        title: 'Bí Quyết Bảo Dưỡng Điều Hòa Ô Tô Luôn Mát Sâu & Khử Mùi Khoang Lái',
        img: 'https://lh3.googleusercontent.com/d/1xGMnyh1VJU2aUqWkzhdEE8DQ5VtI4weI',
        content: `
          <p class="mb-2.5">Thời tiết nắng nóng đặc trưng tại Đà Nẵng và miền Trung khiến hệ thống điều hòa ô tô phải hoạt động liên tục ở cường độ cao.</p>
          <p class="mb-2.5">Để điều hòa luôn mát sâu và không phát sinh mùi hôi khó chịu trong cabin, chủ xe nên:</p>
          <ul class="list-disc pl-5 space-y-1.5 mb-3">
            <li>Vệ sinh lọc gió điều hòa mỗi 5.000km và thay mới định kỳ sau mỗi 15.000km – 20.000km.</li>
            <li>Thực hiện vệ sinh dàn lạnh nội soi bằng dung dịch chuyên dụng 1 lần/năm để loại bỏ nấm mốc, bụi bẩn bám dày trên nan dàn lạnh.</li>
            <li>Kiểm tra áp suất gas lạnh R134a, dầu lạnh lốc nén và vệ sinh dàn nóng phía trước két nước.</li>
          </ul>
          <p>Liên hệ Hotline/Zalo <strong>0339.228.438</strong> để đặt lịch bảo dưỡng điều hòa ô tô nhanh chóng.</p>
        `
      }
    ];

    function openArticleModal(index) {
      const article = articlesData[index];
      if (!article) return;
      showCustomModal(
        article.title,
        `<div>
          <img src="${article.img}" alt="${escapeHtml(article.title)}" class="w-full h-48 sm:h-56 object-cover rounded-xl mb-3 border border-slate-200" />
          ${article.content}
        </div>`
      );
    }

    function openImageModal(imgUrl, caption) {
      showCustomModal(
        'Hình Ảnh Thực Tế Tại Garage',
        `<div>
          <img src="${imgUrl}" alt="${escapeHtml(caption)}" class="w-full max-h-[62vh] object-contain rounded-xl bg-slate-100 mb-3" />
          <p class="text-xs sm:text-sm font-semibold text-brandNavy text-center">${escapeHtml(caption)}</p>
        </div>`
      );
    }

    function showCustomModal(title, htmlContent) {
      const modal = document.getElementById('customModal');
      const modalTitle = document.getElementById('modalTitle');
      const modalBody = document.getElementById('modalBody');
      if (modal && modalTitle && modalBody) {
        modalTitle.textContent = title;
        modalBody.innerHTML = htmlContent;
        modal.classList.remove('hidden');
        modal.classList.add('flex');
      }
    }

    function hideCustomModal() {
      const modal = document.getElementById('customModal');
      if (modal) {
        modal.classList.add('hidden');
        modal.classList.remove('flex');
      }
    }

    function closeCustomModal(e) {
      if (e.target.id === 'customModal') {
        hideCustomModal();
      }
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#039;');
    }

    // Khởi chạy khi tải trang
    window.addEventListener('DOMContentLoaded', () => {
      resetHeroTimer();
      renderPartnerLogos();
      setInterval(() => {
        partnerSetIndex = (partnerSetIndex + 1) % partnerSets.length;
        renderPartnerLogos();
      }, 3000); // Logo tự trượt 3 giây
    });
  </script>
</body>
</html>
