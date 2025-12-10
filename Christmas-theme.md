replace assets/css/pages/punishments.css

_If you see question marks or incorrect symbols instead of snowflakes, you need to change your file to UTF-8 — that means **re-saving** it in UTF-8 format._

need clear cache!

demo: [https://mc.proserver.sk](https://mc.proserver.sk/)
``` * ============================================================================
 * LiteBansU – LED Winter Frost Theme
 * ============================================================================
 * Čistá zimná LED téma s padaním vločiek, modrým UI a fixnutým modalom.
 * ============================================================================ 
 */

/* ==============================
   ROOT PREMENNÉ – LED FARBY
   ============================== */
:root {
    /* LED farby */
    --led-blue: #4db8ff;
    --led-blue-dark: #1a7fcc;
    --led-glow: rgba(125, 210, 255, 0.7);

    /* Override základných farieb layoutu */
    --primary: #4db8ff;
    --accent: #0099ff;
    --gradient-start: #001933;
    --gradient-end: #000000;
}

/* ==============================
   ZÁKLAD POZADIA
   ============================== */
body.theme-dark {
    background: radial-gradient(circle at 30% 20%, #111827, #020617) !important;
    color: #e5f1ff !important;
    overflow-x: hidden;
}

/* Hero gradient fix – žiadna fialová */
.hero-gradient {
    background: linear-gradient(180deg, #0b1220, #020617) !important;
    opacity: 1 !important;
}

/* ==============================
   SNEH – LED WINTER
   ============================== */
@keyframes ledsnow1 {
    from { transform: translateY(-10vh) translateX(0); }
    to   { transform: translateY(110vh) translateX(-40px); }
}

@keyframes ledsnow2 {
    from { transform: translateY(-10vh) translateX(0); }
    to   { transform: translateY(110vh) translateX(60px); }
}

/* Vrstva 1 – menšie vločky */
body::before {
    content: "❄ ❅ ❆ ❄ ❅ ❆ ❄ ❅ ❆ ❄";
    position: fixed;
    top: -120px;
    left: 0;
    width: 100%;
    font-size: 22px;
    color: #e8f7ff;
    opacity: 0.55;
    letter-spacing: 100px;
    text-shadow: 0 0 8px var(--led-glow);
    animation: ledsnow1 14s linear infinite;
    pointer-events: none;
    z-index: 0;
}

/* Vrstva 2 – väčšie vločky */
body::after {
    content: "❆ ❄ ❅ ❆ ❄ ❅ ❆ ❄ ❅ ❆";
    position: fixed;
    top: -150px;
    left: 0;
    width: 100%;
    font-size: 28px;
    color: #dff6ff;
    opacity: 0.35;
    letter-spacing: 160px;
    text-shadow: 0 0 10px var(--led-glow);
    animation: ledsnow2 22s linear infinite;
    pointer-events: none;
    z-index: 0;
}

/* Ak existujú ďalšie overlay vrstvy (JS snow atď.) – zrušíme im klikateľnosť */
.hero-gradient::before,
.hero-gradient::after,
.main-content::before,
.main-content::after,
#snowfall-canvas,
.snowfall-container,
.snowflake {
    pointer-events: none !important;
    z-index: 0 !important;
}

/* ==============================
   NAVBAR – LED ŠTÝL
   ============================== */
.navbar-modern {
    background: linear-gradient(90deg, #111827, #020617) !important;
    border-bottom: 1px solid rgba(148, 163, 184, 0.2);
    box-shadow: 0 0 24px rgba(15, 23, 42, 0.9);
}

.navbar-brand span {
    color: #e5f1ff !important;
    font-weight: 600;
}

/* Links + text v menu */
.navbar-nav .nav-link,
.navbar-nav .nav-item .nav-link span {
    color: #cfeaff !important;
    font-weight: 500;
    transition: color 0.2s ease, text-shadow 0.2s ease, background 0.2s ease;
}

/* Ikonky v menu (Font Awesome) */
.navbar-nav .nav-link i,
.navbar-nav .nav-link .fa,
.navbar-nav .nav-link i::before,
.navbar-nav .nav-link .fa::before {
    color: #cfeaff !important;
    transition: color 0.2s ease, text-shadow 0.2s ease;
}

/* Hover */
.navbar-nav .nav-link:hover,
.navbar-nav .nav-link:hover span {
    color: var(--led-blue) !important;
    text-shadow: 0 0 8px var(--led-glow);
}

.navbar-nav .nav-link:hover i,
.navbar-nav .nav-link:hover .fa,
.navbar-nav .nav-link:hover i::before,
.navbar-nav .nav-link:hover .fa::before {
    color: var(--led-blue) !important;
}

/* Aktívna položka */
.nav-item.active .nav-link {
    background: linear-gradient(135deg, var(--led-blue), var(--led-blue-dark)) !important;
    color: #ffffff !important;
    border-radius: 10px;
    padding-inline: 12px !important;
    box-shadow: 0 0 16px var(--led-glow);
}

/* Ikona v aktívnej položke */
.nav-item.active .nav-link i,
.nav-item.active .nav-link .fa,
.nav-item.active .nav-link i::before,
.nav-item.active .nav-link .fa::before {
    color: #ffffff !important;
}

/* Badge v menu (počty) */
.navbar-nav .nav-link .badge {
    background: rgba(15, 23, 42, 0.9);
    border-radius: 999px;
    color: #e5f1ff;
    font-size: 0.7rem;
    border: 1px solid rgba(148, 163, 184, 0.4);
}

/* ==============================
   HLAVNÝ OBSAH / KARTY
   ============================== */
.main-content {
    position: relative;
    z-index: 1;
}

.card {
    background: radial-gradient(circle at top left, rgba(15,23,42,0.95), rgba(15,23,42,0.9)) !important;
    border-radius: 14px !important;
    border: 1px solid rgba(148, 163, 184, 0.25) !important;
    box-shadow: 0 10px 30px rgba(15, 23, 42, 0.85);
}

/* Stat karty hore (bans, mutes, warnings, kicks) – len jemne LED */
.stat-card-main {
    box-shadow: 0 8px 24px rgba(15, 23, 42, 0.9);
}

/* ==============================
   TABUĽKY – LED FROST
   ============================== */
.table-responsive {
    border-radius: 14px;
    border: 1px solid rgba(148, 163, 184, 0.3);
    background: rgba(15, 23, 42, 0.95);
    backdrop-filter: blur(6px);
    box-shadow: 0 0 20px rgba(15, 23, 42, 1), 0 0 18px rgba(125, 210, 255, 0.18);
    overflow: hidden;
}

.table {
    margin-bottom: 0;
    background: transparent;
    color: #e5f1ff;
}

.table thead {
    background: linear-gradient(90deg, rgba(15, 23, 42, 0.95), rgba(15, 23, 42, 0.9));
}

.table thead th {
    border-bottom: 1px solid rgba(148, 163, 184, 0.35);
    color: #e5f1ff !important;
    padding: 0.6rem 0.75rem;
    font-weight: 600;
    white-space: nowrap;
}

.table tbody td {
    border-top: 1px solid rgba(30, 64, 175, 0.25);
    padding: 0.55rem 0.75rem;
    color: #e5f1ff !important;
    vertical-align: middle;
    height: 52px;
}

/* Hover riadok */
.table tbody tr:hover {
    background: radial-gradient(circle at left, rgba(56, 189, 248, 0.18), rgba(15, 23, 42, 0.95));
    box-shadow: inset 3px 0 0 var(--led-blue);
}

/* Sort linky v hlavičke */
.sort-link {
    display: inline-flex;
    align-items: center;
    gap: 0.35rem;
    color: #e5f1ff !important;
    text-decoration: none;
    cursor: pointer;
    transition: color 0.2s ease, text-shadow 0.2s ease, transform 0.15s ease;
}

.sort-link i {
    font-size: 0.8rem;
    opacity: 0.7;
}

.sort-link:hover {
    color: var(--led-blue) !important;
    text-shadow: 0 0 6px var(--led-glow);
    transform: translateY(-1px);
}

.sort-link:hover i {
    opacity: 1;
}

/* ==============================
   PLAYER CELL – AVATAR + MENO
   ============================== */
.player-info {
    display: inline-flex !important;
    align-items: center !important;
    gap: 0.5rem;
    white-space: nowrap;
}

.player-info .avatar {
    width: 36px !important;
    height: 36px !important;
    border-radius: 8px;
    border: 2px solid var(--led-blue);
    box-shadow: 0 0 10px var(--led-glow);
    flex-shrink: 0;
}

.player-info .fw-bold {
    color: #e5f1ff !important;
    display: block;
}

.player-info small {
    color: #9ca3af !important;
    font-size: 0.75rem;
}

/* ==============================
   STATUS BADGE + BADGE COLORS
   ============================== */
.status-badge {
    font-size: 0.72rem;
    padding: 0.25rem 0.55rem;
    border-radius: 999px;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    font-weight: 700;
}

.status-badge.status-active {
    background: linear-gradient(135deg, #22c55e, #16a34a);
    color: #fff;
    box-shadow: 0 0 12px rgba(34, 197, 94, 0.6);
}

.status-badge.status-expired {
    background: linear-gradient(135deg, #64748b, #4b5563);
    color: #e5e7eb;
}

.status-badge.status-inactive {
    background: linear-gradient(135deg, #6b7280, #374151);
    color: #e5e7eb;
}

/* ==============================
   TLAČIDLÁ – LED GLOW
   ============================== */
.btn,
.pagination .btn,
.search-bar button,
.search-form button,
.btn-navbar {
    background: linear-gradient(135deg, var(--led-blue), var(--led-blue-dark)) !important;
    border: none !important;
    color: #ffffff !important;
    border-radius: 10px !important;
    box-shadow: 0 0 14px var(--led-glow);
    font-weight: 600;
    transition: transform 0.12s ease, box-shadow 0.12s ease, background 0.12s ease;
}

.btn:hover,
.pagination .btn:hover:not(.disabled),
.search-bar button:hover,
.search-form button:hover,
.btn-navbar:hover {
    background: linear-gradient(135deg, var(--led-blue-dark), var(--led-blue)) !important;
    transform: translateY(-1px);
    box-shadow: 0 0 18px var(--led-glow);
}

/* Sekundárne/outline tlačidlá – minimálne úpravy */
.btn-secondary,
.btn-outline-secondary {
    background: rgba(15, 23, 42, 0.9) !important;
    border: 1px solid rgba(148, 163, 184, 0.8) !important;
    color: #e5f1ff !important;
    box-shadow: none !important;
}

.btn-secondary:hover,
.btn-outline-secondary:hover {
    background: rgba(30, 64, 175, 0.85) !important;
    border-color: rgba(191, 219, 254, 1) !important;
}

/* Search input */
.search-bar input[type="text"],
.search-form input[type="search"] {
    background: rgba(15, 23, 42, 0.95);
    border-radius: 10px;
    border: 1px solid rgba(148, 163, 184, 0.45);
    color: #e5f1ff;
}

/* Pagination info */
.pagination-info {
    background: rgba(15, 23, 42, 0.95);
    border-radius: 999px;
    border: 1px solid rgba(148, 163, 184, 0.4);
    color: #cbd5f5;
}

/* Disabled pagination button */
.pagination .btn.disabled {
    opacity: 0.4 !important;
    box-shadow: none !important;
}


/* ==============================
   RESPONSIVE DOĽADENIE
   ============================== */
@media (max-width: 768px) {
    body::before {
        letter-spacing: 60px;
        font-size: 18px;
    }
    body::after {
        letter-spacing: 90px;
        font-size: 22px;
    }

    .navbar-modern {
        box-shadow: 0 0 18px rgba(15, 23, 42, 0.9);
    }
}
/* =========================================
   ABSOLÚTNY FIX Z-INDEX KONFLIKTU
   Reset stacking context pre layout vrstvu
   ========================================= */

main,
.main-content,
.container,
.wrapper,
.content,
.page-wrapper {
    position: static !important;
    z-index: auto !important;
}

/* Backdrop nad všetkým */
.modal-backdrop {
    z-index: 99998 !important;
}

/* Modal nad backdropom */
.modal {
    z-index: 99999 !important;
}

/* Obsah modalu úplne navrchu */
.modal-dialog,
.modal-content {
    z-index: 100000 !important;
}
/* =========================================
   LITEBANSU – ADMIN MODAL FIX (FINAL)
   ========================================= */

/* Sneh + dekorácie vždy pod obsahom aj pod modalom */
body::before,
body::after,
.hero-gradient::before,
.hero-gradient::after,
.main-content::before,
.main-content::after,
#snowfall-canvas,
.snowflake,
.snowfall-container {
    z-index: 1 !important;
    pointer-events: none !important;
}

/* Layout kontajnery nesmú mať vlastný stacking context nad modalom */
body.theme-dark main,
body.theme-dark .main-content,
body.theme-dark .container,
body.theme-dark .content-wrapper,
body.theme-dark .page-wrapper {
    position: static !important;
    z-index: auto !important;
}

/* BACKDROP – ako v stats */
.modal-backdrop {
    background: radial-gradient(circle at 30% 20%, rgba(15,23,42,0.96), rgba(15,23,42,0.98)) !important;
    opacity: 1 !important;
    backdrop-filter: blur(4px);
    z-index: 1050 !important;
}

/* MODAL nad backdropom */
.modal {
    z-index: 1060 !important;
    position: fixed !important;
    inset: 0;
    display: flex !important;
    align-items: flex-start;
    justify-content: center;
    padding-top: 80px;
    pointer-events: none; /* eventy idú na dialog/content */
}

/* Dialóg + obsah – klikateľné */
.modal-dialog {
    pointer-events: auto;
    max-width: 600px;
    width: 100%;
    margin: 0 auto;
}

.modal-content {
    background: radial-gradient(circle at top left, #020617, #020617) !important;
    border-radius: 16px !important;
    border: 1px solid rgba(148, 163, 184, 0.45) !important;
    box-shadow:
        0 24px 60px rgba(15, 23, 42, 0.95),
        0 0 25px rgba(125, 210, 255, 0.35);
    color: #e5f1ff !important;
}

/* Hlavička a päta – rovnaký štýl ako stats modal */
.modal-header,
.modal-footer {
    border-color: rgba(30, 64, 175, 0.55) !important;
    background: rgba(15, 23, 42, 0.98);
}

.modal-title {
    color: #e5f1ff !important;
    font-weight: 600;
}

/* Polia vo formulári */
.modal-content .form-control,
.modal-content input[type="text"],
.modal-content textarea,
.modal-content select {
    background: rgba(15, 23, 42, 0.95) !important;
    border: 1px solid rgba(148, 163, 184, 0.5) !important;
    color: #e5f1ff !important;
}

/* Tlačidlá v modale – použi LED tlačidlá z témy */
.modal-content .btn-primary,
.modal-content .btn-success,
.modal-content .btn-warning,
.modal-content .btn-danger {
    background: linear-gradient(135deg, var(--led-blue), var(--led-blue-dark)) !important;
    border: none !important;
    color: #ffffff !important;
    border-radius: 10px !important;
    box-shadow: 0 0 14px var(--led-glow);
    font-weight: 600;
}

.modal-content .btn-secondary,
.modal-content .btn-outline-secondary {
    background: rgba(15, 23, 42, 0.9) !important;
    border: 1px solid rgba(148, 163, 184, 0.8) !important;
    color: #e5f1ff !important;
}

/* Mobil – nech modal nie je nalepený na kraji */
@media (max-width: 768px) {
    .modal {
        padding-top: 40px;
    }
    .modal-dialog {
        margin: 0 10px;
    }
}


```