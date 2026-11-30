# Rahen-store
<!DOCTYPE html>
<html lang="ckb" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>کۆگای ڕاهێن بازرگانی گشتی</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Kufi+Arabic:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    * {
      font-family: 'Noto Kufi Arabic', sans-serif;
      box-sizing: border-box;
    }
    body {
      background-color: #f8fafc;
      color: #0f172a;
      padding-bottom: 90px;
    }
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>
<body class="antialiased selection:bg-emerald-600 selection:text-white">

  <!-- سەرپەڕە (Header) -->
  <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200 shadow-sm">
    <div class="max-w-7xl mx-auto px-4 py-3 flex items-center justify-between gap-3">
      <div class="flex items-center gap-3">
        <div class="w-11 h-11 rounded-2xl bg-gradient-to-br from-emerald-600 to-teal-700 text-white flex items-center justify-center font-extrabold text-xl shadow-md">
          ڕ
        </div>
        <div>
          <h1 class="text-base sm:text-xl font-extrabold text-slate-900 leading-tight">کۆگای ڕاهێن بازرگانی گشتی</h1>
          <p class="text-xs text-slate-500 font-medium">فرۆشتنی تاک و کۆ • خێرا و متمانەپێکراو</p>
        </div>
      </div>

      <div class="flex items-center gap-2">
        <button onclick="openAdminModal()" class="px-3 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs sm:text-sm font-bold transition flex items-center gap-1.5 border border-slate-200">
          <svg class="w-4 h-4 text-slate-600" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"/></svg>
          <span>بەشی ئادمین</span>
        </button>

        <button onclick="openCartModal()" class="relative px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs sm:text-sm font-bold shadow-sm transition flex items-center gap-2">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"/></svg>
          <span class="hidden sm:inline">سەبەتە</span>
          <span id="header-cart-badge" class="bg-white text-emerald-700 text-xs font-extrabold px-2 py-0.5 rounded-full">0</span>
        </button>
      </div>
    </div>
  </header>

  <!-- بەشی سەرەکی گەڕان و ناساندن -->
  <section class="bg-gradient-to-l from-slate-900 via-slate-800 to-emerald-950 text-white py-6 px-4">
    <div class="max-w-7xl mx-auto flex flex-col md:flex-row md:items-center md:justify-between gap-4">
      <div>
        <span class="inline-block px-3 py-1 rounded-full bg-emerald-500/20 text-emerald-300 text-xs font-bold mb-2 border border-emerald-400/30">
          بێ پێویستی بە دروستکردنی ئەکاونت داواکاری بنێرە
        </span>
        <h2 class="text-xl sm:text-2xl font-extrabold">هەموو پێداویستییەکانی مارکێت و ماڵان بە نرخی کۆگا</h2>
        <p class="text-slate-300 text-xs sm:text-sm mt-1">کاڵاکان هەڵبژێرە بە دانە، پارچە یان کارتۆن و ڕاستەوخۆ بە واتساپ بینێرە بۆ کۆگا</p>
      </div>

      <div class="w-full md:w-96">
        <div class="relative">
          <input type="text" id="search-input" oninput="renderProducts()" placeholder="گەڕان بۆ ناوی کاڵا، شەریکە یان جۆر..." class="w-full pl-4 pr-11 py-3 rounded-2xl bg-white text-slate-900 placeholder-slate-400 text-sm font-medium focus:outline-none focus:ring-2 focus:ring-emerald-400 shadow-lg" />
          <svg class="w-5 h-5 text-slate-400 absolute right-3.5 top-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"/></svg>
        </div>
      </div>
    </div>
  </section>

  <!-- بەشی شەریکەکان (Brands / Companies) -->
  <section class="max-w-7xl mx-auto px-4 pt-6">
    <div class="flex items-center justify-between mb-3">
      <h3 class="text-sm sm:text-base font-extrabold text-slate-800 flex items-center gap-2">
        <span class="w-2 h-5 bg-emerald-600 rounded-full"></span>
        شەریکە و براندەکان
      </h3>
      <button onclick="resetFilters()" class="text-xs font-bold text-emerald-700 hover:underline">پیشاندانی هەمووی</button>
    </div>
    <div id="companies-container" class="flex gap-2.5 overflow-x-auto no-scrollbar pb-2">
      <!-- لە ڕێگەی JS پڕدەکرێتەوە -->
    </div>
  </section>

  <!-- بەشی جۆری ئایتمەکان (Categories) -->
  <section class="max-w-7xl mx-auto px-4 pt-4 pb-2">
    <div class="flex items-center justify-between mb-3">
      <h3 class="text-sm sm:text-base font-extrabold text-slate-800 flex items-center gap-2">
        <span class="w-2 h-5 bg-amber-500 rounded-full"></span>
        بەش و جۆری ئایتمەکان
      </h3>
    </div>
    <div id="categories-container" class="flex gap-2 overflow-x-auto no-scrollbar pb-2">
      <!-- لە ڕێگەی JS پڕدەکرێتەوە -->
    </div>
  </section>

  <!-- لیستی کاڵاکان (Products Grid) -->
  <main class="max-w-7xl mx-auto px-4 pt-4">
    <div class="flex items-center justify-between mb-4">
      <p id="results-count" class="text-xs sm:text-sm font-bold text-slate-600">کۆی کاڵاکان: 0</p>
    </div>

    <div id="products-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-4">
      <!-- لە ڕێگەی JS پڕدەکرێتەوە -->
    </div>
  </main>

  <!-- دوگمەی جێگیری خوارەوەی شاشە بۆ ناردنی داواکاری -->
  <div id="bottom-order-bar" class="fixed bottom-0 inset-x-0 z-30 bg-white border-t border-slate-200 shadow-[0_-6px_20px_rgba(0,0,0,0.08)] px-4 py-3 transition-transform duration-300">
    <div class="max-w-7xl mx-auto flex items-center justify-between gap-3">
      <div class="flex items-center gap-3">
        <div class="bg-emerald-100 text-emerald-800 font-extrabold px-3 py-1.5 rounded-xl text-xs sm:text-sm">
          <span id="bottom-bar-count">0</span> کاڵا
        </div>
        <div>
          <p class="text-[11px] text-slate-500 font-semibold">کۆی گشتی داواکاری</p>
          <p id="bottom-bar-total" class="text-sm sm:text-base font-extrabold text-slate-900">0 دینار</p>
        </div>
      </div>

      <button onclick="openCartModal()" class="flex-1 sm:flex-initial sm:min-w-[240px] bg-emerald-600 hover:bg-emerald-700 active:scale-[0.99] text-white font-extrabold text-sm sm:text-base py-3 px-6 rounded-2xl shadow-lg shadow-emerald-600/30 transition flex items-center justify-center gap-2">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M12 19l9 2-9-18-9 18 9-2zm0 0v-8"/></svg>
        <span>ناردنی داواکاری</span>
      </button>
    </div>
  </div>

  <!-- پەنجەرەی سەبەتە و ناردنی داواکاری بۆ واتساپ -->
  <div id="cart-modal" class="fixed inset-0 z-50 hidden bg-slate-900/60 backdrop-blur-sm flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div class="bg-white w-full max-w-lg rounded-t-3xl sm:rounded-3xl shadow-2xl flex flex-col max-h-[92vh] overflow-hidden">
      <!-- سەرپەڕەی مۆداڵ -->
      <div class="px-5 py-4 border-b border-slate-200 flex items-center justify-between bg-slate-50">
        <div>
          <h3 class="text-lg font-extrabold text-slate-900">سەبەتەی داواکارییەکان</h3>
          <p class="text-xs text-slate-500">ناو و ناونیشان بنووسە و ڕاستەوخۆ بینێرە بۆ کۆگا</p>
        </div>
        <button onclick="closeCartModal()" class="w-9 h-9 rounded-full bg-slate-200 hover:bg-slate-300 text-slate-700 flex items-center justify-center font-bold">✕</button>
      </div>

      <!-- ناوەڕۆکی سەبەتە -->
      <div class="p-5 overflow-y-auto flex-1 space-y-5">
        <div id="cart-items-list" class="space-y-3">
          <!-- کاڵا هەڵبژێردراوەکان -->
        </div>

        <!-- فۆڕمی ناو و ناونیشانی کڕیار (بێ ژمارەی مۆبایل) -->
        <div id="customer-form-section" class="bg-slate-50 p-4 rounded-2xl border border-slate-200 space-y-3">
          <h4 class="text-sm font-extrabold text-slate-800">زانیاری گەیاندن</h4>
          
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">ناوی کڕیار یان ناوی مارکێت *</label>
            <input type="text" id="customer-name" oninput="updateWhatsAppLink()" placeholder="نموونە: مارکێتی هەڵۆ / ئازاد" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:border-emerald-600 bg-white" />
          </div>

          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">ناونیشانی تەواو *</label>
            <textarea id="customer-address" rows="2" oninput="updateWhatsAppLink()" placeholder="شار، گەڕەک، نزیک شوێنێکی دیار..." class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:border-emerald-600 bg-white"></textarea>
          </div>

          <div class="flex items-center justify-between gap-2 pt-1">
            <button type="button" onclick="getGPSLocation()" id="gps-btn" class="text-xs font-bold px-3 py-2 rounded-xl bg-blue-50 text-blue-700 border border-blue-200 hover:bg-blue-100 transition flex items-center gap-1.5">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/></svg>
              <span>ناردنی شوێن لەسەر نەخشە (GPS)</span>
            </button>
            <span id="gps-status" class="text-[11px] font-bold text-emerald-700"></span>
          </div>

          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">تێبینی زیادە (ئارەزوومەندانە)</label>
            <input type="text" id="customer-note" oninput="updateWhatsAppLink()" placeholder="هەر تێبینییەکت هەیە لێرە بینووسە..." class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm focus:outline-none focus:border-emerald-600 bg-white" />
          </div>
        </div>
      </div>

      <!-- خوارەوەی سەبەتە: دوگمەی جێگیری ناردنی داواکاری -->
      <div class="p-4 border-t border-slate-200 bg-white space-y-2.5">
        <div class="flex items-center justify-between text-sm font-extrabold">
          <span class="text-slate-600">کۆی گشتی پارە:</span>
          <span id="modal-cart-total" class="text-lg text-emerald-700">0 دینار</span>
        </div>

        <a id="whatsapp-send-link" href="#" target="_blank" rel="noopener noreferrer" onclick="return handleSendOrder(event)" class="w-full py-3.5 px-5 rounded-2xl bg-emerald-600 hover:bg-emerald-700 text-white font-extrabold text-base shadow-lg shadow-emerald-600/30 flex items-center justify-center gap-2 transition">
          <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24"><path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.582 2.128 2.182-.573c.978.58 1.911.928 3.145.929 3.178 0 5.767-2.587 5.768-5.766.001-3.187-2.575-5.77-5.764-5.771zm3.392 8.244c-.144.405-.837.774-1.17.824-.299.045-.677.063-1.092-.069-.252-.08-.575-.187-.988-.365-1.739-.751-2.874-2.502-2.961-2.617-.087-.116-.708-.94-.708-1.793s.448-1.273.607-1.446c.159-.173.346-.217.462-.217l.332.006c.106.005.249-.04.39.298.144.347.491 1.2.534 1.287.043.087.072.188.014.304-.058.116-.087.188-.173.289l-.26.304c-.087.086-.177.18-.076.354.101.174.449.741.964 1.201.662.591 1.221.774 1.394.86s.274.072.376-.043c.101-.116.433-.506.549-.68.116-.173.231-.145.39-.087s1.011.477 1.184.564.289.13.332.202c.045.072.045.419-.1.824z"/></svg>
          <span>ناردنی داواکاری</span>
        </a>

        <button type="button" onclick="copyOrderText()" class="w-full py-2 px-4 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-xs transition">
          کۆپیکردنی دەقی وەسڵەکە (بۆ دڵنیایی)
        </button>
      </div>
    </div>
  </div>

  <!-- پەنجەرەی بەشی ئادمین -->
  <div id="admin-modal" class="fixed inset-0 z-50 hidden bg-slate-900/70 backdrop-blur-sm flex items-center justify-center p-3 sm:p-4">
    <div class="bg-white w-full max-w-3xl rounded-3xl shadow-2xl flex flex-col max-h-[92vh] overflow-hidden">
      <div class="px-5 py-4 border-b border-slate-200 flex items-center justify-between bg-slate-900 text-white">
        <div>
          <h3 class="text-base sm:text-lg font-extrabold">پانێڵی بەڕێوەبردنی کۆگای ڕاهێن (ئادمین)</h3>
          <p class="text-xs text-slate-300">زیادکردنی کاڵا، وێنە لە گەلەری و هەژمارکردنی ئۆتۆماتیکی نرخەکان</p>
        </div>
        <button onclick="closeAdminModal()" class="w-9 h-9 rounded-full bg-white/10 hover:bg-white/20 text-white flex items-center justify-center font-bold">✕</button>
      </div>

      <!-- چوونەژوورەوەی ئادمین -->
      <div id="admin-login-view" class="p-6 sm:p-8 space-y-4 max-w-md mx-auto w-full">
        <div class="text-center space-y-1">
          <div class="w-14 h-14 rounded-2xl bg-amber-100 text-amber-700 mx-auto flex items-center justify-center text-2xl font-extrabold">🔒</div>
          <h4 class="text-lg font-extrabold text-slate-900">چوونەژوورەوەی ئادمین</h4>
          <p class="text-xs text-slate-500">تەنها بەڕێوەبەری کۆگا دەتوانێت دەستکاری نرخ و کاڵاکان بکات</p>
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1">وشەی نهێنی (Password)</label>
          <input type="password" id="admin-password-input" onkeydown="if(event.key==='Enter') loginAdmin()" placeholder="وشەی نهێنی بنووسە..." class="w-full px-4 py-3 rounded-xl border border-slate-300 text-sm focus:outline-none focus:border-emerald-600" />
          <p class="text-[11px] text-slate-400 mt-1">وشەی نهێنی بنەڕەتی: <span class="font-bold text-slate-600">rahen2026</span></p>
        </div>
        <button onclick="loginAdmin()" class="w-full py-3 rounded-xl bg-slate-900 hover:bg-slate-800 text-white font-extrabold text-sm transition">چوونەژوورەوە</button>
      </div>

      <!-- ناوەڕۆکی پانێڵی ئادمین دوای چوونەژوورەوە -->
      <div id="admin-dashboard-view" class="hidden flex-1 overflow-y-auto p-4 sm:p-6 space-y-6">
        
        <!-- فۆڕمی زیادکردن / دەستکاریکردنی کاڵا -->
        <div class="bg-slate-50 p-4 sm:p-5 rounded-2xl border border-slate-200 space-y-4">
          <div class="flex items-center justify-between">
            <h4 id="admin-form-title" class="text-base font-extrabold text-slate-900">زیادکردنی ئایتمی نوێ</h4>
            <button type="button" id="cancel-edit-btn" onclick="resetAdminForm()" class="hidden text-xs font-bold text-rose-600 hover:underline">هەڵوەشاندنەوەی دەستکاری</button>
          </div>

          <input type="hidden" id="edit-product-id" value="" />

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">ناوی ئایتم *</label>
              <input type="text" id="prod-name" placeholder="نموونە: قاپی شوشەی تورکی گەورە" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm bg-white" />
            </div>

            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">شەریکە / براند *</label>
              <input type="text" id="prod-company" list="company-suggestions" placeholder="نموونە: فیزۆن، فود باک، تورکی..." class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm bg-white" />
              <datalist id="company-suggestions">
                <option value="شەریکەی فیزۆن">
                <option value="شەریکەی فود باک">
                <option value="بەرهەمی تورکی">
                <option value="بەرهەمی ئێرانی">
              </datalist>
            </div>

            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">بەش / جۆری ئایتم *</label>
              <input type="text" id="prod-category" list="category-suggestions" placeholder="نموونە: قاپی تورکی، قاپی ئێرانی، پەرداخ..." class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm bg-white" />
              <datalist id="category-suggestions">
                <option value="قاپی تورکی">
                <option value="قاپی ئێرانی">
                <option value="پەرداخ">
                <option value="پێداویستی چێشتخانە">
                <option value="مەوادی پاککەرەوە">
              </datalist>
            </div>

            <!-- هەڵبژاردنی وێنە لە گەلەری -->
            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">وێنەی ئایتم (لە گەلەری مۆبایل هەڵبژێرە)</label>
              <label class="flex items-center justify-center gap-2 w-full px-3.5 py-2.5 rounded-xl border-2 border-dashed border-emerald-400 bg-emerald-50 hover:bg-emerald-100 text-emerald-800 text-xs font-extrabold cursor-pointer transition">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z"/></svg>
                <span>هەڵبژاردنی وێنە لە گەلەری</span>
                <input type="file" id="prod-image-file" accept="image/*" onchange="handleGalleryImageUpload(event)" class="hidden" />
              </label>
            </div>
          </div>

          <!-- پێشبینینی وێنەی هەڵبژێردراو -->
          <div id="image-preview-wrapper" class="hidden flex items-center gap-3 bg-white p-2.5 rounded-xl border border-slate-200">
            <img id="prod-image-preview" src="" alt="پێشبینین" class="w-16 h-16 rounded-lg object-cover border border-slate-200" />
            <div class="flex-1">
              <p class="text-xs font-bold text-emerald-700">وێنەکە ئامادەیە</p>
              <p class="text-[11px] text-slate-500">قەبارەی وێنەکە بە شێوەی ئۆتۆماتیکی گونجێنراوە</p>
            </div>
            <button type="button" onclick="clearSelectedImage()" class="text-xs font-bold text-rose-600 px-2.5 py-1 rounded-lg bg-rose-50 hover:bg-rose-100">سڕینەوە</button>
          </div>

          <!-- بەشی نرخەکان و هەژمارکردنی ئۆتۆماتیکی -->
          <div class="bg-white p-3.5 rounded-xl border border-emerald-200 space-y-3">
            <div class="flex items-center justify-between">
              <span class="text-xs font-extrabold text-emerald-800">نرخەکان (بە نووسینی نرخی کارتۆن، نرخی دانە و پارچە خۆی هەژمار دەبێت)</span>
            </div>

            <div class="grid grid-cols-2 sm:grid-cols-5 gap-2.5">
              <div>
                <label class="block text-[11px] font-bold text-slate-700 mb-1">نرخی کارتۆن (دینار) *</label>
                <input type="number" id="prod-price-carton" oninput="autoCalculatePrices()" placeholder="نموونە: 24000" class="w-full px-3 py-2 rounded-xl border-2 border-emerald-500 text-sm font-bold bg-emerald-50/40" />
              </div>

              <div>
                <label class="block text-[11px] font-bold text-slate-700 mb-1">ژمارە لە کارتۆندا</label>
                <input type="number" id="prod-qty-carton" value="24" oninput="autoCalculatePrices()" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm font-bold" />
              </div>

              <div>
                <label class="block text-[11px] font-bold text-slate-700 mb-1">ژمارە لە پارچەدا</label>
                <input type="number" id="prod-qty-piece" value="6" oninput="autoCalculatePrices()" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm font-bold" />
              </div>

              <div>
                <label class="block text-[11px] font-bold text-slate-700 mb-1">نرخی پارچە (ئۆتۆماتیکی)</label>
                <input type="number" id="prod-price-piece" placeholder="0" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm font-bold bg-slate-50" />
              </div>

              <div>
                <label class="block text-[11px] font-bold text-slate-700 mb-1">نرخی دانە (ئۆتۆماتیکی)</label>
                <input type="number" id="prod-price-unit" placeholder="0" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm font-bold bg-slate-50" />
              </div>
            </div>
          </div>

          <button type="button" onclick="saveProduct()" class="w-full py-3 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-extrabold text-sm shadow-md transition">
            پاشەکەوتکردنی ئایتم لە کۆگا
          </button>
        </div>

        <!-- لیستی ئایتمە تۆمارکراوەکان لە ئادمین -->
        <div>
          <div class="flex items-center justify-between mb-3">
            <h4 class="text-sm font-extrabold text-slate-800">ئایتمە بەردەستەکانی ناو کۆگا</h4>
            <button onclick="resetToDefaultData()" class="text-[11px] font-bold text-slate-500 hover:text-rose-600 underline">گەڕاندنەوەی داتا بنەڕەتییەکان</button>
          </div>
          <div id="admin-products-list" class="space-y-2.5">
            <!-- لە ڕێگەی JS پڕدەکرێتەوە -->
          </div>
        </div>

      </div>
    </div>
  </div>

  <!-- نامەی ئاگادارکردنەوە (Toast) -->
  <div id="toast" class="fixed top-20 left-1/2 -translate-x-1/2 z-50 hidden bg-slate-900 text-white text-xs sm:text-sm font-bold px-5 py-3 rounded-2xl shadow-xl border border-slate-700"></div>

  <script>
    const WHATSAPP_NUMBER = "9647700281789";
    const ADMIN_PASS = "rahen2026";
    const STORAGE_KEY = "rahen_store_products_v2";

    // داتای نموونەیی سەرەتایی
    const defaultProducts = [
      {
        id: 1,
        name: "قاپی شوشەی تورکی نەخشدار - قەبارە گەورە",
        company: "بەرهەمی تورکی",
        category: "قاپی تورکی",
        priceUnit: 1500,
        pricePiece: 9000,
        priceCarton: 36000,
        qtyPerPiece: 6,
        qtyPerCarton: 24,
        image: "https://images.unsplash.com/photo-1610701596007-11502861dcfa?auto=format&fit=crop&w=600&q=80"
      },
      {
        id: 2,
        name: "پەرداخی چای تورکی کلاسیک (سێتی ٦ دانەیی)",
        company: "بەرهەمی تورکی",
        category: "پەرداخ",
        priceUnit: 750,
        pricePiece: 4500,
        priceCarton: 36000,
        qtyPerPiece: 6,
        qtyPerCarton: 48,
        image: "https://images.unsplash.com/photo-1514432324607-a09d9b4aefdd?auto=format&fit=crop&w=600&q=80"
      },
      {
        id: 3,
        name: "قاپی چینی ئێرانی سپی پلە یەک",
        company: "بەرهەمی ئێرانی",
        category: "قاپی ئێرانی",
        priceUnit: 1250,
        pricePiece: 7500,
        priceCarton: 30000,
        qtyPerPiece: 6,
        qtyPerCarton: 24,
        image: "https://images.unsplash.com/photo-1577937927133-66ef06acdf18?auto=format&fit=crop&w=600&q=80"
      },
      {
        id: 4,
        name: "زاهیی قاپشۆڕی فیزۆن ١ لیتر - بۆنی لیمۆ",
        company: "شەریکەی فیزۆن",
        category: "مەوادی پاککەرەوە",
        priceUnit: 1500,
        pricePiece: 9000,
        priceCarton: 18000,
        qtyPerPiece: 6,
        qtyPerCarton: 12,
        image: "https://images.unsplash.com/photo-1585421514284-efb74c2b69ba?auto=format&fit=crop&w=600&q=80"
      },
      {
        id: 5,
        name: "دەفری سەفەری ئەلەمنیۆم فود باک - قەبارە مامناوەند",
        company: "شەریکەی فود باک",
        category: "پێداویستی چێشتخانە",
        priceUnit: 250,
        pricePiece: 6000,
        priceCarton: 48000,
        qtyPerPiece: 25,
        qtyPerCarton: 200,
        image: "https://images.unsplash.com/photo-1607349913338-fca6f7fc42d0?auto=format&fit=crop&w=600&q=80"
      },
      {
        id: 6,
        name: "پەرداخی ئاو و شەربەتی ئێرانی شووشە",
        company: "بەرهەمی ئێرانی",
        category: "پەرداخ",
        priceUnit: 1000,
        pricePiece: 6000,
        priceCarton: 24000,
        qtyPerPiece: 6,
        qtyPerCarton: 24,
        image: "https://images.unsplash.com/photo-1544145945-f90425340c7e?auto=format&fit=crop&w=600&q=80"
      }
    ];

    let products = JSON.parse(localStorage.getItem(STORAGE_KEY)) || defaultProducts;
    let selectedCompany = "هەمووی";
    let selectedCategory = "هەمووی";
    let productModes = {}; // هەڵگرتنی دۆخی هەر کاڵایەک: 'unit' | 'piece' | 'carton'
    let cart = [];
    let currentUploadedImageBase64 = "";
    let customerGPSLink = "";

    function formatIQD(num) {
      return Number(num || 0).toLocaleString('en-US') + " دینار";
    }

    function showToast(msg) {
      const toast = document.getElementById("toast");
      toast.textContent = msg;
      toast.classList.remove("hidden");
      setTimeout(() => toast.classList.add("hidden"), 3000);
    }

    // فلتەرەکانی شەریکە و بەشەکان
    function renderFilters() {
      const companies = ["هەمووی", ...new Set(products.map(p => p.company))];
      const categories = ["هەمووی", ...new Set(products.map(p => p.category))];

      const compContainer = document.getElementById("companies-container");
      compContainer.innerHTML = companies.map(comp => {
        const active = selectedCompany === comp;
        return `
          <button onclick="selectCompany('${comp}')" class="shrink-0 px-4 py-2.5 rounded-2xl text-xs sm:text-sm font-extrabold transition border ${
            active
              ? "bg-emerald-600 text-white border-emerald-600 shadow-md shadow-emerald-600/20"
              : "bg-white text-slate-700 border-slate-200 hover:border-emerald-400"
          }">
            ${comp}
          </button>
        `;
      }).join("");

      const catContainer = document.getElementById("categories-container");
      catContainer.innerHTML = categories.map(cat => {
        const active = selectedCategory === cat;
        return `
          <button onclick="selectCategory('${cat}')" class="shrink-0 px-4 py-2 rounded-xl text-xs sm:text-sm font-bold transition border ${
            active
              ? "bg-slate-900 text-white border-slate-900 shadow-sm"
              : "bg-white text-slate-600 border-slate-200 hover:bg-slate-100"
          }">
            ${cat}
          </button>
        `;
      }).join("");
    }

    function selectCompany(comp) {
      selectedCompany = comp;
      renderFilters();
      renderProducts();
    }

    function selectCategory(cat) {
      selectedCategory = cat;
      renderFilters();
      renderProducts();
    }

    function resetFilters() {
      selectedCompany = "هەمووی";
      selectedCategory = "هەمووی";
      document.getElementById("search-input").value = "";
      renderFilters();
      renderProducts();
    }

    // گۆڕینی دۆخی فرۆشتن بە یەک دوگمە: دانە -> پارچە -> کارتۆن
    function cycleProductMode(productId) {
      const current = productModes[productId] || "carton";
      const next = current === "unit" ? "piece" : current === "piece" ? "carton" : "unit";
      productModes[productId] = next;
      renderProducts();
    }

    function getModeInfo(product, mode) {
      if (mode === "unit") {
        return {
          label: "دانە",
          price: product.priceUnit,
          badgeClass: "bg-sky-100 text-sky-800 border-sky-300",
          subText: "فرۆشتن بە تاک (١ دانە)"
        };
      }
      if (mode === "piece") {
        return {
          label: "پارچە",
          price: product.pricePiece,
          badgeClass: "bg-amber-100 text-amber-800 border-amber-300",
          subText: `پارچەیەک (${product.qtyPerPiece || 6} دانە)`
        };
      }
      return {
        label: "کارتۆن",
        price: product.priceCarton,
        badgeClass: "bg-emerald-100 text-emerald-800 border-emerald-300",
        subText: `کارتۆنێک (${product.qtyPerCarton || 24} دانە)`
      };
    }

    // پیشاندانی کاڵاکان
    function renderProducts() {
      const query = document.getElementById("search-input").value.trim().toLowerCase();
      const filtered = products.filter(p => {
        const matchComp = selectedCompany === "هەمووی" || p.company === selectedCompany;
        const matchCat = selectedCategory === "هەمووی" || p.category === selectedCategory;
        const matchSearch =
          !query ||
          p.name.toLowerCase().includes(query) ||
          p.company.toLowerCase().includes(query) ||
          p.category.toLowerCase().includes(query);
        return matchComp && matchCat && matchSearch;
      });

      document.getElementById("results-count").textContent = `کۆی کاڵاکان: ${filtered.length}`;
      const grid = document.getElementById("products-grid");

      if (filtered.length === 0) {
        grid.innerHTML = `
          <div class="col-span-full bg-white rounded-3xl p-10 text-center border border-slate-200">
            <p class="text-base font-extrabold text-slate-700">هیچ کاڵایەک نەدۆزرایەوە</p>
            <p class="text-xs text-slate-500 mt-1">تکایە وشەیەکی تر بنووسە یان فلتەرەکان بگۆڕە</p>
          </div>
        `;
        return;
      }

      grid.innerHTML = filtered.map(product => {
        if (!productModes[product.id]) productModes[product.id] = "carton";
        const mode = productModes[product.id];
        const modeInfo = getModeInfo(product, mode);
        const fallbackImg = "https://images.unsplash.com/photo-1586528116311-ad8dd3c8310d?auto=format&fit=crop&w=600&q=80";

        return `
          <div class="bg-white rounded-3xl border border-slate-200 shadow-sm hover:shadow-md transition overflow-hidden flex flex-col">
            <div class="relative h-48 bg-slate-100 overflow-hidden">
              <img src="${product.image || fallbackImg}" alt="${product.name}" onerror="this.src='${fallbackImg}'" class="w-full h-full object-cover" />
              <div class="absolute top-2.5 right-2.5 flex flex-wrap gap-1.5">
                <span class="px-2.5 py-1 rounded-lg bg-slate-900/85 text-white text-[11px] font-bold backdrop-blur-sm">${product.company}</span>
                <span class="px-2.5 py-1 rounded-lg bg-white/90 text-slate-800 text-[11px] font-bold shadow-sm">${product.category}</span>
              </div>
            </div>

            <div class="p-4 flex-1 flex flex-col justify-between space-y-3">
              <div>
                <h3 class="text-sm sm:text-base font-extrabold text-slate-900 leading-snug">${product.name}</h3>
                <p class="text-[11px] text-slate-500 font-semibold mt-1">${modeInfo.subText}</p>
              </div>

              <div class="space-y-2.5 pt-2 border-t border-slate-100">
                <!-- یەک دوگمەی گۆڕین: دانە -> پارچە -> کارتۆن -->
                <button type="button" onclick="cycleProductMode(${product.id})" class="w-full py-2 px-3 rounded-xl border-2 ${modeInfo.badgeClass} flex items-center justify-between transition active:scale-[0.98]">
                  <span class="text-xs font-extrabold">شێواز: ${modeInfo.label}</span>
                  <span class="text-[11px] font-bold underline flex items-center gap-1">
                    گۆڕین ↻
                  </span>
                </button>

                <!-- نرخە لاوەکییەکان بۆ بەرچاوڕوونی -->
                <div class="flex items-center justify-between text-[11px] text-slate-500 px-1">
                  <span>دانە: ${Number(product.priceUnit).toLocaleString()}</span>
                  <span>پارچە: ${Number(product.pricePiece).toLocaleString()}</span>
                  <span>کارتۆن: ${Number(product.priceCarton).toLocaleString()}</span>
                </div>

                <!-- نرخی هەڵبژێردراو و دوگمەی زیادکردن -->
                <div class="flex items-center justify-between gap-2 pt-1">
                  <div>
                    <span class="block text-[10px] text-slate-400 font-bold">نرخی ${modeInfo.label}</span>
                    <span class="text-base font-extrabold text-emerald-700">${formatIQD(modeInfo.price)}</span>
                  </div>

                  <button type="button" onclick="addToCart(${product.id})" class="px-4 py-2.5 rounded-xl bg-slate-900 hover:bg-emerald-600 text-white text-xs font-extrabold transition flex items-center gap-1.5 shadow-sm">
                    <span>+ زیادکردن</span>
                  </button>
                </div>
              </div>
            </div>
          </div>
        `;
      }).join("");
    }

    // زیادکردن بۆ سەبەتە
    function addToCart(productId) {
      const product = products.find(p => p.id === productId);
      if (!product) return;

      const mode = productModes[productId] || "carton";
      const modeInfo = getModeInfo(product, mode);

      const existingIndex = cart.findIndex(item => item.productId === productId && item.mode === mode);
      if (existingIndex > -1) {
        cart[existingIndex].quantity += 1;
      } else {
        cart.push({
          productId: product.id,
          name: product.name,
          company: product.company,
          mode: mode,
          modeLabel: modeInfo.label,
          unitPrice: modeInfo.price,
          quantity: 1
        });
      }

      updateCartUI();
      showToast(`«${product.name}» بە (${modeInfo.label}) زیادکرا`);
    }

    function updateCartQuantity(index, delta) {
      cart[index].quantity += delta;
      if (cart[index].quantity <= 0) {
        cart.splice(index, 1);
      }
      updateCartUI();
    }

    function updateCartUI() {
      const totalItems = cart.reduce((sum, item) => sum + item.quantity, 0);
      const totalPrice = cart.reduce((sum, item) => sum + item.unitPrice * item.quantity, 0);

      document.getElementById("header-cart-badge").textContent = totalItems;
      document.getElementById("bottom-bar-count").textContent = totalItems;
      document.getElementById("bottom-bar-total").textContent = formatIQD(totalPrice);
      document.getElementById("modal-cart-total").textContent = formatIQD(totalPrice);

      const listEl = document.getElementById("cart-items-list");
      if (cart.length === 0) {
        listEl.innerHTML = `
          <div class="text-center py-8 bg-slate-50 rounded-2xl border border-dashed border-slate-300">
            <p class="text-sm font-bold text-slate-600">سەبەتەکەت بەتاڵە</p>
            <p class="text-xs text-slate-400 mt-1">سەرەتا کاڵاکان لە لیستی سەرەکی هەڵبژێرە</p>
          </div>
        `;
      } else {
        listEl.innerHTML = cart.map((item, idx) => `
          <div class="flex items-center justify-between gap-3 bg-white p-3 rounded-2xl border border-slate-200">
            <div class="flex-1 min-w-0">
              <p class="text-xs sm:text-sm font-extrabold text-slate-900 truncate">${item.name}</p>
              <div class="flex items-center gap-2 mt-1">
                <span class="px-2 py-0.5 rounded-md bg-emerald-50 text-emerald-700 text-[11px] font-bold border border-emerald-200">${item.modeLabel}</span>
                <span class="text-xs font-bold text-slate-600">${formatIQD(item.unitPrice)}</span>
              </div>
            </div>

            <div class="flex items-center gap-2">
              <button onclick="updateCartQuantity(${idx}, -1)" class="w-8 h-8 rounded-xl bg-slate-100 hover:bg-rose-100 text-slate-800 font-extrabold">-</button>
              <span class="w-6 text-center text-sm font-extrabold">${item.quantity}</span>
              <button onclick="updateCartQuantity(${idx}, 1)" class="w-8 h-8 rounded-xl bg-slate-100 hover:bg-emerald-100 text-slate-800 font-extrabold">+</button>
            </div>
          </div>
        `).join("");
      }

      updateWhatsAppLink();
    }

    function openCartModal() {
      updateCartUI();
      document.getElementById("cart-modal").classList.remove("hidden");
    }

    function closeCartModal() {
      document.getElementById("cart-modal").classList.add("hidden");
    }

    // وەرگرتنی شوێنی GPS
    function getGPSLocation() {
      const statusEl = document.getElementById("gps-status");
      if (!navigator.geolocation) {
        statusEl.textContent = "ئەم ئامێرە GPS پشتگیری ناکات";
        return;
      }
      statusEl.textContent = "دیاریکردنی شوێن...";
      navigator.geolocation.getCurrentPosition(
        (pos) => {
          const lat = pos.coords.latitude;
          const lng = pos.coords.longitude;
          customerGPSLink = `https://maps.google.com/?q=${lat},${lng}`;
          statusEl.textContent = "✓ شوێنەکەت دیاریکرا";
          updateWhatsAppLink();
        },
        () => {
          statusEl.textContent = "نەتوانرا شوێن وەربگیرێت";
        }
      );
    }

    // دروستکردنی دەقی داواکاری واتساپ
    function buildOrderMessage() {
      const name = document.getElementById("customer-name").value.trim() || "دیاری نەکراوە";
      const address = document.getElementById("customer-address").value.trim() || "دیاری نەکراوە";
      const note = document.getElementById("customer-note").value.trim();
      const totalPrice = cart.reduce((sum, item) => sum + item.unitPrice * item.quantity, 0);

      let lines = [
        "سڵاو کۆگای ڕاهێن بازرگانی گشتی، داواکاری نوێ:",
        "------------------------",
        `👤 ناوی کڕیار / مارکێت: ${name}`,
        `📍 ناونیشان: ${address}`
      ];

      if (customerGPSLink) {
        lines.push(`🗺️ نەخشەی GPS: ${customerGPSLink}`);
      }
      if (note) {
        lines.push(`📝 تێبینی: ${note}`);
      }

      lines.push("------------------------");
      lines.push("📦 کاڵا داواکراوەکان:");

      cart.forEach((item, i) => {
        const subTotal = item.unitPrice * item.quantity;
        lines.push(`${i + 1}. ${item.name} | [${item.quantity} ${item.modeLabel}] = ${formatIQD(subTotal)}`);
      });

      lines.push("------------------------");
      lines.push(`💰 کۆی گشتی: ${formatIQD(totalPrice)}`);

      return lines.join("\n");
    }

    function updateWhatsAppLink() {
      const text = encodeURIComponent(buildOrderMessage());
      const linkEl = document.getElementById("whatsapp-send-link");
      linkEl.href = `https://wa.me/${WHATSAPP_NUMBER}?text=${text}`;
    }

    function handleSendOrder(event) {
      if (cart.length === 0) {
        event.preventDefault();
        showToast("سەرەتا کاڵایەک بخەرە ناو سەبەتەوە!");
        return false;
      }
      const name = document.getElementById("customer-name").value.trim();
      const address = document.getElementById("customer-address").value.trim();
      if (!name || !address) {
        event.preventDefault();
        showToast("تکایە ناو و ناونیشان بنووسە پێش ناردن!");
        return false;
      }
      updateWhatsAppLink();
      return true;
    }

    function copyOrderText() {
      if (cart.length === 0) {
        showToast("سەبەتەکەت بەتاڵە!");
        return;
      }
      navigator.clipboard.writeText(buildOrderMessage()).then(() => {
        showToast("دەقی داواکارییەکە کۆپی کرا!");
      });
    }

    // ================= بەشی ئادمین =================
    function openAdminModal() {
      document.getElementById("admin-modal").classList.remove("hidden");
      renderAdminProductsList();
    }

    function closeAdminModal() {
      document.getElementById("admin-modal").classList.add("hidden");
    }

    function loginAdmin() {
      const pass = document.getElementById("admin-password-input").value;
      if (pass === ADMIN_PASS) {
        document.getElementById("admin-login-view").classList.add("hidden");
        document.getElementById("admin-dashboard-view").classList.remove("hidden");
        renderAdminProductsList();
      } else {
        showToast("وشەی نهێنی هەڵەیە!");
      }
    }

    // هەژمارکردنی ئۆتۆماتیکی نرخی دانە و پارچە لە نرخی کارتۆنەوە
    function autoCalculatePrices() {
      const cartonPrice = parseFloat(document.getElementById("prod-price-carton").value) || 0;
      const qtyCarton = parseFloat(document.getElementById("prod-qty-carton").value) || 1;
      const qtyPiece = parseFloat(document.getElementById("prod-qty-piece").value) || 1;

      if (cartonPrice > 0 && qtyCarton > 0) {
        const unitPrice = Math.round(cartonPrice / qtyCarton);
        const piecePrice = Math.round(unitPrice * qtyPiece);
        document.getElementById("prod-price-unit").value = unitPrice;
        document.getElementById("prod-price-piece").value = piecePrice;
      }
    }

    // ئەپلۆدکردن و بچووککردنەوەی وێنە لە گەلەری مۆبایلەوە
    function handleGalleryImageUpload(event) {
      const file = event.target.files[0];
      if (!file) return;

      const reader = new FileReader();
      reader.onload = function(e) {
        const img = new Image();
        img.onload = function() {
          const canvas = document.createElement("canvas");
          const MAX_WIDTH = 600;
          const scaleSize = MAX_WIDTH / img.width;
          canvas.width = img.width > MAX_WIDTH ? MAX_WIDTH : img.width;
          canvas.height = img.width > MAX_WIDTH ? img.height * scaleSize : img.height;

          const ctx = canvas.getContext("2d");
          ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
          currentUploadedImageBase64 = canvas.toDataURL("image/jpeg", 0.75);

          document.getElementById("prod-image-preview").src = currentUploadedImageBase64;
          document.getElementById("image-preview-wrapper").classList.remove("hidden");
          showToast("وێنەکە بە سەرکەوتوویی هەڵبژێردرا");
        };
        img.src = e.target.result;
      };
      reader.readAsDataURL(file);
    }

    function clearSelectedImage() {
      currentUploadedImageBase64 = "";
      document.getElementById("prod-image-file").value = "";
      document.getElementById("image-preview-wrapper").classList.add("hidden");
    }

    function saveProduct() {
      const editId = document.getElementById("edit-product-id").value;
      const name = document.getElementById("prod-name").value.trim();
      const company = document.getElementById("prod-company").value.trim();
      const category = document.getElementById("prod-category").value.trim();
      const priceCarton = parseFloat(document.getElementById("prod-price-carton").value) || 0;
      const pricePiece = parseFloat(document.getElementById("prod-price-piece").value) || 0;
      const priceUnit = parseFloat(document.getElementById("prod-price-unit").value) || 0;
      const qtyPerCarton = parseInt(document.getElementById("prod-qty-carton").value) || 24;
      const qtyPerPiece = parseInt(document.getElementById("prod-qty-piece").value) || 6;

      if (!name || !company || !category || priceCarton <= 0) {
        showToast("تکایە ناو، شەریکە، بەش و نرخی کارتۆن پڕبکەرەوە!");
        return;
      }

      if (editId) {
        const idx = products.findIndex(p => p.id == editId);
        if (idx > -1) {
          products[idx] = {
            ...products[idx],
            name,
            company,
            category,
            priceCarton,
            pricePiece,
            priceUnit,
            qtyPerCarton,
            qtyPerPiece,
            image: currentUploadedImageBase64 || products[idx].image
          };
        }
        showToast("ئایتمەکە نوێکرایەوە");
      } else {
        const newProduct = {
          id: Date.now(),
          name,
          company,
          category,
          priceCarton,
          pricePiece,
          priceUnit,
          qtyPerCarton,
          qtyPerPiece,
          image: currentUploadedImageBase64 || "https://images.unsplash.com/photo-1586528116311-ad8dd3c8310d?auto=format&fit=crop&w=600&q=80"
        };
        products.unshift(newProduct);
        showToast("ئایتمی نوێ زیادکرا");
      }

      localStorage.setItem(STORAGE_KEY, JSON.stringify(products));
      resetAdminForm();
      renderFilters();
      renderProducts();
      renderAdminProductsList();
    }

    function editProduct(id) {
      const p = products.find(item => item.id === id);
      if (!p) return;

      document.getElementById("edit-product-id").value = p.id;
      document.getElementById("admin-form-title").textContent = "دەستکاریکردنی ئایتم";
      document.getElementById("cancel-edit-btn").classList.remove("hidden");

      document.getElementById("prod-name").value = p.name;
      document.getElementById("prod-company").value = p.company;
      document.getElementById("prod-category").value = p.category;
      document.getElementById("prod-price-carton").value = p.priceCarton;
      document.getElementById("prod-price-piece").value = p.pricePiece;
      document.getElementById("prod-price-unit").value = p.priceUnit;
      document.getElementById("prod-qty-carton").value = p.qtyPerCarton || 24;
      document.getElementById("prod-qty-piece").value = p.qtyPerPiece || 6;

      currentUploadedImageBase64 = p.image || "";
      if (currentUploadedImageBase64) {
        document.getElementById("prod-image-preview").src = currentUploadedImageBase64;
        document.getElementById("image-preview-wrapper").classList.remove("hidden");
      }
    }

    function deleteProduct(id) {
      products = products.filter(p => p.id !== id);
      localStorage.setItem(STORAGE_KEY, JSON.stringify(products));
      renderFilters();
      renderProducts();
      renderAdminProductsList();
      showToast("ئایتمەکە سڕایەوە");
    }

    function resetAdminForm() {
      document.getElementById("edit-product-id").value = "";
      document.getElementById("admin-form-title").textContent = "زیادکردنی ئایتمی نوێ";
      document.getElementById("cancel-edit-btn").classList.add("hidden");
      document.getElementById("prod-name").value = "";
      document.getElementById("prod-company").value = "";
      document.getElementById("prod-category").value = "";
      document.getElementById("prod-price-carton").value = "";
      document.getElementById("prod-price-piece").value = "";
      document.getElementById("prod-price-unit").value = "";
      document.getElementById("prod-qty-carton").value = 24;
      document.getElementById("prod-qty-piece").value = 6;
      clearSelectedImage();
    }

    function renderAdminProductsList() {
      const list = document.getElementById("admin-products-list");
      list.innerHTML = products.map(p => `
        <div class="flex items-center justify-between gap-3 bg-white p-3 rounded-2xl border border-slate-200">
          <div class="flex items-center gap-3 min-w-0">
            <img src="${p.image}" alt="" class="w-12 h-12 rounded-xl object-cover bg-slate-100 shrink-0" />
            <div class="min-w-0">
              <p class="text-xs sm:text-sm font-extrabold text-slate-900 truncate">${p.name}</p>
              <p class="text-[11px] text-slate-500">${p.company} • ${p.category}</p>
              <p class="text-[11px] font-bold text-emerald-700 mt-0.5">
                کارتۆن: ${Number(p.priceCarton).toLocaleString()} | پارچە: ${Number(p.pricePiece).toLocaleString()} | دانە: ${Number(p.priceUnit).toLocaleString()}
              </p>
            </div>
          </div>
          <div class="flex items-center gap-1.5 shrink-0">
            <button onclick="editProduct(${p.id})" class="px-2.5 py-1.5 rounded-lg bg-amber-50 text-amber-700 hover:bg-amber-100 text-xs font-bold">دەستکاری</button>
            <button onclick="deleteProduct(${p.id})" class="px-2.5 py-1.5 rounded-lg bg-rose-50 text-rose-700 hover:bg-rose-100 text-xs font-bold">سڕینەوە</button>
          </div>
        </div>
      `).join("");
    }

    function resetToDefaultData() {
      products = [...defaultProducts];
      localStorage.setItem(STORAGE_KEY, JSON.stringify(products));
      renderFilters();
      renderProducts();
      renderAdminProductsList();
      showToast("داتا بنەڕەتییەکان گەڕێندرانەوە");
    }

    // دەستپێکردنی سەرەتایی
    renderFilters();
    renderProducts();
    updateCartUI();
  </script>
</body>
</html>
