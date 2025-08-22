<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Loja – Lupuleira Cervejaria 🍺</title>
  <meta name="theme-color" content="#001f3f" />
  <meta name="description" content="Catálogo simples para pedidos via WhatsApp – Lupuleira Cervejaria" />
  <style>
    :root{
      --bg:#001f3f; --bg2:#00264d; --bg3:#001a35; --fg:#f1c40f; --white:#ffffff; --danger:#ff4d4d;
    }
    *{box-sizing:border-box}
    body{margin:0;font-family:system-ui,-apple-system,Segoe UI,Roboto,Ubuntu,'Helvetica Neue',Arial,sans-serif;background:var(--bg);color:var(--white)}
    header{position:sticky;top:0;z-index:10;background:linear-gradient(180deg,var(--bg3),var(--bg));border-bottom:1px solid rgba(241,196,15,.25)}
    .wrap{max-width:1200px;margin:auto;padding:16px}
    .topbar{display:flex;gap:12px;align-items:center;justify-content:space-between}
    .brand{display:flex;gap:10px;align-items:center}
    .brand h1{margin:0;color:var(--fg);font-size:20px}
    .brand small{opacity:.8}
    .tools{display:flex;gap:8px}
    button, input, textarea{font:inherit}
    .btn{display:inline-flex;align-items:center;gap:8px;padding:10px 14px;border:0;border-radius:10px;font-weight:700;cursor:pointer;background:var(--fg);color:var(--bg)}
    .btn.secondary{background:transparent;color:var(--fg);border:1px solid var(--fg)}
    .btn.danger{background:var(--danger);color:#fff}
    .btn.icon{padding:10px;width:42px;justify-content:center}
    .searchbar{display:flex;gap:8px;margin-top:12px}
    .searchbar input{flex:1;padding:10px 12px;border-radius:10px;border:1px solid var(--fg);background:#001b36;color:var(--fg)}

    .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:20px;padding:20px}
    .card{background:var(--bg2);border-radius:16px;padding:14px;box-shadow:0 8px 24px rgba(0,0,0,.25);display:flex;flex-direction:column;gap:10px;transition:transform .15s ease, box-shadow .15s ease}
    .card:hover{transform:translateY(-4px);box-shadow:0 12px 28px rgba(0,0,0,.35)}
    .card img{width:100%;height:180px;object-fit:cover;border-radius:12px;border:2px solid var(--fg);cursor:pointer}
    .card h2{margin:2px 0 0;color:var(--fg);font-size:18px}
    .card p{margin:0 0 8px 0;opacity:.95;min-height:44px}
    .price{display:inline-block;background:var(--fg);color:var(--bg);padding:4px 8px;border-radius:8px;font-weight:800;cursor:pointer}
    .actions{display:flex;gap:8px;flex-wrap:wrap}

    .fab{position:fixed;right:20px;bottom:20px;width:64px;height:64px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:28px;box-shadow:0 10px 24px rgba(0,0,0,.4)}

    /* Modal */
    .modal{position:fixed;inset:0;background:rgba(0,0,0,.7);display:none;align-items:center;justify-content:center;padding:16px;z-index:50}
    .modal.open{display:flex}
    .dialog{width:100%;max-width:520px;background:var(--bg2);border:1px solid rgba(241,196,15,.35);border-radius:16px;padding:16px;display:flex;flex-direction:column;gap:10px}
    .dialog h3{margin:0;color:var(--fg)}
    .row{display:grid;grid-template-columns:1fr;gap:10px}
    .row.half{grid-template-columns:1fr 1fr}
    .field{display:flex;flex-direction:column;gap:6px}
    .field input,.field textarea{padding:10px;border-radius:10px;border:1px solid var(--fg);background:#001b36;color:var(--fg)}
    .drop{border:2px dashed var(--fg);border-radius:12px;padding:12px;text-align:center;color:var(--fg);cursor:pointer}
    .preview{max-height:220px;width:100%;object-fit:cover;border-radius:12px;margin-top:8px;display:none}

    footer{padding:20px;text-align:center;opacity:.8;border-top:1px solid rgba(241,196,15,.2)}

    @media (max-width:520px){
      .row.half{grid-template-columns:1fr}
      .brand h1{font-size:18px}
    }
  </style>
</head>
<body>
  <header>
    <div class="wrap">
      <div class="topbar">
        <div class="brand">
          <span aria-hidden>🍺</span>
          <div>
            <h1 id="storeTitle">Lupuleira Cervejaria</h1>
            <small>Catálogo de pedidos via WhatsApp</small>
          </div>
        </div>
        <div class="tools">
          <button class="btn secondary" id="openSettings" title="Configurações">⚙️</button>
        </div>
      </div>
      <div class="searchbar">
        <input id="search" placeholder="Buscar produto…" />
        <button class="btn secondary" id="exportJson" title="Exportar catálogo">Exportar</button>
        <input type="file" id="importJson" accept="application/json" style="display:none" />
        <button class="btn secondary" id="importBtn" title="Importar catálogo">Importar</button>
      </div>
    </div>
  </header>

  <main class="wrap">
    <section id="emptyState" style="display:none;opacity:.85;padding:24px;text-align:center;border:1px dashed rgba(241,196,15,.35);border-radius:12px;">
      <p>Nenhum produto ainda. Clique no ➕ para adicionar seu primeiro item.</p>
    </section>
    <section id="grid" class="grid" aria-live="polite"></section>
  </main>

  <button id="fab" class="btn fab" title="Adicionar produto">➕</button>

  <!-- Modal Produto -->
  <div id="productModal" class="modal" role="dialog" aria-modal="true" aria-labelledby="productTitle">
    <div class="dialog">
      <h3 id="productTitle">Adicionar/Editar Produto</h3>
      <div class="row">
        <div class="field"><label>Nome</label><input id="pNome" maxlength="80" placeholder="Ex.: Pilsen Puro Malte" /></div>
        <div class="field"><label>Descrição</label><textarea id="pDesc" rows="3" maxlength="240" placeholder="Breve descrição do produto"></textarea></div>
        <div class="row half">
          <div class="field"><label>Preço</label><input id="pPreco" inputmode="decimal" placeholder="R$ 10,00" /></div>
          <div class="field"><label>Código (opcional)</label><input id="pSku" maxlength="40" placeholder="SKU/Código" /></div>
        </div>
        <div class="field">
          <div id="drop" class="drop">Clique para selecionar uma imagem (ou solte aqui)</div>
          <input id="pImagem" type="file" accept="image/*" hidden />
          <img id="pPreview" class="preview" alt="Pré-visualização" />
        </div>
      </div>
      <div style="display:flex;gap:8px;justify-content:flex-end;margin-top:4px">
        <button class="btn secondary" id="cancelProduct">Cancelar</button>
        <button class="btn" id="saveProduct">Salvar</button>
      </div>
    </div>
  </div>

  <!-- Modal Configurações -->
  <div id="settingsModal" class="modal" role="dialog" aria-modal="true" aria-labelledby="settingsTitle">
    <div class="dialog">
      <h3 id="settingsTitle">Configurações da Loja</h3>
      <div class="row">
        <div class="field"><label>Nome da loja</label><input id="sNomeLoja" placeholder="Ex.: Lupuleira Cervejaria" /></div>
        <div class="field"><label>WhatsApp (somente números com DDI e DDD)</label><input id="sWhatsapp" inputmode="numeric" placeholder="5514996269554" /></div>
        <div class="field"><label>Mensagem padrão (opcional)</label><input id="sMsg" placeholder="Olá! Quero fazer um pedido:" /></div>
      </div>
      <div style="display:flex;gap:8px;justify-content:flex-end;margin-top:4px">
        <button class="btn secondary" id="cancelSettings">Fechar</button>
        <button class="btn" id="saveSettings">Salvar</button>
      </div>
    </div>
  </div>

  <footer>
    <small>Loja simples © <span id="y"></span> – Pronto para receber pedidos via WhatsApp.</small>
  </footer>

  <script>
  // ================== UTIL ==================
  const $$ = (sel, el=document) => el.querySelector(sel);
  const $$$ = (sel, el=document) => [...el.querySelectorAll(sel)];
  const ls = {
    get: (k, d=null) => { try { return JSON.parse(localStorage.getItem(k)) ?? d } catch { return d } },
    set: (k, v) => localStorage.setItem(k, JSON.stringify(v))
  };
  const moneyBR = (v) => {
    // Normaliza entradas e devolve em R$ 0,00
    if(typeof v!== 'string') v = String(v ?? '');
    v = v.replace(/[^0-9,\.]/g,'').replace(',', '.');
    const n = Number.parseFloat(v);
    if (Number.isNaN(n)) return 'R$ 0,00';
    return n.toLocaleString('pt-BR', { style:'currency', currency:'BRL' });
  };
  const onlyDigits = (s) => (s||'').replace(/\D+/g,'');

  // ================== ESTADO ==================
  const KEY_PRODUCTS = 'catalogoProdutosV1';
  const KEY_SETTINGS = 'configLojaV1';
  let state = {
    products: ls.get(KEY_PRODUCTS, []),
    settings: ls.get(KEY_SETTINGS, { store:'Lupuleira Cervejaria', wa:'5514996269554', msg:'Olá! Quero fazer um pedido:' })
  };
  let editingId = null; // null = criando

  // ================== ELEMENTOS ==================
  const grid = $$('#grid');
  const emptyState = $$('#emptyState');
  const fab = $$('#fab');
  const productModal = $$('#productModal');
  const settingsModal = $$('#settingsModal');
  const pNome = $$('#pNome');
  const pDesc = $$('#pDesc');
  const pPreco = $$('#pPreco');
  const pSku = $$('#pSku');
  const pImagem = $$('#pImagem');
  const pPreview = $$('#pPreview');
  const drop = $$('#drop');
  const storeTitle = $$('#storeTitle');
  const search = $$('#search');

  // ================== RENDER ==================
  function render(){
    storeTitle.textContent = state.settings.store || 'Minha Loja';
    const term = (search.value||'').toLowerCase().trim();
    grid.innerHTML = '';
    const list = state.products.filter(p => !term || p.name.toLowerCase().includes(term) || p.desc.toLowerCase().includes(term));
    if(list.length===0){ emptyState.style.display = 'block'; return; } else { emptyState.style.display='none'; }

    list.forEach(p => grid.appendChild(cardEl(p)));
  }

  function cardEl(p){
    const el = document.createElement('article');
    el.className = 'card';
    el.innerHTML = `
      <img alt="Imagem do produto" ${p.img?`src="${p.img}"`:''} />
      <h2>${escapeHtml(p.name)}</h2>
      <p>${escapeHtml(p.desc)}</p>
      <span class="price">${p.price}</span>
      <div class="actions">
        <button class="btn">Pedir</button>
        <button class="btn secondary">Editar</button>
        <button class="btn danger">Remover</button>
      </div>
    `;
    const [img, price, btnPedir, btnEditar, btnRemover] = [
      $$('img', el), $$('.price', el), ...$$$('.actions .btn', el)
    ];

    img.addEventListener('click', () => changeImage(p.id, img));
    price.addEventListener('click', () => editPrice(p.id));
    btnPedir.addEventListener('click', () => orderWhatsApp(p));
    btnEditar.addEventListener('click', () => openProductModal(p.id));
    btnRemover.addEventListener('click', () => removeProduct(p.id));
    return el;
  }

  function escapeHtml(s=''){
    return s.replace(/[&<>"]+/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
  }

  // ================== CRUD PRODUTOS ==================
  function openProductModal(id=null){
    editingId = id;
    const p = state.products.find(x=>x.id===id) || {name:'',desc:'',price:'',sku:'',img:''};
    pNome.value = p.name; pDesc.value = p.desc; pPreco.value = p.price || ''; pSku.value = p.sku || '';
    pPreview.src = p.img || ''; pPreview.style.display = p.img ? 'block':'none';
    productModal.classList.add('open');
    setTimeout(()=> pNome.focus(), 0);
  }

  function closeProductModal(){ productModal.classList.remove('open'); clearProductForm(); }
  function clearProductForm(){ pNome.value = pDesc.value = pPreco.value = pSku.value = ''; pImagem.value = ''; pPreview.src=''; pPreview.style.display='none'; editingId=null; }

  function pickImage(){ pImagem.click(); }
  function handleFiles(files){
    const f = files && files[0]; if(!f) return;
    const rd = new FileReader();
    rd.onload = e => { pPreview.src = e.target.result; pPreview.style.display='block'; };
    rd.readAsDataURL(f);
  }

  function saveProduct(){
    const name = pNome.value.trim();
    const desc = pDesc.value.trim();
    const price = normalizePrice(pPreco.value.trim());
    const sku = pSku.value.trim();
    const img = pPreview.src || '';
    if(!name || !desc || !price || price === 'R$ 0,00' || !img){
      alert('Preencha nome, descrição, preço (ex.: R$ 10,00) e selecione uma imagem.');
      return;
    }
    if(editingId){
      const idx = state.products.findIndex(p=>p.id===editingId);
      if(idx>=0) state.products[idx] = { ...state.products[idx], name, desc, price, sku, img };
    } else {
      state.products.push({ id: crypto.randomUUID(), name, desc, price, sku, img });
    }
    persist();
    closeProductModal();
  }

  function editPrice(id){
    const p = state.products.find(x=>x.id===id); if(!p) return;
    const novo = prompt('Novo preço (ex.: R$ 10,00):', p.price) || '';
    const fmt = normalizePrice(novo);
    if(fmt) { p.price = fmt; persist(); }
  }

  function changeImage(id, imgEl){
    const inp = document.createElement('input'); inp.type='file'; inp.accept='image/*';
    inp.onchange = e => {
      const f = e.target.files[0]; if(!f) return;
      const rd = new FileReader(); rd.onload = ev => {
        imgEl.src = ev.target.result;
        const i = state.products.findIndex(x=>x.id===id);
        if(i>=0){ state.products[i].img = ev.target.result; persist(false); }
      }; rd.readAsDataURL(f);
    };
    inp.click();
  }

  function removeProduct(id){
    if(!confirm('Deseja realmente remover este produto?')) return;
    state.products = state.products.filter(p=>p.id!==id);
    persist();
  }

  function normalizePrice(x){
    if(!x) return '';
    // aceita 10, 10.5, 10,50, R$ 10,50 etc
    x = String(x).replace(/[Rr$\s]/g,'').replace(',', '.');
    const n = parseFloat(x);
    if(isNaN(n) || n<=0) return 'R$ 0,00';
    return n.toLocaleString('pt-BR',{style:'currency',currency:'BRL'});
  }

  function orderWhatsApp(p){
    const phone = onlyDigits(state.settings.wa||'');
    if(!phone){ alert('Configure seu número de WhatsApp nas Configurações.'); return; }
    const parts = [state.settings.msg||'Olá! Quero fazer um pedido:', '', `📦 Produto: ${p.name}`, `💰 Preço: ${p.price}`];
    if(p.sku) parts.push(`🆔 Código: ${p.sku}`);
    if(p.desc) parts.push('', p.desc);
    const text = encodeURIComponent(parts.join('\n'));
    window.open(`https://wa.me/${phone}?text=${text}`, '_blank');
  }

  function persist(rerender=true){
    ls.set(KEY_PRODUCTS, state.products);
    render();
  }

  // ================== CONFIG ==================
  function openSettings(){
    $$('#sNomeLoja').value = state.settings.store || '';
    $$('#sWhatsapp').value = state.settings.wa || '';
    $$('#sMsg').value = state.settings.msg || '';
    settingsModal.classList.add('open');
  }
  function closeSettings(){ settingsModal.classList.remove('open'); }
  function saveSettings(){
    const store = $$('#sNomeLoja').value.trim() || 'Minha Loja';
    const wa = onlyDigits($$('#sWhatsapp').value.trim());
    if(!wa){ alert('Informe um número de WhatsApp válido (DDI+DDD+Número).'); return; }
    const msg = $$('#sMsg').value.trim();
    state.settings = { store, wa, msg };
    ls.set(KEY_SETTINGS, state.settings);
    render();
    closeSettings();
  }

  // ================== EXPORT / IMPORT ==================
  function exportCatalog(){
    const data = { products: state.products, settings: state.settings, exportedAt: new Date().toISOString() };
    const blob = new Blob([JSON.stringify(data, null, 2)], {type:'application/json'});
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url; a.download = 'catalogo-lupuleira.json'; a.click();
    URL.revokeObjectURL(url);
  }

  function importCatalog(file){
    const rd = new FileReader();
    rd.onload = e => {
      try{
        const data = JSON.parse(e.target.result);
        if(Array.isArray(data.products)) state.products = data.products;
        if(data.settings) state.settings = data.settings;
        ls.set(KEY_PRODUCTS, state.products);
        ls.set(KEY_SETTINGS, state.settings);
        render();
        alert('Catálogo importado com sucesso!');
      }catch(err){
        alert('Arquivo inválido.');
      }
    };
    rd.readAsText(file);
  }

  // ================== LISTENERS ==================
  document.addEventListener('DOMContentLoaded', () => {
    // Produto de exemplo se catálogo estiver vazio
    if(state.products.length === 0){
      state.products = [{
        id: crypto.randomUUID(),
        name: 'Pilsen Puro Malte',
        desc: 'Leve, refrescante e perfeita para qualquer ocasião.',
        price: moneyBR(10),
        sku: 'PIL-001',
        img: ''
      }];
      ls.set(KEY_PRODUCTS, state.products);
    }
    $$('#y').textContent = new Date().getFullYear();
    render();
  });

  // Barra de busca
  search.addEventListener('input', render);

  // FAB (adicionar)
  fab.addEventListener('click', () => openProductModal(null));

  // Modal produto – botões
  $$('#saveProduct').addEventListener('click', saveProduct);
  $$('#cancelProduct').addEventListener('click', closeProductModal);
  productModal.addEventListener('click', (e) => { if(e.target === productModal) closeProductModal(); });

  // Imagem (click/drag&drop)
  drop.addEventListener('click', ()=> pImagem.click());
  pImagem.addEventListener('change', e => handleFiles(e.target.files));
  drop.addEventListener('dragover', e => { e.preventDefault(); drop.style.opacity = .8; });
  drop.addEventListener('dragleave', () => drop.style.opacity = 1);
  drop.addEventListener('drop', e => { e.preventDefault(); drop.style.opacity = 1; handleFiles(e.dataTransfer.files); });

  // Configurações
  $$('#openSettings').addEventListener('click', openSettings);
  $$('#saveSettings').addEventListener('click', saveSettings);
  $$('#cancelSettings').addEventListener('click', closeSettings);
  settingsModal.addEventListener('click', (e) => { if(e.target === settingsModal) closeSettings(); });

  // Exportar/Importar
  $$('#exportJson').addEventListener('click', exportCatalog);
  $$('#importBtn').addEventListener('click', () => $$('#importJson').click());
  $$('#importJson').addEventListener('change', e => {
    const f = e.target.files && e.target.files[0]; if(f) importCatalog(f);
    e.target.value = '';
  });

  </script>
</body>
</html>
