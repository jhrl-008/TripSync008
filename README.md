<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>TripSync — Collaborative Group Trip Planner & Smart Expense Settlement</title>
  <style>
    /* ==========================================================================
       1. DESIGN TOKENS & ZERO-DEPENDENCY MODERN CSS SYSTEM
       ========================================================================== */
    :root {
      --bg-page: #f4f6f9;
      --bg-card: #ffffff;
      --bg-subtle: #f8fafc;
      --bg-muted: #f1f5f9;
      --border-light: #e2e8f0;
      --border-mid: #cbd5e1;
      --text-primary: #0f172a;
      --text-secondary: #475569;
      --text-muted: #64748b;

      --terracotta-50: #fdf6f3;
      --terracotta-100: #fbeae3;
      --terracotta-200: #f7d3c5;
      --terracotta-500: #dc643c;
      --terracotta-600: #c84d27;
      --terracotta-700: #a73c1d;

      --royal-50: #f2f5fc;
      --royal-100: #e3e9f9;
      --royal-200: #c8d4f3;
      --royal-600: #3d4ec0;
      --royal-700: #323ea1;
      --royal-900: #232c6b;

      --emerald-50: #ecfdf5;
      --emerald-100: #d1fae5;
      --emerald-200: #a7f3d0;
      --emerald-600: #059669;
      --emerald-700: #047857;

      --amber-50: #fffbeb;
      --amber-100: #fef3c7;
      --amber-200: #fde68a;
      --amber-600: #d97706;
      --amber-800: #92400e;

      --rose-50: #fff1f2;
      --rose-100: #ffe4e6;
      --rose-200: #fecdd3;
      --rose-600: #e11d48;
      --rose-700: #be123c;

      --radius-sm: 8px;
      --radius-md: 12px;
      --radius-lg: 16px;
      --radius-xl: 20px;
      --shadow-xs: 0 1px 2px rgba(15, 23, 42, 0.04);
      --shadow-sm: 0 2px 6px rgba(15, 23, 42, 0.06);
      --shadow-md: 0 10px 25px -5px rgba(15, 23, 42, 0.12);
      --font-sans: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
      --font-mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: var(--font-sans);
      background-color: var(--bg-page);
      color: var(--text-primary);
      line-height: 1.5;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      -webkit-font-smoothing: antialiased;
    }

    button, input, select {
      font-family: inherit;
    }

    /* ==========================================================================
       2. LAYOUT & HEADER
       ========================================================================== */
    .container {
      width: 100%;
      max-width: 1260px;
      margin: 0 auto;
      padding: 0 16px;
    }

    header.app-header {
      background: var(--bg-card);
      border-bottom: 1px solid var(--border-light);
      position: sticky;
      top: 0;
      z-index: 30;
      box-shadow: var(--shadow-xs);
    }

    .header-top {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding: 14px 0;
    }

    .brand-group {
      display: flex;
      align-items: center;
      gap: 12px;
      min-width: 0;
    }

    .brand-logo {
      width: 42px;
      height: 42px;
      border-radius: var(--radius-md);
      background: linear-gradient(135deg, var(--terracotta-500), var(--royal-700));
      color: #fff;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
      box-shadow: var(--shadow-sm);
    }

    .trip-title-row {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    .brand-name {
      font-weight: 800;
      font-size: 1.125rem;
      letter-spacing: -0.02em;
      color: var(--text-primary);
    }

    .trip-name {
      font-weight: 700;
      font-size: 1.05rem;
      color: var(--terracotta-600);
    }

    .trip-subtitle {
      font-size: 0.78rem;
      color: var(--text-muted);
      margin-top: 2px;
    }

    .header-actions {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    /* Pills & Badges */
    .badge {
      display: inline-flex;
      align-items: center;
      gap: 5px;
      padding: 3px 10px;
      border-radius: 999px;
      font-size: 0.72rem;
      font-weight: 700;
      border: 1px solid transparent;
      white-space: nowrap;
    }

    .badge-active {
      background: var(--emerald-50);
      color: var(--emerald-700);
      border-color: var(--emerald-200);
    }

    .badge-closed {
      background: var(--royal-50);
      color: var(--royal-700);
      border-color: var(--royal-200);
    }

    .badge-amber {
      background: var(--amber-50);
      color: var(--amber-800);
      border-color: var(--amber-200);
    }

    .badge-neutral {
      background: var(--bg-muted);
      color: var(--text-secondary);
      border-color: var(--border-light);
    }

    .badge-royal {
      background: var(--royal-50);
      color: var(--royal-700);
      border-color: var(--royal-200);
    }

    .badge-terracotta {
      background: var(--terracotta-50);
      color: var(--terracotta-700);
      border-color: var(--terracotta-200);
    }

    .dot {
      width: 7px;
      height: 7px;
      border-radius: 50%;
      display: inline-block;
    }

    /* Buttons */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      padding: 8px 14px;
      border-radius: var(--radius-md);
      font-size: 0.8rem;
      font-weight: 600;
      border: 1px solid transparent;
      cursor: pointer;
      transition: all 0.16s ease;
      white-space: nowrap;
    }

    .btn:active {
      transform: translateY(1px);
    }

    .btn-primary {
      background: var(--terracotta-600);
      color: #fff;
      box-shadow: var(--shadow-xs);
    }

    .btn-primary:hover {
      background: var(--terracotta-700);
    }

    .btn-royal {
      background: var(--royal-600);
      color: #fff;
      box-shadow: var(--shadow-xs);
    }

    .btn-royal:hover {
      background: var(--royal-700);
    }

    .btn-dark {
      background: var(--text-primary);
      color: #fff;
    }

    .btn-dark:hover {
      background: #1e293b;
    }

    .btn-outline {
      background: var(--bg-card);
      color: var(--text-secondary);
      border-color: var(--border-mid);
    }

    .btn-outline:hover {
      background: var(--bg-subtle);
      color: var(--text-primary);
    }

    .btn-sm {
      padding: 5px 10px;
      font-size: 0.74rem;
      border-radius: var(--radius-sm);
    }

    .viewer-box {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: var(--bg-muted);
      border: 1px solid var(--border-light);
      border-radius: var(--radius-md);
      padding: 5px 10px;
      font-size: 0.78rem;
    }

    .viewer-box select {
      background: transparent;
      border: none;
      font-weight: 700;
      color: var(--text-primary);
      cursor: pointer;
      outline: none;
    }

    /* Navigation Tabs */
    .nav-tabs {
      display: flex;
      gap: 4px;
      overflow-x: auto;
      border-top: 1px solid var(--bg-muted);
    }

    .tab-btn {
      display: inline-flex;
      align-items: center;
      gap: 7px;
      padding: 11px 16px;
      font-size: 0.84rem;
      font-weight: 600;
      color: var(--text-muted);
      background: transparent;
      border: none;
      border-bottom: 2px solid transparent;
      cursor: pointer;
      white-space: nowrap;
      transition: color 0.15s, border-color 0.15s;
    }

    .tab-btn:hover {
      color: var(--text-primary);
    }

    .tab-btn.active {
      color: var(--terracotta-600);
      border-bottom-color: var(--terracotta-600);
    }

    .tab-count {
      background: var(--bg-muted);
      color: var(--text-secondary);
      padding: 1px 7px;
      border-radius: 999px;
      font-size: 0.72rem;
      font-weight: 700;
    }

    /* ==========================================================================
       3. MAIN CONTENT, CARDS & GRIDS
       ========================================================================== */
    main.main-content {
      flex: 1;
      padding: 22px 0 48px;
    }

    .hidden {
      display: none !important;
    }

    .card {
      background: var(--bg-card);
      border: 1px solid var(--border-light);
      border-radius: var(--radius-lg);
      box-shadow: var(--shadow-xs);
      overflow: hidden;
    }

    .card-header {
      padding: 16px 20px;
      border-bottom: 1px solid var(--border-light);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    .card-title {
      font-size: 1rem;
      font-weight: 700;
      color: var(--text-primary);
    }

    .card-subtitle {
      font-size: 0.78rem;
      color: var(--text-muted);
      margin-top: 2px;
    }

    .card-body {
      padding: 18px 20px;
    }

    /* Closed Trip Banner */
    .closed-banner {
      background: linear-gradient(125deg, var(--royal-900), var(--royal-700) 55%, var(--terracotta-700));
      color: #fff;
      border-radius: var(--radius-lg);
      padding: 18px 22px;
      margin-bottom: 20px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 14px;
      box-shadow: var(--shadow-sm);
    }

    /* KPI Grid */
    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 14px;
      margin-bottom: 20px;
    }

    .kpi-card {
      background: var(--bg-card);
      border: 1px solid var(--border-light);
      border-radius: var(--radius-lg);
      padding: 16px 18px;
      box-shadow: var(--shadow-xs);
    }

    .kpi-label {
      font-size: 0.74rem;
      font-weight: 600;
      color: var(--text-muted);
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .kpi-value {
      font-size: 1.5rem;
      font-weight: 800;
      color: var(--text-primary);
      margin-top: 6px;
      letter-spacing: -0.02em;
    }

    .kpi-sub {
      font-size: 0.74rem;
      color: var(--text-muted);
      margin-top: 3px;
    }

    /* Two-column split layouts */
    .grid-route {
      display: grid;
      grid-template-columns: 5fr 7fr;
      gap: 20px;
      align-items: start;
    }

    .grid-2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 20px;
    }

    .grid-members {
      display: grid;
      grid-template-columns: 7fr 5fr;
      gap: 20px;
      align-items: start;
    }

    /* ==========================================================================
       4. ROUTE TIMELINE & SVG MAP
       ========================================================================== */
    .stop-card {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      padding: 12px 14px;
      border-radius: var(--radius-md);
      border: 1px solid var(--border-light);
      background: var(--bg-card);
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .stop-card:hover {
      border-color: var(--border-mid);
      background: var(--bg-subtle);
    }

    .stop-card.selected {
      background: var(--terracotta-50);
      border-color: var(--terracotta-500);
    }

    .stop-index {
      width: 28px;
      height: 28px;
      border-radius: 50%;
      color: #fff;
      font-size: 0.78rem;
      font-weight: 800;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .leg-connector {
      position: relative;
      padding: 8px 0 8px 28px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      flex-wrap: wrap;
    }

    .leg-connector::before {
      content: "";
      position: absolute;
      left: 13px;
      top: 0;
      bottom: 0;
      width: 2px;
      background: var(--border-mid);
    }

    .mode-pill {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 4px 10px;
      border-radius: var(--radius-sm);
      font-size: 0.75rem;
      font-weight: 700;
      border: 1px solid var(--border-mid);
      background: var(--bg-subtle);
    }

    .mode-pill select {
      border: none;
      background: transparent;
      font-weight: 700;
      font-size: 0.75rem;
      color: inherit;
      cursor: pointer;
      outline: none;
    }

    /* Animated SVG Path */
    @keyframes dashMove {
      to {
        stroke-dashoffset: -28;
      }
    }

    .svg-animated-route {
      stroke-dasharray: 8 6;
      animation: dashMove 1.3s linear infinite;
    }

    .map-wrapper {
      background: #fcfaf5;
      padding: 14px;
    }

    .map-svg {
      width: 100%;
      height: auto;
      display: block;
      border-radius: var(--radius-md);
      border: 1px solid #fde68a;
      background: #fdfbf6;
    }

    /* Destination Guide Box */
    .guide-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 14px;
      margin-bottom: 14px;
    }

    .guide-box {
      padding: 14px;
      border-radius: var(--radius-md);
      border: 1px solid var(--border-light);
    }

    .guide-box.sights {
      background: var(--royal-50);
      border-color: var(--royal-200);
    }

    .guide-box.food {
      background: var(--terracotta-50);
      border-color: var(--terracotta-200);
    }

    .guide-box h4 {
      font-size: 0.74rem;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      margin-bottom: 8px;
    }

    .guide-box ul {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 6px;
      font-size: 0.82rem;
      font-weight: 500;
    }

    .guide-box li {
      display: flex;
      align-items: center;
      gap: 7px;
    }

    .tip-box {
      background: var(--amber-50);
      border: 1px solid var(--amber-200);
      color: var(--amber-800);
      padding: 10px 14px;
      border-radius: var(--radius-md);
      font-size: 0.78rem;
    }

    /* ==========================================================================
       5. ACTIVITY LOG, EXPENSES & MEMBERS
       ========================================================================== */
    .activity-item {
      display: flex;
      align-items: flex-start;
      gap: 10px;
      padding: 10px 0;
      border-bottom: 1px solid var(--bg-muted);
      font-size: 0.8rem;
    }

    .activity-item:last-child {
      border-bottom: none;
    }

    .expense-card {
      background: var(--bg-card);
      border: 1px solid var(--border-light);
      border-radius: var(--radius-lg);
      padding: 16px 20px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 14px;
      margin-bottom: 12px;
      box-shadow: var(--shadow-xs);
    }

    .participant-chip {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      padding: 2px 9px;
      border-radius: 999px;
      font-size: 0.72rem;
      font-weight: 600;
    }

    .chip-included {
      background: var(--emerald-50);
      color: var(--emerald-700);
      border: 1px solid var(--emerald-200);
    }

    .chip-excluded {
      background: var(--bg-muted);
      color: var(--text-muted);
      border: 1px solid var(--border-light);
      text-decoration: line-through;
    }

    .avatar-circle {
      width: 38px;
      height: 38px;
      border-radius: 50%;
      color: #fff;
      font-weight: 800;
      font-size: 0.88rem;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    /* ==========================================================================
       6. ANALYTICS CHARTS & SETTLEMENT TRANSFERS
       ========================================================================== */
    .transfer-row {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      padding: 13px 15px;
      border-radius: var(--radius-md);
      border: 1px solid var(--border-light);
      background: var(--bg-card);
      margin-bottom: 10px;
    }

    .transfer-row.settled {
      background: var(--bg-subtle);
      opacity: 0.68;
    }

    .bar-chart-container {
      display: flex;
      align-items: flex-end;
      justify-content: space-between;
      gap: 10px;
      height: 190px;
      padding: 20px 10px 6px;
      border-bottom: 1px solid var(--border-light);
    }

    .bar-col {
      flex: 1;
      display: flex;
      flex-direction: column;
      align-items: center;
      height: 100%;
      justify-content: flex-end;
    }

    .bar-fill {
      width: 100%;
      max-width: 42px;
      border-radius: 8px 8px 0 0;
      transition: height 0.4s ease;
      min-height: 4px;
    }

    .bar-val {
      font-size: 0.7rem;
      font-weight: 700;
      color: var(--text-secondary);
      margin-bottom: 5px;
    }

    .bar-lbl {
      font-size: 0.74rem;
      font-weight: 700;
      color: var(--text-muted);
      margin-top: 8px;
      text-align: center;
    }

    .cat-row {
      margin-bottom: 14px;
    }

    .cat-row-top {
      display: flex;
      justify-content: space-between;
      font-size: 0.8rem;
      font-weight: 600;
      margin-bottom: 5px;
    }

    .cat-track {
      width: 100%;
      height: 10px;
      background: var(--bg-muted);
      border-radius: 999px;
      overflow: hidden;
    }

    .cat-fill {
      height: 100%;
      border-radius: 999px;
      transition: width 0.4s ease;
    }

    /* ==========================================================================
       7. MODALS, FORMS & TOASTS
       ========================================================================== */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.55);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 50;
    }

    .modal-box {
      background: var(--bg-card);
      border-radius: var(--radius-lg);
      border: 1px solid var(--border-light);
      width: 100%;
      max-width: 480px;
      box-shadow: var(--shadow-md);
      overflow: hidden;
    }

    .form-group {
      margin-bottom: 14px;
    }

    .form-label {
      display: block;
      font-size: 0.76rem;
      font-weight: 700;
      color: var(--text-secondary);
      margin-bottom: 5px;
    }

    .form-control {
      width: 100%;
      padding: 9px 12px;
      border-radius: var(--radius-md);
      border: 1px solid var(--border-mid);
      font-size: 0.85rem;
      color: var(--text-primary);
      background: var(--bg-card);
      outline: none;
    }

    .form-control:focus {
      border-color: var(--terracotta-500);
      box-shadow: 0 0 0 3px rgba(220, 100, 60, 0.14);
    }

    .form-row-2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
    }

    .checkbox-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      background: var(--bg-subtle);
      padding: 10px;
      border-radius: var(--radius-md);
      border: 1px solid var(--border-light);
    }

    .checkbox-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
      padding: 7px 9px;
      background: var(--bg-card);
      border: 1px solid var(--border-light);
      border-radius: var(--radius-sm);
      font-size: 0.78rem;
      cursor: pointer;
    }

    /* Toast Notifications */
    .toast-stack {
      position: fixed;
      bottom: 18px;
      right: 18px;
      z-index: 60;
      display: flex;
      flex-direction: column;
      gap: 8px;
      max-width: 360px;
      width: calc(100% - 36px);
      pointer-events: none;
    }

    .toast-msg {
      background: #0f172a;
      color: #fff;
      padding: 11px 14px;
      border-radius: var(--radius-md);
      font-size: 0.78rem;
      font-weight: 500;
      box-shadow: var(--shadow-md);
      border-left: 4px solid var(--terracotta-500);
      pointer-events: auto;
    }

    .toast-msg.warning {
      border-left-color: var(--amber-600);
    }

    .toast-msg.info {
      border-left-color: var(--royal-600);
    }

    /* Responsive Breakpoints */
    @media (max-width: 960px) {
      .kpi-grid {
        grid-template-columns: repeat(2, 1fr);
      }
      .grid-route,
      .grid-2,
      .grid-members {
        grid-template-columns: 1fr;
      }
    }

    @media (max-width: 560px) {
      .kpi-grid,
      .guide-grid,
      .form-row-2,
      .checkbox-grid {
        grid-template-columns: 1fr;
      }
      .header-top {
        align-items: flex-start;
      }
    }
  </style>
</head>
<body>

  <!-- Toast Container -->
  <div id="toast-stack" class="toast-stack"></div>

  <!-- ===================================================================== -->
  <!-- TOP STICKY APPLICATION HEADER                                         -->
  <!-- ===================================================================== -->
  <header class="app-header">
    <div class="container">
      <div class="header-top">
        <!-- Brand & Trip Info -->
        <div class="brand-group">
          <div class="brand-logo" aria-hidden="true">
            <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
              <circle cx="12" cy="12" r="10"></circle>
              <polygon points="16.24 7.76 14.12 14.12 7.76 16.24 9.88 9.88 16.24 7.76"></polygon>
            </svg>
          </div>
          <div>
            <div class="trip-title-row">
              <span class="brand-name">TripSync</span>
              <span style="color: var(--border-mid);">/</span>
              <span class="trip-name" id="header-trip-name">Rajasthan Trip</span>
              <span id="trip-status-pill" class="badge badge-active">
                <span class="dot" style="background: var(--emerald-600);"></span> Active · Day 1–6
              </span>
            </div>
            <div class="trip-subtitle" id="header-route-summary">
              Delhi → Jaipur → Ajmer → Pushkar → Udaipur · 4 Travellers
            </div>
          </div>
        </div>

        <!-- Controls -->
        <div class="header-actions">
          <div class="viewer-box">
            <span style="color: var(--text-muted); font-weight: 600;">Viewing as:</span>
            <select id="viewer-select" onchange="handleViewerChange(this.value)"></select>
          </div>

          <button class="btn btn-outline btn-sm" onclick="openInviteDrawer()">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M10 13a5 5 0 0 0 7.54.54l3-3a5 5 0 0 0-7.07-7.07l-1.72 1.71"></path><path d="M14 11a5 5 0 0 0-7.54-.54l-3 3a5 5 0 0 0 7.07 7.07l1.71-1.71"></path></svg>
            <span>Invite Link</span>
          </button>

          <button id="close-trip-btn" class="btn btn-royal btn-sm" onclick="toggleCloseTrip()">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><rect x="3" y="11" width="18" height="11" rx="2" ry="2"></rect><path d="M7 11V7a5 5 0 0 1 10 0v4"></path></svg>
            <span>Close Trip (Day 6)</span>
          </button>

          <button class="btn btn-outline btn-sm" onclick="resetDemoData()" title="Restore default Rajasthan Trip scenario">
            <span>Reset Demo Data</span>
          </button>
        </div>
      </div>

      <!-- Navigation Tabs -->
      <nav class="nav-tabs" role="tablist">
        <button id="tab-btn-route" class="tab-btn active" onclick="switchTab('route')">
          <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"></path><circle cx="12" cy="10" r="3"></circle></svg>
          <span>Route, Map & Local Guide</span>
        </button>
        <button id="tab-btn-expenses" class="tab-btn" onclick="switchTab('expenses')">
          <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"></path><polyline points="14 2 14 8 20 8"></polyline><line x1="16" y1="13" x2="8" y2="13"></line><line x1="16" y1="17" x2="8" y2="17"></line></svg>
          <span>Expenses & Fair Splits</span>
          <span id="badge-expense-count" class="tab-count">3</span>
        </button>
        <button id="tab-btn-members" class="tab-btn" onclick="switchTab('members')">
          <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"></path><circle cx="9" cy="7" r="4"></circle><path d="M23 21v-2a4 4 0 0 0-3-3.87"></path><path d="M16 3.13a4 4 0 0 1 0 7.75"></path></svg>
          <span>Members & Activity Log</span>
          <span id="badge-member-count" class="tab-count">4</span>
        </button>
        <button id="tab-btn-settlement" class="tab-btn" onclick="switchTab('settlement')">
          <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><line x1="18" y1="20" x2="18" y2="10"></line><line x1="12" y1="20" x2="12" y2="4"></line><line x1="6" y1="20" x2="6" y2="14"></line></svg>
          <span>Settlement & Analytics</span>
          <span class="badge badge-amber" style="padding: 1px 7px; font-size: 0.68rem;">Smart Split</span>
        </button>
      </nav>
    </div>
  </header>

  <!-- ===================================================================== -->
  <!-- MAIN CONTENT WORKSPACE                                                -->
  <!-- ===================================================================== -->
  <main class="main-content">
    <div class="container">

      <!-- Banner shown when Admin closes the trip on Day 6 -->
      <div id="closed-trip-banner" class="closed-banner hidden">
        <div>
          <div style="font-weight: 800; font-size: 1.05rem;">Trip Closed on Day 6 — Final Audit & Settlement Locked</div>
          <div style="font-size: 0.8rem; opacity: 0.9; margin-top: 3px;">
            All expenses are finalized with join-date fairness. Review category/day charts and execute the minimised transfers below.
          </div>
        </div>
        <button class="btn" style="background: #fff; color: var(--royal-900);" onclick="switchTab('settlement')">
          View Minimised Settlement →
        </button>
      </div>

      <!-- =================================================================== -->
      <!-- TAB 1: ROUTE TIMELINE, SVG MAP & DESTINATION GUIDE                  -->
      <!-- =================================================================== -->
      <section id="panel-route" class="tab-panel">
        <!-- KPI Summary Row -->
        <div class="kpi-grid">
          <div class="kpi-card">
            <div class="kpi-label"><span>Route Stops</span><span class="badge badge-terracotta">Day 1–6</span></div>
            <div class="kpi-value" id="kpi-stops">5 Cities</div>
            <div class="kpi-sub">Delhi to Udaipur circuit</div>
          </div>
          <div class="kpi-card">
            <div class="kpi-label"><span>Total Transit</span><span class="badge badge-royal">Multi-Modal</span></div>
            <div class="kpi-value" id="kpi-distance">715 km</div>
            <div class="kpi-sub" id="kpi-duration">~12h 15m across 4 legs</div>
          </div>
          <div class="kpi-card">
            <div class="kpi-label"><span>Total Group Spend</span><span class="badge badge-active">Synced</span></div>
            <div class="kpi-value" id="kpi-spend">₹12,600</div>
            <div class="kpi-sub">Join-date protected ledger</div>
          </div>
          <div class="kpi-card">
            <div class="kpi-label"><span>Latest Route Update</span><span class="badge badge-amber">Day 3</span></div>
            <div class="kpi-value" id="kpi-update" style="font-size: 1.05rem; margin-top: 10px;">Ajmer added (Day 3)</div>
            <div class="kpi-sub">Updated live for all travellers</div>
          </div>
        </div>

        <div class="grid-route">
          <!-- Left: Multi-Stop Route Builder -->
          <div class="card">
            <div class="card-header">
              <div>
                <h2 class="card-title">Multi-Stop Itinerary & Travel Modes</h2>
                <p class="card-subtitle">Insert stops anywhere & switch inter-city transport modes</p>
              </div>
              <button class="btn btn-primary btn-sm" onclick="openAddStopModal()">+ Add Stop</button>
            </div>
            <div class="card-body" id="route-timeline-container">
              <!-- Populated by JS -->
            </div>
          </div>

          <!-- Right: Interactive Rajasthan SVG Map + Local Destination Guide -->
          <div style="display: flex; flex-direction: column; gap: 20px;">
            <div class="card">
              <div class="card-header">
                <div>
                  <h2 class="card-title">Interactive Rajasthan & Delhi Route Map</h2>
                  <p class="card-subtitle">Click any city pin to inspect travel duration, sights & local cuisine</p>
                </div>
                <span class="badge badge-terracotta">Live Collaborative Map</span>
              </div>
              <div class="map-wrapper">
                <svg id="route-map-svg" class="map-svg" viewBox="0 0 700 365" role="img" aria-label="Rajasthan Trip Route Map">
                  <defs>
                    <pattern id="gridPattern" width="35" height="35" patternUnits="userSpaceOnUse">
                      <path d="M 35 0 L 0 0 0 35" fill="none" stroke="#e2e8f0" stroke-width="0.7" />
                    </pattern>
                    <linearGradient id="routeStrokeGrad" x1="0%" y1="0%" x2="100%" y2="100%">
                      <stop offset="0%" stop-color="#3d4ec0" />
                      <stop offset="50%" stop-color="#dc643c" />
                      <stop offset="100%" stop-color="#059669" />
                    </linearGradient>
                  </defs>

                  <rect width="700" height="365" fill="url(#gridPattern)" />

                  <!-- Stylized Rajasthan & NCR Regional Contour -->
                  <path d="M 480,42 L 565,52 L 580,96 L 540,132 L 515,175 L 485,220 L 440,265 L 390,320 L 325,342 L 260,325 L 205,275 L 140,235 L 110,175 L 160,115 L 245,92 L 345,82 L 425,62 Z"
                        fill="#fef3c7" fill-opacity="0.45" stroke="#f59e0b" stroke-opacity="0.38" stroke-width="2" />

                  <text x="155" y="185" fill="#d97706" fill-opacity="0.22" font-weight="800" font-size="21" letter-spacing="4">THAR DESERT</text>
                  <text x="355" y="295" fill="#64748b" fill-opacity="0.24" font-weight="700" font-size="13" letter-spacing="3">ARAVALLI HILLS</text>
                  <text x="545" y="38" fill="#475569" fill-opacity="0.55" font-weight="700" font-size="11">DELHI NCR</text>

                  <g id="svg-edges-layer"></g>
                  <g id="svg-nodes-layer"></g>
                </svg>
              </div>
            </div>

            <!-- Local Destination Guide Card -->
            <div class="card" id="destination-guide-container">
              <!-- Populated dynamically -->
            </div>
          </div>
        </div>
      </section>

      <!-- =================================================================== -->
      <!-- TAB 2: EXPENSES & JOIN-DATE AWARE FAIR SPLITS                       -->
      <!-- =================================================================== -->
      <section id="panel-expenses" class="tab-panel hidden">
        <div class="card" style="margin-bottom: 18px;">
          <div class="card-header">
            <div>
              <h2 class="card-title">Shared Expense Ledger</h2>
              <p class="card-subtitle">Expenses automatically respect each member's join day (Neha joined Day 4 → excluded from Day 1 & Day 2 costs)</p>
            </div>
            <div style="display: flex; gap: 8px; flex-wrap: wrap;">
              <select id="expense-day-filter" class="form-control" style="width: auto; padding: 7px 12px; font-size: 0.78rem; font-weight: 600;" onchange="renderExpenses()">
                <option value="all">All Days (Day 1–6)</option>
                <option value="1">Day 1</option>
                <option value="2">Day 2</option>
                <option value="3">Day 3</option>
                <option value="4">Day 4</option>
                <option value="5">Day 5</option>
                <option value="6">Day 6</option>
              </select>
              <button class="btn btn-primary btn-sm" onclick="openAddExpenseModal()">+ Add Expense</button>
            </div>
          </div>
          <div class="card-body" style="background: var(--royal-50); border-bottom: 1px solid var(--royal-200); padding: 12px 20px; font-size: 0.8rem; color: var(--royal-900);">
            <strong>Join-Date Fairness Guarantee:</strong> When a friend joins mid-trip via the invite link, earlier fixed costs and meals are never retroactively charged to them.
          </div>
        </div>

        <div id="expenses-list">
          <!-- Populated dynamically -->
        </div>
      </section>

      <!-- =================================================================== -->
      <!-- TAB 3: MEMBERS, INVITE LINK & CHRONOLOGICAL ACTIVITY LOG            -->
      <!-- =================================================================== -->
      <section id="panel-members" class="tab-panel hidden">
        <div class="grid-members">
          <!-- Left: Members + Chronological Trip Activity Log -->
          <div style="display: flex; flex-direction: column; gap: 20px;">
            <div class="card">
              <div class="card-header">
                <div>
                  <h2 class="card-title">Trip Travellers & Join Days</h2>
                  <p class="card-subtitle">Join day determines expense split eligibility across Day 1–6</p>
                </div>
                <span class="badge badge-neutral" id="members-count-pill">4 Travellers</span>
              </div>
              <div id="members-list">
                <!-- Populated dynamically -->
              </div>
            </div>

            <!-- Chronological Activity Log -->
            <div class="card">
              <div class="card-header">
                <div>
                  <h2 class="card-title">Collaborative Trip Timeline & Activity Log</h2>
                  <p class="card-subtitle">Complete audit trail of route edits, member joins & expenses</p>
                </div>
                <span class="badge badge-royal">Live Audit Log</span>
              </div>
              <div class="card-body" id="activity-log-list">
                <!-- Populated dynamically -->
              </div>
            </div>
          </div>

          <!-- Right: Invite Link Drawer Card & Mid-Trip Join Simulator -->
          <div style="display: flex; flex-direction: column; gap: 20px;">
            <div class="card">
              <div class="card-header">
                <div>
                  <h2 class="card-title">Shareable Group Invite Link</h2>
                  <p class="card-subtitle">Share with friends so they can join on their arrival day</p>
                </div>
              </div>
              <div class="card-body">
                <div style="display: flex; gap: 8px; margin-bottom: 12px;">
                  <input id="invite-url-field" type="text" readonly class="form-control" style="font-family: var(--font-mono); font-size: 0.76rem; background: var(--bg-subtle);" value="https://tripsync.app/join/RAJASTHAN-DAY1-6" />
                  <button class="btn btn-dark btn-sm" onclick="copyInviteLink()">Copy</button>
                </div>
                <p style="font-size: 0.76rem; color: var(--text-muted);">
                  Aman created this trip on Day 1 and invited Riya & Karan. Neha used this link on Day 4, recording <strong>Join Date: Day 4</strong>.
                </p>
              </div>
            </div>

            <div class="card">
              <div class="card-header">
                <div>
                  <h2 class="card-title">Simulate Member Joining on Day X</h2>
                  <p class="card-subtitle">Add a friend mid-trip and watch balances recalculate live</p>
                </div>
              </div>
              <div class="card-body">
                <form onsubmit="handleJoinMember(event)">
                  <div class="form-group">
                    <label class="form-label" for="sim-member-name">Friend's Name</label>
                    <input id="sim-member-name" type="text" class="form-control" required placeholder="e.g. Kabir or Meera" />
                  </div>
                  <div class="form-group">
                    <label class="form-label" for="sim-member-day">Join Day (Day 1 – Day 6)</label>
                    <select id="sim-member-day" class="form-control">
                      <option value="1">Day 1 (Delhi — From Start)</option>
                      <option value="2">Day 2 (Jaipur)</option>
                      <option value="3">Day 3 (Ajmer / Pushkar)</option>
                      <option value="4" selected>Day 4 (Pushkar / Udaipur)</option>
                      <option value="5">Day 5 (Udaipur)</option>
                      <option value="6">Day 6 (Final Day)</option>
                    </select>
                  </div>
                  <button type="submit" class="btn btn-royal" style="width: 100%;">
                    Simulate Join via Invite Link
                  </button>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- =================================================================== -->
      <!-- TAB 4: SETTLEMENT DASHBOARD & ANALYTICS CHARTS                      -->
      <!-- =================================================================== -->
      <section id="panel-settlement" class="tab-panel hidden">
        <!-- Summary KPI Cards -->
        <div class="kpi-grid">
          <div class="kpi-card">
            <div class="kpi-label"><span>Total Trip Spend</span></div>
            <div class="kpi-value" id="settle-kpi-total">₹12,600</div>
            <div class="kpi-sub" id="settle-kpi-exp-count">Across 3 shared expenses</div>
          </div>
          <div class="kpi-card">
            <div class="kpi-label"><span>Per-Person Average</span></div>
            <div class="kpi-value" style="color: var(--royal-600);" id="settle-kpi-avg">₹3,150</div>
            <div class="kpi-sub">Weighted by active trip days</div>
          </div>
          <div class="kpi-card">
            <div class="kpi-label"><span>Active Travellers</span></div>
            <div class="kpi-value" id="settle-kpi-members">4 Members</div>
            <div class="kpi-sub">3 from Day 1 · 1 joined Day 4</div>
          </div>
          <div class="kpi-card">
            <div class="kpi-label"><span>Trip Status</span></div>
            <div class="kpi-value" id="settle-kpi-status" style="font-size: 1.25rem; margin-top: 8px; color: var(--emerald-600);">Active (Day 1–6)</div>
            <div class="kpi-sub"><a href="#" onclick="event.preventDefault(); toggleCloseTrip();" id="settle-status-link" style="color: var(--royal-600); font-weight: 700; text-decoration: none;">Close Trip as Admin →</a></div>
          </div>
        </div>

        <!-- Minimised Transfers + Per-Person Ledger -->
        <div class="grid-2" style="margin-bottom: 20px;">
          <!-- Minimised Debt Settlement Engine -->
          <div class="card">
            <div class="card-header" style="background: linear-gradient(90deg, var(--terracotta-50), var(--royal-50));">
              <div>
                <h2 class="card-title">Minimised Debt Settlement</h2>
                <p class="card-subtitle">Greedy cash-flow minimisation reduces transfers to the fewest payments</p>
              </div>
              <span class="badge badge-royal" id="transfer-count-badge">3 Transfers</span>
            </div>
            <div class="card-body" id="minimised-transfers-container">
              <!-- Populated dynamically -->
            </div>
          </div>

          <!-- Per-Person Fair Share Breakdown -->
          <div class="card">
            <div class="card-header">
              <div>
                <h2 class="card-title">Member Ledger Breakdown</h2>
                <p class="card-subtitle">Upfront Paid vs. Join-Date Fair Share & Net Balance</p>
              </div>
            </div>
            <div id="member-ledger-container">
              <!-- Populated dynamically -->
            </div>
          </div>
        </div>

        <!-- Pure SVG/CSS Charts Row -->
        <div class="grid-2">
          <!-- Category-wise Spend Breakdown -->
          <div class="card">
            <div class="card-header">
              <div>
                <h2 class="card-title">Category-Wise Spend Breakdown</h2>
                <p class="card-subtitle">Accommodation, Food, Transport & Activities share</p>
              </div>
            </div>
            <div class="card-body" id="category-chart-container">
              <!-- Populated dynamically -->
            </div>
          </div>

          <!-- Day-wise Spend Bar Chart -->
          <div class="card">
            <div class="card-header">
              <div>
                <h2 class="card-title">Day-Wise Spend Progression (Day 1 – Day 6)</h2>
                <p class="card-subtitle">Daily expenditure distribution across the itinerary</p>
              </div>
            </div>
            <div class="card-body" id="day-chart-container">
              <!-- Populated dynamically -->
            </div>
          </div>
        </div>
      </section>

    </div>
  </main>

  <!-- ===================================================================== -->
  <!-- MODAL 1: ADD / INSERT ROUTE STOP                                      -->
  <!-- ===================================================================== -->
  <div id="modal-add-stop" class="modal-backdrop hidden">
    <div class="modal-box">
      <div class="card-header">
        <h3 class="card-title">Add / Insert Route Stop</h3>
        <button class="btn btn-outline btn-sm" onclick="closeAddStopModal()">✕</button>
      </div>
      <form class="card-body" onsubmit="handleAddStop(event)">
        <div class="form-group">
          <label class="form-label" for="input-stop-city">Destination City</label>
          <input id="input-stop-city" type="text" class="form-control" required list="city-suggestions" placeholder="e.g. Jodhpur, Bikaner, Mount Abu" />
          <datalist id="city-suggestions">
            <option value="Jodhpur"></option>
            <option value="Jaisalmer"></option>
            <option value="Mount Abu"></option>
            <option value="Bikaner"></option>
            <option value="Chittorgarh"></option>
          </datalist>
        </div>
        <div class="form-row-2">
          <div class="form-group">
            <label class="form-label" for="input-stop-pos">Insert Position</label>
            <select id="input-stop-pos" class="form-control"></select>
          </div>
          <div class="form-group">
            <label class="form-label" for="input-stop-day">Day Label</label>
            <select id="input-stop-day" class="form-control">
              <option value="Day 1">Day 1</option>
              <option value="Day 2">Day 2</option>
              <option value="Day 3" selected>Day 3</option>
              <option value="Day 4">Day 4</option>
              <option value="Day 5">Day 5</option>
              <option value="Day 6">Day 6</option>
            </select>
          </div>
        </div>
        <div class="form-group">
          <label class="form-label" for="input-stop-mode">Travel Mode into Stop</label>
          <select id="input-stop-mode" class="form-control">
            <option value="Train">Train</option>
            <option value="Cab" selected>Cab</option>
            <option value="Bus">Bus</option>
            <option value="Flight">Flight</option>
            <option value="Bike">Bike</option>
          </select>
        </div>
        <div style="display: flex; justify-content: flex-end; gap: 8px; margin-top: 16px;">
          <button type="button" class="btn btn-outline" onclick="closeAddStopModal()">Cancel</button>
          <button type="submit" class="btn btn-primary">Save Stop to Route</button>
        </div>
      </form>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- MODAL 2: ADD EXPENSE (AUTO-SPLIT BY JOIN DATE OR CUSTOM CHECKBOXES)   -->
  <!-- ===================================================================== -->
  <div id="modal-add-expense" class="modal-backdrop hidden">
    <div class="modal-box" style="max-width: 520px;">
      <div class="card-header">
        <div>
          <h3 class="card-title">Add Shared Expense</h3>
          <p class="card-subtitle">Supports automatic join-date filtering or custom participant selection</p>
        </div>
        <button class="btn btn-outline btn-sm" onclick="closeAddExpenseModal()">✕</button>
      </div>
      <form class="card-body" onsubmit="handleAddExpense(event)">
        <div class="form-group">
          <label class="form-label" for="input-exp-title">Expense Description</label>
          <input id="input-exp-title" type="text" class="form-control" required placeholder="e.g. City Palace Entry Tickets or Sunset Dinner" />
        </div>
        <div class="form-row-2">
          <div class="form-group">
            <label class="form-label" for="input-exp-amount">Amount (₹)</label>
            <input id="input-exp-amount" type="number" min="1" step="1" class="form-control" required placeholder="1600" />
          </div>
          <div class="form-group">
            <label class="form-label" for="input-exp-day">Trip Day (Day 1–6)</label>
            <select id="input-exp-day" class="form-control" onchange="syncExpenseParticipantsUI()">
              <option value="1">Day 1</option>
              <option value="2">Day 2</option>
              <option value="3">Day 3</option>
              <option value="4" selected>Day 4</option>
              <option value="5">Day 5</option>
              <option value="6">Day 6</option>
            </select>
          </div>
        </div>
        <div class="form-row-2">
          <div class="form-group">
            <label class="form-label" for="input-exp-payer">Paid By</label>
            <select id="input-exp-payer" class="form-control"></select>
          </div>
          <div class="form-group">
            <label class="form-label" for="input-exp-category">Category</label>
            <select id="input-exp-category" class="form-control">
              <option value="Accommodation">Accommodation</option>
              <option value="Food">Food</option>
              <option value="Transport">Transport</option>
              <option value="Activities" selected>Activities</option>
            </select>
          </div>
        </div>

        <div class="form-group">
          <div style="display: flex; align-items: center; justify-content: space-between; margin-bottom: 6px;">
            <label class="form-label" style="margin-bottom: 0;">Split Mode & Participants</label>
            <label style="font-size: 0.74rem; font-weight: 700; color: var(--royal-600); display: inline-flex; align-items: center; gap: 5px; cursor: pointer;">
              <input id="input-exp-auto-join" type="checkbox" checked onchange="syncExpenseParticipantsUI()" />
              Auto-split by Join Date
            </label>
          </div>
          <div id="expense-participants-grid" class="checkbox-grid"></div>
        </div>

        <div style="display: flex; justify-content: flex-end; gap: 8px; margin-top: 16px;">
          <button type="button" class="btn btn-outline" onclick="closeAddExpenseModal()">Cancel</button>
          <button type="submit" class="btn btn-primary">Record Expense</button>
        </div>
      </form>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- MODAL 3: SHAREABLE INVITE LINK DRAWER / MODAL                         -->
  <!-- ===================================================================== -->
  <div id="modal-invite-drawer" class="modal-backdrop hidden">
    <div class="modal-box">
      <div class="card-header">
        <div>
          <h3 class="card-title">Invite Friends to Rajasthan Trip</h3>
          <p class="card-subtitle">Share this link or simulate a friend joining on any day</p>
        </div>
        <button class="btn btn-outline btn-sm" onclick="closeInviteDrawer()">✕</button>
      </div>
      <div class="card-body">
        <div class="form-group">
          <label class="form-label">Shareable Trip Link</label>
          <div style="display: flex; gap: 8px;">
            <input id="drawer-invite-url" type="text" readonly class="form-control" style="font-family: var(--font-mono); font-size: 0.76rem; background: var(--bg-subtle);" value="https://tripsync.app/join/RAJASTHAN-DAY1-6" />
            <button type="button" class="btn btn-dark btn-sm" onclick="copyInviteLink('drawer-invite-url')">Copy Invite Link</button>
          </div>
        </div>

        <hr style="border: none; border-top: 1px solid var(--border-light); margin: 16px 0;" />

        <form onsubmit="handleJoinMember(event, 'drawer')">
          <div style="font-weight: 700; font-size: 0.85rem; margin-bottom: 10px;">Simulate Member Joining on Day X</div>
          <div class="form-row-2">
            <div class="form-group">
              <label class="form-label" for="drawer-member-name">Traveller Name</label>
              <input id="drawer-member-name" type="text" class="form-control" required placeholder="e.g. Aarav" />
            </div>
            <div class="form-group">
              <label class="form-label" for="drawer-member-day">Join Date</label>
              <select id="drawer-member-day" class="form-control">
                <option value="1">Day 1</option>
                <option value="2">Day 2</option>
                <option value="3">Day 3</option>
                <option value="4" selected>Day 4</option>
                <option value="5">Day 5</option>
                <option value="6">Day 6</option>
              </select>
            </div>
          </div>
          <button type="submit" class="btn btn-royal" style="width: 100%;">Simulate Member Joining</button>
        </form>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- JAVASCRIPT ENGINE (100% SELF-CONTAINED, ZERO EXTERNAL LIBRARIES)      -->
  <!-- ===================================================================== -->
  <script>
    // -------------------------------------------------------------------------
    // 1. DESTINATION KNOWLEDGE BASE (Travel Times, Sights & Must-Try Local Food)
    // -------------------------------------------------------------------------
    const CITY_DATA = {
      'Delhi': {
        tagline: 'Historic Capital & Trip Departure Hub',
        coords: { x: 545, y: 74 },
        sights: ['India Gate & Kartavya Path', 'Humayun’s Tomb', 'Qutub Minar'],
        food: ['Chole Bhature at Paharganj', 'Paranthe Wali Gali', 'Kullhad Masala Chai'],
        tip: 'Catch the early morning Shatabdi Express from New Delhi Station for a comfortable 4h 30m train journey to Jaipur.'
      },
      'Jaipur': {
        tagline: 'The Pink City of Palaces & Forts',
        coords: { x: 435, y: 145 },
        sights: ['Amber Fort & Sheesh Mahal', 'Hawa Mahal', 'Chokhi Dhani Cultural Village'],
        food: ['Pyaz Kachori at Rawat', 'Dal Baati Churma Thali', 'Mawa Ghewar & Lassi'],
        tip: 'Jaipur Heritage Hotel (₹9,000) & Chokhi Dhani Dinner (₹2,400) are split only among Day 1–2 members (Aman, Riya & Karan).'
      },
      'Ajmer': {
        tagline: 'Sufi Heritage & Ana Sagar Lake (Inserted Day 3)',
        coords: { x: 355, y: 185 },
        sights: ['Ajmer Sharif Dargah', 'Ana Sagar Lake Promenade', 'Adhai Din Ka Jhonpra'],
        food: ['Kadhi Kachori', 'Sohan Halwa', 'Dargah Bazaar Malpua'],
        tip: 'Added on Day 3 between Jaipur and Pushkar — just a 30-minute scenic cab drive across Nag Pahar to Pushkar.'
      },
      'Pushkar': {
        tagline: 'Sacred Lake Ghats & Desert Cafes',
        coords: { x: 295, y: 205 },
        sights: ['Pushkar Lake & 52 Ghats', 'Brahma Temple', 'Savitri Mata Hill Ropeway'],
        food: ['Hot Pushkar Malpua', 'Rooftop Falafel & Hummus', 'Rose Gulkand Lassi'],
        tip: 'Neha joins the group here on Day 4 via the invite link!'
      },
      'Udaipur': {
        tagline: 'The City of Lakes & Royal Courtyards',
        coords: { x: 255, y: 305 },
        sights: ['Lake Pichola & City Palace', 'Gangaur Ghat Sunset', 'Saheliyon-ki-Bari'],
        food: ['Rajasthani Laal Maas & Gatte', 'Kachori by Lake Pichola', 'Mewari Thali'],
        tip: 'Karan’s ₹1,200 Lake Pichola Scooter Rental on Day 4 is split equally across all 4 active members (₹300 each).'
      },
      'Jodhpur': {
        tagline: 'The Blue City & Mehrangarh Ramparts',
        coords: { x: 190, y: 175 },
        sights: ['Mehrangarh Fort', 'Jaswant Thada', 'Toorji Ka Jhalra Stepwell'],
        food: ['Mirchi Bada', 'Makhaniya Lassi', 'Mawa Kachori'],
        tip: 'Explore the blue Brahmpuri heritage lanes right beneath the fort walls.'
      },
      'Jaisalmer': {
        tagline: 'Golden Sandstone Fortress & Sam Dunes',
        coords: { x: 120, y: 150 },
        sights: ['Sonar Quila Living Fort', 'Patwon Ki Haveli', 'Sam Sand Dunes'],
        food: ['Ker Sangri', 'Ghotua Ladoo', 'Desert Camp Dinner'],
        tip: 'Ideal overnight desert extension.'
      }
    };

    const MODE_META = {
      'Train': { badgeClass: 'badge-royal', speed: 65 },
      'Cab': { badgeClass: 'badge-amber', speed: 55 },
      'Bus': { badgeClass: 'badge-active', speed: 48 },
      'Flight': { badgeClass: 'badge-terracotta', speed: 500 },
      'Bike': { badgeClass: 'badge-neutral', speed: 40 }
    };

    function estimateLeg(fromCity, toCity, mode) {
      const key = `${fromCity}->${toCity}`;
      const known = {
        'Delhi->Jaipur': { km: 280, duration: '4h 30m' },
        'Jaipur->Ajmer': { km: 135, duration: '2h 15m' },
        'Ajmer->Pushkar': { km: 15, duration: '30m' },
        'Jaipur->Pushkar': { km: 145, duration: '2h 40m' },
        'Pushkar->Udaipur': { km: 285, duration: '5h 00m' },
        'Ajmer->Udaipur': { km: 270, duration: '4h 45m' }
      };
      if (known[key]) {
        return mode === 'Flight' ? { km: known[key].km, duration: '55m' } : known[key];
      }
      const c1 = CITY_DATA[fromCity]?.coords || { x: 320, y: 190 };
      const c2 = CITY_DATA[toCity]?.coords || { x: 260, y: 240 };
      const km = Math.max(25, Math.round(Math.hypot(c2.x - c1.x, c2.y - c1.y) * 1.45));
      const minsTotal = Math.round((km / (MODE_META[mode]?.speed || 50)) * 60);
      const h = Math.floor(minsTotal / 60);
      const m = minsTotal % 60;
      return { km, duration: h > 0 ? `${h}h ${m}m` : `${m}m` };
    }

    // -------------------------------------------------------------------------
    // 2. PRE-LOADED SCENARIO DATA & LOCALSTORAGE PERSISTENCE
    // -------------------------------------------------------------------------
    const STORAGE_KEY = 'tripsync_gh_pages_v2';

    function createDefaultScenario() {
      return {
        tripName: 'Rajasthan Trip',
        isClosed: false,
        viewingAs: 'aman',
        selectedStopId: 'stop-ajmer',
        latestRouteNote: 'Ajmer added (Day 3)',
        members: [
          { id: 'aman', name: 'Aman', role: 'Admin', joinedDay: 1, color: '#3d4ec0' },
          { id: 'riya', name: 'Riya', role: 'Member', joinedDay: 1, color: '#dc643c' },
          { id: 'karan', name: 'Karan', role: 'Member', joinedDay: 1, color: '#059669' },
          { id: 'neha', name: 'Neha', role: 'Member', joinedDay: 4, color: '#d97706' }
        ],
        stops: [
          { id: 'stop-delhi', city: 'Delhi', dayLabel: 'Day 1', modeFromPrev: null, badge: 'Start' },
          { id: 'stop-jaipur', city: 'Jaipur', dayLabel: 'Day 1–2', modeFromPrev: 'Train', badge: '2 Nights' },
          { id: 'stop-ajmer', city: 'Ajmer', dayLabel: 'Day 3', modeFromPrev: 'Cab', badge: 'Added Day 3' },
          { id: 'stop-pushkar', city: 'Pushkar', dayLabel: 'Day 3–4', modeFromPrev: 'Cab', badge: 'Neha joins Day 4' },
          { id: 'stop-udaipur', city: 'Udaipur', dayLabel: 'Day 5–6', modeFromPrev: 'Bus', badge: 'Finale' }
        ],
        expenses: [
          {
            id: 'exp-1',
            title: 'Jaipur Heritage Hotel Booking',
            amount: 9000,
            paidBy: 'aman',
            day: 1,
            category: 'Accommodation',
            participants: ['aman', 'riya', 'karan']
          },
          {
            id: 'exp-2',
            title: 'Chokhi Dhani Group Dinner in Jaipur',
            amount: 2400,
            paidBy: 'riya',
            day: 2,
            category: 'Food',
            participants: ['aman', 'riya', 'karan']
          },
          {
            id: 'exp-3',
            title: 'Udaipur Lake Pichola Scooter Rental',
            amount: 1200,
            paidBy: 'karan',
            day: 4,
            category: 'Transport',
            participants: ['aman', 'riya', 'karan', 'neha']
          }
        ],
        activityLog: [
          { day: 'Day 1', text: 'Aman created "Rajasthan Trip" (Delhi → Jaipur → Pushkar → Udaipur) and invited Riya & Karan via link.' },
          { day: 'Day 1', text: 'Aman logged Jaipur Heritage Hotel Booking (₹9,000) split among Aman, Riya & Karan (₹3,000 each).' },
          { day: 'Day 2', text: 'Riya logged Chokhi Dhani Group Dinner in Jaipur (₹2,400) split among Aman, Riya & Karan (₹800 each).' },
          { day: 'Day 3', text: 'Group inserted Ajmer stop between Jaipur and Pushkar (Cab transit). Route updated for everyone.' },
          { day: 'Day 4', text: 'Neha joined via invite link (Join Date: Day 4). Earlier Day 1–3 expenses remain excluded for her.' },
          { day: 'Day 4', text: 'Karan logged Udaipur Lake Pichola Scooter Rental (₹1,200) split equally among all 4 active members (₹300 each).' }
        ],
        settledKeys: []
      };
    }

    let state = loadState();
    let activeTab = 'route';

    function loadState() {
      try {
        const saved = localStorage.getItem(STORAGE_KEY);
        if (saved) return JSON.parse(saved);
      } catch (err) {
        // Fallback if localStorage is restricted
      }
      return createDefaultScenario();
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch (err) {
        // Ignore storage errors in private mode
      }
    }

    function resetDemoData() {
      state = createDefaultScenario();
      saveState();
      renderAll();
      toast('Demo data reset to the Rajasthan Trip scenario.', 'info');
    }

    // -------------------------------------------------------------------------
    // 3. TOAST NOTIFICATIONS & TAB SWITCHING
    // -------------------------------------------------------------------------
    function toast(message, kind = 'default') {
      const stack = document.getElementById('toast-stack');
      const el = document.createElement('div');
      el.className = `toast-msg ${kind}`;
      el.textContent = message;
      stack.appendChild(el);
      setTimeout(() => {
        el.style.opacity = '0';
        el.style.transition = 'opacity 0.25s ease';
        setTimeout(() => el.remove(), 260);
      }, 3200);
    }

    function switchTab(tab) {
      activeTab = tab;
      document.querySelectorAll('.tab-panel').forEach(p => p.classList.add('hidden'));
      document.getElementById(`panel-${tab}`).classList.remove('hidden');

      document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
      document.getElementById(`tab-btn-${tab}`).classList.add('active');

      if (tab === 'settlement') {
        renderSettlement();
      }
    }

    function handleViewerChange(memberId) {
      state.viewingAs = memberId;
      saveState();
      const m = state.members.find(x => x.id === memberId);
      toast(`Switched view to ${m.name} (${m.role})`, 'info');
    }

    function toggleCloseTrip() {
      const viewer = state.members.find(m => m.id === state.viewingAs);
      if (viewer && viewer.role !== 'Admin') {
        toast('Only Admin (Aman) can close or reopen the trip. Switch "Viewing as" to Aman.', 'warning');
        return;
      }
      state.isClosed = !state.isClosed;
      if (state.isClosed) {
        state.activityLog.push({
          day: 'Day 6',
          text: 'Admin Aman closed the trip on Day 6. Final charts & minimised debt settlement generated.'
        });
        saveState();
        renderAll();
        switchTab('settlement');
        toast('Trip closed on Day 6! Final Settlement & Analytics ready.', 'default');
      } else {
        state.activityLog.push({
          day: 'Day 6',
          text: 'Admin Aman reopened the trip for itinerary or expense updates.'
        });
        saveState();
        renderAll();
        toast('Trip reopened for editing.', 'info');
      }
    }

    // -------------------------------------------------------------------------
    // 4. HEADER RENDERING
    // -------------------------------------------------------------------------
    function renderHeader() {
      const viewerSelect = document.getElementById('viewer-select');
      viewerSelect.innerHTML = state.members.map(m =>
        `<option value="${m.id}" ${m.id === state.viewingAs ? 'selected' : ''}>${m.name} (${m.role})</option>`
      ).join('');

      const routeText = state.stops.map(s => s.city).join(' → ');
      document.getElementById('header-route-summary').textContent =
        `${routeText} · ${state.members.length} Travellers`;

      const statusPill = document.getElementById('trip-status-pill');
      const closeBtn = document.getElementById('close-trip-btn');
      const banner = document.getElementById('closed-trip-banner');

      if (state.isClosed) {
        statusPill.className = 'badge badge-closed';
        statusPill.innerHTML = `<span class="dot" style="background: var(--royal-600);"></span> Closed · Day 6 Final`;
        closeBtn.className = 'btn btn-dark btn-sm';
        closeBtn.innerHTML = `<span>Reopen Trip</span>`;
        banner.classList.remove('hidden');
      } else {
        statusPill.className = 'badge badge-active';
        statusPill.innerHTML = `<span class="dot" style="background: var(--emerald-600);"></span> Active · Day 1–6`;
        closeBtn.className = 'btn btn-royal btn-sm';
        closeBtn.innerHTML = `<span>Close Trip (Day 6)</span>`;
        banner.classList.add('hidden');
      }

      document.getElementById('badge-expense-count').textContent = state.expenses.length;
      document.getElementById('badge-member-count').textContent = state.members.length;
    }

    // -------------------------------------------------------------------------
    // 5. ROUTE TIMELINE, SVG MAP & DESTINATION GUIDE
    // -------------------------------------------------------------------------
    function renderRoute() {
      const container = document.getElementById('route-timeline-container');
      let totalKm = 0;
      let totalMins = 0;
      let html = '';

      state.stops.forEach((stop, idx) => {
        const selected = stop.id === state.selectedStopId;

        if (idx > 0) {
          const prev = state.stops[idx - 1];
          const mode = stop.modeFromPrev || 'Cab';
          const est = estimateLeg(prev.city, stop.city, mode);
          totalKm += est.km;

          const hMatch = est.duration.match(/(\d+)h/);
          const mMatch = est.duration.match(/(\d+)m/);
          totalMins += (hMatch ? parseInt(hMatch[1], 10) * 60 : 0) + (mMatch ? parseInt(mMatch[1], 10) : 0);

          const badgeCls = MODE_META[mode]?.badgeClass || 'badge-neutral';
          html += `
            <div class="leg-connector">
              <div style="display: flex; align-items: center; gap: 8px; flex-wrap: wrap;">
                <span class="mode-pill ${badgeCls}">
                  <span>Transit:</span>
                  <select onchange="changeStopMode('${stop.id}', this.value)">
                    ${Object.keys(MODE_META).map(m => `<option value="${m}" ${m === mode ? 'selected' : ''}>${m}</option>`).join('')}
                  </select>
                </span>
                <span style="font-size: 0.74rem; color: var(--text-muted); font-weight: 600;">${est.km} km · ~${est.duration}</span>
              </div>
              <button class="btn btn-outline btn-sm" style="padding: 3px 8px; font-size: 0.7rem;" onclick="openAddStopModal(${idx})">
                + Insert stop
              </button>
            </div>
          `;
        }

        const pinColor = idx === 0 ? 'var(--royal-600)' : idx === state.stops.length - 1 ? 'var(--emerald-600)' : 'var(--terracotta-600)';
        html += `
          <div class="stop-card ${selected ? 'selected' : ''}" onclick="selectStop('${stop.id}')">
            <div style="display: flex; align-items: center; gap: 11px; min-width: 0;">
              <div class="stop-index" style="background: ${pinColor};">${idx + 1}</div>
              <div style="min-width: 0;">
                <div style="display: flex; align-items: center; gap: 6px; flex-wrap: wrap;">
                  <span style="font-weight: 800; font-size: 0.94rem;">${stop.city}</span>
                  <span class="badge badge-neutral">${stop.dayLabel}</span>
                  ${stop.badge ? `<span class="badge badge-amber">${stop.badge}</span>` : ''}
                </div>
                <div style="font-size: 0.75rem; color: var(--text-muted); margin-top: 2px;">
                  ${CITY_DATA[stop.city]?.tagline || 'Custom Rajasthan Destination'}
                </div>
              </div>
            </div>
            ${state.stops.length > 2 ? `
              <button class="btn btn-outline btn-sm" style="padding: 4px 8px; color: var(--rose-600);" onclick="event.stopPropagation(); removeStop('${stop.id}')" title="Remove stop">✕</button>
            ` : ''}
          </div>
        `;
      });

      container.innerHTML = html;

      const totalSpend = state.expenses.reduce((s, e) => s + e.amount, 0);
      const hrs = Math.floor(totalMins / 60);
      const mins = totalMins % 60;
      document.getElementById('kpi-stops').textContent = `${state.stops.length} Cities`;
      document.getElementById('kpi-distance').textContent = `${totalKm} km`;
      document.getElementById('kpi-duration').textContent = `~${hrs}h ${mins}m across ${Math.max(0, state.stops.length - 1)} legs`;
      document.getElementById('kpi-spend').textContent = `₹${totalSpend.toLocaleString('en-IN')}`;
      document.getElementById('kpi-update').textContent = state.latestRouteNote;

      renderMapSvg();
      renderDestinationGuide();
    }

    function getStopCoordinates(stop, idx) {
      if (CITY_DATA[stop.city]) return CITY_DATA[stop.city].coords;
      const customSlots = [
        { x: 195, y: 170 },
        { x: 140, y: 230 },
        { x: 325, y: 265 },
        { x: 475, y: 215 }
      ];
      return customSlots[idx % customSlots.length];
    }

    function renderMapSvg() {
      const edgesG = document.getElementById('svg-edges-layer');
      const nodesG = document.getElementById('svg-nodes-layer');
      const points = state.stops.map((s, i) => ({ ...s, ...getStopCoordinates(s, i), index: i }));

      let edgesHtml = '';
      for (let i = 0; i < points.length - 1; i++) {
        const a = points[i];
        const b = points[i + 1];
        const mx = (a.x + b.x) / 2;
        const my = (a.y + b.y) / 2;
        const mode = b.modeFromPrev || 'Cab';
        const est = estimateLeg(a.city, b.city, mode);

        edgesHtml += `
          <line x1="${a.x}" y1="${a.y}" x2="${b.x}" y2="${b.y}" stroke="#cbd5e1" stroke-width="5" stroke-linecap="round" />
          <line x1="${a.x}" y1="${a.y}" x2="${b.x}" y2="${b.y}" stroke="url(#routeStrokeGrad)" stroke-width="3" stroke-linecap="round" class="svg-animated-route" />
          <g transform="translate(${mx}, ${my})">
            <rect x="-38" y="-11" width="76" height="22" rx="11" fill="#ffffff" stroke="#cbd5e1" stroke-width="1.2" />
            <text x="0" y="3.5" text-anchor="middle" font-size="9" font-weight="700" fill="#1e293b">${mode} · ${est.duration}</text>
          </g>
        `;
      }

      let nodesHtml = '';
      points.forEach((p, idx) => {
        const isSel = p.id === state.selectedStopId;
        const fill = idx === 0 ? '#3d4ec0' : idx === points.length - 1 ? '#059669' : '#dc643c';
        nodesHtml += `
          <g onclick="selectStop('${p.id}')" style="cursor: pointer;">
            ${isSel ? `<circle cx="${p.x}" cy="${p.y}" r="18" fill="${fill}" fill-opacity="0.22" />` : ''}
            <circle cx="${p.x}" cy="${p.y}" r="${isSel ? 13 : 10}" fill="${fill}" stroke="#ffffff" stroke-width="3" />
            <text x="${p.x}" y="${p.y + 3.5}" text-anchor="middle" font-size="10" font-weight="800" fill="#ffffff">${idx + 1}</text>
            <g transform="translate(${p.x}, ${p.y - 23})">
              <rect x="-42" y="-12" width="84" height="20" rx="8" fill="${isSel ? '#0f172a' : '#ffffff'}" stroke="${isSel ? '#0f172a' : '#cbd5e1'}" stroke-width="1" />
              <text x="0" y="1.5" text-anchor="middle" font-size="10.5" font-weight="700" fill="${isSel ? '#ffffff' : '#0f172a'}">${p.city}</text>
            </g>
          </g>
        `;
      });

      edgesG.innerHTML = edgesHtml;
      nodesG.innerHTML = nodesHtml;
    }

    function renderDestinationGuide() {
      const box = document.getElementById('destination-guide-container');
      const stop = state.stops.find(s => s.id === state.selectedStopId) || state.stops[0];
      const idx = state.stops.findIndex(s => s.id === stop.id);
      const info = CITY_DATA[stop.city] || {
        tagline: 'Custom Rajasthan Heritage Stop',
        sights: ['Historic Old Town Walk', 'Sunset Fort Viewpoint', 'Local Handicraft Market'],
        food: ['Traditional Rajasthani Thali', 'Masala Kachori', 'Kullhad Chai'],
        tip: 'Coordinate morning departure times with the group to stay on schedule.'
      };

      let legInfo = 'Trip Departure Hub (Day 1)';
      if (idx > 0) {
        const prev = state.stops[idx - 1];
        const mode = stop.modeFromPrev || 'Cab';
        const est = estimateLeg(prev.city, stop.city, mode);
        legInfo = `${prev.city} → ${stop.city} by ${mode} (${est.km} km · ~${est.duration})`;
      }

      box.innerHTML = `
        <div class="card-header" style="background: var(--bg-subtle);">
          <div>
            <div style="display: flex; align-items: center; gap: 8px; flex-wrap: wrap;">
              <span class="badge badge-terracotta">Stop #${idx + 1}</span>
              <h3 class="card-title">${stop.city} — Local Destination Guide</h3>
            </div>
            <p class="card-subtitle">${info.tagline} · <strong style="color: var(--royal-700);">${legInfo}</strong></p>
          </div>
          <span class="badge badge-neutral">${stop.dayLabel}</span>
        </div>
        <div class="card-body">
          <div class="guide-grid">
            <div class="guide-box sights">
              <h4 style="color: var(--royal-700);">Top Places to Visit</h4>
              <ul>
                ${info.sights.map(s => `<li><span class="dot" style="background: var(--royal-600);"></span><span>${s}</span></li>`).join('')}
              </ul>
            </div>
            <div class="guide-box food">
              <h4 style="color: var(--terracotta-700);">Must-Try Local Food</h4>
              <ul>
                ${info.food.map(f => `<li><span class="dot" style="background: var(--terracotta-600);"></span><span>${f}</span></li>`).join('')}
              </ul>
            </div>
          </div>
          <div class="tip-box">
            <strong>TripSync Note:</strong> ${info.tip}
          </div>
        </div>
      `;
    }

    function selectStop(id) {
      state.selectedStopId = id;
      saveState();
      renderRoute();
    }

    function changeStopMode(stopId, newMode) {
      const stop = state.stops.find(s => s.id === stopId);
      if (stop) {
        stop.modeFromPrev = newMode;
        state.latestRouteNote = `${stop.city} transit set to ${newMode}`;
        state.activityLog.push({
          day: stop.dayLabel,
          text: `Updated travel mode into ${stop.city} to ${newMode}.`
        });
        saveState();
        renderAll();
        toast(`Travel mode to ${stop.city} updated to ${newMode}.`);
      }
    }

    function removeStop(stopId) {
      if (state.isClosed) {
        toast('Trip is closed on Day 6. Reopen trip to edit route.', 'warning');
        return;
      }
      const target = state.stops.find(s => s.id === stopId);
      state.stops = state.stops.filter(s => s.id !== stopId);
      if (state.stops.length > 0) state.stops[0].modeFromPrev = null;
      if (state.selectedStopId === stopId && state.stops.length > 0) {
        state.selectedStopId = state.stops[0].id;
      }
      state.latestRouteNote = `Removed ${target?.city || 'stop'}`;
      saveState();
      renderAll();
      toast(`Removed ${target?.city} from route.`, 'info');
    }

    function openAddStopModal(insertIndex = null) {
      if (state.isClosed) {
        toast('Trip is closed on Day 6. Reopen trip to add stops.', 'warning');
        return;
      }
      const posSel = document.getElementById('input-stop-pos');
      let opts = '';
      for (let i = 1; i <= state.stops.length; i++) {
        const prev = state.stops[i - 1].city;
        const next = state.stops[i]?.city;
        const label = next ? `Between ${prev} & ${next}` : `After ${prev} (End of route)`;
        const sel = (insertIndex === i || (insertIndex === null && i === state.stops.length)) ? 'selected' : '';
        opts += `<option value="${i}" ${sel}>${label}</option>`;
      }
      posSel.innerHTML = opts;
      document.getElementById('input-stop-city').value = '';
      document.getElementById('modal-add-stop').classList.remove('hidden');
    }

    function closeAddStopModal() {
      document.getElementById('modal-add-stop').classList.add('hidden');
    }

    function handleAddStop(e) {
      e.preventDefault();
      const raw = document.getElementById('input-stop-city').value.trim();
      if (!raw) return;
      const city = raw.charAt(0).toUpperCase() + raw.slice(1);
      const idx = parseInt(document.getElementById('input-stop-pos').value, 10);
      const dayLabel = document.getElementById('input-stop-day').value;
      const mode = document.getElementById('input-stop-mode').value;

      const newStop = {
        id: 'stop-' + Date.now(),
        city,
        dayLabel,
        modeFromPrev: mode,
        badge: `Added ${dayLabel}`
      };
      state.stops.splice(idx, 0, newStop);
      state.selectedStopId = newStop.id;
      state.latestRouteNote = `${city} added (${dayLabel})`;
      state.activityLog.push({
        day: dayLabel,
        text: `Inserted new stop ${city} (${mode} transit). Route updated for all ${state.members.length} members.`
      });
      saveState();
      closeAddStopModal();
      renderAll();
      toast(`Added ${city} to route! Synced for all members.`);
    }

    // -------------------------------------------------------------------------
    // 6. EXPENSES & JOIN-DATE-AWARE FAIR SPLITS
    // -------------------------------------------------------------------------
    function renderExpenses() {
      const list = document.getElementById('expenses-list');
      const dayFilter = document.getElementById('expense-day-filter').value;
      const items = state.expenses
        .filter(e => dayFilter === 'all' || String(e.day) === dayFilter)
        .sort((a, b) => a.day - b.day);

      if (items.length === 0) {
        list.innerHTML = `
          <div class="card"><div class="card-body" style="text-align: center; padding: 32px;">
            <div style="font-weight: 700;">No expenses recorded for this day filter.</div>
            <div style="font-size: 0.78rem; color: var(--text-muted); margin-top: 4px;">Click "+ Add Expense" to log a shared cost.</div>
          </div></div>
        `;
        return;
      }

      list.innerHTML = items.map(exp => {
        const payer = state.members.find(m => m.id === exp.paidBy) || { name: 'Unknown' };
        const perHead = exp.participants.length > 0 ? exp.amount / exp.participants.length : 0;
        const excluded = state.members.filter(m => !exp.participants.includes(m.id));

        return `
          <div class="expense-card">
            <div style="flex: 1; min-width: 240px;">
              <div style="display: flex; align-items: center; gap: 7px; flex-wrap: wrap;">
                <span class="badge" style="background: var(--text-primary); color: #fff;">Day ${exp.day}</span>
                <span class="badge badge-neutral">${exp.category}</span>
                <strong style="font-size: 0.96rem;">${exp.title}</strong>
              </div>
              <div style="font-size: 0.78rem; color: var(--text-secondary); margin-top: 5px;">
                Paid by <strong>${payer.name}</strong> · Split equally among
                <strong style="color: var(--royal-700);">${exp.participants.length} members</strong>
                (<strong>₹${Math.round(perHead).toLocaleString('en-IN')}/person</strong>)
              </div>
              <div style="display: flex; flex-wrap: wrap; gap: 6px; margin-top: 9px;">
                ${exp.participants.map(pid => {
                  const m = state.members.find(x => x.id === pid);
                  return m ? `<span class="participant-chip chip-included">✓ ${m.name}</span>` : '';
                }).join('')}
                ${excluded.map(m => `
                  <span class="participant-chip chip-excluded" title="Joined on Day ${m.joinedDay}">
                    ✕ ${m.name} (Joined Day ${m.joinedDay})
                  </span>
                `).join('')}
              </div>
            </div>

            <div style="display: flex; flex-direction: column; align-items: flex-end; gap: 6px;">
              <div style="font-size: 1.25rem; font-weight: 800;">₹${exp.amount.toLocaleString('en-IN')}</div>
              ${!state.isClosed
                ? `<button class="btn btn-outline btn-sm" style="color: var(--rose-600); padding: 3px 8px; font-size: 0.7rem;" onclick="deleteExpense('${exp.id}')">Remove</button>`
                : `<span style="font-size: 0.7rem; color: var(--text-muted); font-weight: 600;">Locked</span>`
              }
            </div>
          </div>
        `;
      }).join('');
    }

    function openAddExpenseModal() {
      if (state.isClosed) {
        toast('Trip is closed on Day 6. Reopen trip to add expenses.', 'warning');
        return;
      }
      const payerSel = document.getElementById('input-exp-payer');
      payerSel.innerHTML = state.members.map(m =>
        `<option value="${m.id}" ${m.id === state.viewingAs ? 'selected' : ''}>${m.name} (Joined Day ${m.joinedDay})</option>`
      ).join('');

      document.getElementById('input-exp-title').value = '';
      document.getElementById('input-exp-amount').value = '';
      document.getElementById('input-exp-day').value = '4';
      document.getElementById('input-exp-auto-join').checked = true;
      syncExpenseParticipantsUI();
      document.getElementById('modal-add-expense').classList.remove('hidden');
    }

    function closeAddExpenseModal() {
      document.getElementById('modal-add-expense').classList.add('hidden');
    }

    function syncExpenseParticipantsUI() {
      const day = parseInt(document.getElementById('input-exp-day').value, 10);
      const autoJoin = document.getElementById('input-exp-auto-join').checked;
      const grid = document.getElementById('expense-participants-grid');

      grid.innerHTML = state.members.map(m => {
        const eligible = m.joinedDay <= day;
        const checked = autoJoin ? eligible : true;
        return `
          <label class="checkbox-item" style="${!eligible && autoJoin ? 'opacity: 0.65; background: var(--bg-muted);' : ''}">
            <span style="display: inline-flex; align-items: center; gap: 6px; font-weight: 600;">
              <input type="checkbox" name="exp-part" value="${m.id}" ${checked ? 'checked' : ''} />
              ${m.name}
            </span>
            <span class="badge ${eligible ? 'badge-active' : 'badge-amber'}" style="font-size: 0.65rem; padding: 1px 6px;">
              Day ${m.joinedDay}+
            </span>
          </label>
        `;
      }).join('');
    }

    function handleAddExpense(e) {
      e.preventDefault();
      const title = document.getElementById('input-exp-title').value.trim();
      const amount = parseFloat(document.getElementById('input-exp-amount').value);
      const day = parseInt(document.getElementById('input-exp-day').value, 10);
      const paidBy = document.getElementById('input-exp-payer').value;
      const category = document.getElementById('input-exp-category').value;
      const participants = Array.from(document.querySelectorAll('input[name="exp-part"]:checked')).map(cb => cb.value);

      if (participants.length === 0) {
        toast('Select at least one participant to split this expense.', 'warning');
        return;
      }

      const payer = state.members.find(m => m.id === paidBy);
      state.expenses.push({
        id: 'exp-' + Date.now(),
        title,
        amount,
        paidBy,
        day,
        category,
        participants
      });
      state.activityLog.push({
        day: `Day ${day}`,
        text: `${payer?.name || 'Member'} logged "${title}" (₹${amount.toLocaleString('en-IN')}) split among ${participants.length} members.`
      });
      state.settledKeys = [];
      saveState();
      closeAddExpenseModal();
      renderAll();
      toast(`Recorded "${title}" (₹${amount.toLocaleString('en-IN')}).`);
    }

    function deleteExpense(id) {
      state.expenses = state.expenses.filter(e => e.id !== id);
      state.settledKeys = [];
      saveState();
      renderAll();
      toast('Expense removed and balances updated.', 'info');
    }

    // -------------------------------------------------------------------------
    // 7. MEMBERS, INVITE DRAWER & ACTIVITY LOG
    // -------------------------------------------------------------------------
    function renderMembersAndLog() {
      document.getElementById('members-count-pill').textContent = `${state.members.length} Travellers`;
      const membersList = document.getElementById('members-list');

      membersList.innerHTML = state.members.map(m => `
        <div style="display: flex; align-items: center; justify-content: space-between; gap: 12px; padding: 14px 20px; border-bottom: 1px solid var(--bg-muted);">
          <div style="display: flex; align-items: center; gap: 12px;">
            <div class="avatar-circle" style="background: ${m.color};">${m.name.charAt(0).toUpperCase()}</div>
            <div>
              <div style="display: flex; align-items: center; gap: 7px;">
                <strong style="font-size: 0.92rem;">${m.name}</strong>
                <span class="badge ${m.role === 'Admin' ? 'badge-royal' : 'badge-neutral'}">${m.role}</span>
              </div>
              <div style="font-size: 0.75rem; color: var(--text-muted); margin-top: 2px;">
                ${m.joinedDay === 1 ? 'Joined at trip creation (Day 1)' : `Joined via invite link on Day ${m.joinedDay}`}
              </div>
            </div>
          </div>
          <span class="badge ${m.joinedDay === 1 ? 'badge-active' : 'badge-amber'}">
            Join Date: Day ${m.joinedDay}
          </span>
        </div>
      `).join('');

      const logContainer = document.getElementById('activity-log-list');
      logContainer.innerHTML = state.activityLog.map(item => `
        <div class="activity-item">
          <span class="badge badge-neutral" style="flex-shrink: 0;">${item.day}</span>
          <span style="color: var(--text-secondary);">${item.text}</span>
        </div>
      `).join('');
    }

    function openInviteDrawer() {
      document.getElementById('modal-invite-drawer').classList.remove('hidden');
    }

    function closeInviteDrawer() {
      document.getElementById('modal-invite-drawer').classList.add('hidden');
    }

    function copyInviteLink(fieldId = 'invite-url-field') {
      const input = document.getElementById(fieldId);
      input.select();
      input.setSelectionRange(0, 99999);
      try {
        document.execCommand('copy');
        toast('Invite link copied to clipboard!');
      } catch (e) {
        toast('Invite link: ' + input.value, 'info');
      }
    }

    function handleJoinMember(e, source = 'tab') {
      e.preventDefault();
      if (state.isClosed) {
        toast('Trip is closed on Day 6. Reopen trip to add members.', 'warning');
        return;
      }
      const nameEl = document.getElementById(source === 'drawer' ? 'drawer-member-name' : 'sim-member-name');
      const dayEl = document.getElementById(source === 'drawer' ? 'drawer-member-day' : 'sim-member-day');
      const rawName = nameEl.value.trim();
      if (!rawName) return;

      const joinedDay = parseInt(dayEl.value, 10);
      const palette = ['#7c3aed', '#0891b2', '#db2777', '#4f46e5', '#16a34a'];
      const newMember = {
        id: 'member-' + Date.now(),
        name: rawName.charAt(0).toUpperCase() + rawName.slice(1),
        role: 'Member',
        joinedDay,
        color: palette[state.members.length % palette.length]
      };

      state.members.push(newMember);

      // Include new member in existing expenses on or after their join day
      state.expenses.forEach(exp => {
        if (exp.day >= joinedDay && !exp.participants.includes(newMember.id)) {
          exp.participants.push(newMember.id);
        }
      });

      state.activityLog.push({
        day: `Day ${joinedDay}`,
        text: `${newMember.name} joined via invite link (Join Date: Day ${joinedDay}). Expenses prior to Day ${joinedDay} are excluded.`
      });

      nameEl.value = '';
      state.settledKeys = [];
      saveState();
      if (source === 'drawer') closeInviteDrawer();
      renderAll();
      toast(`${newMember.name} joined on Day ${joinedDay}! Ledgers recalculated.`);
    }

    // -------------------------------------------------------------------------
    // 8. GREEDY SETTLEMENT ENGINE & PURE SVG/CSS ANALYTICS CHARTS
    // -------------------------------------------------------------------------
    function calculateSettlements() {
      const ledger = {};
      state.members.forEach(m => {
        ledger[m.id] = { member: m, paid: 0, share: 0, net: 0 };
      });

      state.expenses.forEach(exp => {
        if (ledger[exp.paidBy]) {
          ledger[exp.paidBy].paid += exp.amount;
        }
        if (exp.participants.length > 0) {
          const splitAmt = exp.amount / exp.participants.length;
          exp.participants.forEach(pid => {
            if (ledger[pid]) ledger[pid].share += splitAmt;
          });
        }
      });

      const debtors = [];
      const creditors = [];

      Object.values(ledger).forEach(row => {
        row.net = Math.round((row.paid - row.share) * 100) / 100;
        if (row.net < -0.5) {
          debtors.push({ id: row.member.id, name: row.member.name, amount: Math.abs(row.net) });
        } else if (row.net > 0.5) {
          creditors.push({ id: row.member.id, name: row.member.name, amount: row.net });
        }
      });

      // Greedy cash-flow minimisation
      debtors.sort((a, b) => b.amount - a.amount);
      creditors.sort((a, b) => b.amount - a.amount);

      const transfers = [];
      let i = 0;
      let j = 0;
      while (i < debtors.length && j < creditors.length) {
        const pay = Math.min(debtors[i].amount, creditors[j].amount);
        const rounded = Math.round(pay);
        if (rounded > 0) {
          transfers.push({
            key: `${debtors[i].id}->${creditors[j].id}:${rounded}`,
            fromName: debtors[i].name,
            toName: creditors[j].name,
            amount: rounded
          });
        }
        debtors[i].amount -= pay;
        creditors[j].amount -= pay;
        if (debtors[i].amount < 0.5) i++;
        if (creditors[j].amount < 0.5) j++;
      }

      return { rows: Object.values(ledger), transfers };
    }

    function toggleTransferSettled(key) {
      const idx = state.settledKeys.indexOf(key);
      if (idx >= 0) {
        state.settledKeys.splice(idx, 1);
      } else {
        state.settledKeys.push(key);
        toast('Transfer marked as settled!');
      }
      saveState();
      renderSettlement();
    }

    function renderSettlement() {
      const { rows, transfers } = calculateSettlements();
      const totalSpend = state.expenses.reduce((s, e) => s + e.amount, 0);
      const avgSpend = state.members.length > 0 ? Math.round(totalSpend / state.members.length) : 0;

      document.getElementById('settle-kpi-total').textContent = `₹${totalSpend.toLocaleString('en-IN')}`;
      document.getElementById('settle-kpi-exp-count').textContent = `Across ${state.expenses.length} shared expenses`;
      document.getElementById('settle-kpi-avg').textContent = `₹${avgSpend.toLocaleString('en-IN')}`;
      document.getElementById('settle-kpi-members').textContent = `${state.members.length} Members`;

      const statusEl = document.getElementById('settle-kpi-status');
      const linkEl = document.getElementById('settle-status-link');
      if (state.isClosed) {
        statusEl.textContent = 'Closed (Day 6)';
        statusEl.style.color = 'var(--royal-700)';
        linkEl.textContent = 'Reopen Trip as Admin →';
      } else {
        statusEl.textContent = 'Active (Day 1–6)';
        statusEl.style.color = 'var(--emerald-600)';
        linkEl.textContent = 'Close Trip (Day 6) as Admin →';
      }

      // Minimised Transfers
      document.getElementById('transfer-count-badge').textContent = `${transfers.length} Payment${transfers.length === 1 ? '' : 's'}`;
      const transfersBox = document.getElementById('minimised-transfers-container');

      if (transfers.length === 0) {
        transfersBox.innerHTML = `<div style="padding: 18px; text-align: center; background: var(--emerald-50); border-radius: var(--radius-md); color: var(--emerald-700); font-weight: 700; font-size: 0.85rem;">All balances are completely settled (₹0 pending)!</div>`;
      } else {
        transfersBox.innerHTML = transfers.map(t => {
          const isDone = state.settledKeys.includes(t.key);
          return `
            <div class="transfer-row ${isDone ? 'settled' : ''}">
              <div style="display: flex; align-items: center; gap: 8px; flex-wrap: wrap;">
                <span class="badge" style="background: var(--rose-50); color: var(--rose-700); border-color: var(--rose-200);">${t.fromName}</span>
                <span style="font-size: 0.76rem; color: var(--text-muted); font-weight: 600;">pays →</span>
                <span class="badge badge-active">${t.toName}</span>
              </div>
              <div style="display: flex; align-items: center; gap: 10px;">
                <strong style="font-size: 1.05rem; ${isDone ? 'text-decoration: line-through; color: var(--text-muted);' : ''}">₹${t.amount.toLocaleString('en-IN')}</strong>
                <button class="btn btn-sm ${isDone ? 'btn-primary' : 'btn-outline'}" style="${isDone ? 'background: var(--emerald-600);' : ''}" onclick="toggleTransferSettled('${t.key}')">
                  ${isDone ? '✓ Settled' : 'Mark Settled'}
                </button>
              </div>
            </div>
          `;
        }).join('');
      }

      // Member Ledger Breakdown
      const ledgerBox = document.getElementById('member-ledger-container');
      ledgerBox.innerHTML = rows.map(r => {
        const net = Math.round(r.net);
        const badgeStyle = net > 0
          ? 'background: var(--emerald-50); color: var(--emerald-700); border-color: var(--emerald-200);'
          : net < 0
            ? 'background: var(--rose-50); color: var(--rose-700); border-color: var(--rose-200);'
            : 'background: var(--bg-muted); color: var(--text-secondary);';
        const netText = net > 0
          ? `+₹${net.toLocaleString('en-IN')} gets back`
          : net < 0
            ? `-₹${Math.abs(net).toLocaleString('en-IN')} owes`
            : '₹0 settled';

        return `
          <div style="display: flex; align-items: center; justify-content: space-between; gap: 10px; padding: 13px 20px; border-bottom: 1px solid var(--bg-muted);">
            <div style="display: flex; align-items: center; gap: 10px;">
              <div class="avatar-circle" style="width: 34px; height: 34px; font-size: 0.8rem; background: ${r.member.color};">${r.member.name.charAt(0)}</div>
              <div>
                <div style="font-weight: 700; font-size: 0.88rem;">${r.member.name} <span style="font-weight: 500; font-size: 0.72rem; color: var(--text-muted);">· Day ${r.member.joinedDay}+</span></div>
                <div style="font-size: 0.75rem; color: var(--text-secondary);">
                  Paid <strong>₹${Math.round(r.paid).toLocaleString('en-IN')}</strong> · Fair Share <strong>₹${Math.round(r.share).toLocaleString('en-IN')}</strong>
                </div>
              </div>
            </div>
            <span class="badge" style="${badgeStyle}">${netText}</span>
          </div>
        `;
      }).join('');

      // Pure CSS Category-wise Spend Chart
      const catTotals = {};
      state.expenses.forEach(e => {
        catTotals[e.category] = (catTotals[e.category] || 0) + e.amount;
      });
      const catColors = {
        'Accommodation': '#3d4ec0',
        'Food': '#dc643c',
        'Transport': '#059669',
        'Activities': '#d97706'
      };
      const catBox = document.getElementById('category-chart-container');
      const catEntries = Object.entries(catTotals);

      if (catEntries.length === 0) {
        catBox.innerHTML = `<div style="font-size: 0.8rem; color: var(--text-muted);">No expenses to chart.</div>`;
      } else {
        catBox.innerHTML = catEntries.map(([cat, val]) => {
          const pct = totalSpend > 0 ? Math.round((val / totalSpend) * 100) : 0;
          const color = catColors[cat] || '#6366f1';
          return `
            <div class="cat-row">
              <div class="cat-row-top">
                <span>${cat} (${pct}%)</span>
                <span>₹${val.toLocaleString('en-IN')}</span>
              </div>
              <div class="cat-track">
                <div class="cat-fill" style="width: ${pct}%; background: ${color};"></div>
              </div>
            </div>
          `;
        }).join('');
      }

      // Pure CSS Day-wise Spend Bar Chart (Day 1 to Day 6)
      const daySums = [1, 2, 3, 4, 5, 6].map(d => ({
        day: `Day ${d}`,
        amount: state.expenses.filter(e => e.day === d).reduce((s, e) => s + e.amount, 0)
      }));
      const maxDay = Math.max(...daySums.map(x => x.amount), 1);
      const dayBox = document.getElementById('day-chart-container');

      dayBox.innerHTML = `
        <div class="bar-chart-container">
          ${daySums.map(item => {
            const heightPct = Math.round((item.amount / maxDay) * 100);
            return `
              <div class="bar-col">
                <div class="bar-val">${item.amount > 0 ? '₹' + item.amount.toLocaleString('en-IN') : '₹0'}</div>
                <div class="bar-fill" style="height: ${Math.max(heightPct, 4)}%; background: ${item.amount > 0 ? 'var(--terracotta-500)' : 'var(--border-light)'};"></div>
                <div class="bar-lbl">${item.day}</div>
              </div>
            `;
          }).join('')}
        </div>
      `;
    }

    // -------------------------------------------------------------------------
    // 9. INITIALIZE APPLICATION
    // -------------------------------------------------------------------------
    function renderAll() {
      renderHeader();
      renderRoute();
      renderExpenses();
      renderMembersAndLog();
      if (activeTab === 'settlement') {
        renderSettlement();
      }
    }

    document.addEventListener('DOMContentLoaded', renderAll);
  </script>
</body>
</html>
