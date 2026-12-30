<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>طِراز — كتالوج الملابس</title>
  <style>
    :root { --bg:#f6f6f6; --card:#fff; --ink:#111; --muted:#666; }
    * { box-sizing:border-box; font-family:system-ui,-apple-system,sans-serif; }
    body { margin:0; background:var(--bg); color:var(--ink); padding-bottom:76px; }
    header { position:sticky; top:0; z-index:10; background:#fff; padding:14px 16px; border-bottom:1px solid #eee; text-align:center; font-weight:800; font-size:22px; }
    .controls { padding:12px; display:flex; flex-direction:column; gap:10px; }
    input { width:100%; padding:12px 14px; border:none; border-radius:12px; background:#fff; font-size:15px; }
    .cats { display:flex; gap:8px; overflow-x:auto; padding-bottom:4px; }
    .cat { border:none; background:#fff; color:var(--ink); padding:8px 14px; border-radius:999px; white-space:nowrap; font-weight:600; }
    .cat.active { background:var(--ink); color:#fff; }
    .grid { display:grid; grid-template-columns:repeat(2,1fr); gap:12px; padding:0 12px; }
    .card { background:var(--card); border-radius:14px; overflow:hidden; box-shadow:0 2px 10px rgba(0,0,0,.05); position:relative; }
    .card img { width:100%; height:190px; object-fit:cover; display:block; background:#e5e5e5; }
    .badge { position:absolute; top:8px; right:8px; background:#111; color:#fff; font-size:11px; padding:3px 8px; border-radius:6px; }
    .fav { position:absolute; top:8px; left:8px; width:34px; height:34px; border-radius:50%; border:none; background:rgba(255,255,255,.92); font-size:17px; }
    .info { padding:10px; }
    .title { font-weight:700; font-size:14px; margin-bottom:4px; }
    .price { color:var(--muted); font-weight:700; font-size:13px; }
    .sheet { position:fixed; inset:0; background:rgba(0,0,0,.5); display:none; align-items:flex-end; z-index:30; }
    .sheet.open { display:flex; }
    .sheet-box { background:#fff; width:100%; max-height:88vh; overflow:auto; border-radius:20px 20px 0 0; padding:16px; }
    .sheet-box img { width:100%; height:290px; object-fit:cover; border-radius:14px; }
    .sizes { display:flex; gap:8px; flex-wrap:wrap; margin:10px 0 18px; }
    .size { border:1px solid #ccc; background:#fff; padding:8px 14px; border-radius:10px; font-weight:700; }
    .size.active { background:#111; color:#fff; border-color:#111; }
    nav { position:fixed; bottom:0; left:0; right:0; background:#fff; border-top:1px solid #eee; display:flex; }
    nav button { flex:1; border:none; background:none; padding:12px; font-weight:700; font-size:14px; }
    nav button.active { color:#111; border-top:2px solid #111; }
  </style>
</head>
<body>
  <header id="headerTitle">طِراز</header>
  <div class="controls" id="searchArea">
    <input id="searchInput" type="search" placeholder="ابحث عن قطعة أو تصنيف..." />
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
      { id:1, name:'قميص كتان كلاسيكي', cat:'قمصان', price:33, isNew:true, img:'https://images.unsplash.com/photo-1596755094514-f87e34085b2c?w=600', desc:'قميص كتان طبيعي مريح للاستخدام اليومي والمناسبات.', sizes:['S','M','L','XL'] },
      { id:2, name:'جاكيت دنيم أزرق', cat:'جاكيتات', price:40, isNew:true, img:'https://images.unsplash.com/photo-1576995853123-5a10305d93c0?w=600', desc:'جاكيت جينز بقصة عصرية وخياطة متينة.', sizes:['M','L','XL'] },
      { id:3, name:'بنطال تشينو بيج', cat:'بناطيل', price:70, isNew:false, img:'https://images.unsplash.com/photo-1473966968600-fa801b869a1a?w=600', desc:'بنطال قماشي مرن سهل التنسيق.', sizes:['30','32','34','36'] },
      { id:4, name:'تيشيرت قطني أسود', cat:'تيشيرتات', price:55, isNew:false, img:'https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=600', desc:'قطن ناعم ثابت اللون بقصة مريحة.', sizes:['S','M','L','XL'] }
    ];
    const cats = ['الكل','قمصان','جاكيتات','بناطيل','تيشيرتات'];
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
          <div style="display:flex;justify-content:space-between;align-items:center;margin-top:12px">
            <h2 style="margin:0;font-size:20px">${p.name}</h2>
            <strong>${p.price} ر.س</strong>
          </div>
          <p style="color:#555;line-height:1.6">${p.desc}</p>
          <div style="font-weight:700">المقاس:</div>
          <div class="sizes">${p.sizes.map(s => `<button class="size ${s===chosen?'active':''}" onclick="chosen='${s}';draw()">${s}</button>`).join('')}</div>
          <button style="width:100%;padding:13px;border:none;border-radius:12px;background:#111;color:#fff;font-weight:700" onclick="toggleFav(${p.id});draw()">${favs.includes(p.id)?'إزالة من المفضلة':'حفظ في المفضلة'}</button>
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
