<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <title>Tạo hình Chibi - Hà Chi</title>
  <style>
    body {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      min-height: 100vh;
      margin: 0;
      background-color: #fdf6f8;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }
    .card {
      background: white;
      padding: 20px 30px;
      border-radius: 20px;
      box-shadow: 0 10px 25px rgba(120, 75, 85, 0.12);
      text-align: center;
      border: 2px solid #f3dce2;
    }
    h2 {
      color: #6d3b47;
      margin: 10px 0 5px;
      font-size: 20px;
    }
    p {
      color: #9e6b78;
      font-size: 13px;
      margin: 0;
    }
  </style>
</head>
<body>

<div class="card">
  <svg width="260" height="360" viewBox="0 0 300 420" xmlns="http://w3.org">
    <defs>
      <style>
        .outline { stroke: #6e3d42; stroke-width: 4.5; stroke-linecap: round; stroke-linejoin: round; }
        .skin { fill: #fff2ee; }
        .hair { fill: #2c2529; }
        .uniform-shirt { fill: #ffffff; }
        .uniform-skirt { fill: #2c3e50; }
        .ribbon { fill: #c0392b; }
      </style>
    </defs>

    <!-- 1. TÓC ĐUÔI NGỰA PHÍA SAU -->
    <path d="M 190 75 Q 255 65 265 145 Q 270 195 245 225 Q 235 190 220 175 Q 210 130 185 105 Z" class="hair outline"/>
    <ellipse cx="195" cy="88" rx="8" ry="12" transform="rotate(-25 195 88)" class="ribbon outline"/>

    <!-- 2. CƠ THỂ & ĐỒNG PHỤC HỌC SINH -->
    <rect x="138" y="198" width="24" height="22" class="skin outline"/>
    <path d="M 118 220 L 82 285 Q 78 292 85 294 L 94 290 L 92 299 Q 96 302 100 296 L 106 285 L 122 248" class="skin outline"/>
    <path d="M 182 220 L 218 285 Q 222 292 215 294 L 206 290 L 208 299 Q 204 302 200 296 L 194 285 L 178 248" class="skin outline"/>
    <path d="M 122 305 L 122 385 Q 122 396 134 396 Q 145 396 145 385 L 145 315" class="skin outline"/>
    <path d="M 155 315 L 155 385 Q 155 396 166 396 Q 178 396 178 385 L 178 305" class="skin outline"/>
    <path d="M 120 380 Q 133 376 147 380 L 147 390 Q 133 398 120 390 Z" fill="#3a3236" class="outline"/>
    <path d="M 153 380 Q 166 376 180 380 L 180 390 Q 166 398 153 390 Z" fill="#3a3236" class="outline"/>

    <!-- Chân váy xếp ly đồng phục -->
    <path d="M 115 275 L 185 275 L 196 322 L 104 322 Z" class="uniform-skirt outline"/>
    <line x1="132" y1="278" x2="128" y2="320" class="outline"/>
    <line x1="150" y1="278" x2="150" y2="320" class="outline"/>
    <line x1="168" y1="278" x2="172" y2="320" class="outline"/>

    <!-- Áo sơ mi trắng đồng phục -->
    <path d="M 118 216 L 182 216 L 186 278 L 114 278 Z" class="uniform-shirt outline"/>
    <path d="M 118 216 L 96 248 L 112 256 L 122 236" class="uniform-shirt outline"/>
    <path d="M 182 216 L 204 248 L 188 256 L 178 236" class="uniform-shirt outline"/>
    <polygon points="134,216 150,234 142,242 126,222" class="uniform-shirt outline"/>
    <polygon points="166,216 150,234 158,242 174,222" class="uniform-shirt outline"/>
    <polygon points="150,232 138,226 140,242" class="ribbon outline"/>
    <polygon points="150,232 162,226 160,242" class="ribbon outline"/>
    <circle cx="150" cy="233" r="4" class="ribbon outline"/>

    <!-- 3. ĐẦU & KHUÔN MẶT -->
    <circle cx="76" cy="148" r="14" class="skin outline"/>
    <circle cx="224" cy="148" r="14" class="skin outline"/>
    <path d="M 78 125 C 78 65, 222 65, 222 125 C 225 182, 195 206, 150 206 C 105 206, 75 182, 78 125 Z" class="skin outline"/>

    <!-- Má hồng nhẹ -->
    <ellipse cx="102" cy="172" rx="12" ry="6" fill="#f7b7be" opacity="0.7"/>
    <ellipse cx="198" cy="172" rx="12" ry="6" fill="#f7b7be" opacity="0.7"/>

    <!-- Mắt to đặc trưng -->
    <rect x="103" y="134" width="26" height="34" rx="11" fill="#ffffff" stroke="#6e3d42" stroke-width="4"/>
    <rect x="107" y="140" width="18" height="24" rx="8" fill="#4a2c31"/>
    <circle cx="112" cy="146" r="4" fill="#ffffff"/>
    <path d="M 98 124 Q 116 114 132 124" fill="none" stroke="#6e3d42" stroke-width="5" stroke-linecap="round"/>

    <rect x="171" y="134" width="26" height="34" rx="11" fill="#ffffff" stroke="#6e3d42" stroke-width="4"/>
    <rect x="175" y="140" width="18" height="24" rx="8" fill="#4a2c31"/>
    <circle cx="180" cy="146" r="4" fill="#ffffff"/>
    <path d="M 168 124 Q 184 114 202 124" fill="none" stroke="#6e3d42" stroke-width="5" stroke-linecap="round"/>

    <!-- Miệng cười nhỏ xinh -->
    <path d="M 145 182 Q 150 187 155 182" fill="none" stroke="#6e3d42" stroke-width="3" stroke-linecap="round"/>

    <!-- 4. TÓC MÁI NGỐ & TÓC MAI -->
    <path d="M 76 135 C 72 62, 228 62, 224 135 C 216 118, 210 108, 206 126 L 192 126 L 186 112 L 180 126 L 162 126 L 156 110 L 150 126 L 130 126 L 124 112 L 118 126 L 96 126 C 92 108, 84 118, 76 135 Z" class="hair outline"/>
    <path d="M 77 128 Q 74 162 86 184 Q 90 165 86 135 Z" class="hair outline"/>
    <path d="M 223 128 Q 226 162 214 184 Q 210 165 214 135 Z" class="hair outline"/>

    <!-- 5. MIẾNG DÁN TÓC MÀU ĐEN -->
    <rect x="176" y="96" width="28" height="12" rx="4" transform="rotate(12 176 96)" fill="#18181b" stroke="#4a4a52" stroke-width="1.5"/>

    <!-- 6. KÍNH GỌNG TRONG SUỐT -->
    <g opacity="0.85">
      <rect x="94" y="130" width="44" height="40" rx="10" fill="#e8f6ff" fill-opacity="0.35" stroke="#a8c0d0" stroke-width="3.5"/>
      <rect x="162" y="130" width="44" height="40" rx="10" fill="#e8f6ff" fill-opacity="0.35" stroke="#a8c0d0" stroke-width="3.5"/>
      <path d="M 138 145 Q 150 141 162 145" fill="none" stroke="#a8c0d0" stroke-width="3.5"/>
      <line x1="78" y1="144" x2="94" y2="144" stroke="#a8c0d0" stroke-width="3"/>
      <line x1="206" y1="144" x2="222" y2="144" stroke="#a8c0d0" stroke-width="3"/>
      <line x1="102" y1="138" x2="112" y2="152" stroke="#ffffff" stroke-width="2.5" stroke-linecap="round"/>
      <line x1="170" y1="138" x2="180" y2="152" stroke="#ffffff" stroke-width="2.5" stroke-linecap="round"/>
    </g>
  </svg>

  <h2>Hà Chi</h2>
  <p>Tóc đuôi ngựa • Mái ngố • Miếng dán tóc đen • Kính trong suốt</p>
</div>

</body>
</html>
