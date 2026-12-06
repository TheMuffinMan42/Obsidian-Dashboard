```dataviewjs
// Dashboard-Komorebi

const wrap = dv.container.createDiv({ cls: 'komo-quotes' });
const quotes = [
    { text: "We suffer more in imagination than in reality.", author: "-Seneca" },
    { text: "In the ashes all men are levelled. We're born unequal, we die equal.", author: "-Seneca" },
    { text: "Waste no more time arguing what a good man should be. Be One.", author: "-Marcus Aurelius" },
    { text: "Be tolerant with others and strict with yourself.", author: "-Marcus Aurelius"}
];
const pick = quotes[Math.floor(Math.random() * quotes.length)];
wrap.createDiv({ cls: 'komo-quote-text', text: pick.text });
wrap.createDiv({ cls: 'komo-quote-author', text: pick.author });

```
```dataviewjs
// Dashboard-Komorebi
// more dashboards → https://github.com/InlitX/Obsidian-Dashboard-Gallery

const wrap = dv.container.createDiv({ cls: 'komo-header-block' });
const hdr  = wrap.createDiv({ cls: 'komo-header' });

// ── BRAND (left) ─────────────────────────────
const brand = hdr.createDiv({ cls: 'komo-brand' });

const savedTitle  = localStorage.getItem('komo-title')  || 'Komorebi';
const savedMantra = localStorage.getItem('komo-mantra') || 'notes, thoughts & things that matter';

const titleEl = brand.createEl('div', {
    cls: 'komo-title',
    attr: { contenteditable: 'true', spellcheck: 'false', 'data-placeholder': 'KOMOREBI' }
});
titleEl.textContent = savedTitle;
titleEl.addEventListener('blur', () => {
    const v = titleEl.textContent.trim();
    if (v) localStorage.setItem('komo-title', v);
});

const mantraEl = brand.createEl('div', {
    cls: 'komo-mantra',
    attr: { contenteditable: 'true', spellcheck: 'false' }
});
mantraEl.textContent = savedMantra;
mantraEl.addEventListener('blur', () => {
    const v = mantraEl.textContent.trim();
    if (v) localStorage.setItem('komo-mantra', v);
});

// ── CLOCK (center) ────────────────────────────
const clk    = hdr.createDiv({ cls: 'komo-clock-block' });
const timeEl = clk.createDiv({ cls: 'komo-time' });
const dateEl = clk.createDiv({ cls: 'komo-date' });

function tick() {
    const now = new Date();
    const pad = n => String(n).padStart(2, '0');
    timeEl.textContent = `${pad(now.getHours())}:${pad(now.getMinutes())}:${pad(now.getSeconds())}`;
    const jpDate = now.toLocaleDateString('ja-JP', {
        year: 'numeric', month: 'long', day: 'numeric', weekday: 'long'
    });
    const enDate = now.toLocaleDateString('en-US', { month: 'short', day: 'numeric', year: 'numeric' });
    dateEl.innerHTML = `<span>${jpDate}</span><span class="komo-sep"> · </span><span class="komo-date-en">${enDate}</span>`;
}
tick();
setInterval(tick, 1000);

// ── RIGHT — GREETING + STATS ──────────────────
const rightHdr = hdr.createDiv({ cls: 'komo-header-right' });

const HOUR = new Date().getHours();
const GREETS = [
    { h: [0,5],  jp: 'late',    en: 'Still going?' },
    { h: [5,9],  jp: 'dawn',    en: 'New day, new flow.' },
    { h: [9,13], jp: 'morning', en: 'Peak focus. Engage.' },
    { h: [13,18],jp: 'afternoon',    en: 'Stay in the flow.' },
    { h: [18,21],jp: 'dusk',    en: 'Review your progress.' },
    { h: [21,24],jp: 'night',   en: 'Wind down. Reflect.' }
];
const G = GREETS.find(g => HOUR >= g.h[0] && HOUR < g.h[1]) || GREETS[5];
const gEl = rightHdr.createDiv({ cls: 'komo-greeting' });
gEl.createEl('span', { cls: 'komo-greet-jp', text: G.jp });
gEl.createEl('span', { cls: 'komo-greet-en', text: G.en });

// Vault stats
const statsRow = rightHdr.createDiv({ cls: 'komo-stats-row' });
const pages  = dv.pages();
const tasks  = pages.file.tasks;
const doneN  = tasks.where(t => t.completed).length;
const openN  = tasks.where(t => !t.completed).length;

[
    { n: pages.length, l: 'notes' },
    { n: openN,        l: 'open'  },
    { n: doneN,        l: 'done'  },
].forEach(({ n, l }) => {
    const p = statsRow.createDiv({ cls: 'komo-pill' });
    p.createDiv({ cls: 'komo-pill-num', text: n.toString() });
    p.createDiv({ cls: 'komo-pill-lbl', text: l });
});

// Thin sakura divider
wrap.createDiv({ cls: 'komo-divider' });
```
```dataviewjs
// Dashboard-Komorebi
// more dashboards → https://github.com/InlitX/Obsidian-Dashboard-Gallery

const wrap  = dv.container.createDiv({ cls: 'komo-grid-block' });
const grid  = wrap.createDiv({ cls: 'komo-grid' });

// ══════════════════════════════════════════════
//  LEFT COLUMN
// ══════════════════════════════════════════════
const colL = grid.createDiv({ cls: 'komo-col-left' });

// ── SYSTEM CARD ──────────────────────────────
const sysCard = colL.createDiv({ cls: 'komo-card komo-sys-card' });
sysCard.createDiv({ cls: 'komo-label', text: 'system' });

const ACTIONS = [
    { icon: 'calendar',    lbl: 'daily',   em: '☼' },
    { icon: 'search',      lbl: 'search',  cmd: 'global-search:open',        em: '⌕' },
    { icon: 'share-2',     lbl: 'graph',   cmd: 'graph:open',                em: '⌬' },
    { icon: 'file-plus',   lbl: 'new',     cmd: 'file-explorer:new-file',    em: '＋' },
    { icon: 'zap',         lbl: 'quick',   cmd: 'quickadd:runQuickAdd',      em: '»' },
    { icon: 'terminal',    lbl: 'cmds',    cmd: 'command-palette:open',      em: '⌘' },
];

const actGrid = sysCard.createDiv({ cls: 'komo-act-grid' });
ACTIONS.forEach(a => {
    const btn = actGrid.createDiv({ cls: 'komo-act-btn' });
    const ico = btn.createDiv({ cls: 'komo-act-icon' });
    try { setIcon(ico, a.icon); } catch(e) { ico.textContent = a.em; }
    btn.createDiv({ cls: 'komo-act-lbl', text: a.lbl });
    btn.addEventListener('click', () => {
        if (a.lbl === 'daily') {
            const today = new Date();
            const dateStr = today.toISOString().split('T')[0];
            const fileName = dateStr + '.md';
            const existingFile = app.vault.getAbstractFileByPath(fileName);
            if (existingFile) {
                app.workspace.openLinkText(fileName, '', false);
                new Notice('📅 Opened: ' + fileName);
            } else {
                app.vault.create(fileName, '# ' + today.toLocaleDateString() + '\n\n').then(() => {
                    app.workspace.openLinkText(fileName, '', false);
                    new Notice('📅 Created: ' + fileName);
                });
            }
            return;
        }
        try {
            if (!app.commands.commands[a.cmd]) {
                if (a.lbl === 'quick') new Notice('⚡ QuickAdd plugin not installed');
                else new Notice(`Command "${a.lbl}" not available`);
                return;
            }
            app.commands.executeCommandById(a.cmd);
        } catch(e) {
            new Notice(`Failed to run: ${a.lbl}`);
        }
    });
});

// ── WEATHER WIDGET (BIG) ─────────────────────
const weatherCard = colL.createDiv({ cls: 'komo-card komo-weather-card komo-big-widget' });

async function renderWeather() {
    const savedApiKey = localStorage.getItem('komo-weather-api-key') || '';
    const savedCity = localStorage.getItem('komo-weather-city') || 'london';
    const savedUnits = localStorage.getItem('komo-weather-units') || 'metric';
    const savedLang = localStorage.getItem('komo-weather-lang') || 'en';

    weatherCard.innerHTML = '';
    weatherCard.createDiv({ cls: 'komo-label', text: 'weather' });

    // Settings button
    const settingsBtn = weatherCard.createDiv({ cls: 'komo-weather-settings' });
    try { setIcon(settingsBtn, 'settings'); } catch(e) { settingsBtn.textContent = '⚙'; }
    settingsBtn.addEventListener('click', showWeatherSettings);

    const weatherContent = weatherCard.createDiv({ cls: 'komo-weather-content' });

    if (!savedApiKey) {
        const setupMsg = weatherContent.createDiv({ cls: 'komo-weather-setup' });
        setupMsg.innerHTML = '<div class="komo-weather-big-icon">☁</div><div>configure weather</div>';
        setupMsg.addEventListener('click', showWeatherSettings);
        return;
    }

    try {
        const url = `https://api.openweathermap.org/data/2.5/weather?q=${savedCity}&units=${savedUnits}&lang=${savedLang}&appid=${savedApiKey}`;
        const response = await fetch(url);
        if (!response.ok) throw new Error('Weather error');
        const data = await response.json();

        const temp = Math.round(data.main.temp);
        const iconCode = data.weather[0].icon;
        const description = data.weather[0].description;
        const city = data.name;

        const mainRow = weatherContent.createDiv({ cls: 'komo-weather-main-big' });
        const iconEl = mainRow.createDiv({ cls: 'komo-weather-big-icon' });
        iconEl.innerHTML = getWeatherIcon(iconCode);

        const tempWrap = mainRow.createDiv({ cls: 'komo-weather-temp-wrap' });
        tempWrap.createDiv({ cls: 'komo-weather-temp-big', text: `${temp}°` });
        tempWrap.createDiv({ cls: 'komo-weather-city-big', text: city });

        weatherContent.createDiv({ cls: 'komo-weather-desc-big', text: description });

    } catch (e) {
        weatherContent.createDiv({ cls: 'komo-weather-error', text: '⚠ weather unavailable' });
    }
}

function getWeatherIcon(code) {
    const icons = {
        '01d': '☀', '01n': '☽',
        '02d': '⛅', '02n': '☁',
        '03d': '☁', '03n': '☁',
        '04d': '☁', '04n': '☁',
        '09d': '🌧', '09n': '🌧',
        '10d': '🌦', '10n': '🌧',
        '11d': '⚡', '11n': '⚡',
        '13d': '❄', '13n': '❄',
        '50d': '🌫', '50n': '🌫'
    };
    return icons[code] || '◌';
}

function showWeatherSettings() {
    const overlay = document.body.createDiv({ cls: 'komo-modal-overlay' });
    const modal = overlay.createDiv({ cls: 'komo-modal' });

    modal.createDiv({ cls: 'komo-modal-title', text: 'weather settings' });

    const form = modal.createDiv({ cls: 'komo-card-form' });

    const apiRow = form.createDiv({ cls: 'komo-form-row' });
    apiRow.createEl('label', { text: 'openweathermap api key' });
    const apiInput = apiRow.createEl('input', {
        cls: 'komo-modal-search',
        type: 'password',
        attr: { placeholder: 'your api key...', value: localStorage.getItem('komo-weather-api-key') || '' }
    });

    const cityRow = form.createDiv({ cls: 'komo-form-row' });
    cityRow.createEl('label', { text: 'city' });
    const cityInput = cityRow.createEl('input', {
        cls: 'komo-modal-search',
        attr: { placeholder: 'city name...', value: localStorage.getItem('komo-weather-city') || 'barcelona' }
    });

    const unitRow = form.createDiv({ cls: 'komo-form-row' });
    unitRow.createEl('label', { text: 'units' });
    const unitSelect = unitRow.createEl('select', { cls: 'komo-modal-search' });
    ['metric', 'imperial', 'kelvin'].forEach(u => {
        const opt = unitSelect.createEl('option', { text: u, value: u });
        if (u === (localStorage.getItem('komo-weather-units') || 'metric')) opt.selected = true;
    });

    const btns = modal.createDiv({ cls: 'komo-modal-btns' });
    const cancelBtn = btns.createEl('button', { cls: 'komo-modal-btn komo-btn-cancel', text: 'cancel' });
    const saveBtn = btns.createEl('button', { cls: 'komo-modal-btn komo-btn-save', text: 'save' });

    cancelBtn.addEventListener('click', () => overlay.remove());
    saveBtn.addEventListener('click', () => {
        localStorage.setItem('komo-weather-api-key', apiInput.value.trim());
        localStorage.setItem('komo-weather-city', cityInput.value.trim() || 'barcelona');
        localStorage.setItem('komo-weather-units', unitSelect.value);
        renderWeather();
        overlay.remove();
    });

    overlay.addEventListener('click', e => { if (e.target === overlay) overlay.remove(); });
}

renderWeather();

// ══════════════════════════════════════════════
//  CENTER — RELATED CARDS (BIG)
// ══════════════════════════════════════════════
const colC    = grid.createDiv({ cls: 'komo-col-center' });
const cardsCard = colC.createDiv({ cls: 'komo-card komo-cards-card' });

// Header with add button
const cardsHdr = cardsCard.createDiv({ cls: 'komo-cards-hdr' });
cardsHdr.createDiv({ cls: 'komo-label', text: 'Maps of Content' });

const addCardBtn = cardsHdr.createDiv({ cls: 'komo-add-card-btn', text: '+ add' });
addCardBtn.addEventListener('click', showAddCardModal);

// Cards container
const cardsContainer = cardsCard.createDiv({ cls: 'komo-cards-container komo-cards-big' });

// Load cards from localStorage
let cards = JSON.parse(localStorage.getItem('komo-cards') || '[]');

// Get all available files for dropdown
function getAllFiles() {
    return app.vault.getMarkdownFiles()
        .map(f => ({ name: f.name, path: f.path }))
        .sort((a, b) => a.name.localeCompare(b.name));
}

// Get all image files in the vault for the image dropdown
function getAllImages() {
    const exts = ['png', 'jpg', 'jpeg', 'gif', 'webp', 'svg', 'avif'];
    return app.vault.getFiles()
        .filter(f => exts.includes(f.extension.toLowerCase()))
        .map(f => ({ name: f.name, path: f.path }))
        .sort((a, b) => a.path.localeCompare(b.path));
}

// Build a single card DOM element
function buildCardEl(card, idx) {
    const cardEl = document.createElement('div');
    cardEl.className = 'komo-related-card komo-card-big';
    cardEl.dataset.cardIdx = idx;

    const imgWrap = document.createElement('div');
    imgWrap.className = 'komo-card-img-wrap-big';
    if (card.image) {
        const img = document.createElement('img');
        img.className = 'komo-card-img-big';
        if (card.image.startsWith('http://') || card.image.startsWith('https://')) {
            img.src = card.image;
        } else {
            try { img.src = app.vault.adapter.getResourcePath(card.image); }
            catch(e) { img.src = card.image; }
        }
        img.onerror = () => { imgWrap.innerHTML = ''; imgWrap.textContent = '◻'; };
        imgWrap.appendChild(img);
    } else {
        imgWrap.textContent = '◻';
    }
    cardEl.appendChild(imgWrap);

    const content = document.createElement('div');
    content.className = 'komo-card-content-big';
    const titleEl2 = document.createElement('div');
    titleEl2.className = 'komo-card-title-big';
    titleEl2.textContent = card.title;
    content.appendChild(titleEl2);
    cardEl.appendChild(content);

    const actions = document.createElement('div');
    actions.className = 'komo-card-actions';
    const editBtn = document.createElement('div');
    editBtn.className = 'komo-card-action';
    editBtn.textContent = '✎';
    const delBtn2 = document.createElement('div');
    delBtn2.className = 'komo-card-action komo-card-del';
    delBtn2.textContent = '✕';
    actions.appendChild(editBtn);
    actions.appendChild(delBtn2);
    cardEl.appendChild(actions);

    editBtn.addEventListener('click', (e) => { e.stopPropagation(); editCard(idx); });
    delBtn2.addEventListener('click', (e) => { e.stopPropagation(); deleteCard(idx); });

    if (card.link) {
        cardEl.addEventListener('click', () => app.workspace.openLinkText(card.link, '', false));
        cardEl.style.cursor = 'pointer';
    }
    return cardEl;
}

// Full render — only called on first load
function renderCards() {
    cardsContainer.innerHTML = '';
    if (cards.length === 0) {
        const empty = cardsContainer.createDiv({ cls: 'komo-cards-empty' });
        empty.createEl('span', { cls: 'komo-empty-icon', text: '◻' });
        empty.createEl('span', { text: 'no cards yet — click +add to create one' });
        return;
    }
    cards.forEach((card, idx) => cardsContainer.appendChild(buildCardEl(card, idx)));
}

// Surgical update — replaces only ONE card node, never touches others
function patchCard(idx) {
    cards = JSON.parse(localStorage.getItem('komo-cards') || '[]');
    if (!cardsContainer.isConnected) { renderCards(); return; }

    const existing = cardsContainer.querySelector(`[data-card-idx="${idx}"]`);
    if (existing) {
        const newEl = buildCardEl(cards[idx], idx);
        cardsContainer.replaceChild(newEl, existing);
    } else {
        // Card is new — append it and remove empty placeholder if present
        const empty = cardsContainer.querySelector('.komo-cards-empty');
        if (empty) empty.remove();
        cardsContainer.appendChild(buildCardEl(cards[idx], idx));
    }
    // Re-index all cards so their idx stays correct after any reorder
    Array.from(cardsContainer.children).forEach((el, i) => { el.dataset.cardIdx = i; });
}

function showAddCardModal() {
    const overlay = document.body.createDiv({ cls: 'komo-modal-overlay' });
    const modal = overlay.createDiv({ cls: 'komo-modal komo-card-modal' });

    modal.createDiv({ cls: 'komo-modal-title', text: 'create card' });

    const form = modal.createDiv({ cls: 'komo-card-form' });

    const titleRow = form.createDiv({ cls: 'komo-form-row' });
    titleRow.createEl('label', { text: 'title' });
    const titleInput = titleRow.createEl('input', {
        cls: 'komo-modal-search',
        attr: { placeholder: 'card name...', type: 'text' }
    });

    const imgRow = form.createDiv({ cls: 'komo-form-row' });
    imgRow.createEl('label', { text: 'image' });
    const imgSelect = imgRow.createEl('select', { cls: 'komo-modal-search' });
    imgSelect.createEl('option', { text: '-- no image --', value: '' });
    getAllImages().forEach(f => imgSelect.createEl('option', { text: f.path, value: f.path }));

    const linkRow = form.createDiv({ cls: 'komo-form-row' });
    linkRow.createEl('label', { text: 'link to note' });
    const linkSelect = linkRow.createEl('select', { cls: 'komo-modal-search' });
    linkSelect.createEl('option', { text: '-- no link --', value: '' });
    getAllFiles().forEach(f => linkSelect.createEl('option', { text: f.name, value: f.path }));

    const btns = modal.createDiv({ cls: 'komo-modal-btns' });
    const cancelBtn = btns.createEl('button', { cls: 'komo-modal-btn komo-btn-cancel', text: 'cancel' });
    const saveBtn = btns.createEl('button', { cls: 'komo-modal-btn komo-btn-save', text: 'create' });

    cancelBtn.addEventListener('click', () => overlay.remove());
    saveBtn.addEventListener('click', () => {
        const newCard = {
            id: Date.now(),
            title: titleInput.value.trim() || 'untitled',
            image: imgSelect.value,
            link: linkSelect.value
        };
        cards.push(newCard);
        localStorage.setItem('komo-cards', JSON.stringify(cards));
        overlay.remove();
        patchCard(cards.length - 1);
    });

    titleInput.focus();
    overlay.addEventListener('click', e => { if (e.target === overlay) overlay.remove(); });
}

function editCard(idx) {
    const card = cards[idx];
    const overlay = document.body.createDiv({ cls: 'komo-modal-overlay' });
    const modal = overlay.createDiv({ cls: 'komo-modal komo-card-modal' });

    modal.createDiv({ cls: 'komo-modal-title', text: 'edit card' });

    const form = modal.createDiv({ cls: 'komo-card-form' });

    const titleRow = form.createDiv({ cls: 'komo-form-row' });
    titleRow.createEl('label', { text: 'title' });
    const titleInput = titleRow.createEl('input', {
        cls: 'komo-modal-search',
        attr: { placeholder: 'card name...', type: 'text', value: card.title }
    });

    const imgRow = form.createDiv({ cls: 'komo-form-row' });
    imgRow.createEl('label', { text: 'image' });
    const imgSelect = imgRow.createEl('select', { cls: 'komo-modal-search' });
    imgSelect.createEl('option', { text: '-- no image --', value: '' });
    const allImages = getAllImages();
    allImages.forEach(f => {
        const opt = imgSelect.createEl('option', { text: f.path, value: f.path });
        if (f.path === card.image) opt.selected = true;
    });
    // Keep an older image (e.g. a web URL) so saving doesn't wipe it
    if (card.image && !allImages.some(f => f.path === card.image)) {
        const opt = imgSelect.createEl('option', { text: card.image, value: card.image });
        opt.selected = true;
    }

    // File selector dropdown
    const linkRow = form.createDiv({ cls: 'komo-form-row' });
    linkRow.createEl('label', { text: 'link to note' });

    const linkSelect = linkRow.createEl('select', { cls: 'komo-modal-search' });
    linkSelect.createEl('option', { text: '-- no link --', value: '' });

    const allFiles = getAllFiles();
    allFiles.forEach(f => {
        const opt = linkSelect.createEl('option', { text: f.name, value: f.path });
        if (f.path === card.link) opt.selected = true;
    });

    const btns = modal.createDiv({ cls: 'komo-modal-btns' });
    const cancelBtn = btns.createEl('button', { cls: 'komo-modal-btn komo-btn-cancel', text: 'cancel' });
    const saveBtn = btns.createEl('button', { cls: 'komo-modal-btn komo-btn-save', text: 'save' });
    const delBtn = btns.createEl('button', { cls: 'komo-modal-btn komo-btn-delete', text: 'delete' });

    cancelBtn.addEventListener('click', () => overlay.remove());
    saveBtn.addEventListener('click', () => {
        cards[idx] = {
            ...card,
            title: titleInput.value.trim() || 'untitled',
            image: imgSelect.value,
            link: linkSelect.value
        };
        localStorage.setItem('komo-cards', JSON.stringify(cards));
        overlay.remove();
        patchCard(idx);
    });
    delBtn.addEventListener('click', () => {
        // Remove the DOM node directly — no full re-render needed
        const el = cardsContainer.querySelector(`[data-card-idx="${idx}"]`);
        if (el) el.remove();
        cards.splice(idx, 1);
        localStorage.setItem('komo-cards', JSON.stringify(cards));
        overlay.remove();
        // Re-index remaining cards
        Array.from(cardsContainer.children).forEach((e, i) => { e.dataset.cardIdx = i; });
        if (cards.length === 0) {
            const empty = cardsContainer.createDiv({ cls: 'komo-cards-empty' });
            empty.createEl('span', { cls: 'komo-empty-icon', text: '◻' });
            empty.createEl('span', { text: 'no cards yet — click +add to create one' });
        }
    });

    overlay.addEventListener('click', e => { if (e.target === overlay) overlay.remove(); });
}

function showConfirmModal(message, onConfirm, onCancel) {
    const overlay = document.body.createDiv({ cls: 'komo-modal-overlay' });
    const modal = overlay.createDiv({ cls: 'komo-modal komo-confirm-modal' });

    const content = modal.createDiv({ cls: 'komo-confirm-content' });
    content.createDiv({ cls: 'komo-confirm-icon', text: '⚠' });
    content.createDiv({ cls: 'komo-confirm-title', text: 'confirm deletion' });
    content.createDiv({ cls: 'komo-confirm-message', text: message });

    const btns = modal.createDiv({ cls: 'komo-modal-btns' });
    const cancelBtn = btns.createEl('button', { cls: 'komo-modal-btn komo-btn-cancel', text: 'cancel' });
    const confirmBtn = btns.createEl('button', { cls: 'komo-modal-btn komo-btn-delete', text: 'delete' });

    cancelBtn.addEventListener('click', () => {
        overlay.remove();
        if (onCancel) onCancel();
    });

    confirmBtn.addEventListener('click', () => {
        overlay.remove();
        if (onConfirm) onConfirm();
    });

    overlay.addEventListener('click', e => {
        if (e.target === overlay) {
            overlay.remove();
            if (onCancel) onCancel();
        }
    });
}

function deleteCard(idx) {
    const card = cards[idx];
    showConfirmModal(`delete "${card.title}"?`, () => {
        const el = cardsContainer.querySelector(`[data-card-idx="${idx}"]`);
        if (el) el.remove();
        cards.splice(idx, 1);
        localStorage.setItem('komo-cards', JSON.stringify(cards));
        Array.from(cardsContainer.children).forEach((e, i) => { e.dataset.cardIdx = i; });
        if (cards.length === 0) {
            const empty = cardsContainer.createDiv({ cls: 'komo-cards-empty' });
            empty.createEl('span', { cls: 'komo-empty-icon', text: '◻' });
            empty.createEl('span', { text: 'no cards yet — click +add to create one' });
        }
    });
}

renderCards();

// Thin sakura divider
wrap.createDiv({ cls: 'komo-divider' });
```
```dataviewjs
// Dashboard-Komorebi: to-do list (left) + note search (right)

// ── Row that holds both boxes side by side ──
const pair = dv.container.createDiv({ cls: 'komo-bottom-pair' });

// ══════════════════════════════════════════════
//  LEFT: TO DO
// ══════════════════════════════════════════════
const todoBox = pair.createDiv({ cls: 'komo-card komo-todo' });
todoBox.createDiv({ cls: 'komo-label', text: 'to do' });

let todos = [];
try {
    todos = JSON.parse(localStorage.getItem('komo-todos') || '[]');
} catch (e) {
    todos = [];
}

function saveTodos() {
    localStorage.setItem('komo-todos', JSON.stringify(todos));
}

const input = todoBox.createEl('input', {
    cls: 'komo-todo-input',
    attr: { type: 'text', placeholder: 'add a task and press enter...', spellcheck: 'false' }
});
const listEl = todoBox.createDiv({ cls: 'komo-todo-list' });

function renderTodos() {
    listEl.innerHTML = '';

    if (todos.length === 0) {
        listEl.createDiv({ cls: 'komo-todo-empty', text: 'All caught up :)' });
        return;
    }

    todos.forEach((t, idx) => {
        const row = listEl.createDiv({ cls: 'komo-todo-row' });
        row.classList.toggle('komo-todo-done', t.done);

        const box = row.createEl('input', { cls: 'komo-todo-check', attr: { type: 'checkbox' } });
        box.checked = t.done;
        box.addEventListener('change', () => {
            t.done = box.checked;
            row.classList.toggle('komo-todo-done', t.done);
            saveTodos();
        });

        const label = row.createDiv({ cls: 'komo-todo-text', text: t.text });
        label.addEventListener('click', () => box.click());

        const del = row.createDiv({ cls: 'komo-todo-del', text: '✕' });
        del.addEventListener('click', () => {
            todos.splice(idx, 1);
            saveTodos();
            renderTodos();
        });
    });
}

input.addEventListener('keydown', e => {
    if (e.key !== 'Enter' || e.isComposing) return;
    const text = input.value.trim();
    if (!text) return;
    todos.push({ text: text, done: false });
    saveTodos();
    input.value = '';
    renderTodos();
});

renderTodos();

// ══════════════════════════════════════════════
//  RIGHT: SEARCH 
// ══════════════════════════════════════════════
const MAX_RESULTS = 5;   // how many matches to show at most

const searchBox = pair.createDiv({ cls: 'komo-card komo-search-box' });
searchBox.createDiv({ cls: 'komo-label', text: 'search' });

const field = searchBox.createDiv({ cls: 'komo-search-field' });
const searchInput = field.createEl('input', {
    cls: 'komo-search-input',
    attr: { type: 'text', placeholder: 'search notes...', spellcheck: 'false' }
});

document.querySelectorAll('.komo-search-results').forEach(el => el.remove());
const results = document.body.createDiv({ cls: 'komo-search-results' });

let matches = [];
let active = -1;

function closeResults() {
    results.classList.remove('komo-search-open');
    results.innerHTML = '';
    matches = [];
    active = -1;
}

function openNote(file) {
    app.workspace.openLinkText(file.path, '', false);
    searchInput.value = '';
    closeResults();
    searchInput.blur();
}

function positionResults() {
    const r = searchInput.getBoundingClientRect();
    results.style.left = r.left + 'px';
    results.style.width = r.width + 'px';

    const spaceBelow = window.innerHeight - r.bottom;
    const spaceAbove = r.top;
    if (spaceBelow < 340 && spaceAbove > spaceBelow) {
        results.style.top = 'auto';
        results.style.bottom = (window.innerHeight - r.top + 4) + 'px';
    } else {
        results.style.bottom = 'auto';
        results.style.top = (r.bottom + 4) + 'px';
    }
}

function onPageMove(e) {
    if (!searchInput.isConnected) {          
        results.remove();
        window.removeEventListener('resize', onPageMove);
        document.removeEventListener('scroll', onPageMove, true);
        return;
    }
    if (e.target && results.contains(e.target)) return;
    closeResults();
}
window.addEventListener('resize', onPageMove);
document.addEventListener('scroll', onPageMove, true);

function highlightActive() {
    Array.from(results.children).forEach((el, i) => {
        el.classList.toggle('komo-search-active', i === active);
        if (i === active) el.scrollIntoView({ block: 'nearest' });
    });
}

function runSearch() {
    const q = searchInput.value.trim().toLowerCase();
    if (!q) { closeResults(); return; }

    results.innerHTML = '';

    matches = app.vault.getMarkdownFiles()
        .filter(f => f.basename.toLowerCase().includes(q))
        .sort((a, b) => {
            // names that START with what you typed come first
            const aStarts = a.basename.toLowerCase().startsWith(q) ? 0 : 1;
            const bStarts = b.basename.toLowerCase().startsWith(q) ? 0 : 1;
            if (aStarts !== bStarts) return aStarts - bStarts;
            return a.basename.localeCompare(b.basename);
        })
        .slice(0, MAX_RESULTS);

    results.classList.add('komo-search-open');
    positionResults();

    if (matches.length === 0) {
        results.createDiv({ cls: 'komo-search-empty', text: 'no matches' });
        active = -1;
        return;
    }

    matches.forEach((f, i) => {
        const row = results.createDiv({ cls: 'komo-search-item' });
        row.createDiv({ cls: 'komo-search-name', text: f.basename });
        const folder = f.parent && f.parent.path !== '/' ? f.parent.path : '';
        if (folder) row.createDiv({ cls: 'komo-search-path', text: folder });

        // mousedown (not click) so the input doesn't lose focus first
        row.addEventListener('mousedown', e => { e.preventDefault(); openNote(f); });
        row.addEventListener('mouseenter', () => { active = i; highlightActive(); });
    });

    active = 0;
    highlightActive();
}

searchInput.addEventListener('input', runSearch);
searchInput.addEventListener('focus', runSearch);
searchInput.addEventListener('blur', closeResults);

searchInput.addEventListener('keydown', e => {
    if (e.isComposing) return;
    if (e.key === 'ArrowDown' && matches.length) {
        e.preventDefault();
        active = (active + 1) % matches.length;
        highlightActive();
    } else if (e.key === 'ArrowUp' && matches.length) {
        e.preventDefault();
        active = (active - 1 + matches.length) % matches.length;
        highlightActive();
    } else if (e.key === 'Enter' && matches[active]) {
        e.preventDefault();
        openNote(matches[active]);
    } else if (e.key === 'Escape') {
        closeResults();
        searchInput.blur();
    }
});
```
