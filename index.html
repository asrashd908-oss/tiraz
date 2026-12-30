<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="طِراز" />
  <title>طِراز — ساعات وسبح وخواتم</title>
  <style>
    :root { --bg:#f5f5f7; --card:#fff; --ink:#111; --muted:#666; --accent:#1c1c1e; }
    * { box-sizing:border-box; font-family:system-ui,-apple-system,sans-serif; -webkit-tap-highlight-color:transparent; }
    body { margin:0; background:var(--bg); color:var(--ink); padding-bottom:84px; }
    header { position:sticky; top:0; z-index:10; background:rgba(255,255,255,0.92); backdrop-filter:blur(10px); padding:16px 16px 12px; border-bottom:1px solid #e5e5e5; text-align:center; font-weight:800; font-size:22px; }
    .controls { padding:12px; display:flex; flex-direction:column; gap:10px; }
    input { width:100%; padding:12px 14px; border:none; border-radius:12px; background:#fff; font-size:15px; box-shadow:0 1px 4px rgba(0,0,0,.04); }
    .cats { display:flex; gap:8px; overflow-x:auto; padding-bottom:4px; }
    .cats::-webkit-scrollbar { display:none; }
    .cat { border:none; background:#fff; color:var(--ink); padding:9px 16px; border-radius:999px; white-space:nowrap; font-weight:600; font-size:14px; box-shadow:0 1px 4px rgba(0,0,0,.04); }
    .cat.active { background:var(--accent); color:#fff; }
    .grid { display:grid; grid-template-columns:repeat(2,1fr); gap:12px; padding:0 12px; }
    .card { background:var(--card); border-radius:16px; overflow:hidden; box-shadow:0 2px 10px rgba(0,0,0,.05); position:relative; }
    .card img { width:100%; height:180px; object-fit:cover; display:block; background:#e5e5e5; }
    .badge { position:absolute; top:8px; right:8px; background:#111; color:#fff; font-size:11px; padding:3px 8px; border-radius:6px; font-weight:700; }
    .fav { position:absolute; top:8px; left:8px; width:34px; height:34px; border-radius:50%; border:none; background:rgba(255,255,255,.92); font-size:17px; display:flex; align-items:center; justify-content:center; }
    .info { padding:10px 12px 12px; }
    .title { font-weight:700; font-size:14px; margin-bottom:4px; line-height:1.35; }
    .price { color:var(--muted); font-weight:700; font-size:13px; }
    .sheet { position:fixed; inset:0; background:rgba(0,0,0,.5); display:none; align-items:flex-end; z-index:30; }
    .sheet.open { display:flex; }
    .sheet-box { background:#fff; width:100%; max-height:88vh; overflow:auto; border-radius:22px 22px 0 0; padding:16px 16px 28px; }
    .sheet-box img { width:100%; height:280px; object-fit:cover; border-radius:14px; background:#eee; }
    .sizes { display:flex; gap:8px; flex-wrap:wrap; margin:10px 0 18px; }
    .size { border:1px solid #ccc; background:#fff; padding:8px 14px; border-radius:10px; font-weight:700; font-size:14px; }
    .size.active { background:#111; color:#fff; border-color:#111; }
    nav { position:fixed; bottom:0; left:0; right:0; background:rgba(255,255,255,0.95); backdrop-filter:blur(10px); border-top:1px solid #e5e5e5; display:flex; padding-bottom:env(safe-area-inset-bottom); }
    nav button { flex:1; border:none; background:none; padding:14px; font-weight:700; font-size:14px; color:#666; }
    nav button.active { color:#111; border-top:2px solid #111; }
  </style>
</head>
<body>
  <header id="headerTitle">طِراز</header>
  <div class="controls" id="searchArea">
    <input id="searchInput" type="search" placeholder="ابحث عن ساعة، سبحة، أو خاتم..." />
    <div class="cats" id="catsBar"></div>
  </div>
  <main class="grid" id="grid"></main>

  <div class="sheet" id="sheet" onclick="if(event.target===this)closeSheet()">
    <div class="sheet-box" id="sheetBox"></div>
  </div>

  <nav>
    <button id="tabCatalog" class="active" onclick="switchTab('catalog')">الكتالوج</button>
    <button id="tabFav" onclick="switchTab('fav')">المفضلة</button>
  </nav>

  <script>
    const products = [
      { id:1, name:'ساعة كلاسيكية ستانلس ستيل', cat:'ساعات', price:350, isNew:true, img:'https://images.unsplash.com/photo-1524592094714-0f0654e20314?w=600', desc:'ساعة رجالية بتصميم أنيق ومقاومة للماء مع سوار ستانلس ستيل.', sizes:['38mm','40mm','42mm'] },
      { id:2, name:'ساعة جلد أسود فاخرة', cat:'ساعات', price:290, isNew:false, img:'https://images.unsplash.com/photo-1522312346375-d1a52e2b99b3?w=600', desc:'حزام جلد طبيعي أسود وميناء بسيط يناسب الإطلالات الرسمية.', sizes:['40mm','42mm'] },
      { id:3, name:'ساعة كرونوغراف رياضية', cat:'ساعات', price:420, isNew:true, img:'https://images.unsplash.com/photo-1523170335258-f5ed11844a49?w=600', desc:'ساعة كرونوغراف دقيقة بزجاج مقاوم للخدش.', sizes:['42mm','44mm'] },
      { id:4, name:'سبحة بكلايت بلجيكي عنابي', cat:'سبح', price:160, isNew:true, img:'https://images.unsplash.com/photo-1611085583191-a3b181a88401?w=600', desc:'سبحة بكلايت فاخرة ملمس ناعم وخراطة متقنة مع كركوشة أنيقة.', sizes:['33 خرزة','45 خرزة','51 خرزة'] },
      { id:5, name:'سبحة كهرمان طبيعي عسلي', cat:'سبح', price:280, isNew:false, img:'https://images.unsplash.com/photo-1605100804763-247f67b3557e?w=600', desc:'لون عسلي جذاب ووزن خفيف مناسب للاستخدام اليومي والمناسبات.', sizes:['33 خرزة','45 خرزة'] },
      { id:6, name:'سبحة عود طبيعي فواحة', cat:'سبح', price:190, isNew:false, img:'https://images.unsplash.com/photo-1599643478518-a784e5dc4c8f?w=600', desc:'سبحة خشب عود طبيعي برائحة زكية وتصميم تقليدي فاخر.', sizes:['33 خرزة','51 خرزة'] },
      { id:7, name:'خاتم فضة عقيق يماني أحمر', cat:'خواتم', price:240, isNew:true, img:'https://images.unsplash.com/photo-1605100804763-247f67b3557e?w=600', desc:'خاتم فضة عيار 925 مرصع بحجر عقيق يماني أحمر طبيعي.', sizes:['7','8','9','10','11'] },
      { id:8, name:'خاتم فضة فيروز نيشابوري', cat:'خواتم', price:310, isNew:false, img:'https://images.unsplash.com/photo-1573408301185-9146fe634ad0?w=600', desc:'صياغة يدوية متقنة من الفضة الإسترليني مع حجر فيروز أزرق.', sizes:['8','9','10','11'] },
      { id:9, name:'خاتم أونيكس أسود ملكي', cat:'خواتم', price:195, isNew:true, img:'https://images.unsplash.com/photo-1602751584552-8ba73aad10e1?w=600', desc:'تصميم عصري هادئ من الفضة الداكنة وحجر الأونيكس الأسود.', sizes:['7','8','9','10'] }
    ];
    const cats = ['الكل','ساعات','سبح','خواتم'];
    let tab = 'catalog', activeCat = 'الكل', query = '', favs = JSON.parse(localStorage.getItem('tiraz_favs') || '[]');

    function saveFavs(){ localStorage.setItem('tiraz_favs', JSON.stringify(favs)); }
    function toggleFav(id, e){
      e && e.stopPropagation();
      favs = favs.includes(id) ? favs.filter(x => x !== id) : [...favs, id];
      saveFavs(); render();
    }
    function switchTab(next){
      tab = next;
      document.getElementById('tabCatalog').classList.toggle('active', tab === 'catalog');
      document.getElementById('tabFav').classList.toggle('active', tab === 'fav');
      document.getElementById('searchArea').style.display = tab === 'catalog' ? 'flex' : 'none';
      document.getElementById('headerTitle').textContent = tab === 'catalog' ? 'طِراز' : 'المفضلة';
      render();
    }
    function renderCats(){
      const bar = document.getElementById('catsBar');
      bar.innerHTML = cats.map(c => `<button class="cat ${c===activeCat?'active':''}" onclick="activeCat='${c}';render()">${c}</button>`).join('');
    }
    function openSheet(id){
      const p = products.find(x => x.id === id);
      const box = document.getElementById('sheetBox');
      let chosen = p.sizes[0];
      const draw = () => {
        box.innerHTML = `
          <img src="${p.img}" alt="${p.name}" />
          <div style="display:flex;justify-content:space-between;align-items:center;margin-top:14px;gap:10px">
            <h2 style="margin:0;font-size:19px">${p.name}</h2>
            <strong style="white-space:nowrap;font-size:16px">${p.price} ر.س</strong>
          </div>
          <p style="color:#555;line-height:1.6;margin:10px 0 14px">${p.desc}</p>
          <div style="font-weight:700;font-size:14px">الخيار / المقاس:</div>
          <div class="sizes">${p.sizes.map(s => `<button class="size ${s===chosen?'active':''}" onclick="chosen='${s}';draw()">${s}</button>`).join('')}</div>
          <button style="width:100%;padding:14px;border:none;border-radius:12px;background:#111;color:#fff;font-weight:700;font-size:15px" onclick="toggleFav(${p.id});draw()">${favs.includes(p.id)?'إزالة من المفضلة':'حفظ في المفضلة'}</button>
        `;
      };
      draw();
      document.getElementById('sheet').classList.add('open');
    }
    function closeSheet(){ document.getElementById('sheet').classList.remove('open'); }
    function render(){
      renderCats();
      const list = tab === 'fav'
        ? products.filter(p => favs.includes(p.id))
        : products.filter(p => (activeCat==='الكل' || p.cat===activeCat) && (!query || p.name.includes(query) || p.cat.includes(query)));
      const grid = document.getElementById('grid');
      if(!list.length){
        grid.innerHTML = `<p style="grid-column:1/-1;text-align:center;color:#666;padding:40px 0">${tab==='fav'?'لا توجد قطع محفوظة في المفضلة':'لا توجد نتائج مطابقة'}</p>`;
        return;
      }
      grid.innerHTML = list.map(p => `
        <div class="card" onclick="openSheet(${p.id})">
          <img src="${p.img}" alt="${p.name}" onerror="this.src='data:image/svg+xml,<svg xmlns=%22http://www.w3.org/2000/svg%22 width=%22300%22 height=%22200%22><rect width=%22100%25%22 height=%22100%25%22 fill=%22%23ddd%22/></svg>'" />
          ${p.isNew ? '<span class="badge">جديد</span>' : ''}
          <button class="fav" onclick="toggleFav(${p.id},event)">${favs.includes(p.id)?'♥':'♡'}</button>
          <div class="info">
            <div class="title">${p.name}</div>
            <div class="price">${p.price} ر.س</div>
          </div>
        </div>
      `).join('');
    }
    document.getElementById('searchInput').addEventListener('input', e => { query = e.target.value.trim(); render(); });
    render();
  </script>
</body>
</html>
