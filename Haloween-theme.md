replace assets/css/pages/punishments.css

demo: https://litebans.avalonia.sk


```
/**
 * ============================================================================
 * LiteBansU
 * ============================================================================
 *
 * Plugin Name:   LiteBansU
 * Description:   A modern, secure, and responsive web interface for LiteBans punishment management system.
 * Version:       2.5
 * Market URI:    https://builtbybit.com/resources/litebansu-litebans-website.69448/
 * Author URI:    https://yamiru.com
 * License:       MIT
 * License URI:   https://opensource.org/licenses/MIT
 * Repository:    https://github.com/Yamiru/LitebansU/
 * ============================================================================
 */
/* 🎃 Halloween Theme 🎃 */

:root {
    --primary: #ff6b00; /* Pumpkin Orange */
    --info: #b14cff;    /* Mystic Purple */
    --warning: #ffb347;
    --danger: #ff3c00;

    --bg-secondary: #fffaf3;
    --bg-tertiary: #fff0e0;
    --card-bg: #ffffff;
    --table-bg: #ffffff;

    --border-color: rgba(255, 107, 0, 0.15);
    --text-primary: #2a1200;
    --text-secondary: #6b3b00;
    --text-tertiary: #9c5300;
}

/* === Dark Mode (Pumpkin Night) === */
@media (prefers-color-scheme: dark) {
    :root {
        --bg-secondary: #130a05;
        --bg-tertiary: #1a0f09;
        --card-bg: #160c07;
        --table-bg: #130a05;

        --border-color: rgba(255, 107, 0, 0.25);
        --text-primary: #ffecd7;
        --text-secondary: #ffb974;
        --text-tertiary: #d98d4c;
    }
}

/* === Base === */
body {
    color: var(--text-primary);
    background: radial-gradient(circle at 30% 20%, var(--bg-tertiary) 0%, var(--bg-secondary) 100%);
}

/* === Table === */
.table-responsive {
    border-radius: var(--radius-lg);
    box-shadow: inset 0 0 10px rgba(255, 107, 0, 0.08);
    background: var(--table-bg);
    overflow: auto;
}

.table {
    margin-bottom: 0;
    background: var(--table-bg);
    table-layout: auto;
    border-collapse: collapse;
}

.table thead {
    background: var(--bg-tertiary);
    position: sticky;
    top: 0;
    z-index: 10;
}

.table thead th {
    background: var(--bg-tertiary);
    color: var(--text-primary) !important;
    border-bottom: 2px solid var(--border-color);
    padding: 0.45rem 0.65rem;
    vertical-align: middle;
    white-space: nowrap;
    line-height: 1.2;
}

.table tbody tr {
    border-bottom: 1px solid rgba(255, 107, 0, 0.12);
    transition: all var(--transition-fast);
    height: auto;
    vertical-align: middle;
}

.table tbody td {
    color: var(--text-primary) !important;
    background: transparent;
    border: none;
    padding: 0.4rem 0.65rem;
    line-height: 1.2;
}

.table tbody tr:hover {
    background: linear-gradient(90deg, rgba(255, 110, 0, 0.07), rgba(177, 76, 255, 0.05));
    box-shadow: inset 0 0 8px rgba(255, 107, 0, 0.15);
}

/* === Sorting links === */
.sort-link {
    color: var(--text-primary) !important;
    text-decoration: none;
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    cursor: pointer;
    transition: color var(--transition-fast);
}

.sort-link:hover {
    color: var(--primary) !important;
    text-shadow: 0 0 6px rgba(255, 120, 0, 0.4);
}

.sort-link i {
    font-size: 0.875rem;
    opacity: 0.6;
    transition: all 0.3s ease;
}

.sort-link:hover i {
    opacity: 1;
    transform: translateY(-1px);
}

/* === Player Info === */
.player-info {
    display: flex;
    align-items: center;
    gap: 0.4rem;
}

.player-info .avatar {
    width: 40px;
    height: 40px;
    border-radius: var(--radius-md);
    border: 2px solid rgba(255, 110, 0, 0.25);
    box-shadow: inset 0 0 6px rgba(255, 110, 0, 0.15);
}

.player-info .fw-bold {
    font-weight: 600;
    color: var(--text-primary) !important;
    line-height: 1.1;
}

.player-info small {
    font-size: 0.75rem;
    color: var(--text-secondary) !important;
    font-family: var(--font-mono);
    display: block;
}

/* === Reason Cell === */
.reason-cell {
    display: inline-block;
    vertical-align: middle;
    padding: 0 0.25rem;
    color: var(--text-primary) !important;
    line-height: 1.1;
    cursor: help;
    border-bottom: 1px dotted var(--border-color);
    transition: color var(--transition-fast);
}

.reason-cell:hover {
    color: var(--primary) !important;
}

/* === Status Badge === */
.status-badge {
    font-size: 0.75rem;
    padding: var(--space-xs) var(--space-sm);
    border-radius: var(--radius-md);
    background: linear-gradient(135deg, #ff6b00, #b14cff);
    color: #fff;
    box-shadow: inset 0 0 6px rgba(255, 110, 0, 0.25);
    transition: all 0.3s ease;
}

.status-badge:hover {
    background: linear-gradient(135deg, #b14cff, #ff6b00);
    box-shadow: inset 0 0 10px rgba(255, 110, 0, 0.35);
    transform: scale(1.05);
}

/* === Buttons === */
.btn {
    background: linear-gradient(135deg, #ff6b00, #b14cff);
    color: #fff !important;
    border: none;
    border-radius: var(--radius-md);
    padding: 0.45rem 1rem;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.3px;
    transition: all 0.25s ease;
    box-shadow: inset 0 0 6px rgba(255, 110, 0, 0.25);
    font-size: 0.9rem;
    line-height: 1.2;
}

.btn:hover {
    background: linear-gradient(135deg, #b14cff, #ff6b00);
    box-shadow: inset 0 0 10px rgba(255, 110, 0, 0.4);
    transform: translateY(-1px);
}

/* === Pagination === */
.pagination {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: var(--space-sm);
    margin-top: var(--space-xl);
}

.pagination .btn {
    background: linear-gradient(135deg, #ff6b00, #b14cff);
    color: #fff !important;
    box-shadow: inset 0 0 5px rgba(255, 110, 0, 0.2);
    border: none;
    padding: 0.4rem 1rem;
    border-radius: var(--radius-md);
    font-size: 0.9rem;
    line-height: 1.2;
}

.pagination .btn:hover:not(.disabled) {
    background: linear-gradient(135deg, #b14cff, #ff6b00);
    box-shadow: inset 0 0 8px rgba(255, 110, 0, 0.3);
}

.pagination .btn.disabled {
    opacity: 0.5;
}

.pagination-info {
    padding: var(--space-sm) var(--space-lg);
    background: var(--bg-secondary);
    border-radius: var(--radius-md);
    color: var(--text-secondary);
    font-weight: 500;
}

/* === Search Bar (original dimensions restored) === */
.search-bar,
.search-form {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 0.4rem;
    width: 100%;
}

.search-bar input[type="text"],
.search-form input[type="search"] {
    flex: 1;
    padding: 0.45rem 0.9rem;
    border: 1px solid var(--border-color);
    border-radius: var(--radius-md);
    background: var(--bg-secondary);
    color: var(--text-primary);
    font-size: 0.9rem;
    line-height: 1.2;
    transition: all 0.25s ease;
    height: 38px; /* pôvodná výška */
}

.search-bar input[type="text"]:focus,
.search-form input[type="search"]:focus {
    border-color: var(--primary);
    box-shadow: 0 0 5px rgba(255, 110, 0, 0.2);
    outline: none;
}

.search-bar button,
.search-form button {
    position: relative;
    overflow: hidden;
    padding: 0.45rem 1rem;
    height: 55px; /* pôvodná výška tlačidla */
    border-radius: var(--radius-md);
    background: linear-gradient(135deg, #ff6b00, #b14cff);
    color: #fff;
    font-weight: 600;
    text-transform: uppercase;
    font-size: 0.85rem;
    letter-spacing: 0.3px;
    border: none;
    cursor: pointer;
    transition: all 0.25s ease;
    box-shadow: 0 0 4px rgba(255, 110, 0, 0.2);
    display: flex;
    align-items: center;
    justify-content: center;
    top: 2px; /* zachované posunutie */
}

.search-bar button:hover,
.search-form button:hover {
    background: linear-gradient(135deg, #b14cff, #ff6b00);
    transform: translateY(-1px);
    box-shadow: 0 0 8px rgba(255, 110, 0, 0.3);
}

.search-bar button::before,
.search-form button::before {
    content: "";
    position: absolute;
    top: 0;
    left: -100%;
    width: 35%;
    height: 100%;
    background: linear-gradient(120deg, rgba(255,255,255,0.1), rgba(255,255,255,0));
    transform: skewX(-20deg);
}

.search-bar button:hover::before,
.search-form button:hover::before {
    animation: scanline 1.2s forwards;
}

.search-bar button i,
.search-form button i {
    margin-right: 0.35rem;
    font-size: 0.9rem;
}

/* === Headings === */
.punishments-page h1 {
    background: linear-gradient(90deg, #ff6b00, #b14cff);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    text-shadow: 0 0 12px rgba(255, 110, 0, 0.35);
}

/* === Icon Glow === */
.punishments-page i {
    filter: drop-shadow(0 0 5px rgba(255, 110, 0, 0.35));
}

/* === Mobile Cards === */
.mobile-punishment-card .card {
    background: linear-gradient(160deg, var(--card-bg) 0%, rgba(255, 110, 0, 0.02) 100%);
    border: 1px solid rgba(255, 110, 0, 0.15);
}

.mobile-punishment-card:hover .card {
    background: linear-gradient(160deg, var(--card-bg) 0%, rgba(255, 110, 0, 0.08) 100%);
    box-shadow: 0 0 14px rgba(255, 110, 0, 0.25);
}

.mobile-punishment-card .card-body {
    padding: 0.9rem;
}

/* === Scanline animation (from original) === */
@keyframes scanline {
    0% { left: -100%; opacity: 0.2; }
    50% { left: 40%; opacity: 0.5; }
    100% { left: 120%; opacity: 0; }
}

```