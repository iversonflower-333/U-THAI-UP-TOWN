<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>U-THAI THAI MASSAGE | Premium Thai Massage</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,600;1,600&display=swap" rel="stylesheet">
    <style>
        :root { 
            /* 方案 A：完美平衡的泰式静谧深夜紫 */
            --purple-deep: #30204d; 
            --purple-main: #412d69; 
            --gold: #df9e67;        
            --gold-bright: #fad6b4; 
            --whatsapp: #25D366; --telegram: #0088cc; --wechat: #07C160; --waze: #33ccff; --gmaps: #4285F4; 
        }
        
        html { scroll-behavior: smooth; }
        
        body { 
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; 
            margin: 0; 
            color: var(--gold-bright); 
            line-height: 1.6; 
            background-color: var(--purple-deep);
            /* 泰式/曼陀罗几何重叠暗纹背景 */
            background-image: 
                radial-gradient(circle at center, rgba(65, 45, 105, 0.65) 0%, rgba(48, 32, 77, 0.98) 100%),
                url("data:image/svg+xml,%3Csvg width='120' height='120' viewBox='0 0 120 120' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='%23df9e67' fill-opacity='0.08' fill-rule='evenodd'%3E%3Cpath d='M60 120c-33.137 0-60-26.863-60-60S26.863 0 60 0s60 26.863 60 60-26.863 60-60 60zm0-2c32.032 0 58-25.968 58-58S92.032 2 60 2 2 27.968 2 60s25.968 58 58 58zm0-14c-24.301 0-44-19.699-44-44S35.699 16 60 16s44 19.699 44 44-19.699 44-44 44zm0-2c23.196 0 42-18.804 42-42S83.196 18 60 18 18 36.804 18 60s18.804 42 42 42zm0-14c-15.464 0-28-12.536-28-28S44.536 32 60 32s28 12.536 28 28-12.536 28-28 28zm0-2c14.359 0 26-11.641 26-26S74.359 34 60 34 34 45.641 34 60s11.641 26 26 26zm0-14c-6.627 0-12-5.373-12-12s5.373-12 12-12 12 5.373 12 12-5.373 12-12 12zm0-2c5.523 0 10-4.477 10-10s-4.477-10-10-10-10 4.477-10 10 4.477 10 10 10z'/%3E%3Cpath d='M30 60c0-16.569 13.431-30 30-30v2c-15.464 0-28 12.536-28 28H30zm60 0c0 16.569-13.431 30-30 30v-2c15.464 0 28-12.536 28-28h2zM60 30c16.569 0 30 13.431 30 30h-2c0-15.464-12.536-28-28-28V30zm0 60c-16.569 0-30-13.431-30-30h2c0 15.464 12.536 28 28 28v2z'/%3E%3C/g%3E%3C/svg%3E");
            background-size: cover, 140px 140px;
            background-attachment: fixed;
        }
        
        /* 导航栏 */
        nav { background: rgba(48, 32, 77, 0.9); color: var(--gold); padding: 0.8rem 1.2rem; display: flex; align-items: center; justify-content: space-between; position: sticky; top: 0; z-index: 100; border-bottom: 1px solid rgba(223, 158, 103, 0.4); backdrop-filter: blur(10px); box-shadow: 0 4px 20px rgba(0,0,0,0.4); }
        .nav-logo { display: flex; align-items: center; gap: 10px; font-weight: bold; font-family: 'Playfair Display', serif; letter-spacing: 1px; }
        .nav-logo img { height: 45px; background: transparent; mix-blend-mode: screen; }
        
        /* 置顶 PROMO 特惠横幅 */
        .promo-top-bar { background: linear-gradient(90deg, #b53c24, #ef6a42, #b53c24); color: white; text-align: center; padding: 10px; font-weight: bold; font-size: 1rem; letter-spacing: 1.5px; animation: pulse 2s infinite; text-transform: uppercase; box-shadow: 0 2px 10px rgba(0,0,0,0.3); }
        .hours-bar { background: var(--gold); color: var(--purple-deep); text-align: center; padding: 8px; font-weight: bold; font-size: 0.9rem; letter-spacing: 2px; }
        
        /* 英雄横幅区域 */
        .hero { background: linear-gradient(135deg, rgba(65, 45, 105, 0.7) 0%, rgba(48, 32, 77, 0.95) 100%); height: 45vh; display: flex; align-items: center; justify-content: center; text-align: center; border-bottom: 1px solid var(--gold); position: relative; }
        .hero-content img { width: 150px; margin-bottom: 10px; background: transparent; mix-blend-mode: screen; filter: drop-shadow(0 0 10px rgba(223,158,103,0.5)); }
        .hero-content h1 { font-family: 'Playfair Display', serif; color: var(--gold); font-size: 3rem; margin: 0; text-shadow: 2px 2px 8px rgba(0,0,0,0.8); line-height: 1.2; font-weight: bold; }
        .hero-content h1 span { display: block; font-size: 2.2rem; margin-top: 5px; color: var(--gold-bright); font-weight: normal; }
        
        section { padding: 60px 20px; max-width: 1200px; margin: auto; }
        .section-title-container { text-align: center; margin-bottom: 40px; }
        h2 { display: inline-block; color: var(--gold); font-size: 2.2rem; text-transform: uppercase; margin: 0; font-family: 'Playfair Display', serif; letter-spacing: 2px; text-shadow: 0 4px 10px rgba(0,0,0,0.4); }
        
        .decorative-line { height: 1px; background: linear-gradient(90deg, transparent, var(--gold), transparent); margin: 20px auto; position: relative; width: 60%; }
        .decorative-line::after { content: '✧'; position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); color: var(--gold); background: var(--purple-deep); padding: 0 10px; font-size: 1.2rem; }

        /* 半透明磨砂玻璃卡片 */
        .glass-card { background: rgba(65, 45, 105, 0.4); backdrop-filter: blur(8px); border: 1px solid rgba(223, 158, 103, 0.35); box-shadow: 0 8px 32px rgba(0, 0, 0, 0.35); border-radius: 15px; }

        /* 价目表样式 */
        .pricing-menu { padding: 45px 20px; margin-bottom: 50px; text-align: center; }
        .price-section { margin-bottom: 40px; }
        .price-section:last-child { margin-bottom: 0; }
        .price-title { color: var(--gold); letter-spacing: 2px; font-size: 1.4rem; margin-bottom: 20px; }
        .price-time { font-size: 1rem; color: var(--gold-bright); font-weight: normal; margin-left: 10px; opacity: 0.9; }
        .price-row { display: flex; justify-content: center; align-items: center; font-family: 'Playfair Display', serif; font-size: 1.3rem; color: var(--gold-bright); }
        .price-item { text-align: center; border-right: 1px solid rgba(223, 158, 103, 0.4); padding: 0 35px; }
        .price-item:last-child { border-right: none; }
        .price-duration { margin-bottom: 8px; letter-spacing: 1px; }
        .price-amount { font-weight: bold; color: var(--gold); font-size: 1.6rem; }

        /* 皇家古典圆格技师排版样式 */
        .therapist-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 30px; margin-bottom: 30px; }
        .therapist-card { display: flex; flex-direction: column; align-items: center; background: transparent; padding: 10px; transition: transform 0.4s cubic-bezier(0.165, 0.84, 0.44, 1); }
        
        .therapist-avatar-wrapper { width: 190px; height: 190px; border-radius: 50%; padding: 6px; border: 2px solid var(--gold); background: rgba(65, 45, 105, 0.4); box-shadow: 0 8px 25px rgba(0,0,0,0.4), inset 0 0 15px rgba(223,158,103,0.2); position: relative; overflow: hidden; transition: all 0.4s ease; }
        
        /* 1:1比例并使用cover高级裁剪 */
        .therapist-img { width: 100%; height: 100%; aspect-ratio: 1 / 1; object-fit: cover; object-position: center; border-radius: 50%; transition: transform 0.5s ease; }
        
        .therapist-card:hover { transform: translateY(-10px); }
        .therapist-card:hover .therapist-avatar-wrapper { border-color: var(--gold-bright); box-shadow: 0 0 30px rgba(223, 158, 103, 0.5); }
        .therapist-card:hover .therapist-img { transform: scale(1.08); }
        
        .therapist-info { margin-top: 15px; text-align: center; width: 100%; }
        .therapist-no { font-size: 1.5rem; font-weight: bold; color: var(--gold); font-family: 'Playfair Display', serif; margin: 5px 0; letter-spacing: 1px; }
        .tag { background: transparent; color: var(--gold-bright); display: inline-block; padding: 2px 12px; border-radius: 20px; font-size: 0.75rem; font-weight: 500; border: 1px solid rgba(223,158,103,0.5); letter-spacing: 1px; margin-bottom: 5px; text-transform: uppercase; }
        .therapist-desc { font-size: 0.85rem; color: #cfb1e8; line-height: 1.4; margin: 0; font-style: italic; opacity: 0.85; }

        /* 预约表单 */
        .booking-container { padding: 40px 30px; margin-bottom: 20px; }
        .form-group { margin-bottom: 20px; }
        label { display: block; margin-bottom: 8px; font-weight: bold; font-size: 0.95rem; color: var(--gold); letter-spacing: 1px; }
        input, select { width: 100%; padding: 14px 15px; border-radius: 8px; border: 1px solid rgba(223, 158, 103, 0.4); font-size: 16px; background: rgba(48, 32, 77, 0.85); color: var(--gold-bright); box-sizing: border-box; transition: 0.3s; font-family: 'Segoe UI', sans-serif; }
        input:focus, select:focus { outline: none; border-color: var(--gold); box-shadow: 0 0 12px rgba(223, 158, 103, 0.3); background: rgba(65, 45, 105, 0.9); }
        optgroup { background: var(--purple-main); color: var(--gold); font-weight: bold; }
        option { background: var(--purple-deep); color: var(--gold-bright); font-weight: normal; }
        .btn-submit { background: linear-gradient(90deg, #c48248, #df9e67); color: var(--purple-deep); padding: 18px; border: none; width: 100%; border-radius: 8px; font-weight: bold; font-size: 1.2rem; cursor: pointer; transition: 0.3s; text-transform: uppercase; letter-spacing: 2px; box-shadow: 0 4px 15px rgba(0,0,0,0.5); }
        .btn-submit:hover { transform: translateY(-2px); box-shadow: 0 6px 20px rgba(223,158,103,0.4); filter: brightness(1.1); }

        .location-box { padding: 35px 20px; text-align: center; }
        .map-iframe { width: 100%; height: 400px; border-radius: 12px; border: 1px solid rgba(223,158,103,0.5); margin-top: 25px; opacity: 0.9; filter: contrast(1.1) brightness(0.9); }
        .nav-buttons { display: flex; gap: 15px; justify-content: center; margin-top: 25px; max-width: 500px; margin-left: auto; margin-right: auto; }
        .nav-btn { flex: 1; padding: 14px; border-radius: 8px; text-decoration: none; color: white; font-weight: bold; display: flex; align-items: center; justify-content: center; gap: 8px; font-size: 1rem; border: 1px solid rgba(255,255,255,0.15); transition: 0.3s; box-shadow: 0 4px 10px rgba(0,0,0,0.3); }
        .nav-btn:hover { transform: translateY(-3px); filter: brightness(1.15); }

        .floating-container { position: fixed; bottom: 30px; right: 20px; display: flex; flex-direction: column; gap: 15px; z-index: 1000; }
        .float-btn { width: 55px; height: 55px; border-radius: 50%; display: flex; align-items: center; justify-content: center; color: white; text-decoration: none; font-size: 28px; box-shadow: 0 4px 15px rgba(0,0,0,0.6); border: 1px solid var(--gold); transition: all 0.3s ease; cursor: pointer; }
        .float-btn:hover { transform: scale(1.1) rotate(5deg); }

        .wechat-modal { display: none; position: fixed; z-index: 2000; left: 0; top: 0; width: 100%; height: 100%; background-color: rgba(0,0,0,0.85); align-items: center; justify-content: center; backdrop-filter: blur(5px); }
        .wechat-modal-content { background: var(--purple-main); padding: 30px 25px; border-radius: 15px; border: 1px solid var(--gold); text-align: center; color: var(--gold); width: 85%; max-width: 320px; position: relative; box-shadow: 0 10px 40px rgba(223, 158, 103, 0.3); background-image: radial-gradient(circle at center, rgba(65, 45, 105, 0.8) 0%, rgba(48, 32, 77, 0.95) 100%); }
        .wechat-close { position: absolute; top: 5px; right: 15px; color: var(--gold); font-size: 28px; cursor: pointer; transition: 0.3s; }
        .wechat-close:hover { color: #fff; }
        
        footer { text-align: center; padding: 30px; background: rgba(0,0,0,0.2); color: #a38db8; font-size: 0.9rem; border-top: 1px solid rgba(223, 158, 103, 0.2); letter-spacing: 1px; }

        @keyframes pulse { 0% { opacity: 0.8; transform: scale(1); } 50% { opacity: 1; transform: scale(1.01); } 100% { opacity: 0.8; transform: scale(1); } }
        
        @media (max-width: 768px) { 
            .hero-content h1 { font-size: 2.2rem; } .hero-content h1 span { font-size: 1.6rem; } h2 { font-size: 1.8rem; } 
            .therapist-grid { grid-template-columns: repeat(2, 1fr); gap: 20px; }
            .therapist-avatar-wrapper { width: 140px; height: 140px; }
            .nav-buttons { flex-direction: column; gap: 12px; } .decorative-line { width: 80%; }
            .price-row { gap: 10px; font-size: 1.1rem; }
            .price-item { padding: 0 15px; }
            .price-amount { font-size: 1.3rem; }
        }
    </style>
</head>
<body>

<div class="promo-top-bar">🔥 Limited Offer: 1 Hour Thai / Oil Massage Only RM50! 🔥</div>

<nav>
    <div class="nav-logo">
        <img src="https://i.postimg.cc/FRq56wWr/IMG-20260703-024159.jpg" alt="U-THAI Logo">
        <span>U-THAI THAI MASSAGE</span>
    </div>
    <div style="display: flex; gap: 15px; align-items: center;">
        <a href="https://t.me/+gP3ywX1UaERjMmI1" target="_blank" style="color:var(--gold); font-size: 1.6rem;"><i class="fab fa-telegram"></i></a>
        <a href="https://wa.me/601160981887" target="_blank" style="color:var(--whatsapp); font-size: 1.6rem;"><i class="fab fa-whatsapp"></i></a>
    </div>
</nav>

<div class="hours-bar">✨ ROYAL THAI SERVICE DAILY: 11:30 AM – 12:30 AM ✨</div>

<div class="hero">
    <div class="hero-content">
        <img src="https://i.postimg.cc/FRq56wWr/IMG-20260703-024159.jpg" alt="U-THAI Logo">
        <h1>U-THAI<span>THAI MASSAGE</span></h1>
        <p style="color: var(--gold-bright); font-weight: bold; letter-spacing: 2px; margin: 10px 0 0 0;">Authentic Urut Tradisional</p>
    </div>
</div>

<section id="pricing">
    <div class="pricing-menu glass-card">
        <div class="section-title-container" style="margin-bottom: 35px;">
            <h2 style="border: none; font-size: 2.4rem; display: block; margin-bottom: 5px;">THAI / OIL</h2>
            <h2 style="border: none; font-size: 2.4rem; display: block;">BODY MASSAGE</h2>
            <div class="decorative-line"></div>
        </div>

        <div class="price-section">
            <h3 class="price-title">HAPPY HOUR <span class="price-time">11.30am - 5pm</span></h3>
            <div class="price-row">
                <div class="price-item">
                    <div class="price-duration">1 HOUR</div>
                    <div class="price-amount">RM50</div>
                </div>
                <div class="price-item">
                    <div class="price-duration">1.5 HOUR</div>
                    <div class="price-amount">RM80</div>
                </div>
                <div class="price-item">
                    <div class="price-duration">2 HOUR</div>
                    <div class="price-amount">RM110</div>
                </div>
            </div>
        </div>

        <div class="price-section">
            <h3 class="price-title">STANDARD <span class="price-time">5pm - 12.30 am <span style="font-size: 0.85rem;">(LAST CALL)</span></span></h3>
            <div class="price-row">
                <div class="price-item">
                    <div class="price-duration">1 HOUR</div>
                    <div class="price-amount">RM70</div>
                </div>
                <div class="price-item">
                    <div class="price-duration">1.5 HOUR</div>
                    <div class="price-amount">RM100</div>
                </div>
                <div class="price-item">
                    <div class="price-duration">2 HOUR</div>
                    <div class="price-amount">RM130</div>
                </div>
            </div>
        </div>
    </div>
</section>

<section id="therapists">
    <div class="section-title-container">
        <h2>Elite Thailand Therapists</h2>
        <div class="decorative-line"></div>
    </div>
    <div class="therapist-grid">
        <div class="therapist-card">
            <div class="therapist-avatar-wrapper">
                <img src="https://i.postimg.cc/qRktTCKc/IMG-20260709-WA0007-edit-6474862515863.jpg" class="therapist-img" style="object-position: center 20%;" alt="No. 1">
            </div>
            <div class="therapist-info">
                <div class="tag">RECOMMENDED</div>
                <div class="therapist-no">No. 1</div>
                <p class="therapist-desc">Professional skill from Thailand.</p>
            </div>
        </div>

        <div class="therapist-card">
            <div class="therapist-avatar-wrapper">
                <img src="https://i.postimg.cc/zfcL78ty/IMG-20260630-WA0012.jpg" class="therapist-img" alt="No. 8">
            </div>
            <div class="therapist-info">
                <div class="tag">EXPERT</div>
                <div class="therapist-no">No. 8</div>
                <p class="therapist-desc">Authentic Thai techniques.</p>
            </div>
        </div>
        
        <div class="therapist-card">
            <div class="therapist-avatar-wrapper">
                <img src="https://i.postimg.cc/HLqYjxvt/IMG-20260630-WA0010.jpg" class="therapist-img" alt="No. 9">
            </div>
            <div class="therapist-info">
                <div class="tag">POPULAR</div>
                <div class="therapist-no">No. 9</div>
                <p class="therapist-desc">Expert in deep tissue relaxation.</p>
            </div>
        </div>
        
        <div class="therapist-card">
            <div class="therapist-avatar-wrapper">
                <img src="https://i.postimg.cc/cCM4pSmd/IMG-20260630-WA0011.jpg" class="therapist-img" style="object-position: center 10%;" alt="No. 65">
            </div>
            <div class="therapist-info">
                <div class="tag">NEW STAR</div>
                <div class="therapist-no">No. 65</div>
                <p class="therapist-desc">Deep state of Zen relaxation.</p>
            </div>
        </div>

        <div class="therapist-card">
            <div class="therapist-avatar-wrapper">
                <img src="https://i.postimg.cc/MH71D81Z/IMG-20260709-WA0006.jpg" class="therapist-img" alt="No. 77">
            </div>
            <div class="therapist-info">
                <div class="tag">VIP</div>
                <div class="therapist-no">No. 77</div>
                <p class="therapist-desc">Professional skill from Thailand.</p>
            </div>
        </div>

        <div class="therapist-card">
            <div class="therapist-avatar-wrapper">
                <img src="https://i.postimg.cc/KzR1jh0s/IMG-20260706-WA0056(1)-edit-6493051225960.jpg" class="therapist-img" alt="No. 88">
            </div>
            <div class="therapist-info">
                <div class="tag">SKILLED</div>
                <div class="therapist-no">No. 88</div>
                <p class="therapist-desc">Specialized in aroma detox.</p>
            </div>
        </div>
    </div>
</section>

<section id="booking">
    <div class="section-title-container">
        <h2>Royal Booking</h2>
        <div class="decorative-line"></div>
    </div>
    <div class="booking-container glass-card">
        <form id="bookingForm">
            <div class="form-group"><label>Guest Name</label><input type="text" id="name" placeholder="Enter Your Name" required></div>
            <div class="form-group"><label>Arrival Time</label>
                <select id="timeSlot" required>
                    <option>11:30 AM</option><option>12:00 PM</option><option>12:30 PM</option>
                    <option>1:00 PM</option><option>1:30 PM</option><option>2:00 PM</option>
                    <option>2:30 PM</option><option>3:00 PM</option><option>3:30 PM</option>
                    <option>4:00 PM</option><option>4:30 PM</option><option>5:00 PM</option>
                    <option>5:30 PM</option><option>6:00 PM</option><option>6:30 PM</option>
                    <option>7:00 PM</option><option>7:30 PM</option><option>8:00 PM</option>
                    <option>8:30 PM</option><option>9:00 PM</option><option>9:30 PM</option>
                    <option>10:00 PM</option><option>10:30 PM</option><option>11:00 PM</option>
                    <option>11:30 PM</option><option>12:00 AM</option><option>12:30 AM</option>
                </select>
            </div>
            <div class="form-group"><label>Select Service & Price</label>
                <select id="duration" required>
                    <optgroup label="Single Massage (Happy Hour: 11:30 AM - 5:00 PM)">
                        <option value="Single (Happy Hour): 1 Hour (RM50)">1 Hour - RM50</option>
                        <option value="Single (Happy Hour): 1.5 Hours (RM80)" selected>1.5 Hours - RM80</option>
                        <option value="Single (Happy Hour): 2 Hours (RM110)">2 Hours - RM110</option>
                    </optgroup>
                    <optgroup label="Single Massage (Standard: 5:00 PM - 12:30 AM)">
                        <option value="Single (Standard): 1 Hour (RM70)">1 Hour - RM70</option>
                        <option value="Single (Standard): 1.5 Hours (RM100)">1.5 Hours - RM100</option>
                        <option value="Single (Standard): 2 Hours (RM130)">2 Hours - RM130</option>
                    </optgroup>
                    <optgroup label="Double 4-Hand Massage (Happy Hour: 11:30 AM - 5:00 PM)">
                        <option value="4-Hand (Happy Hour): 1 Hour (RM100)">1 Hour - RM100</option>
                        <option value="4-Hand (Happy Hour): 1.5 Hours (RM160)">1.5 Hours - RM160</option>
                        <option value="4-Hand (Happy Hour): 2 Hours (RM220)">2 Hours - RM220</option>
                    </optgroup>
                    <optgroup label="Double 4-Hand Massage (Standard: 5:00 PM - 12:30 AM)">
                        <option value="4-Hand (Standard): 1 Hour (RM130)">1 Hour - RM130</option>
                        <option value="4-Hand (Standard): 1.5 Hours (RM190)">1.5 Hours - RM190</option>
                        <option value="4-Hand (Standard): 2 Hours (RM250)">2 Hours - RM250</option>
                    </optgroup>
                </select>
            </div>
            <div class="form-group"><label>Select Therapist</label>
                <select id="staff1">
                    <option>Any Available</option>
                    <option>No. 1</option><option>No. 8</option><option>No. 9</option>
                    <option>No. 65</option><option>No. 77</option><option>No. 88</option>
                </select>
            </div>
            <div class="form-group"><label>Member Status</label>
                <select id="isVip"><option>New Guest</option><option>VIP Member</option><option>Interested in RM350 Promo</option></select>
            </div>
            <button type="submit" class="btn-submit">Confirm Via WhatsApp</button>
        </form>
    </div>
</section>

<section id="location">
    <div class="section-title-container">
        <h2>Visit Us</h2>
        <div class="decorative-line"></div>
    </div>
    <div class="location-box glass-card">
        <p style="font-size: 1.1rem; color: var(--gold-bright); margin: 0 0 15px 0; font-family: 'Playfair Display', serif; letter-spacing: 1px;">5A, JALAN SS 21/1A DAMANSARA UTAMA <br>47400 PETALING JAYA SELANGOR</p>
        <div class="nav-buttons">
            <a href="https://waze.com/ul/hw283b7n1r" target="_blank" class="nav-btn" style="background:var(--waze);"><i class="fab fa-waze"></i> Waze</a>
            <a href="https://maps.app.goo.gl/yZ3VrTsiviQ14kAF7" target="_blank" class="nav-btn" style="background:var(--gmaps);"><i class="fa fa-map-marked-alt"></i> Google Maps</a>
        </div>
        <iframe class="map-iframe" src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3983.824707255146!2d101.61868357599025!3d3.1408892532057763!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x31cc492b6a22f483%3A0xcda6b7d2bf61327!2sDamansara%20Utama%2C%20Petaling%20Jaya%2C%20Selangor!5e0!3m2!1sen!2smy!4v1718818888888!5m2!1sen!2smy" allowfullscreen="" loading="lazy"></iframe>
    </div>
</section>

<div class="floating-container">
    <a onclick="openWechatModal()" class="float-btn" style="background: var(--wechat);"><i class="fab fa-weixin"></i></a>
    <a href="https://t.me/+gP3ywX1UaERjMmI1" target="_blank" class="float-btn" style="background: #0088cc;"><i class="fab fa-telegram"></i></a>
    <a href="https://wa.me/601160981887" target="_blank" class="float-btn" style="background: var(--whatsapp);"><i class="fab fa-whatsapp"></i></a>
</div>

<div id="wechatModal" class="wechat-modal">
    <div class="wechat-modal-content">
        <span class="wechat-close" onclick="closeWechatModal()">×</span>
        <h3 style="margin-top: 0; font-family: 'Playfair Display', serif; font-size: 1.5rem; color: var(--gold);">Add us on WeChat</h3>
        <img src="https://i.postimg.cc/nrgbSw8n/IMG-20260629-WA0028.jpg" style="width: 100%; border-radius: 8px; border: 1px solid var(--gold); box-shadow: 0 0 15px rgba(223, 158, 103, 0.4);">
        <p style="font-size: 0.95rem; margin-top: 15px; color: var(--gold-bright);">Long press to scan QR code</p>
        <p style="font-size: 1.1rem; margin-top: 5px; font-weight: bold; letter-spacing: 2px; color: var(--gold);">ID: massageuptown</p>
    </div>
</div>

<footer>
    © 2026 U-THAI THAI MASSAGE. All Rights Reserved.<br>
    <span style="color: var(--gold); font-style: italic;">Authentic Thai Experience in Petaling Jaya.</span>
</footer>

<script>
    function openWechatModal() { document.getElementById('wechatModal').style.display = 'flex'; }
    function closeWechatModal() { document.getElementById('wechatModal').style.display = 'none'; }
    window.onclick = function(event) { var modal = document.getElementById('wechatModal'); if (event.target == modal) { modal.style.display = 'none'; } }

    document.getElementById('bookingForm').addEventListener('submit', function(e) {
        e.preventDefault();
        const name = document.getElementById('name').value;
        const timeSlot = document.getElementById('timeSlot').value;
        const duration = document.getElementById('duration').value;
        const staff = document.getElementById('staff1').value;
        const isVip = document.getElementById('isVip').value;
        const message = `Hello U-THAI THAI MASSAGE,\n\nI would like to make a booking:\n👤 Name: ${name}\n⏰ Time: ${timeSlot}\n⏳ Service: ${duration}\n💆 Therapist: ${staff}\n👑 Member Status: ${isVip}`;
        window.open(`https://wa.me/601160981887?text=${encodeURIComponent(message)}`, '_blank');
    });
</script>
</body>
</html>
