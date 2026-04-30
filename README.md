<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Terminal Operations Dashboard</title>
  <style>
    :root {
      --bg: #f4f7f6;
      --panel: rgba(255,255,255,0.88);
      --panel-strong: #ffffff;
      --line: #d9e3df;
      --line-soft: #e8efec;
      --text: #16211d;
      --muted: #60706a;
      --muted-2: #7b8a84;
      --brand: #0f6e56;
      --brand-soft: #e6f4ef;
      --success: #2f7d32;
      --success-soft: #eaf6ea;
      --warn: #a86412;
      --warn-soft: #fff2df;
      --danger: #b42318;
      --danger-soft: #fdecec;
      --info: #175cd3;
      --info-soft: #eaf2ff;
      --shadow: 0 12px 32px rgba(15, 35, 28, 0.08);
      --radius-xl: 22px;
      --radius-lg: 18px;
      --radius-md: 14px;
      --radius-sm: 10px;
    }

    * { box-sizing: border-box; }
    html, body { margin: 0; padding: 0; }
    body {
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      background:
        radial-gradient(circle at top left, rgba(15,110,86,0.08), transparent 26%),
        radial-gradient(circle at top right, rgba(23,92,211,0.06), transparent 24%),
        var(--bg);
      color: var(--text);
    }

    .shell {
      max-width: 1500px;
      margin: 0 auto;
      padding: 28px;
    }

    .hero {
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 20px;
      padding: 26px 28px;
      border: 1px solid rgba(255,255,255,0.45);
      background: linear-gradient(135deg, #113a31 0%, #0f6e56 48%, #1b8a6d 100%);
      color: white;
      border-radius: 28px;
      box-shadow: var(--shadow);
      margin-bottom: 18px;
      position: relative;
      overflow: hidden;
    }

    .hero::after {
      content: "";
      position: absolute;
      inset: auto -80px -90px auto;
      width: 280px;
      height: 280px;
      border-radius: 50%;
      background: radial-gradient(circle, rgba(255,255,255,0.15), transparent 62%);
      pointer-events: none;
    }

    .hero-left {
      position: relative;
      z-index: 1;
    }

    .eyebrow {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      font-size: 12px;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      font-weight: 700;
      padding: 8px 12px;
      border-radius: 999px;
      background: rgba(255,255,255,0.14);
      color: rgba(255,255,255,0.95);
      backdrop-filter: blur(6px);
      margin-bottom: 14px;
    }

    .live-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: #8cffd7;
      box-shadow: 0 0 0 6px rgba(140,255,215,0.16);
    }

    .hero h1 {
      margin: 0;
      font-size: clamp(28px, 3vw, 40px);
      line-height: 1.05;
      letter-spacing: -0.04em;
      font-weight: 750;
    }

    .hero p {
      margin: 10px 0 0;
      color: rgba(255,255,255,0.82);
      font-size: 14px;
      max-width: 720px;
      line-height: 1.55;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      align-self: center;
      position: relative;
      z-index: 1;
    }

    .btn {
      border: 0;
      border-radius: 999px;
      padding: 11px 16px;
      font-size: 13px;
      font-weight: 650;
      cursor: pointer;
      transition: transform 0.18s ease, box-shadow 0.18s ease, background 0.18s ease;
    }

    .btn:hover { transform: translateY(-1px); }
    .btn-primary {
      background: #ffffff;
      color: #11453b;
      box-shadow: 0 10px 24px rgba(8, 23, 18, 0.18);
    }
    .btn-secondary {
      background: rgba(255,255,255,0.12);
      color: #fff;
      border: 1px solid rgba(255,255,255,0.18);
      backdrop-filter: blur(8px);
    }

    .toolbar {
      display: flex;
      gap: 12px;
      justify-content: space-between;
      align-items: center;
      margin: 0 0 18px;
      flex-wrap: wrap;
    }

    .toolbar-left, .toolbar-right {
      display: flex;
      gap: 10px;
      align-items: center;
      flex-wrap: wrap;
    }

    .chip {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 9px 12px;
      border-radius: 999px;
      background: rgba(255,255,255,0.76);
      border: 1px solid var(--line);
      color: var(--muted);
      font-size: 12px;
      font-weight: 600;
      box-shadow: 0 6px 18px rgba(15, 35, 28, 0.04);
    }

    .chip.active {
      background: var(--brand-soft);
      color: var(--brand);
      border-color: rgba(15,110,86,0.18);
    }

    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(6, minmax(0, 1fr));
      gap: 14px;
      margin-bottom: 18px;
    }

    .kpi {
      background: var(--panel);
      border: 1px solid rgba(255,255,255,0.65);
      backdrop-filter: blur(16px);
      border-radius: var(--radius-xl);
      padding: 16px;
      box-shadow: var(--shadow);
      position: relative;
      overflow: hidden;
    }

    .kpi::before {
      content: "";
      position: absolute;
      inset: 0 auto 0 0;
      width: 4px;
      background: linear-gradient(180deg, rgba(15,110,86,0.9), rgba(15,110,86,0.15));
      opacity: 0.65;
    }

    .kpi-top {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 10px;
      margin-bottom: 16px;
    }

    .kpi-label {
      font-size: 11px;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: var(--muted);
      font-weight: 700;
    }

    .kpi-badge {
      font-size: 11px;
      font-weight: 700;
      padding: 6px 10px;
      border-radius: 999px;
      white-space: nowrap;
    }

    .res { background: #fef0e8; color: #9a3412; }
    .term { background: var(--info-soft); color: var(--info); }
    .done { background: var(--success-soft); color: var(--success); }
    .early { background: #fdf3e2; color: #9a6700; }
    .late { background: var(--danger-soft); color: var(--danger); }
    .dmg { background: #fdebf3; color: #a33763; }

    .kpi-value {
      font-size: 34px;
      line-height: 1;
      letter-spacing: -0.05em;
      font-weight: 780;
      margin-bottom: 8px;
    }

    .kpi-meta {
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      gap: 10px;
      font-size: 12px;
      color: var(--muted);
      line-height: 1.4;
    }

    .progress-track {
      margin-top: 10px;
      height: 7px;
      background: #edf2f0;
      border-radius: 999px;
      overflow: hidden;
    }

    .progress-fill {
      height: 100%;
      border-radius: inherit;
      background: linear-gradient(90deg, #0f6e56, #3eb58f);
    }

    .grid {
      display: grid;
      grid-template-columns: minmax(0, 1.55fr) minmax(300px, 0.82fr);
      gap: 18px;
      margin-bottom: 18px;
      align-items: stretch;
    }

    .stack {
      display: grid;
      grid-template-rows: auto auto 1fr;
      gap: 18px;
      height: 100%;
      align-self: stretch;
    }

    .card {
      background: var(--panel);
      border: 1px solid rgba(255,255,255,0.65);
      border-radius: 24px;
      backdrop-filter: blur(14px);
      box-shadow: var(--shadow);
      overflow: hidden;
    }

    .stack > .card,
    .bottom-grid > .card {
      height: 100%;
      display: flex;
      flex-direction: column;
    }

    .card-head {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 12px;
      padding: 18px 20px 14px;
      border-bottom: 1px solid var(--line-soft);
      flex-wrap: wrap;
      min-height: 82px;
    }

    .card-title-wrap h2 {
      margin: 0;
      font-size: 18px;
      letter-spacing: -0.03em;
    }

    .card-title-wrap p {
      margin: 4px 0 0;
      color: var(--muted);
      font-size: 12px;
    }

    .mini-tabs {
      display: inline-flex;
      padding: 4px;
      background: #eef3f1;
      border-radius: 999px;
      gap: 4px;
    }

    .mini-tabs span {
      padding: 7px 11px;
      border-radius: 999px;
      font-size: 12px;
      color: var(--muted);
      font-weight: 650;
    }

    .mini-tabs .active {
      background: #fff;
      color: var(--text);
      box-shadow: 0 2px 8px rgba(15,35,28,0.08);
    }

    .movement-stack {
      display: flex;
      flex-direction: column;
      gap: 18px;
    }

    .movement-block {
      padding: 0 20px 20px;
    }

    .movement-subhead {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      margin: 2px 0 12px;
      flex-wrap: wrap;
    }

    .movement-subhead h3 {
      margin: 0;
      font-size: 14px;
      letter-spacing: -0.02em;
    }

    .movement-subhead p {
      margin: 0;
      font-size: 12px;
      color: var(--muted);
    }


    .movement-controls {
      display: flex;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
    }

    .filter-select {
      appearance: none;
      -webkit-appearance: none;
      -moz-appearance: none;
      padding: 9px 36px 9px 12px;
      border-radius: 999px;
      border: 1px solid var(--line);
      background:
        linear-gradient(45deg, transparent 50%, var(--muted) 50%) right 14px center / 8px 8px no-repeat,
        linear-gradient(135deg, var(--muted) 50%, transparent 50%) right 8px center / 8px 8px no-repeat,
        rgba(255,255,255,0.82);
      color: var(--text);
      font-size: 12px;
      font-weight: 600;
      box-shadow: 0 6px 18px rgba(15, 35, 28, 0.04);
      cursor: pointer;
    }

    .movement-subhead .count {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      min-width: 32px;
      height: 32px;
      padding: 0 10px;
      border-radius: 999px;
      background: #f1f6f4;
      border: 1px solid var(--line-soft);
      color: var(--brand);
      font-size: 12px;
      font-weight: 750;
    }

    .dir-slider {
      display: inline-flex;
      padding: 4px;
      background: #eef3f1;
      border-radius: 999px;
      gap: 2px;
    }

    .dir-btn {
      padding: 7px 16px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: 600;
      color: var(--muted);
      background: transparent;
      border: none;
      cursor: pointer;
      transition: all 0.18s ease;
    }

    .dir-btn.active {
      background: #fff;
      color: var(--text);
      box-shadow: 0 2px 8px rgba(15,35,28,0.10);
    }

    .mov-pill {
      display: inline-flex;
      align-items: center;
      gap: 5px;
      padding: 5px 10px;
      border-radius: 999px;
      font-size: 11px;
      font-weight: 600;
      white-space: nowrap;
    }
    .mov-pill.empty-in  { background: #e6f4ef; color: #0f6e56; }
    .mov-pill.empty-out { background: #eaf2ff; color: #175cd3; }
    .mov-pill.laden-in  { background: #fff2df; color: #a86412; }
    .mov-pill.laden-out { background: #eaf6ea; color: #2f7d32; }

    .dir-pill {
      display: inline-flex;
      align-items: center;
      gap: 5px;
      padding: 5px 10px;
      border-radius: 999px;
      font-size: 11px;
      font-weight: 600;
      white-space: nowrap;
    }

    .dir-pill.inbound {
      background: var(--info-soft);
      color: var(--info);
    }

    .dir-pill.outbound {
      background: var(--brand-soft);
      color: var(--brand);
    }

    .movement-table { min-width: unset; width: 100%; }

    .movement-table thead th {
      position: static;
    }

    .section-divider {
      height: 1px;
      background: var(--line-soft);
      margin: 0 20px 2px;
    }

    .table-wrap {
      overflow: auto;
    }

    table {
      width: 100%;
      border-collapse: separate;
      border-spacing: 0;
    }

    thead th {
      position: sticky;
      top: 0;
      z-index: 1;
      background: #f9fbfa;
      color: var(--muted);
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      text-align: left;
      padding: 14px 16px;
      border-bottom: 1px solid var(--line-soft);
      font-weight: 750;
    }

    tbody td {
      padding: 14px 16px;
      border-bottom: 1px solid var(--line-soft);
      font-size: 13px;
      vertical-align: middle;
      background: rgba(255,255,255,0.55);
    }

    tbody tr:hover td {
      background: #f7fbf9;
    }

    .mono {
      font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
      font-size: 12px;
      letter-spacing: -0.01em;
    }

    .muted { color: var(--muted); }

    .booking strong, .container strong {
      display: block;
      font-size: 13px;
      color: var(--text);
    }

    .booking small, .container small {
      display: block;
      margin-top: 4px;
      color: var(--muted-2);
      font-size: 11px;
    }

    .status-pill {
      display: inline-flex;
      align-items: center;
      gap: 7px;
      padding: 7px 10px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: 700;
      white-space: nowrap;
    }

    .status-pill::before {
      content: "";
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background: currentColor;
      opacity: 0.9;
    }

    .status-complete { background: var(--success-soft); color: var(--success); }
    .status-yard { background: var(--warn-soft); color: var(--warn); }
    .status-progress { background: var(--info-soft); color: var(--info); }
    .status-reserved { background: #f1f0fe; color: #5b4fcf; }

    .time {
      display: flex;
      flex-direction: column;
      gap: 4px;
      font-size: 12px;
    }

    .time strong { font-size: 13px; }
    .time span { color: var(--muted); }

    .stat-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 12px;
      padding: 18px 20px 20px;
    }

    .stat {
      background: #f7faf9;
      border: 1px solid var(--line-soft);
      border-radius: 18px;
      padding: 14px;
    }

    .stat-label {
      font-size: 12px;
      color: var(--muted);
      margin-bottom: 8px;
    }

    .stat-value {
      font-size: 24px;
      font-weight: 760;
      letter-spacing: -0.04em;
    }

    .stat-sub {
      margin-top: 6px;
      font-size: 11px;
      color: var(--muted-2);
    }

    .activity-list,
    .alert-list,
    .yard-list { padding: 6px 20px 18px; }

    .alert-list {
      flex: 1;
      display: flex;
      flex-direction: column;
      justify-content: flex-start;
    }

    .activity,
    .alert,
    .yard-row {
      display: flex;
      gap: 12px;
      align-items: flex-start;
      padding: 14px 0;
      border-bottom: 1px solid var(--line-soft);
    }

    .activity:last-child,
    .alert:last-child,
    .yard-row:last-child { border-bottom: 0; }

    .dot {
      width: 10px;
      height: 10px;
      border-radius: 50%;
      margin-top: 5px;
      flex-shrink: 0;
    }

    .green { background: #3aa374; }
    .amber { background: #d48a2a; }
    .blue { background: #4d7fff; }
    .red { background: #d14b4b; }

    .activity-body strong,
    .alert strong { display: block; font-size: 13px; margin-bottom: 4px; }
    .activity-body span,
    .alert span { color: var(--muted); font-size: 12px; line-height: 1.45; }

    .bottom-grid {
      display: grid;
      grid-template-columns: minmax(0, 1.6fr) minmax(0, 0.85fr);
      gap: 18px;
      align-items: start;
    }

    .bottom-grid > .card {
      display: grid;
      grid-template-rows: auto 1fr;
      align-self: stretch;
      margin-top: 0;
    }

    .bottom-grid .card-head {
      min-height: 72px;
      align-items: flex-start;
    }

    .bottom-grid .card-title-wrap p {
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .bottom-grid .table-wrap,
    .bottom-grid .chart-wrap {
      height: 100%;
    }

    .bottom-grid .chart-wrap {
      display: flex;
      flex-direction: column;
      justify-content: flex-start;
    }

    .yard-search-bar {
      padding: 12px 20px;
      border-bottom: 1px solid var(--line-soft);
    }

    .yard-search-wrap {
      position: relative;
    }

    .yard-search-input {
      width: 100%;
      padding: 9px 12px 9px 36px;
      border: 1px solid var(--line);
      border-radius: 999px;
      background: #f7faf9;
      font-size: 13px;
      color: var(--text);
      outline: none;
      font-family: inherit;
      transition: border-color 0.15s;
    }

    .yard-search-input:focus { border-color: var(--brand); background: #fff; }
    .yard-search-input::placeholder { color: var(--muted-2); }
      width: 100%;
      table-layout: fixed;
    }

    .yard-table th, .yard-table td {
      padding: 10px 12px;
    }

    .dwell-wrap {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .dwell-track {
      width: 72px;
      height: 8px;
      border-radius: 999px;
      background: #edf2f0;
      overflow: hidden;
    }

    .dwell-fill {
      height: 100%;
      border-radius: inherit;
      background: linear-gradient(90deg, #f1b14c, #d48a2a);
    }

    .condition {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      color: var(--success);
      font-weight: 650;
      font-size: 12px;
    }

    .condition::before {
      content: "";
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: currentColor;
    }

    .chart-wrap {
      padding: 18px 20px 20px;
    }

    .bars {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 16px;
      align-items: end;
      height: 220px;
      padding: 12px 8px 0;
    }

    .bar-col {
      display: flex;
      flex-direction: column;
      justify-content: end;
      align-items: center;
      gap: 10px;
      height: 100%;
    }

    .bar-label-top {
      font-size: 12px;
      font-weight: 700;
      color: var(--text);
    }

    .bar {
      width: 76%;
      border-radius: 18px 18px 8px 8px;
      background: linear-gradient(180deg, #1aa07a 0%, #0f6e56 100%);
      box-shadow: inset 0 -10px 22px rgba(255,255,255,0.14);
      position: relative;
      min-height: 24px;
    }

    .bar.warn {
      background: linear-gradient(180deg, #f0b24f 0%, #d38212 100%);
    }

    .bar-label-bottom {
      font-size: 12px;
      color: var(--muted);
      font-weight: 650;
    }

    .legend {
      display: flex;
      gap: 14px;
      flex-wrap: wrap;
      margin-top: 16px;
      color: var(--muted);
      font-size: 12px;
    }

    .legend span {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 8px 10px;
      background: #f8fbfa;
      border: 1px solid var(--line-soft);
      border-radius: 999px;
    }

    .legend i {
      display: inline-block;
      width: 10px;
      height: 10px;
      border-radius: 999px;
    }

    .divider-note {
      padding: 0 20px 18px;
      color: var(--muted);
      font-size: 12px;
      line-height: 1.5;
    }

    @media (min-width: 1201px) {
      .bottom-grid > .card {
        min-height: 500px;
      }
    }

    @media (max-width: 1200px) {
      .kpi-grid { grid-template-columns: repeat(3, minmax(0, 1fr)); }
      .grid, .bottom-grid { grid-template-columns: 1fr; }
    }

    @media (max-width: 760px) {
      .shell { padding: 16px; }
      .hero { padding: 20px; border-radius: 24px; }
      .hero-actions { width: 100%; }
      .btn { flex: 1 1 auto; text-align: center; }
      .kpi-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
      .card-head { padding: 16px; }
      .stat-grid { grid-template-columns: 1fr 1fr; padding: 16px; }
    }

    @media (max-width: 560px) {
      .kpi-grid, .stat-grid { grid-template-columns: 1fr; }
      .bars { gap: 12px; }
    }

    th.sortable { cursor: pointer; user-select: none; white-space: nowrap; }
    th.sortable::after { content: " ↕"; opacity: 0.28; font-size: 10px; font-weight: 400; }
    th.sortable.asc::after { content: " ↑"; opacity: 1; color: var(--brand); }
    th.sortable.desc::after { content: " ↓"; opacity: 1; color: var(--brand); }
    th.sortable:hover { color: var(--text); background: #f3f8f6; }

    tbody tr.row-pending td { background: #fafbfa; color: var(--muted); }
    tbody tr.row-pending:hover td { background: #f4f7f5; }
    tbody tr.row-pending .mono { color: var(--muted-2); }

    .refresh-btn {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 9px 14px;
      border-radius: 999px;
      border: 1px solid var(--line);
      background: rgba(255,255,255,0.76);
      color: var(--muted);
      font-size: 12px;
      font-weight: 600;
      font-family: inherit;
      cursor: pointer;
      box-shadow: 0 6px 18px rgba(15,35,28,0.04);
      transition: all 0.18s;
    }
    .refresh-btn:hover { border-color: var(--brand); color: var(--brand); background: var(--brand-soft); }
    .refresh-btn.spinning svg { animation: spin 0.7s linear infinite; }
    @keyframes spin { to { transform: rotate(360deg); } }

    .export-btn {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 8px 14px;
      border-radius: 999px;
      border: 1px solid var(--line);
      background: rgba(255,255,255,0.82);
      color: var(--muted);
      font-size: 12px;
      font-weight: 600;
      font-family: inherit;
      cursor: pointer;
      white-space: nowrap;
      transition: all 0.15s;
      flex-shrink: 0;
    }
    .export-btn:hover { border-color: var(--brand); color: var(--brand); background: var(--brand-soft); }

    .show-rows-wrap {
      display: flex;
      align-items: center;
      gap: 8px;
    }
    .show-rows-label {
      font-size: 12px;
      color: var(--muted);
      font-weight: 600;
    }
    .show-rows-slider {
      display: inline-flex;
      padding: 3px;
      background: #eef3f1;
      border-radius: 999px;
      gap: 2px;
    }
    .show-rows-btn {
      padding: 5px 13px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: 600;
      color: var(--muted);
      background: transparent;
      border: none;
      cursor: pointer;
      transition: all 0.15s ease;
      font-family: inherit;
    }
    .show-rows-btn.active {
      background: #fff;
      color: var(--text);
      box-shadow: 0 2px 8px rgba(15,35,28,0.10);
    }
  </style>
</head>
<body>
  <div class="shell">
    <section class="hero">
      <div class="hero-left">
        <div class="eyebrow"><span class="live-dot"></span> Live terminal control</div>
        <h1>Afifah Logistics</h1>
        <p id="heroDate"></p>
      </div>
    </section>

    <div class="toolbar">
      <div class="toolbar-left">
        <span class="chip active">Today</span>
      </div>
      <div class="toolbar-right">
        <span class="chip" id="syncChip">Last sync · 09:42 AM</span>
        <button class="refresh-btn" onclick="refreshSync()" title="Refresh">
          <svg id="refreshIcon" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M23 4v6h-6"/><path d="M1 20v-6h6"/>
            <path d="M3.51 9a9 9 0 0 1 14.85-3.36L23 10M1 14l4.64 4.36A9 9 0 0 0 20.49 15"/>
          </svg>
          Refresh
        </button>
        <span class="chip">12 total moves</span>
      </div>
    </div>

    <section class="kpi-grid">
      <article class="kpi">
        <div class="kpi-top">
          <div class="kpi-label">Reservations</div>
          <span class="kpi-badge res">On the Way</span>
        </div>
        <div class="kpi-value">3</div>
        <div class="kpi-meta">
          <span>Entries awaiting arrival</span>
          <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" style="color:var(--muted-2);opacity:0.55;flex-shrink:0"><rect x="1" y="3" width="15" height="13" rx="1"/><path d="M16 8h4l3 5v3h-7V8z"/><circle cx="5.5" cy="18.5" r="2.5"/><circle cx="18.5" cy="18.5" r="2.5"/></svg>
        </div>
      </article>
      <article class="kpi">
        <div class="kpi-top">
          <div class="kpi-label">In Terminal</div>
          <span class="kpi-badge term">Gated In</span>
        </div>
        <div class="kpi-value">3</div>
        <div class="kpi-meta">
          <span>Current active entries</span>
          <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" style="color:var(--muted-2);opacity:0.55;flex-shrink:0"><rect x="1" y="3" width="15" height="13" rx="1"/><path d="M16 8h4l3 5v3h-7V8z"/><circle cx="5.5" cy="18.5" r="2.5"/><circle cx="18.5" cy="18.5" r="2.5"/></svg>
        </div>
      </article>
      <article class="kpi">
        <div class="kpi-top">
          <div class="kpi-label">Completed</div>
          <span class="kpi-badge done">Gated Out</span>
        </div>
        <div class="kpi-value">6</div>
        <div class="kpi-meta">
          <span>Completed movements today</span>
          <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" style="color:var(--muted-2);opacity:0.55;flex-shrink:0"><rect x="1" y="3" width="15" height="13" rx="1"/><path d="M16 8h4l3 5v3h-7V8z"/><circle cx="5.5" cy="18.5" r="2.5"/><circle cx="18.5" cy="18.5" r="2.5"/></svg>
        </div>
      </article>
      <article class="kpi">
        <div class="kpi-top">
          <div class="kpi-label">Early</div>
          <span class="kpi-badge early">Ahead</span>
        </div>
        <div class="kpi-value">0</div>
        <div class="kpi-meta">
          <span>Arrivals ahead of slot</span>
          <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" style="color:var(--muted-2);opacity:0.55;flex-shrink:0"><rect x="1" y="3" width="15" height="13" rx="1"/><path d="M16 8h4l3 5v3h-7V8z"/><circle cx="5.5" cy="18.5" r="2.5"/><circle cx="18.5" cy="18.5" r="2.5"/></svg>
        </div>
      </article>
      <article class="kpi">
        <div class="kpi-top">
          <div class="kpi-label">Late</div>
          <span class="kpi-badge late">Delayed</span>
        </div>
        <div class="kpi-value">0</div>
        <div class="kpi-meta">
          <span>No delayed entries flagged</span>
          <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" style="color:var(--muted-2);opacity:0.55;flex-shrink:0"><rect x="1" y="3" width="15" height="13" rx="1"/><path d="M16 8h4l3 5v3h-7V8z"/><circle cx="5.5" cy="18.5" r="2.5"/><circle cx="18.5" cy="18.5" r="2.5"/></svg>
        </div>
      </article>
      <article class="kpi">
        <div class="kpi-top">
          <div class="kpi-label">Damaged</div>
          <span class="kpi-badge dmg">Container Condition</span>
        </div>
        <div class="kpi-value">0</div>
        <div class="kpi-meta">
          <span>No reported unit damage</span>
          <svg width="36" height="22" viewBox="0 0 54 28" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" style="color:var(--muted-2);opacity:0.55;flex-shrink:0">
            <!-- outer body -->
            <rect x="1" y="2" width="52" height="20" rx="1.5"/>
            <!-- corrugation ribs -->
            <line x1="9"  y1="2" x2="9"  y2="22"/>
            <line x1="17" y1="2" x2="17" y2="22"/>
            <line x1="25" y1="2" x2="25" y2="22"/>
            <line x1="33" y1="2" x2="33" y2="22"/>
            <line x1="41" y1="2" x2="41" y2="22"/>
            <!-- door seam on right end -->
            <line x1="46" y1="2" x2="46" y2="22"/>
            <!-- door handle bars -->
            <line x1="47" y1="9"  x2="53" y2="9"/>
            <line x1="47" y1="15" x2="53" y2="15"/>
            <!-- floor rail / bottom edge -->
            <line x1="1" y1="24" x2="53" y2="24"/>
          </svg>
        </div>
      </article>
    </section>

    <section class="grid">
      <div class="card">
        <div class="card-head">
          <div class="card-title-wrap">
            <h2>Today’s Movements</h2>

          </div>
          <button class="export-btn" onclick="exportTable('combinedTable','movements')">&#8595; Export</button>
        </div>

        <div class="movement-stack">
          <div class="movement-block">
            <div class="movement-subhead">
              <div style="display:flex;align-items:center;gap:10px;flex-wrap:wrap;">
                <div class="dir-slider" id="dirSlider">
                  <button class="dir-btn active" data-dir="all" onclick="setDir('all',this)">All</button>
                  <button class="dir-btn" data-dir="inbound" onclick="setDir('inbound',this)">Inbound</button>
                  <button class="dir-btn" data-dir="outbound" onclick="setDir('outbound',this)">Outbound</button>
                </div>
                <span class="count" id="movCount">12</span>
              </div>
              <div class="show-rows-wrap">
                <span class="show-rows-label">Show</span>
                <div class="show-rows-slider" id="movRowSlider">
                  <button class="show-rows-btn active" onclick="setMovRows(5, this)">5</button>
                  <button class="show-rows-btn" onclick="setMovRows(10, this)">10</button>
                  <button class="show-rows-btn" onclick="setMovRows(9999, this)">All</button>
                </div>
                <span class="show-rows-label">rows</span>
              </div>
            </div>
            <div class="table-wrap">
              <table class="movement-table" id="combinedTable">
                <thead>
                  <tr>
                    <th class="sortable" data-table="movement" data-col="0">Booking</th>
                    <th class="sortable" data-table="movement" data-col="1">Container</th>
                    <th class="sortable" data-table="movement" data-col="2">Movement</th>
                    <th class="sortable" data-table="movement" data-col="3">Status</th>
                    <th class="sortable" data-table="movement" data-col="4">Gate time</th>
                    <th class="sortable" data-table="movement" data-col="5">Truck</th>
                  </tr>
                </thead>
                <tbody>
                  <tr data-dir="inbound">
                    <td class="booking" data-sort="TML-2026-0041"><strong>TML-2026-0041</strong></td>
                    <td class="container" data-sort="EGHU3021847"><strong class="mono">EGHU3021847</strong></td>
                    <td data-sort="Empty In"><span class="mov-pill empty-in">↓ Empty In</span></td>
                    <td data-sort="Complete"><span class="status-pill status-complete">Complete</span></td>
                    <td data-sort="0714"><strong>07:14</strong></td>
                    <td class="mono muted" data-sort="TRK-4471-MY">TRK-4471-MY</td>
                  </tr>
                  <tr data-dir="outbound">
                    <td class="booking" data-sort="TML-2026-0042"><strong>TML-2026-0042</strong></td>
                    <td class="container" data-sort="MSKU7734562"><strong class="mono">MSKU7734562</strong></td>
                    <td data-sort="Laden Out"><span class="mov-pill laden-out">↑ Laden Out</span></td>
                    <td data-sort="Complete"><span class="status-pill status-complete">Complete</span></td>
                    <td data-sort="0738"><strong>07:38</strong></td>
                    <td class="mono muted" data-sort="TRK-3302-MY">TRK-3302-MY</td>
                  </tr>
                  <tr data-dir="inbound">
                    <td class="booking" data-sort="TML-2026-0043"><strong>TML-2026-0043</strong></td>
                    <td class="container" data-sort="COSU4819203"><strong class="mono">COSU4819203</strong></td>
                    <td data-sort="Laden In"><span class="mov-pill laden-in">↓ Laden In</span></td>
                    <td data-sort="Complete"><span class="status-pill status-complete">Complete</span></td>
                    <td data-sort="0805"><strong>08:05</strong></td>
                    <td class="mono muted" data-sort="TRK-8812-MY">TRK-8812-MY</td>
                  </tr>
                  <tr data-dir="outbound">
                    <td class="booking" data-sort="TML-2026-0044"><strong>TML-2026-0044</strong></td>
                    <td class="container" data-sort="CMAU9012341"><strong class="mono">CMAU9012341</strong></td>
                    <td data-sort="Empty Out"><span class="mov-pill empty-out">↑ Empty Out</span></td>
                    <td data-sort="Complete"><span class="status-pill status-complete">Complete</span></td>
                    <td data-sort="0822"><strong>08:22</strong></td>
                    <td class="mono muted" data-sort="TRK-5590-MY">TRK-5590-MY</td>
                  </tr>
                  <tr data-dir="inbound">
                    <td class="booking" data-sort="TML-2026-0045"><strong>TML-2026-0045</strong></td>
                    <td class="container" data-sort="YMLU6634871"><strong class="mono">YMLU6634871</strong></td>
                    <td data-sort="Empty In"><span class="mov-pill empty-in">↓ Empty In</span></td>
                    <td data-sort="Complete"><span class="status-pill status-complete">Complete</span></td>
                    <td data-sort="0851"><strong>08:51</strong></td>
                    <td class="mono muted" data-sort="TRK-2204-MY">TRK-2204-MY</td>
                  </tr>
                  <tr data-dir="outbound">
                    <td class="booking" data-sort="TML-2026-0046"><strong>TML-2026-0046</strong></td>
                    <td class="container" data-sort="PILU3388120"><strong class="mono">PILU3388120</strong></td>
                    <td data-sort="Laden Out"><span class="mov-pill laden-out">↑ Laden Out</span></td>
                    <td data-sort="Complete"><span class="status-pill status-complete">Complete</span></td>
                    <td data-sort="0910"><strong>09:10</strong></td>
                    <td class="mono muted" data-sort="TRK-7741-MY">TRK-7741-MY</td>
                  </tr>
                  <tr data-dir="inbound">
                    <td class="booking" data-sort="TML-2026-0047"><strong>TML-2026-0047</strong></td>
                    <td class="container" data-sort="ONEY5502984"><strong class="mono">ONEY5502984</strong></td>
                    <td data-sort="Laden In"><span class="mov-pill laden-in">↓ Laden In</span></td>
                    <td data-sort="In Progress"><span class="status-pill status-progress">In Progress</span></td>
                    <td data-sort="0933"><strong>09:33</strong></td>
                    <td class="mono muted" data-sort="TRK-6630-MY">TRK-6630-MY</td>
                  </tr>
                  <tr data-dir="outbound">
                    <td class="booking" data-sort="TML-2026-0048"><strong>TML-2026-0048</strong></td>
                    <td class="container" data-sort="HLCU4471039"><strong class="mono">HLCU4471039</strong></td>
                    <td data-sort="Empty Out"><span class="mov-pill empty-out">↑ Empty Out</span></td>
                    <td data-sort="In Progress"><span class="status-pill status-progress">In Progress</span></td>
                    <td data-sort="0947"><strong>09:47</strong></td>
                    <td class="mono muted" data-sort="TRK-1123-MY">TRK-1123-MY</td>
                  </tr>
                  <tr data-dir="inbound">
                    <td class="booking" data-sort="TML-2026-0049"><strong>TML-2026-0049</strong></td>
                    <td class="container" data-sort="WHLU2219045"><strong class="mono">WHLU2219045</strong></td>
                    <td data-sort="Empty In"><span class="mov-pill empty-in">↓ Empty In</span></td>
                    <td data-sort="In Progress"><span class="status-pill status-progress">In Progress</span></td>
                    <td data-sort="1002"><strong>10:02</strong></td>
                    <td class="mono muted" data-sort="TRK-9980-MY">TRK-9980-MY</td>
                  </tr>
                  <tr data-dir="outbound">
                    <td class="booking" data-sort="TML-2026-0050"><strong>TML-2026-0050</strong></td>
                    <td class="container" data-sort="MSCU8873301"><strong class="mono">MSCU8873301</strong></td>
                    <td data-sort="Laden Out"><span class="mov-pill laden-out">↑ Laden Out</span></td>
                    <td data-sort="Reserved"><span class="status-pill status-reserved">Reserved</span></td>
                    <td data-sort="9999"><strong>—</strong></td>
                    <td class="mono muted" data-sort="—">—</td>
                  </tr>
                  <tr data-dir="inbound">
                    <td class="booking" data-sort="TML-2026-0051"><strong>TML-2026-0051</strong></td>
                    <td class="container" data-sort="EGHU4409872"><strong class="mono">EGHU4409872</strong></td>
                    <td data-sort="Empty In"><span class="mov-pill empty-in">↓ Empty In</span></td>
                    <td data-sort="Reserved"><span class="status-pill status-reserved">Reserved</span></td>
                    <td data-sort="9999"><strong>—</strong></td>
                    <td class="mono muted" data-sort="—">—</td>
                  </tr>
                  <tr data-dir="outbound">
                    <td class="booking" data-sort="TML-2026-0052"><strong>TML-2026-0052</strong></td>
                    <td class="container" data-sort="COSU3312908"><strong class="mono">COSU3312908</strong></td>
                    <td data-sort="Laden Out"><span class="mov-pill laden-out">↑ Laden Out</span></td>
                    <td data-sort="Reserved"><span class="status-pill status-reserved">Reserved</span></td>
                    <td data-sort="9999"><strong>—</strong></td>
                    <td class="mono muted" data-sort="—">—</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>
        </div>

      </div>

      <div class="stack">
        <section class="card">
          <div class="card-head">
            <div class="card-title-wrap">
              <h2>Movement summary</h2>
            </div>
          </div>
          <div class="stat-grid">
            <div class="stat">
              <div class="stat-label">Empty in</div>
              <div class="stat-value">3</div>
            </div>
            <div class="stat">
              <div class="stat-label">Empty out</div>
              <div class="stat-value">2</div>
            </div>
            <div class="stat">
              <div class="stat-label">Laden in</div>
              <div class="stat-value">2</div>
            </div>
            <div class="stat">
              <div class="stat-label">Laden out</div>
              <div class="stat-value">2</div>
            </div>
          </div>
        </section>

        <section class="card">
          <div class="card-head">
            <div class="card-title-wrap">
              <h2>Recent activity</h2>
            </div>
          </div>
          <div class="activity-list">
            <div class="activity">
              <span class="dot green"></span>
              <div class="activity-body">
                <strong>MSKU7734562 completed gate out</strong>
                <span>07:38 · TRK-3302-MY · Departed without exception.</span>
              </div>
            </div>
            <div class="activity">
              <span class="dot blue"></span>
              <div class="activity-body">
                <strong>COSU4819203 gate-in confirmed</strong>
                <span>08:05 · TRK-8812-MY · Accepted into terminal flow.</span>
              </div>
            </div>
            <div class="activity">
              <span class="dot amber"></span>
              <div class="activity-body">
                <strong>PILU4490021 extended dwell</strong>
                <span>Yard · 8 days, exceeds 7-day free storage threshold.</span>
              </div>
            </div>
            <div class="activity">
              <span class="dot green"></span>
              <div class="activity-body">
                <strong>EGHU3021847 gate-in confirmed</strong>
                <span>07:14 · TRK-4471-MY · Normal flow.</span>
              </div>
            </div>
          </div>
        </section>

        <section class="card">
          <div class="card-head">
            <div class="card-title-wrap">
              <h2>Operational alerts</h2>
            </div>
          </div>
          <div class="alert-list">
            <div class="alert">
              <span class="dot amber"></span>
              <div>
                <strong>Extended dwell — PILU4490021</strong>
                <span>8 days in yard. Exceeds 7-day free storage. Clearance required.</span>
              </div>
            </div>
            <div class="alert">
              <span class="dot green"></span>
              <div>
                <strong>No damage incidents</strong>
                <span>All units currently report good condition.</span>
              </div>
            </div>
          </div>
        </section>
      </div>
    </section>

    <section class="bottom-grid">
      <div class="card">
        <div class="card-head">
          <div class="card-title-wrap">
            <h2>Yard Dwell Report</h2>
            <p>Live inventory of all units currently on-site.</p>
          </div>
          <button class="export-btn" onclick="exportTable('yardBody','yard')">↓ Export</button>
        </div>
        <div class="yard-search-bar" style="display:flex;align-items:center;gap:12px;flex-wrap:wrap;">
          <div class="yard-search-wrap" style="flex:1;min-width:200px;">
            <svg width="14" height="14" viewBox="0 0 16 16" fill="none" style="position:absolute;left:12px;top:50%;transform:translateY(-50%);pointer-events:none;color:var(--muted-2)">
              <circle cx="6.5" cy="6.5" r="5" stroke="currentColor" stroke-width="1.5"/>
              <path d="M10.5 10.5L14 14" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
            </svg>
            <input class="yard-search-input" id="yardSearch" type="text" placeholder="Search container, booking or type…" oninput="filterYard()">
          </div>
          <div class="show-rows-slider" id="yardLoadFilter">
            <button class="show-rows-btn active" onclick="setYardLoad('all', this)">All</button>
            <button class="show-rows-btn" onclick="setYardLoad('Empty', this)">Empty</button>
            <button class="show-rows-btn" onclick="setYardLoad('Laden', this)">Laden</button>
          </div>
          <div class="show-rows-wrap">
            <span class="show-rows-label">Show</span>
            <div class="show-rows-slider" id="yardRowSlider">
              <button class="show-rows-btn active" onclick="setYardRows(5, this)">5</button>
              <button class="show-rows-btn" onclick="setYardRows(10, this)">10</button>
              <button class="show-rows-btn" onclick="setYardRows(9999, this)">All</button>
            </div>
            <span class="show-rows-label">rows</span>
          </div>
        </div>
        <div class="table-wrap">
          <table class="yard-table">
            <thead>
              <tr>
                <th class="sortable" data-table="yard" data-col="0">Container</th>
                <th class="sortable" data-table="yard" data-col="1">Booking</th>
                <th class="sortable" data-table="yard" data-col="2">Type</th>
                <th class="sortable" data-table="yard" data-col="3">Gate in</th>
                <th class="sortable" data-table="yard" data-col="4">Load</th>
                <th class="sortable" data-table="yard" data-col="5">Dwell</th>
                <th class="sortable" data-table="yard" data-col="6">Condition</th>
              </tr>
            </thead>
            <tbody id="yardBody">
              <tr>
                <td class="mono" data-sort="EGHU3021847">EGHU3021847</td>
                <td class="muted" data-sort="TML-2026-0041">TML-2026-0041</td>
                <td class="muted" data-sort="General">General</td>
                <td data-sort="20260420071400"><strong>20 Apr 07:14</strong></td>
                <td data-sort="Empty"><span class="chip">Empty</span></td>
                <td data-sort="1"><div class="dwell-wrap"><div class="dwell-track"><div class="dwell-fill" style="width:13px"></div></div><strong>1d</strong></div></td>
                <td data-sort="Good"><span class="condition">Good</span></td>
              </tr>
              <tr>
                <td class="mono" data-sort="COSU4819203">COSU4819203</td>
                <td class="muted" data-sort="TML-2026-0043">TML-2026-0043</td>
                <td class="muted" data-sort="General">General</td>
                <td data-sort="20260420080500"><strong>20 Apr 08:05</strong></td>
                <td data-sort="Laden"><span class="chip active">Laden</span></td>
                <td data-sort="1"><div class="dwell-wrap"><div class="dwell-track"><div class="dwell-fill" style="width:13px"></div></div><strong>1d</strong></div></td>
                <td data-sort="Good"><span class="condition">Good</span></td>
              </tr>
              <tr>
                <td class="mono" data-sort="YMLU6634871">YMLU6634871</td>
                <td class="muted" data-sort="TML-2026-0045">TML-2026-0045</td>
                <td class="muted" data-sort="High Cube">High Cube</td>
                <td data-sort="20260420085100"><strong>20 Apr 08:51</strong></td>
                <td data-sort="Empty"><span class="chip">Empty</span></td>
                <td data-sort="1"><div class="dwell-wrap"><div class="dwell-track"><div class="dwell-fill" style="width:13px"></div></div><strong>1d</strong></div></td>
                <td data-sort="Good"><span class="condition">Good</span></td>
              </tr>
              <tr>
                <td class="mono" data-sort="WHLU2219045">WHLU2219045</td>
                <td class="muted" data-sort="TML-2026-0049">TML-2026-0049</td>
                <td class="muted" data-sort="General">General</td>
                <td data-sort="20260420100200"><strong>20 Apr 10:02</strong></td>
                <td data-sort="Empty"><span class="chip">Empty</span></td>
                <td data-sort="1"><div class="dwell-wrap"><div class="dwell-track"><div class="dwell-fill" style="width:13px"></div></div><strong>1d</strong></div></td>
                <td data-sort="Good"><span class="condition">Good</span></td>
              </tr>
              <tr>
                <td class="mono" data-sort="MSKU4401238">MSKU4401238</td>
                <td class="muted" data-sort="TML-2026-0031">TML-2026-0031</td>
                <td class="muted" data-sort="High Cube">High Cube</td>
                <td data-sort="20260418062200"><strong>18 Apr 06:22</strong></td>
                <td data-sort="Laden"><span class="chip active">Laden</span></td>
                <td data-sort="2"><div class="dwell-wrap"><div class="dwell-track"><div class="dwell-fill" style="width:26px"></div></div><strong>2d</strong></div></td>
                <td data-sort="Good"><span class="condition">Good</span></td>
              </tr>
              <tr>
                <td class="mono" data-sort="CMAU7712340">CMAU7712340</td>
                <td class="muted" data-sort="TML-2026-0033">TML-2026-0033</td>
                <td class="muted" data-sort="General">General</td>
                <td data-sort="20260418110500"><strong>18 Apr 11:05</strong></td>
                <td data-sort="Empty"><span class="chip">Empty</span></td>
                <td data-sort="2"><div class="dwell-wrap"><div class="dwell-track"><div class="dwell-fill" style="width:26px"></div></div><strong>2d</strong></div></td>
                <td data-sort="Good"><span class="condition">Good</span></td>
              </tr>
              <tr>
                <td class="mono" data-sort="HLCU3300182">HLCU3300182</td>
                <td class="muted" data-sort="TML-2026-0028">TML-2026-0028</td>
                <td class="muted" data-sort="High Cube">High Cube</td>
                <td data-sort="20260416094400"><strong>16 Apr 09:44</strong></td>
                <td data-sort="Laden"><span class="chip active">Laden</span></td>
                <td data-sort="4"><div class="dwell-wrap"><div class="dwell-track"><div class="dwell-fill" style="width:52px"></div></div><strong>4d</strong></div></td>
                <td data-sort="Good"><span class="condition">Good</span></td>
              </tr>
              <tr>
                <td class="mono" data-sort="ONEY2208841">ONEY2208841</td>
                <td class="muted" data-sort="TML-2026-0021">TML-2026-0021</td>
                <td class="muted" data-sort="General">General</td>
                <td data-sort="20260414143000"><strong>14 Apr 14:30</strong></td>
                <td data-sort="Empty"><span class="chip">Empty</span></td>
                <td data-sort="6"><div class="dwell-wrap"><div class="dwell-track"><div class="dwell-fill" style="width:65px; background:linear-gradient(90deg,#f1b14c,#d48a2a)"></div></div><strong style="color:var(--warn)">6d</strong></div></td>
                <td data-sort="Good"><span class="condition">Good</span></td>
              </tr>
              <tr>
                <td class="mono" data-sort="PILU4490021">PILU4490021</td>
                <td class="muted" data-sort="TML-2026-0019">TML-2026-0019</td>
                <td class="muted" data-sort="General">General</td>
                <td data-sort="20260412081700"><strong>12 Apr 08:17</strong></td>
                <td data-sort="Laden"><span class="chip active">Laden</span></td>
                <td data-sort="8"><div class="dwell-wrap"><div class="dwell-track"><div class="dwell-fill" style="width:72px; background:linear-gradient(90deg,#e07a3a,#c0461a)"></div></div><strong style="color:var(--danger)">8d</strong></div></td>
                <td data-sort="Good"><span class="condition">Good</span></td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <div class="card">
        <div class="card-head">
          <div class="card-title-wrap">
            <h2>Dwell distribution</h2>
            <p>Free storage: 7 days. Extended dwell charged beyond day 7.</p>
          </div>
        </div>
        <div class="chart-wrap">
          <div class="bars" aria-label="Dwell distribution chart" role="img">
            <div class="bar-col">
              <div class="bar-label-top">4</div>
              <div class="bar" style="height:82%"></div>
              <div class="bar-label-bottom">1d</div>
            </div>
            <div class="bar-col">
              <div class="bar-label-top">2</div>
              <div class="bar" style="height:44%"></div>
              <div class="bar-label-bottom">2d</div>
            </div>
            <div class="bar-col">
              <div class="bar-label-top">1</div>
              <div class="bar" style="height:24%"></div>
              <div class="bar-label-bottom">4d</div>
            </div>
            <div class="bar-col">
              <div class="bar-label-top">1</div>
              <div class="bar" style="height:24%"></div>
              <div class="bar-label-bottom">6d</div>
            </div>
            <div class="bar-col">
              <div class="bar-label-top">1</div>
              <div class="bar warn" style="height:24%"></div>
              <div class="bar-label-bottom">8d</div>
            </div>
          </div>
          <div class="legend">
            <span><i style="background:#0f6e56"></i> Free (≤ 7d)</span>
            <span><i style="background:#d38212"></i> Extended (&gt; 7d)</span>
          </div>
        </div>
        <div class="divider-note">
          1 unit (PILU4490021) has exceeded the 7-day free storage window and is accruing charges.
        </div>
      </div>

    </section>
  </div>

  <script>
    // ── Live date ──────────────────────────────────────────────────────────
    document.getElementById('heroDate').textContent = new Date().toLocaleDateString('en-GB', { weekday: 'long', day: 'numeric', month: 'long', year: 'numeric' });

    // ── Refresh sync ───────────────────────────────────────────────────────
    function refreshSync() {
      const btn = document.querySelector('.refresh-btn');
      const chip = document.getElementById('syncChip');
      btn.classList.add('spinning');
      btn.disabled = true;
      setTimeout(() => {
        btn.classList.remove('spinning');
        btn.disabled = false;
        const now = new Date();
        const h = String(now.getHours()).padStart(2,'0');
        const m = String(now.getMinutes()).padStart(2,'0');
        chip.textContent = 'Last sync · ' + h + ':' + m;
      }, 800);
    }
    function exportTable(tableId, filename) {
      const isYard = tableId === 'yardBody';
      const rows = isYard
        ? Array.from(document.querySelectorAll('#yardBody tr')).filter(r => r.style.display !== 'none')
        : Array.from(document.querySelectorAll('#combinedTable tbody tr')).filter(r => r.style.display !== 'none');
      const headers = isYard
        ? Array.from(document.querySelectorAll('.yard-table thead th')).map(th => th.innerText.replace(/\s*↕.*/, '').trim())
        : Array.from(document.querySelectorAll('#combinedTable thead th')).map(th => th.innerText.replace(/\s*↕.*/, '').trim());

      const csvRows = [headers.join(',')];
      rows.forEach(row => {
        const cells = Array.from(row.cells).map(td => {
          const val = (td.dataset.sort && td.dataset.sort !== td.innerText.trim()) ? td.dataset.sort : td.innerText.trim();
          return '"' + val.replace(/"/g, '""').replace(/\n/g, ' ') + '"';
        });
        csvRows.push(cells.join(','));
      });

      const blob = new Blob([csvRows.join('\n')], { type: 'text/csv' });
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = filename + '_' + new Date().toISOString().slice(0,10) + '.csv';
      a.click();
    }
    let currentDir = 'all';
    let movRowLimit = 5;
    let yardRowLimit = 5;

    function setDir(dir, btn) {
      currentDir = dir;
      document.querySelectorAll('.dir-btn').forEach(b => b.classList.remove('active'));
      btn.classList.add('active');
      applyMovFilter();
    }

    function applyMovFilter() {
      const rows = Array.from(document.querySelectorAll('#combinedTable tbody tr'));
      let visible = 0;
      rows.forEach(r => {
        const dirMatch = currentDir === 'all' || r.dataset.dir === currentDir;
        if (dirMatch && visible < movRowLimit) {
          r.style.display = '';
          visible++;
        } else {
          r.style.display = 'none';
        }
      });
      document.getElementById('movCount').textContent = visible;
    }

    function setMovRows(n, btn) {
      movRowLimit = n;
      document.querySelectorAll('#movRowSlider .show-rows-btn').forEach(b => b.classList.remove('active'));
      btn.classList.add('active');
      applyMovFilter();
    }

    // ── Yard search & rows ─────────────────────────────────────────────────
    let yardLoadFilter = 'all';

    function filterYard() { applyYardFilter(); }

    function setYardLoad(val, btn) {
      yardLoadFilter = val;
      document.querySelectorAll('#yardLoadFilter .show-rows-btn').forEach(b => b.classList.remove('active'));
      btn.classList.add('active');
      applyYardFilter();
    }

    function applyYardFilter() {
      const q = document.getElementById('yardSearch').value.toLowerCase().trim();
      const rows = Array.from(document.querySelectorAll('#yardBody tr'));
      let visible = 0;
      rows.forEach(r => {
        const loadCell = r.cells[4] ? r.cells[4].dataset.sort || '' : '';
        const matchQ = !q || r.innerText.toLowerCase().includes(q);
        const matchLoad = yardLoadFilter === 'all' || loadCell === yardLoadFilter;
        if (matchQ && matchLoad && visible < yardRowLimit) {
          r.style.display = '';
          visible++;
        } else {
          r.style.display = 'none';
        }
      });
    }

    function setYardRows(n, btn) {
      yardRowLimit = n;
      document.querySelectorAll('#yardRowSlider .show-rows-btn').forEach(b => b.classList.remove('active'));
      btn.classList.add('active');
      applyYardFilter();
    }

    // ── Universal column sort ──────────────────────────────────────────────
    const sortState = {};

    document.addEventListener('click', function(e) {
      const th = e.target.closest('th.sortable');
      if (!th) return;

      const table = th.dataset.table;
      const col = parseInt(th.dataset.col);
      const tbody = table === 'yard'
        ? document.getElementById('yardBody')
        : document.getElementById('combinedTable').querySelector('tbody');

      if (!tbody) return;

      const key = table + ':' + col;
      const asc = sortState[key] !== 'asc';
      sortState[key] = asc ? 'asc' : 'desc';

      th.closest('thead').querySelectorAll('th.sortable').forEach(t => t.classList.remove('asc', 'desc'));
      th.classList.add(asc ? 'asc' : 'desc');

      const allRows = Array.from(tbody.querySelectorAll('tr'));
      allRows.sort((a, b) => {
        const aVal = (a.cells[col]?.dataset?.sort ?? a.cells[col]?.innerText ?? '').trim();
        const bVal = (b.cells[col]?.dataset?.sort ?? b.cells[col]?.innerText ?? '').trim();
        const aNum = parseFloat(aVal);
        const bNum = parseFloat(bVal);
        const isNum = !isNaN(aNum) && !isNaN(bNum);
        const cmp = isNum ? aNum - bNum : aVal.localeCompare(bVal);
        return asc ? cmp : -cmp;
      });
      allRows.forEach(r => tbody.appendChild(r));

      // Re-apply row limit after sort
      if (table === 'yard') applyYardFilter();
      else applyMovFilter();
    });

    // ── Init ───────────────────────────────────────────────────────────────
    applyMovFilter();
    applyYardFilter();
  </script>

</body>
</html>
