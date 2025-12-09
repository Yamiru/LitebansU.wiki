replace assets/css/pages/punishments.css

```/**
 * ============================================================================
 * LiteBansU 
 * ============================================================================
 * 
 * Plugin Name:   LiteBansU
 * Description:   A modern, secure, and responsive web interface for LiteBans punishment management system.
 * Version:       3.5
 * Market URI:    https://builtbybit.com/resources/litebansu-litebans-website.69448/
 * Author URI:    https://yamiru.com
 * License:       MIT
 * License URI:   https://opensource.org/licenses/MIT
 * Repository:    https://github.com/Yamiru/LitebansU/
 * ============================================================================
 */

/* 🎄 Christmas Edition 🎄 */ 

/* ========================
   VIANOČNÉ FARBY & PREMENNÉ
   ======================== */
:root {
    --christmas-red: #c41e3a;
    --christmas-green: #165b33;
    --christmas-gold: #ffd700;
    --christmas-silver: #c0c0c0;
    --christmas-white: #f8f9fa;
    --christmas-dark-red: #8b1e2f;
    --christmas-dark-green: #0d3d22;
    --christmas-light-red: #ff4458;
    --christmas-light-green: #2e8b57;
    --snow-white: #ffffff;
}

/* ========================
   SNEHOVÉ VLOČKY ANIMÁCIA
   ======================== */
@keyframes snowfall {
    0% {
        transform: translateY(-10vh) translateX(0) rotate(0deg);
        opacity: 0;
    }
    10% {
        opacity: 1;
    }
    90% {
        opacity: 1;
    }
    100% {
        transform: translateY(110vh) translateX(100px) rotate(360deg);
        opacity: 0;
    }
}

@keyframes snowfall-slow {
    0% {
        transform: translateY(-10vh) translateX(0) rotate(0deg);
        opacity: 0;
    }
    10% {
        opacity: 0.8;
    }
    90% {
        opacity: 0.8;
    }
    100% {
        transform: translateY(110vh) translateX(-80px) rotate(-360deg);
        opacity: 0;
    }
}

/* Snehové vločky overlay */
body::before {
    content: "❄ ❄ ❄ ❄ ❄ ❄ ❄ ❄ ❄ ❄ ❄ ❄ ❄ ❄ ❄";
    position: fixed;
    top: -50px;
    left: 0;
    width: 100%;
    font-size: 24px;
    color: var(--snow-white);
    opacity: 0.6;
    pointer-events: none;
    z-index: 9999;
    animation: snowfall 15s linear infinite;
    letter-spacing: 80px;
    text-shadow: 0 0 5px rgba(255, 255, 255, 0.8);
}

body::after {
    content: "❅ ❅ ❅ ❅ ❅ ❅ ❅ ❅ ❅ ❅ ❅ ❅";
    position: fixed;
    top: -100px;
    left: 0;
    width: 100%;
    font-size: 32px;
    color: var(--snow-white);
    opacity: 0.4;
    pointer-events: none;
    z-index: 9998;
    animation: snowfall-slow 20s linear infinite;
    letter-spacing: 120px;
    text-shadow: 0 0 8px rgba(255, 255, 255, 0.9);
}

/* ========================
   VIANOČNÉ SVETIELKA
   ======================== */
@keyframes twinkle {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.3; }
}

@keyframes lights {
    0% { color: var(--christmas-red); }
    25% { color: var(--christmas-gold); }
    50% { color: var(--christmas-green); }
    75% { color: var(--christmas-gold); }
    100% { color: var(--christmas-red); }
}

/* Page Header s vianočnými dekoráciami */
.punishments-page h1 {
    display: flex;
    align-items: center;
    gap: var(--space-sm);
    margin-bottom: var(--space-xl);
    position: relative;
    padding: var(--space-md);
    background: linear-gradient(135deg, var(--christmas-dark-red) 0%, var(--christmas-dark-green) 100%);
    border-radius: var(--radius-lg);
    color: var(--christmas-white) !important;
    box-shadow: 0 4px 20px rgba(196, 30, 58, 0.3);
}

.punishments-page h1::before {
    content: "🎄";
    font-size: 1.5em;
    margin-right: 0.3em;
    animation: twinkle 2s ease-in-out infinite;
}

.punishments-page h1::after {
    content: "🎅";
    font-size: 1.2em;
    margin-left: auto;
    animation: twinkle 2.5s ease-in-out infinite;
}

/* ========================
   TABLE STYLES - VIANOČNÉ
   ======================== */
.table-responsive {
    border-radius: var(--radius-lg);
    box-shadow: 0 8px 30px rgba(196, 30, 58, 0.2);
    overflow: auto;
    background: linear-gradient(180deg, rgba(22, 91, 51, 0.1) 0%, rgba(196, 30, 58, 0.05) 100%);
    -webkit-overflow-scrolling: touch;
    border: 2px solid var(--christmas-gold);
    position: relative;
}

.table-responsive::before {
    content: "🌟";
    position: absolute;
    top: 10px;
    right: 10px;
    font-size: 20px;
    animation: twinkle 1.5s ease-in-out infinite;
    z-index: 1;
}

.table {
    margin-bottom: 0;
    background: var(--table-bg);
    table-layout: auto;
}

.table thead {
    background: linear-gradient(135deg, var(--christmas-red) 0%, var(--christmas-dark-red) 100%);
    position: sticky;
    top: 0;
    z-index: 10;
    border-bottom: 3px solid var(--christmas-gold);
}

.table thead th {
    background: transparent;
    color: var(--christmas-white) !important;
    border-bottom: 2px solid var(--christmas-gold);
    padding: var(--space-sm);
    vertical-align: middle;
    white-space: nowrap;
    text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
    font-weight: 700;
}

/* Sortovací linky - vianočné */
.sort-link {
    color: var(--christmas-white) !important;
    text-decoration: none;
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    cursor: pointer;
    transition: all var(--transition-fast);
}

.sort-link:hover {
    color: var(--christmas-gold) !important;
    transform: scale(1.05);
}

.sort-link i {
    font-size: 0.875rem;
    opacity: 0.8;
    transition: all var(--transition-fast);
}

.sort-link:hover i {
    opacity: 1;
    color: var(--christmas-gold);
}

.table tbody {
    background: var(--table-bg);
}

.table tbody tr {
    cursor: pointer;
    transition: all var(--transition-fast);
    background: transparent;
    border-color: rgba(196, 30, 58, 0.1);
    position: relative;
}

.table tbody tr:nth-child(even) {
    background: rgba(22, 91, 51, 0.03);
}

.table tbody tr:hover {
    background: linear-gradient(90deg, rgba(196, 30, 58, 0.1) 0%, rgba(22, 91, 51, 0.1) 100%);
    box-shadow: inset 3px 0 0 var(--christmas-gold);
}

.table tbody td {
    background: transparent;
    color: var(--text-primary) !important;
    border-color: rgba(196, 30, 58, 0.1);
    padding: var(--space-sm);
    vertical-align: middle;
    word-wrap: break-word;
    word-break: break-word;
}

/* ========================
   PLAYER INFO - VIANOČNÉ
   ======================== */
.player-info {
    display: flex;
    align-items: center;
    gap: var(--space-sm);
}

.player-info .avatar {
    width: 40px;
    height: 40px;
    border-radius: var(--radius-md);
    flex-shrink: 0;
    border: 2px solid var(--christmas-gold);
    box-shadow: 0 0 10px rgba(255, 215, 0, 0.3);
    transition: all var(--transition-fast);
}

.player-info:hover .avatar {
    transform: rotate(5deg) scale(1.1);
    box-shadow: 0 0 20px rgba(255, 215, 0, 0.6);
}

.player-info > div {
    flex: 1;
}

.player-info .fw-bold {
    font-weight: 600;
    color: var(--text-primary) !important;
    display: block;
}

.player-info small {
    font-size: 0.75rem;
    color: var(--text-secondary) !important;
    font-family: var(--font-mono);
    display: block;
}

/* ========================
   REASON CELL - VIANOČNÉ
   ======================== */
.reason-cell {
    display: inline-block;
    vertical-align: middle;
    padding: 0 0.25rem;
    color: var(--text-primary) !important;
    line-height: 1.4;
    cursor: help;
    border-bottom: 1px dotted var(--christmas-gold);
    transition: all var(--transition-fast);
    word-wrap: break-word;
    word-break: break-word;
}

.reason-cell:hover {
    color: var(--christmas-red) !important;
    border-bottom-color: var(--christmas-red);
}

/* Staff name color - vianočné */
.table .text-primary {
    color: var(--christmas-green) !important;
    font-weight: 600;
}

/* Date text */
.table small {
    color: var(--text-secondary) !important;
}

/* ========================
   BADGES - VIANOČNÉ
   ======================== */
.badge {
    border-radius: var(--radius-md);
    padding: 0.35em 0.65em;
    font-weight: 600;
    border: 1px solid transparent;
    transition: all var(--transition-fast);
}

/* Status badges s vianočnými farbami */
.status-badge {
    font-size: 0.75rem;
    padding: var(--space-xs) var(--space-sm);
    border-radius: var(--radius-md);
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.5px;
}

.status-badge.status-active {
    background: linear-gradient(135deg, var(--christmas-red), var(--christmas-dark-red));
    color: white;
    box-shadow: 0 2px 8px rgba(196, 30, 58, 0.4);
}

.status-badge.status-expired {
    background: linear-gradient(135deg, var(--christmas-green), var(--christmas-dark-green));
    color: white;
    box-shadow: 0 2px 8px rgba(22, 91, 51, 0.4);
}

.status-badge.status-inactive {
    background: linear-gradient(135deg, var(--christmas-silver), #999);
    color: white;
    box-shadow: 0 2px 8px rgba(192, 192, 192, 0.4);
}

.badge.bg-danger {
    background: linear-gradient(135deg, var(--christmas-red), var(--christmas-light-red)) !important;
    border-color: var(--christmas-dark-red);
    box-shadow: 0 2px 8px rgba(196, 30, 58, 0.3);
}

.badge.bg-success {
    background: linear-gradient(135deg, var(--christmas-green), var(--christmas-light-green)) !important;
    border-color: var(--christmas-dark-green);
    box-shadow: 0 2px 8px rgba(22, 91, 51, 0.3);
}

.badge.bg-warning {
    background: linear-gradient(135deg, var(--christmas-gold), #ffed4e) !important;
    color: #333 !important;
    border-color: #d4af37;
    box-shadow: 0 2px 8px rgba(255, 215, 0, 0.3);
}

.badge.bg-secondary {
    background: linear-gradient(135deg, #6c757d, #545b62) !important;
    border-color: #4e555b;
}

/* ========================
   MOBILE CARDS - VIANOČNÉ
   ======================== */
.mobile-punishment-list {
    display: none;
    margin: 0 calc(var(--space-sm) * -1);
}

.mobile-punishment-card {
    cursor: pointer;
    transition: all var(--transition-fast);
    margin-bottom: var(--space-md);
}

.mobile-punishment-card:hover {
    transform: translateY(-3px) scale(1.02);
}

.mobile-punishment-card .card {
    border: 2px solid var(--christmas-gold);
    transition: all var(--transition-fast);
    margin: 0 var(--space-sm);
    background: linear-gradient(135deg, rgba(196, 30, 58, 0.05), rgba(22, 91, 51, 0.05));
    border-radius: var(--radius-lg);
    box-shadow: 0 4px 15px rgba(196, 30, 58, 0.1);
}

.mobile-punishment-card:active .card,
.mobile-punishment-card:hover .card {
    border-color: var(--christmas-red);
    box-shadow: 0 8px 25px rgba(196, 30, 58, 0.3);
    background: linear-gradient(135deg, rgba(196, 30, 58, 0.1), rgba(22, 91, 51, 0.1));
}

.mobile-punishment-card .avatar {
    width: 48px;
    height: 48px;
    border-radius: var(--radius-md);
    flex-shrink: 0;
    border: 2px solid var(--christmas-gold);
    box-shadow: 0 0 10px rgba(255, 215, 0, 0.3);
}

.mobile-punishment-card h6 {
    font-size: 1rem;
    color: var(--text-primary) !important;
    margin-bottom: 0.25rem;
    word-break: break-word;
    font-weight: 700;
}

.mobile-punishment-card .badge {
    font-size: 0.75rem;
    display: inline-block;
    margin-right: 0.25rem;
    margin-bottom: 0.25rem;
}

.mobile-punishment-card .text-truncate {
    color: var(--text-primary) !important;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
}

.mobile-punishment-card .text-muted {
    color: var(--text-secondary) !important;
    font-size: 0.875rem;
}

.mobile-punishment-card strong {
    color: var(--christmas-green) !important;
    font-weight: 600;
}

.mobile-punishment-card .row {
    margin-left: 0;
    margin-right: 0;
    gap: var(--space-xs);
}

.mobile-punishment-card .col-6,
.mobile-punishment-card .col-12 {
    padding-left: 0;
    padding-right: var(--space-sm);
}

.mobile-punishment-card .card-body {
    padding: var(--space-md);
}

/* ========================
   NO DATA STATE - VIANOČNÉ
   ======================== */
.no-data-state {
    text-align: center;
    padding: var(--space-3xl) var(--space-lg);
    background: linear-gradient(135deg, rgba(196, 30, 58, 0.05), rgba(22, 91, 51, 0.05));
    border-radius: var(--radius-lg);
    border: 2px dashed var(--christmas-gold);
}

.no-data-state i {
    font-size: 3rem;
    color: var(--christmas-red);
    margin-bottom: var(--space-md);
    animation: twinkle 2s ease-in-out infinite;
}

.no-data-state h4 {
    color: var(--christmas-green);
    margin-bottom: var(--space-sm);
    font-weight: 700;
}

.no-data-state p {
    color: var(--text-tertiary);
}

/* ========================
   PAGINATION - VIANOČNÉ
   ======================== */
.pagination {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: var(--space-sm);
    margin-top: var(--space-xl);
}

.pagination .btn {
    min-width: auto;
    padding: var(--space-sm) var(--space-md);
    background: linear-gradient(135deg, var(--christmas-red), var(--christmas-dark-red));
    border: 2px solid var(--christmas-gold);
    color: white;
    font-weight: 600;
    transition: all var(--transition-fast);
}

.pagination .btn:hover:not(.disabled) {
    background: linear-gradient(135deg, var(--christmas-green), var(--christmas-dark-green));
    transform: scale(1.05);
    box-shadow: 0 4px 15px rgba(196, 30, 58, 0.3);
}

.pagination .btn.disabled {
    opacity: 0.4;
    cursor: not-allowed;
}

.pagination-info {
    padding: var(--space-sm) var(--space-lg);
    background: linear-gradient(135deg, rgba(196, 30, 58, 0.1), rgba(22, 91, 51, 0.1));
    border-radius: var(--radius-md);
    color: var(--christmas-green);
    font-weight: 600;
    border: 2px solid var(--christmas-gold);
}

/* ========================
   MOBILE RESPONSIVE
   ======================== */
@media (max-width: 768px) {
    .table-responsive {
        display: none;
    }
    
    .mobile-punishment-list {
        display: block;
    }
    
    .punishments-page h1 {
        font-size: 1.5rem;
        margin-bottom: var(--space-lg);
    }
    
    .pagination {
        flex-wrap: wrap;
    }
    
    .pagination-info {
        order: -1;
        width: 100%;
        text-align: center;
        margin-bottom: var(--space-sm);
        font-size: 0.875rem;
    }
    
    .pagination .btn {
        font-size: 0.875rem;
        padding: var(--space-xs) var(--space-sm);
    }
    
    /* Menej snehových vločiek na mobile */
    body::before {
        letter-spacing: 40px;
        font-size: 18px;
    }
    
    body::after {
        letter-spacing: 60px;
        font-size: 24px;
    }
}

/* ========================
   PUNISHMENT TYPE ICONS - VIANOČNÉ
   ======================== */
.punishments-page .fa-ban { 
    color: var(--christmas-red); 
    filter: drop-shadow(0 0 5px rgba(196, 30, 58, 0.5));
}

.punishments-page .fa-volume-mute { 
    color: var(--christmas-gold); 
    filter: drop-shadow(0 0 5px rgba(255, 215, 0, 0.5));
}

.punishments-page .fa-exclamation-triangle { 
    color: var(--christmas-green); 
    filter: drop-shadow(0 0 5px rgba(22, 91, 51, 0.5));
}

.punishments-page .fa-sign-out-alt { 
    color: var(--christmas-silver); 
}

/* ========================
   TABLE WRAPPER - VIANOČNÉ
   ======================== */
.punishments-page .table-responsive {
    border-radius: var(--radius-lg);
    box-shadow: 0 8px 30px rgba(196, 30, 58, 0.2);
    overflow: hidden;
    background: var(--card-bg);
    border: 2px solid var(--christmas-gold);
}

.punishments-page .table {
    margin-bottom: 0;
    background: transparent;
}

.punishments-page .table thead {
    background: linear-gradient(135deg, var(--christmas-red) 0%, var(--christmas-dark-red) 100%);
}

.punishments-page .table thead th {
    background: transparent;
    color: var(--christmas-white) !important;
    border-bottom: 2px solid var(--christmas-gold);
}

.punishments-page .table tbody {
    background: var(--card-bg);
}

.punishments-page .table tbody tr {
    cursor: pointer;
    transition: all var(--transition-fast);
    background: transparent;
}

.punishments-page .table tbody tr:hover {
    background: linear-gradient(90deg, rgba(196, 30, 58, 0.1) 0%, rgba(22, 91, 51, 0.1) 100%);
    box-shadow: inset 3px 0 0 var(--christmas-gold);
}

.punishments-page .table tbody td {
    background: transparent;
    color: var(--text-primary) !important;
    border-color: rgba(196, 30, 58, 0.1);
}

/* ========================
   VIANOČNÉ DOPLNKOVÉ ANIMÁCIE
   ======================== */
@keyframes shine {
    0% { background-position: -200% center; }
    100% { background-position: 200% center; }
}

/* Lesklý efekt na tlačidlá */
.pagination .btn:not(.disabled)::before {
    content: "";
    position: absolute;
    top: 0;
    left: -100%;
    width: 100%;
    height: 100%;
    background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.3), transparent);
    transition: left 0.5s;
}

.pagination .btn:not(.disabled):hover::before {
    left: 100%;
}

/* Jemný glow efekt na borders */
.table-responsive,
.mobile-punishment-card .card,
.pagination-info {
    animation: glow 3s ease-in-out infinite;
}

@keyframes glow {
    0%, 100% { 
        box-shadow: 0 0 5px rgba(255, 215, 0, 0.3);
    }
    50% { 
        box-shadow: 0 0 15px rgba(255, 215, 0, 0.6);
    }
}
```