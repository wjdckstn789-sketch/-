<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Cat Hero · 보스 보상 룰렛 (지분 비례)</title>
  <style>
    :root {
      --bg-base: #070b14;
      --bg-panel: rgba(15, 23, 42, 0.88);
      --bg-input: #090f1d;
      --border: rgba(51, 65, 85, 0.75);
      --border-strong: rgba(100, 116, 139, 0.55);
      --text-main: #f8fafc;
      --text-muted: #94a3b8;
      --text-dim: #64748b;
      --amber: #f59e0b;
      --amber-light: #fcd34d;
      --amber-glow: rgba(245, 158, 11, 0.35);
      --indigo: #6366f1;
      --emerald: #10b981;
      --rose: #f43f5e;
      --radius-lg: 18px;
      --radius-md: 12px;
      --radius-sm: 8px;
      --shadow-card: 0 12px 32px rgba(0, 0, 0, 0.38);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      min-height: 100%;
      background-color: var(--bg-base);
      background-image:
        radial-gradient(circle at 12% 8%, rgba(245, 158, 11, 0.12), transparent 36%),
        radial-gradient(circle at 88% 12%, rgba(99, 102, 241, 0.14), transparent 38%),
        radial-gradient(circle at 50% 95%, rgba(16, 185, 129, 0.08), transparent 40%);
      color: var(--text-main);
      font-family: "Pretendard", -apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo", "Noto Sans KR", "Malgun Gothic", sans-serif;
      -webkit-font-smoothing: antialiased;
    }

    /* 스크롤바 */
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: #090e1a; }
    ::-webkit-scrollbar-thumb { background: #334155; border-radius: 999px; }
    ::-webkit-scrollbar-thumb:hover { background: #475569; }

    /* 상단 헤더 */
    .header {
      position: sticky;
      top: 0;
      z-index: 30;
      border-bottom: 1px solid var(--border);
      background: rgba(7, 11, 20, 0.85);
      backdrop-filter: blur(12px);
    }

    .header-inner {
      max-width: 1260px;
      margin: 0 auto;
      padding: 14px 20px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      flex-wrap: wrap;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .brand-icon {
      width: 42px;
      height: 42px;
      border-radius: 13px;
      background: linear-gradient(135deg, #fbbf24, #ea580c);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 22px;
      box-shadow: 0 6px 20px var(--amber-glow);
      flex-shrink: 0;
    }

    .brand-title {
      font-size: 18px;
      font-weight: 800;
      letter-spacing: -0.02em;
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    .badge-pill {
      font-size: 11px;
      font-weight: 700;
      color: var(--amber-light);
      background: rgba(245, 158, 11, 0.14);
      border: 1px solid rgba(245, 158, 11, 0.35);
      padding: 2px 9px;
      border-radius: 999px;
    }

    .brand-sub {
      font-size: 12px;
      color: var(--text-muted);
      margin-top: 2px;
    }

    .header-actions {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    /* 탭 바 */
    .tab-bar {
      max-width: 1260px;
      margin: 0 auto;
      padding: 0 20px 12px;
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    .tab-btn {
      display: inline-flex;
      align-items: center;
      gap: 7px;
      padding: 9px 16px;
      border-radius: 11px;
      border: 1px solid var(--border);
      background: rgba(15, 23, 42, 0.72);
      color: var(--text-muted);
      font-size: 13px;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.18s ease;
      font-family: inherit;
    }

    .tab-btn:hover {
      color: #fff;
      border-color: var(--border-strong);
      background: #131c31;
    }

    .tab-btn.active {
      background: linear-gradient(135deg, rgba(245, 158, 11, 0.2), rgba(234, 88, 12, 0.16));
      border-color: rgba(251, 191, 36, 0.55);
      color: var(--amber-light);
      box-shadow: 0 0 18px rgba(245, 158, 11, 0.18);
    }

    .tab-btn.active-upper {
      background: linear-gradient(135deg, rgba(99, 102, 241, 0.24), rgba(139, 92, 246, 0.18));
      border-color: rgba(129, 140, 248, 0.6);
      color: #e0e7ff;
      box-shadow: 0 0 18px rgba(99, 102, 241, 0.2);
    }

    .field-grid-2 {
      display: grid;
      grid-template-columns: 1fr 104px;
      gap: 10px;
    }

    @media (max-width: 480px) {
      .field-grid-2 {
        grid-template-columns: 1fr 88px;
      }
    }

    .hidden {
      display: none !important;
    }

    /* 격전지 상층 보상 선택기 & 목록 */
    .upper-selector-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
      margin-bottom: 10px;
    }

    .upper-selector-grid.has-slot {
      grid-template-columns: 1fr 1fr 1fr;
    }

    @media (max-width: 480px) {
      .upper-selector-grid.has-slot {
        grid-template-columns: 1fr 1fr;
      }
    }

    .grade-select {
      font-weight: 700;
    }

    .grade-legend { color: #f87171; }
    .grade-hero { color: #c084fc; }
    .grade-rare { color: #60a5fa; }
    .grade-uncommon { color: #4ade80; }
    .grade-common { color: #f8fafc; }

    .reward-list-panel {
      margin-top: 12px;
      margin-bottom: 14px;
      padding: 10px;
      border-radius: var(--radius-md);
      background: rgba(9, 15, 29, 0.72);
      border: 1px solid var(--border);
    }

    .reward-list-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 8px;
      font-size: 11px;
      font-weight: 700;
      color: var(--text-muted);
    }

    .reward-list-chips {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
    }

    .reward-chip {
      display: inline-flex;
      align-items: center;
      gap: 5px;
      padding: 5px 8px;
      border-radius: 999px;
      border: 1px solid rgba(100, 116, 139, 0.45);
      background: #131c31;
      font-size: 11px;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .reward-chip:hover {
      border-color: rgba(148, 163, 184, 0.8);
      transform: translateY(-1px);
    }

    .reward-chip.active {
      background: rgba(245, 158, 11, 0.18);
      border-color: rgba(251, 191, 36, 0.7);
      box-shadow: 0 0 10px rgba(245, 158, 11, 0.2);
    }

    .reward-chip-del {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 15px;
      height: 15px;
      border-radius: 50%;
      background: rgba(15, 23, 42, 0.8);
      color: #94a3b8;
      font-size: 10px;
      line-height: 1;
      margin-left: 2px;
    }

    .reward-chip-del:hover {
      background: rgba(244, 63, 94, 0.35);
      color: #fff;
    }

    /* 버튼 스타일 */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      padding: 8px 13px;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: #131c31;
      color: #e2e8f0;
      font-size: 12px;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.18s ease;
      font-family: inherit;
      white-space: nowrap;
    }

    .btn:hover:not(:disabled) {
      background: #1e293b;
      border-color: var(--border-strong);
      color: #fff;
      transform: translateY(-1px);
    }

    .btn:active:not(:disabled) {
      transform: translateY(0);
    }

    .btn:disabled {
      opacity: 0.45;
      cursor: not-allowed;
    }

    .btn-amber {
      background: linear-gradient(135deg, #f59e0b, #d97706);
      border-color: rgba(251, 191, 36, 0.5);
      color: #0b0f19;
      font-weight: 800;
    }
    .btn-amber:hover:not(:disabled) {
      background: linear-gradient(135deg, #fbbf24, #f59e0b);
      color: #070b14;
      box-shadow: 0 4px 16px var(--amber-glow);
    }

    .btn-indigo {
      background: rgba(99, 102, 241, 0.16);
      border-color: rgba(99, 102, 241, 0.45);
      color: #c7d2fe;
    }
    .btn-indigo:hover:not(:disabled) {
      background: rgba(99, 102, 241, 0.28);
      color: #fff;
    }

    .btn-rose-ghost {
      background: transparent;
      border-color: transparent;
      color: var(--text-dim);
      padding: 6px 8px;
    }
    .btn-rose-ghost:hover:not(:disabled) {
      background: rgba(244, 63, 94, 0.15);
      color: #fda4af;
      border-color: transparent;
    }

    /* 메인 레이아웃 */
    .container {
      max-width: 1260px;
      margin: 0 auto;
      padding: 24px 20px 64px;
      display: grid;
      grid-template-columns: 420px 1fr;
      gap: 24px;
      align-items: start;
    }

    @media (max-width: 1024px) {
      .container {
        grid-template-columns: 1fr;
      }
    }

    .col-stack {
      display: flex;
      flex-direction: column;
      gap: 20px;
    }

    /* 카드 */
    .card {
      background: var(--bg-panel);
      border: 1px solid var(--border);
      border-radius: var(--radius-lg);
      padding: 20px;
      box-shadow: var(--shadow-card);
      backdrop-filter: blur(8px);
    }

    .card-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 16px;
      flex-wrap: wrap;
    }

    .card-title {
      font-size: 14px;
      font-weight: 800;
      color: #fff;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      flex-shrink: 0;
    }
    .dot-amber { background: var(--amber); box-shadow: 0 0 8px var(--amber); }
    .dot-indigo { background: var(--indigo); box-shadow: 0 0 8px var(--indigo); }
    .dot-emerald { background: var(--emerald); box-shadow: 0 0 8px var(--emerald); }

    /* 폼 요소 */
    .field {
      margin-bottom: 14px;
    }
    .field:last-child {
      margin-bottom: 0;
    }
    .field label {
      display: block;
      font-size: 12px;
      font-weight: 600;
      color: #cbd5e1;
      margin-bottom: 6px;
    }

    .input, .textarea {
      width: 100%;
      background: var(--bg-input);
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      color: #fff;
      padding: 10px 13px;
      font-size: 13px;
      font-family: inherit;
      transition: border-color 0.15s, box-shadow 0.15s;
    }

    .input:focus, .textarea:focus {
      outline: none;
      border-color: var(--amber);
      box-shadow: 0 0 0 3px rgba(245, 158, 11, 0.18);
    }

    .input::placeholder, .textarea::placeholder {
      color: var(--text-dim);
    }

    .checkbox-row {
      display: flex;
      align-items: center;
      gap: 10px;
      padding: 10px 12px;
      border-radius: var(--radius-md);
      background: rgba(9, 15, 29, 0.7);
      border: 1px solid var(--border);
      cursor: pointer;
      user-select: none;
    }

    .checkbox-row input[type="checkbox"] {
      width: 17px;
      height: 17px;
      accent-color: var(--amber);
      cursor: pointer;
      flex-shrink: 0;
    }

    .checkbox-label-main {
      font-size: 13px;
      font-weight: 700;
      color: #f1f5f9;
    }
    .checkbox-label-sub {
      font-size: 11px;
      color: var(--text-muted);
      margin-top: 2px;
    }

    /* 요약 통계 바 */
    .stats-mini {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 10px;
      margin-bottom: 14px;
    }

    .stat-box {
      background: var(--bg-input);
      border: 1px solid rgba(51, 65, 85, 0.6);
      border-radius: var(--radius-md);
      padding: 10px 12px;
    }

    .stat-box-label {
      font-size: 11px;
      color: var(--text-muted);
    }

    .stat-box-val {
      font-size: 16px;
      font-weight: 800;
      margin-top: 3px;
      font-variant-numeric: tabular-nums;
      color: var(--amber-light);
    }

    /* 참여자 목록 */
    .participant-list {
      display: flex;
      flex-direction: column;
      gap: 8px;
      max-height: 390px;
      overflow-y: auto;
      padding-right: 4px;
    }

    .participant-row {
      display: grid;
      grid-template-columns: 14px 1fr 112px 54px 32px;
      align-items: center;
      gap: 7px;
      background: rgba(9, 15, 29, 0.65);
      border: 1px solid rgba(51, 65, 85, 0.55);
      border-radius: 11px;
      padding: 6px 8px;
      transition: border-color 0.15s;
    }

    .participant-row:hover {
      border-color: rgba(148, 163, 184, 0.45);
    }

    .color-swatch {
      width: 12px;
      height: 12px;
      border-radius: 4px;
      box-shadow: 0 0 0 1px rgba(255, 255, 255, 0.15);
    }

    .row-input {
      width: 100%;
      background: transparent;
      border: 1px solid transparent;
      border-radius: 7px;
      padding: 6px 7px;
      font-size: 13px;
      color: #fff;
      font-family: inherit;
    }
    .row-input:focus {
      outline: none;
      background: #0f172a;
      border-color: rgba(245, 158, 11, 0.55);
    }
    .row-input-dmg {
      text-align: right;
      font-variant-numeric: tabular-nums;
      color: #fde68a;
      font-weight: 600;
    }

    .row-share {
      text-align: right;
      font-size: 11px;
      font-weight: 700;
      color: #a5b4fc;
      font-variant-numeric: tabular-nums;
      white-space: nowrap;
    }

    .empty-state {
      text-align: center;
      padding: 28px 16px;
      font-size: 12px;
      color: var(--text-dim);
      border: 1px dashed var(--border);
      border-radius: var(--radius-md);
      line-height: 1.6;
    }

    .list-footer-actions {
      display: flex;
      gap: 8px;
      margin-top: 12px;
      flex-wrap: wrap;
    }

    /* 룰렛 스테이지 */
    .wheel-card {
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
      padding: 26px 20px 28px;
    }

    .reward-banner-top {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 6px 16px;
      border-radius: 999px;
      background: rgba(245, 158, 11, 0.12);
      border: 1px solid rgba(245, 158, 11, 0.35);
      color: var(--amber-light);
      font-size: 13px;
      font-weight: 700;
      margin-bottom: 18px;
      max-width: 100%;
    }

    .wheel-stage {
      position: relative;
      width: 100%;
      max-width: 470px;
      aspect-ratio: 1 / 1;
      display: flex;
      align-items: center;
      justify-content: center;
      margin: 0 auto 22px;
    }

    .wheel-glow-ring {
      position: absolute;
      inset: 4px;
      border-radius: 50%;
      background: conic-gradient(from 0deg, #f59e0b, #6366f1, #ec4899, #10b981, #38bdf8, #f59e0b);
      opacity: 0.28;
      filter: blur(18px);
      pointer-events: none;
    }

    canvas#wheelCanvas {
      width: 100%;
      height: 100%;
      display: block;
      position: relative;
      z-index: 2;
      filter: drop-shadow(0 14px 28px rgba(0, 0, 0, 0.55));
    }

    /* 12시 포인터 */
    .wheel-pointer {
      position: absolute;
      top: -10px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 10;
      width: 38px;
      height: 46px;
      filter: drop-shadow(0 6px 10px rgba(0, 0, 0, 0.65));
      transform-origin: 50% 10px;
      transition: transform 0.06s ease-out;
    }

    .wheel-pointer.tick {
      transform: translateX(-50%) rotate(-16deg);
    }

    /* 중앙 허브 */
    .wheel-hub {
      position: absolute;
      z-index: 5;
      width: 58px;
      height: 58px;
      border-radius: 50%;
      background: radial-gradient(circle at 35% 30%, #334155, #0f172a 75%);
      border: 3px solid #fbbf24;
      box-shadow: 0 0 22px rgba(245, 158, 11, 0.45), inset 0 2px 6px rgba(255, 255, 255, 0.15);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 22px;
      pointer-events: none;
    }

    /* SPIN 버튼 */
    .btn-spin {
      min-width: 240px;
      padding: 15px 32px;
      border-radius: 999px;
      border: none;
      background: linear-gradient(135deg, #fcd34d 0%, #f59e0b 45%, #ea580c 100%);
      color: #090d16;
      font-size: 17px;
      font-weight: 900;
      letter-spacing: 0.02em;
      cursor: pointer;
      box-shadow: 0 10px 30px rgba(245, 158, 11, 0.4), inset 0 2px 2px rgba(255, 255, 255, 0.45);
      transition: all 0.2s ease;
      font-family: inherit;
    }

    .btn-spin:hover:not(:disabled) {
      transform: translateY(-2px) scale(1.02);
      box-shadow: 0 14px 36px rgba(245, 158, 11, 0.55), inset 0 2px 4px rgba(255, 255, 255, 0.6);
    }

    .btn-spin:active:not(:disabled) {
      transform: translateY(1px) scale(0.99);
    }

    .btn-spin:disabled {
      opacity: 0.45;
      cursor: not-allowed;
      box-shadow: none;
    }

    .spin-hint {
      font-size: 12px;
      color: var(--text-muted);
      margin-top: 10px;
    }

    /* 추첨 기록 테이블 */
    .history-wrap {
      max-height: 280px;
      overflow-y: auto;
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
    }

    table.history-table {
      width: 100%;
      border-collapse: collapse;
      font-size: 13px;
      text-align: left;
    }

    table.history-table thead th {
      position: sticky;
      top: 0;
      background: #0b1220;
      color: var(--text-muted);
      font-size: 11px;
      font-weight: 700;
      padding: 10px 12px;
      border-bottom: 1px solid var(--border);
      white-space: nowrap;
    }

    table.history-table tbody td {
      padding: 10px 12px;
      border-bottom: 1px solid rgba(51, 65, 85, 0.45);
      vertical-align: middle;
    }

    table.history-table tbody tr:last-child td {
      border-bottom: none;
    }

    .round-badge {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      min-width: 28px;
      height: 22px;
      padding: 0 6px;
      border-radius: 6px;
      background: rgba(99, 102, 241, 0.16);
      color: #a5b4fc;
      font-size: 11px;
      font-weight: 700;
      font-variant-numeric: tabular-nums;
    }

    /* 모달 */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      z-index: 60;
      background: rgba(2, 6, 23, 0.8);
      backdrop-filter: blur(6px);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 18px;
    }

    .modal-backdrop.open {
      display: flex;
      animation: fadeIn 0.18s ease-out;
    }

    .modal-box {
      width: 100%;
      max-width: 480px;
      background: #0f172a;
      border: 1px solid rgba(100, 116, 139, 0.5);
      border-radius: 20px;
      padding: 22px;
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.65);
      position: relative;
    }

    .modal-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 12px;
    }

    .modal-title {
      font-size: 16px;
      font-weight: 800;
      color: #fff;
    }

    .modal-desc {
      font-size: 12px;
      color: var(--text-muted);
      line-height: 1.55;
      margin-bottom: 12px;
    }

    .modal-actions {
      display: flex;
      justify-content: flex-end;
      gap: 8px;
      margin-top: 14px;
      flex-wrap: wrap;
    }

    /* 당첨 축하 모달 */
    .winner-modal-box {
      text-align: center;
      max-width: 440px;
      background: radial-gradient(circle at 50% 0%, rgba(245, 158, 11, 0.22), #0f172a 58%);
      border: 1px solid rgba(251, 191, 36, 0.55);
    }

    .winner-trophy {
      font-size: 54px;
      line-height: 1;
      margin-bottom: 8px;
      animation: popBounce 0.55s cubic-bezier(0.22, 1.4, 0.36, 1);
    }

    .winner-reward-tag {
      display: inline-block;
      padding: 4px 12px;
      border-radius: 999px;
      background: rgba(245, 158, 11, 0.16);
      border: 1px solid rgba(245, 158, 11, 0.4);
      color: var(--amber-light);
      font-size: 12px;
      font-weight: 700;
      margin-bottom: 10px;
    }

    .winner-name {
      font-size: 32px;
      font-weight: 900;
      color: #fff;
      letter-spacing: -0.02em;
      text-shadow: 0 0 24px rgba(245, 158, 11, 0.45);
      margin-bottom: 14px;
      word-break: break-all;
    }

    .winner-stats {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
      margin-bottom: 18px;
    }

    .winner-stat-card {
      background: rgba(9, 15, 29, 0.78);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 10px;
    }

    .winner-stat-card span {
      display: block;
      font-size: 11px;
      color: var(--text-muted);
    }

    .winner-stat-card strong {
      display: block;
      font-size: 17px;
      font-weight: 800;
      color: #fcd34d;
      margin-top: 2px;
      font-variant-numeric: tabular-nums;
    }

    /* 토스트 */
    .toast {
      position: fixed;
      bottom: 24px;
      left: 50%;
      transform: translateX(-50%) translateY(16px);
      z-index: 80;
      background: #1e293b;
      border: 1px solid rgba(148, 163, 184, 0.45);
      color: #f8fafc;
      padding: 10px 18px;
      border-radius: 999px;
      font-size: 13px;
      font-weight: 600;
      box-shadow: 0 10px 28px rgba(0, 0, 0, 0.45);
      opacity: 0;
      pointer-events: none;
      transition: all 0.25s ease;
      display: flex;
      align-items: center;
      gap: 8px;
      white-space: nowrap;
    }

    .toast.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }

    @keyframes fadeIn {
      from { opacity: 0; }
      to { opacity: 1; }
    }

    @keyframes popBounce {
      0% { transform: scale(0.4); opacity: 0; }
      70% { transform: scale(1.12); opacity: 1; }
      100% { transform: scale(1); }
    }

    .code-area {
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      font-size: 11px;
      word-break: break-all;
      color: #a5b4fc;
    }
  </style>
</head>
<body>

  <!-- 상단 헤더 -->
  <header class="header">
    <div class="header-inner">
      <div class="brand">
        <div class="brand-icon">🐾</div>
        <div>
          <div class="brand-title">
            Cat Hero · 보스 보상 룰렛
            <span class="badge-pill">지분 비례</span>
          </div>
          <p class="brand-sub">딜량(지분율)에 비례해 조각 크기가 결정되는 공정한 레이드 보상 추첨기</p>
        </div>
      </div>

      <div class="header-actions">
        <button id="btnMute" class="btn" type="button" title="효과음 켜기/끄기">🔊 효과음 켜짐</button>
        <button id="btnOpenShare" class="btn btn-indigo" type="button">🔗 공유 코드</button>
        <button id="btnLoadSample" class="btn" type="button">✨ 샘플 불러오기</button>
      </div>
    </div>

    <!-- 독립 탭 전환 바 -->
    <nav class="tab-bar" aria-label="컨텐츠 탭">
      <button id="tabBtnBoss" class="tab-btn active" type="button" data-tab="boss">
        <span>🐾</span>
        <span>일반 격전지</span>
      </button>
      <button id="tabBtnUpper" class="tab-btn" type="button" data-tab="upper">
        <span>⚔️</span>
        <span>격전지 상층</span>
      </button>
    </nav>
  </header>

  <!-- 메인 2컬럼 대시보드 -->
  <main class="container">

    <!-- 좌측: 설정 및 참여자 관리 -->
    <div class="col-stack">

      <!-- 보상 및 추첨 옵션 -->
      <section class="card">
        <div class="card-header">
          <h2 class="card-title"><span class="dot dot-amber"></span><span id="settingsCardTitle">보상 & 추첨 설정</span></h2>
        </div>

        <!-- 보스 레이드 전용 보상 입력 -->
        <div id="bossRewardFields" style="margin-bottom:14px;">
          <div class="field">
            <label for="rewardName">이번 추첨 보상 / 아이템 이름</label>
            <input id="rewardName" class="input" type="text" placeholder="예: 보스 전리품 상자, 10,000 다이아" />
          </div>
        </div>

        <!-- 격전지 상층 전용 보상 아이템 이름 + 수량 입력 -->
        <div id="upperRewardFields" class="hidden">
          <div class="field-grid-2" style="grid-template-columns: 96px 1fr; margin-bottom:14px;">
            <div class="field" style="margin-bottom:0;">
              <label for="upperFloorSelect">층 선택</label>
              <select id="upperFloorSelect" class="input">
                <option value="1층">1층</option>
                <option value="2층">2층</option>
              </select>
            </div>
            <div class="field" style="margin-bottom:0;">
              <label for="upperBossSelect">보스 선택</label>
              <select id="upperBossSelect" class="input">
                <option value="게">게</option>
                <option value="꿀벌">꿀벌</option>
                <option value="토끼">토끼</option>
                <option value="쥐">쥐</option>
              </select>
            </div>
          </div>
          <div class="field-grid-2" style="margin-bottom:14px;">
            <div class="field" style="margin-bottom:0;">
              <label for="upperTicketSelect">소환권 선택</label>
              <select id="upperTicketSelect" class="input">
                <option value="룬 소환권">룬 소환권</option>
                <option value="전설 동료 픽업">전설 동료 픽업</option>
                <option value="동료 소환권">동료 소환권</option>
                <option value="특수 룬 소환권">특수 룬 소환권</option>
              </select>
            </div>
            <div class="field" style="margin-bottom:0;">
              <label for="upperTicketQty">개수</label>
              <input id="upperTicketQty" class="input" type="text" inputmode="numeric" placeholder="예: 1, 5, 10" />
            </div>
          </div>

          <button id="btnAddUpperTicket" class="btn btn-indigo" type="button" style="width:100%; margin-bottom:14px;">⚖️ 소환권 균등 배분하기</button>

          <!-- 등급 / 분류 / 장비 부위 선택 창 -->
          <div id="upperSelectorGrid" class="upper-selector-grid">
            <div class="field" style="margin-bottom:0;">
              <label for="upperGradeSelect">등급</label>
              <select id="upperGradeSelect" class="input grade-select grade-legend">
                <option value="전설" style="color:#f87171;">전설</option>
                <option value="영웅" style="color:#c084fc;">영웅</option>
                <option value="희귀" style="color:#60a5fa;">희귀</option>
                <option value="고급" style="color:#4ade80;">고급</option>
                <option value="일반" style="color:#f8fafc;">일반</option>
              </select>
            </div>
            <div class="field" style="margin-bottom:0;">
              <label for="upperTypeSelect">분류</label>
              <select id="upperTypeSelect" class="input">
                <option value="레시피">레시피</option>
                <option value="장비">장비</option>
              </select>
            </div>
            <div id="upperEquipSlotField" class="field hidden" style="margin-bottom:0;">
              <label for="upperEquipSlotSelect">장비 부위</label>
              <select id="upperEquipSlotSelect" class="input">
                <option value="모자">모자</option>
                <option value="목도리">목도리</option>
                <option value="장갑">장갑</option>
                <option value="신발">신발</option>
              </select>
            </div>
            <div id="upperBoxQtyField" class="field hidden" style="margin-bottom:0;">
              <label for="upperBoxQtySelect">상자 개수</label>
              <select id="upperBoxQtySelect" class="input">
                <option value="1">1</option>
                <option value="2">2</option>
                <option value="3">3</option>
              </select>
            </div>
          </div>

          <button id="btnAddUpperReward" class="btn btn-indigo" type="button" style="width:100%;">+ 보상 목록에 추가</button>

          <!-- 격전지 상층 보상 목록 탭 -->
          <div id="upperRewardListPanel" class="reward-list-panel">
            <div class="reward-list-head">
              <span>보상 목록 (룰렛 대상)</span>
              <span id="upperRewardListCount">0개</span>
            </div>
            <div id="upperRewardListChips" class="reward-list-chips"></div>
          </div>
        </div>

        <label class="checkbox-row" for="removeWinner">
          <input id="removeWinner" type="checkbox" />
          <div>
            <div class="checkbox-label-main">당첨자 제외하고 계속 돌리기</div>
            <div class="checkbox-label-sub">여러 개 아이템을 중복 없이 순차 추첨할 때 켜세요.</div>
          </div>
        </label>
      </section>

      <!-- 참여자 목록 (딜량/지분) -->
      <section class="card">
        <div class="card-header">
          <h2 class="card-title"><span class="dot dot-indigo"></span>참여자 목록 (딜량 / 지분)</h2>
          <div style="display:flex; gap:6px;">
            <button id="btnOpenBulk" class="btn btn-indigo" type="button">📋 일괄 붙여넣기</button>
          </div>
        </div>

        <!-- 분배자 선택 -->
        <div class="field" style="margin-bottom:12px;">
          <label for="distributorSelect">분배자 선택</label>
          <select id="distributorSelect" class="input"></select>
        </div>

        <!-- 참여자 선택 추가 -->
        <div class="field-grid-2" style="grid-template-columns: 1fr auto; margin-bottom:14px;">
          <select id="participantSelect" class="input"></select>
          <button id="btnAddRow" class="btn btn-amber" type="button">+ 참여자 추가</button>
        </div>

        <div class="stats-mini">
          <div class="stat-box">
            <div class="stat-box-label">활성 참여자</div>
            <div id="statCount" class="stat-box-val">0명</div>
          </div>
          <div class="stat-box">
            <div class="stat-box-label">총 누적 딜량</div>
            <div id="statTotalDamage" class="stat-box-val">0</div>
          </div>
        </div>

        <div id="participantList" class="participant-list"></div>

        <div class="list-footer-actions">
          <button id="btnSortDamage" class="btn" type="button" style="flex:1;">↓ 딜량 순 정렬</button>
          <button id="btnClearParticipants" class="btn" type="button" style="color:#fda4af;">전체 비우기</button>
        </div>
      </section>

    </div>

    <!-- 우측: 룰렛 휠 & 추첨 기록 -->
    <div class="col-stack">

      <!-- 룰렛 카드 -->
      <section class="card wheel-card">
        <div id="rewardBannerTop" class="reward-banner-top">
          <span>🎁 이번 보상:</span>
          <span id="rewardPreviewText">보스 전리품 상자</span>
        </div>

        <div class="wheel-stage">
          <div class="wheel-glow-ring"></div>

          <!-- 12시 포인터 -->
          <svg id="wheelPointer" class="wheel-pointer" viewBox="0 0 38 46" fill="none" xmlns="http://www.w3.org/2000/svg">
            <path d="M19 44L3 14C1.2 10.6 3.6 6.5 7.5 6.5H30.5C34.4 6.5 36.8 10.6 35 14L19 44Z" fill="#F59E0B" stroke="#FEF3C7" stroke-width="2.5" stroke-linejoin="round"/>
            <circle cx="19" cy="14" r="4.5" fill="#0F172A" stroke="#FEF3C7" stroke-width="2"/>
          </svg>

          <canvas id="wheelCanvas"></canvas>

          <div class="wheel-hub">🐱</div>
        </div>

        <button id="btnSpin" class="btn-spin" type="button">룰렛 돌리기 (SPIN)</button>
        <p id="spinStatus" class="spin-hint">참여자의 딜량(지분율)에 정확히 비례해 당첨 확률이 적용됩니다.</p>
      </section>

      <!-- 추첨 기록 카드 -->
      <section class="card">
        <div class="card-header">
          <h2 class="card-title"><span class="dot dot-emerald"></span>추첨 기록</h2>
          <div style="display:flex; gap:6px; flex-wrap:wrap;">
            <button id="btnClearHistory" class="btn" type="button">기록 비우기</button>
          </div>
        </div>

        <div class="history-wrap">
          <table class="history-table">
            <thead>
              <tr>
                <th style="width:58px;">회차</th>
                <th>당첨자</th>
                <th>보상</th>
                <th>분배자</th>
                <th style="text-align:right;">당첨 지분</th>
                <th style="text-align:right;">시간</th>
              </tr>
            </thead>
            <tbody id="historyBody"></tbody>
          </table>
        </div>
      </section>

    </div>
  </main>

  <!-- 모달: 일괄 붙여넣기 -->
  <div id="bulkModal" class="modal-backdrop">
    <div class="modal-box">
      <div class="modal-head">
        <h3 class="modal-title">📋 참여자 일괄 붙여넣기</h3>
        <button class="btn btn-rose-ghost" type="button" data-close="bulkModal">✕</button>
      </div>
      <p class="modal-desc">
        한 줄에 하나씩 <strong style="color:#fcd34d;">닉네임 딜량</strong> 형식으로 입력하거나 붙여넣으세요.<br />
        공백, 탭, 쉼표 구분 및 <code>만/억/K/M/B</code> 단위도 자동 인식합니다.
      </p>
      <textarea id="bulkTextarea" class="textarea" rows="8" placeholder="치즈냥 4,520,000&#10;고등어킹 318만&#10;까망이, 2450000&#10;삼색이 1.58M&#10;우유식빵 920K"></textarea>
      <label class="checkbox-row" style="margin-top:10px;" for="bulkReplace">
        <input id="bulkReplace" type="checkbox" checked />
        <div class="checkbox-label-main">기존 참여자 목록 덮어쓰기</div>
      </label>
      <div class="modal-actions">
        <button class="btn" type="button" data-close="bulkModal">취소</button>
        <button id="btnApplyBulk" class="btn btn-amber" type="button">목록 적용하기</button>
      </div>
    </div>
  </div>

  <!-- 모달: 공유 코드 (Base64 JSON) -->
  <div id="shareModal" class="modal-backdrop">
    <div class="modal-box">
      <div class="modal-head">
        <h3 class="modal-title">🔗 공유 코드 (저장 / 불러오기)</h3>
        <button class="btn btn-rose-ghost" type="button" data-close="shareModal">✕</button>
      </div>
      <p class="modal-desc">
        현재 참여자 목록·지분·보상 설정이 압축된 Base64 코드입니다. 길드원에게 전달하면 동일한 룰렛을 그대로 불러올 수 있습니다.
      </p>
      <div class="field">
        <label>현재 상태 공유 코드</label>
        <textarea id="shareCodeOut" class="textarea code-area" rows="3" readonly></textarea>
      </div>
      <div style="display:flex; justify-content:flex-end; margin-bottom:14px;">
        <button id="btnCopyShare" class="btn btn-indigo" type="button">공유 코드 복사</button>
      </div>
      <div class="field">
        <label for="shareCodeIn">공유 코드로 불러오기</label>
        <textarea id="shareCodeIn" class="textarea code-area" rows="3" placeholder="전달받은 공유 코드를 여기에 붙여넣으세요..."></textarea>
      </div>
      <div class="modal-actions">
        <button class="btn" type="button" data-close="shareModal">닫기</button>
        <button id="btnLoadShare" class="btn btn-amber" type="button">코드 불러오기</button>
      </div>
    </div>
  </div>

  <!-- 모달: 당첨 축하 -->
  <div id="winnerModal" class="modal-backdrop">
    <div class="modal-box winner-modal-box">
      <div class="winner-trophy">🏆</div>
      <div id="winnerRewardTag" class="winner-reward-tag">🎁 보스 전리품 상자</div>
      <div id="winnerNameDisplay" class="winner-name">치즈냥</div>
      <div class="winner-stats">
        <div class="winner-stat-card">
          <span>당첨 확률 (지분율)</span>
          <strong id="winnerShareDisplay">0.00%</strong>
        </div>
        <div class="winner-stat-card">
          <span>누적 딜량 / 지분</span>
          <strong id="winnerDamageDisplay">0</strong>
        </div>
      </div>
      <p id="winnerNote" style="font-size:12px; color:#94a3b8; margin-bottom:16px;"></p>
      <div class="modal-actions" style="justify-content:center;">
        <button class="btn btn-amber" type="button" data-close="winnerModal" style="min-width:140px; padding:10px 20px;">확인</button>
      </div>
    </div>
  </div>

  <!-- 토스트 -->
  <div id="toast" class="toast"></div>

  <script>
    (() => {
      'use strict';

      const ACTIVE_TAB_KEY = 'cat_hero_active_tab_v1';
      const STORAGE_KEYS = {
        boss: 'cat_hero_boss_roulette_v1',
        upper: 'cat_hero_upper_battlefield_v1'
      };

      const TAB_META = {
        boss: {
          label: '일반 격전지',
          title: '보상 & 추첨 설정'
        },
        upper: {
          label: '격전지 상층',
          title: '격전지 상층 보상 & 추첨 설정'
        }
      };

      // 고대비 네온/골드 룰렛 색상 팔레트
      const SLICE_PALETTE = [
        '#f59e0b', '#6366f1', '#10b981', '#ec4899', '#0ea5e9',
        '#a855f7', '#14b8a6', '#f97316', '#84cc16', '#38bdf8',
        '#e11d48', '#eab308'
      ];
      const UPPER_FLOOR_BOSSES = {
        '1층': ['게', '꿀벌', '토끼', '쥐'],
        '2층': ['루이', '루니', '루나', '바나냥']
      };
      const UPPER_FLOOR_OPTIONS = Object.keys(UPPER_FLOOR_BOSSES);
      const UPPER_GRADE_META = {
        '전설': { color: '#f87171', className: 'grade-legend' },
        '영웅': { color: '#c084fc', className: 'grade-hero' },
        '희귀': { color: '#60a5fa', className: 'grade-rare' },
        '고급': { color: '#4ade80', className: 'grade-uncommon' },
        '일반': { color: '#f8fafc', className: 'grade-common' }
      };
      const UPPER_TYPE_OPTIONS = ['레시피', '장비'];
      const UPPER_EQUIP_SLOTS = ['모자', '목도리', '장갑', '신발'];
      const UPPER_TICKET_OPTIONS = ['룬 소환권', '전설 동료 픽업', '동료 소환권', '특수 룬 소환권'];
      const MEMBER_OPTIONS = [
        '냥코센세', 'nothanxxx', '따노스', '김재준', '동동휘',
        '범갱', '오그', '크로로로로롱', '아기5리', 'AU', '고양이가게'
      ];

      // 층별 옵션 반환 (1층 전용 규칙 / 2층 기본 규칙)
      function getUpperFloorConfig(floorName) {
        if (floorName === '1층') {
          return {
            tickets: ['룬 소환권', '전설 동료 픽업', '신화 동료 픽업', '동료 소환권', '특수 룬 소환권'],
            grades: ['전설', '영웅', '희귀', '고급', '일반'],
            types: ['상자', '장비'],
            equipSlots: ['반지', '목걸이'],
            hasBoxQty: true
          };
        }
        return {
          tickets: UPPER_TICKET_OPTIONS,
          grades: ['전설', '영웅', '희귀', '고급', '일반'],
          types: UPPER_TYPE_OPTIONS,
          equipSlots: UPPER_EQUIP_SLOTS,
          hasBoxQty: false
        };
      }

      // 탭별 기본 샘플 데이터
      const SAMPLE_DATA_BY_TAB = {
        boss: {
          floorName: '',
          bossName: '',
          rewardName: '보스 전리품 상자 (전설)',
          rewardQty: '1',
          removeWinner: false,
          participants: [
            { id: 's1', name: '치즈냥', damage: 4520000 },
            { id: 's2', name: '고등어킹', damage: 3180000 },
            { id: 's3', name: '까망이', damage: 2450000 },
            { id: 's4', name: '삼색이', damage: 1580000 },
            { id: 's5', name: '우유식빵', damage: 920000 },
            { id: 's6', name: '먼치킨대장', damage: 650000 }
          ]
        },
        upper: {
          floorName: '2층',
          bossName: '루이',
          rewardName: '룬 소환권',
          rewardQty: '1',
          removeWinner: false,
          participants: [
            { id: 'u1', name: '홍길동', damage: 3250000 },
            { id: 'u2', name: '달빛냥', damage: 2890000 },
            { id: 'u3', name: '번개발톱', damage: 2140000 },
            { id: 'u4', name: '별사탕', damage: 1620000 },
            { id: 'u5', name: '초코우유', damage: 980000 }
          ]
        }
      };

      function createDefaultTabState(tabId) {
        const sample = SAMPLE_DATA_BY_TAB[tabId];
        return {
          floorName: sample.floorName || '',
          bossName: sample.bossName || '',
          rewardName: sample.rewardName,
          rewardQty: sample.rewardQty,
          rewardGrade: sample.floorName === '1층' ? '희귀' : '전설',
          rewardType: sample.floorName === '1층' ? '상자' : '레시피',
          equipSlot: sample.floorName === '1층' ? '반지' : '모자',
          boxQty: '1',
          rewardList: [],
          activeRewardId: '',
          distributor: MEMBER_OPTIONS[0],
          removeWinner: false,
          muted: false,
          groupHistory: true,
          participants: [],
          history: []
        };
      }

      // 탭별 독립 상태
      let activeTab = 'boss';
      let tabStates = {
        boss: createDefaultTabState('boss'),
        upper: createDefaultTabState('upper')
      };

      // 현재 활성 탭의 상태 참조
      let state = tabStates[activeTab];

      // 룰렛 회전 상태
      let currentAngle = 0; // 라디안 (0 = 3시 기준, 12시는 -Math.PI/2)
      let isSpinning = false;
      let lastSliceIndex = -1;
      let audioCtx = null;
      let toastTimer = null;

      // DOM 참조
      const el = {
        tabBtnBoss: document.getElementById('tabBtnBoss'),
        tabBtnUpper: document.getElementById('tabBtnUpper'),
        settingsCardTitle: document.getElementById('settingsCardTitle'),
        bossRewardFields: document.getElementById('bossRewardFields'),
        upperRewardFields: document.getElementById('upperRewardFields'),
        rewardName: document.getElementById('rewardName'),
        upperFloorSelect: document.getElementById('upperFloorSelect'),
        upperBossSelect: document.getElementById('upperBossSelect'),
        upperTicketSelect: document.getElementById('upperTicketSelect'),
        upperTicketQty: document.getElementById('upperTicketQty'),
        btnAddUpperTicket: document.getElementById('btnAddUpperTicket'),
        upperSelectorGrid: document.getElementById('upperSelectorGrid'),
        upperGradeSelect: document.getElementById('upperGradeSelect'),
        upperTypeSelect: document.getElementById('upperTypeSelect'),
        upperEquipSlotField: document.getElementById('upperEquipSlotField'),
        upperEquipSlotSelect: document.getElementById('upperEquipSlotSelect'),
        upperBoxQtyField: document.getElementById('upperBoxQtyField'),
        upperBoxQtySelect: document.getElementById('upperBoxQtySelect'),
        btnAddUpperReward: document.getElementById('btnAddUpperReward'),
        upperRewardListCount: document.getElementById('upperRewardListCount'),
        upperRewardListChips: document.getElementById('upperRewardListChips'),
        rewardBannerTop: document.getElementById('rewardBannerTop'),
        rewardPreviewText: document.getElementById('rewardPreviewText'),
        removeWinner: document.getElementById('removeWinner'),
        distributorSelect: document.getElementById('distributorSelect'),
        participantSelect: document.getElementById('participantSelect'),
        participantList: document.getElementById('participantList'),
        statCount: document.getElementById('statCount'),
        statTotalDamage: document.getElementById('statTotalDamage'),
        wheelCanvas: document.getElementById('wheelCanvas'),
        wheelPointer: document.getElementById('wheelPointer'),
        btnSpin: document.getElementById('btnSpin'),
        spinStatus: document.getElementById('spinStatus'),
        btnToggleGroupHistory: document.getElementById('btnToggleGroupHistory'),
        historyBody: document.getElementById('historyBody'),
        btnMute: document.getElementById('btnMute'),
        toast: document.getElementById('toast')
      };

      const ctx = el.wheelCanvas.getContext('2d');

      // 현재 탭 기준 보상 표시 문자열 반환
      function getFormattedReward(targetTab = activeTab, targetState = state) {
        if (targetTab === 'upper') {
          const floor = String(targetState.floorName || '').trim();
          const boss = String(targetState.bossName || '').trim();
          const tag = [floor, boss].filter(Boolean).join(' ');
          const prefix = tag ? `[${tag}] ` : '';
          const list = Array.isArray(targetState.rewardList) ? targetState.rewardList : [];
          const activeItem = list.find(item => item.id === targetState.activeRewardId);
          if (!activeItem) return '';
          const qtyRaw = String(activeItem.qty ?? '').trim();
          const qty = qtyRaw || '1';
          return `${prefix}${activeItem.name} x ${qty}`;
        }
        const name = String(targetState.rewardName || '').trim();
        return name || '보스 보상';
      }

      /* ---------------------------------- 유틸 ---------------------------------- */

      function uid() {
        return 'p_' + Math.random().toString(36).slice(2, 9);
      }

      function escapeHtml(str) {
        return String(str ?? '')
          .replace(/&/g, '&amp;')
          .replace(/</g, '&lt;')
          .replace(/>/g, '&gt;')
          .replace(/"/g, '&quot;')
          .replace(/'/g, '&#39;');
      }

      // 숫자 파싱 (쉼표 및 한글 만/억/조, 영문 K/M/B 지원)
      function parseDamage(raw) {
        if (typeof raw === 'number') return Number.isFinite(raw) ? Math.max(0, raw) : 0;
        let s = String(raw ?? '').trim().replace(/,/g, '').replace(/\s+/g, '');
        if (!s) return 0;

        let mult = 1;
        const unitMatch = s.match(/([0-9.]+)(억|만|조|[kKmMbB])?$/);
        if (unitMatch) {
          const num = parseFloat(unitMatch[1]);
          const u = (unitMatch[2] || '').toLowerCase();
          if (u === '조') mult = 1e12;
          else if (u === '억') mult = 1e8;
          else if (u === '만') mult = 1e4;
          else if (u === 'k') mult = 1e3;
          else if (u === 'm') mult = 1e6;
          else if (u === 'b') mult = 1e9;
          return Number.isFinite(num) ? Math.max(0, Math.round(num * mult)) : 0;
        }

        const cleaned = s.replace(/[^0-9.]/g, '');
        const num = parseFloat(cleaned);
        return Number.isFinite(num) ? Math.max(0, Math.round(num)) : 0;
      }

      function fmt(num) {
        return Math.round(num || 0).toLocaleString('ko-KR');
      }

      function showToast(msg, type = 'ok') {
        const dotColor = type === 'err' ? '#fb7185' : '#34d399';
        el.toast.innerHTML = `<span style="width:8px;height:8px;border-radius:50%;background:${dotColor};"></span><span>${escapeHtml(msg)}</span>`;
        el.toast.classList.add('show');
        clearTimeout(toastTimer);
        toastTimer = setTimeout(() => el.toast.classList.remove('show'), 2400);
      }

      function copyText(text, successMsg) {
        if (navigator.clipboard && navigator.clipboard.writeText) {
          navigator.clipboard.writeText(text)
            .then(() => showToast(successMsg))
            .catch(() => fallbackCopy(text, successMsg));
        } else {
          fallbackCopy(text, successMsg);
        }
      }

      function fallbackCopy(text, successMsg) {
        const ta = document.createElement('textarea');
        ta.value = text;
        ta.style.position = 'fixed';
        ta.style.left = '-9999px';
        document.body.appendChild(ta);
        ta.focus();
        ta.select();
        try {
          document.execCommand('copy');
          showToast(successMsg);
        } catch {
          showToast('복사에 실패했습니다. 직접 선택해 복사해 주세요.', 'err');
        } finally {
          document.body.removeChild(ta);
        }
      }

      // Base64 UTF-8 안전 인코딩 / 디코딩
      function encodeShareCode(obj) {
        const bytes = new TextEncoder().encode(JSON.stringify(obj));
        let bin = '';
        bytes.forEach(b => (bin += String.fromCharCode(b)));
        return btoa(bin);
      }

      function decodeShareCode(code) {
        const bin = atob(code.trim());
        const bytes = new Uint8Array(bin.length);
        for (let i = 0; i < bin.length; i++) bytes[i] = bin.charCodeAt(i);
        return JSON.parse(new TextDecoder().decode(bytes));
      }

      /* ---------------------------------- 사운드 (Web Audio API) ---------------------------------- */

      function ensureAudio() {
        if (state.muted) return null;
        if (!audioCtx) {
          const AC = window.AudioContext || window.webkitAudioContext;
          if (AC) audioCtx = new AC();
        }
        if (audioCtx && audioCtx.state === 'suspended') {
          audioCtx.resume().catch(() => {});
        }
        return audioCtx;
      }

      function playTickSound(speedRatio = 0.5) {
        const ac = ensureAudio();
        if (!ac) return;
        try {
          const now = ac.currentTime;
          const osc = ac.createOscillator();
          const gain = ac.createGain();
          osc.type = 'triangle';
          osc.frequency.setValueAtTime(520 + speedRatio * 340, now);
          osc.frequency.exponentialRampToValueAtTime(180, now + 0.035);

          gain.gain.setValueAtTime(0.08, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.04);

          osc.connect(gain);
          gain.connect(ac.destination);
          osc.start(now);
          osc.stop(now + 0.042);
        } catch {}
      }

      function playWinFanfare() {
        const ac = ensureAudio();
        if (!ac) return;
        try {
          const notes = [523.25, 659.25, 783.99, 1046.5]; // C5 E5 G5 C6
          const base = ac.currentTime;
          notes.forEach((freq, i) => {
            const osc = ac.createOscillator();
            const gain = ac.createGain();
            osc.type = 'triangle';
            const start = base + i * 0.09;
            osc.frequency.setValueAtTime(freq, start);

            gain.gain.setValueAtTime(0.001, start);
            gain.gain.linearRampToValueAtTime(0.11, start + 0.02);
            gain.gain.exponentialRampToValueAtTime(0.001, start + 0.42);

            osc.connect(gain);
            gain.connect(ac.destination);
            osc.start(start);
            osc.stop(start + 0.45);
          });
        } catch {}
      }

      /* ---------------------------------- 저장 / 로드 ---------------------------------- */

      function saveState(tabId = activeTab) {
        try {
          localStorage.setItem(STORAGE_KEYS[tabId], JSON.stringify(tabStates[tabId]));
          localStorage.setItem(ACTIVE_TAB_KEY, activeTab);
        } catch {}
      }

      function loadTabState(tabId) {
        try {
          const raw = localStorage.getItem(STORAGE_KEYS[tabId]);
          if (!raw) return;
          const parsed = JSON.parse(raw);
          if (parsed && Array.isArray(parsed.participants)) {
            const fallback = SAMPLE_DATA_BY_TAB[tabId];
            let floorName = '';
            let bossName = '';
            if (tabId === 'upper') {
              floorName = UPPER_FLOOR_OPTIONS.includes(parsed.floorName)
                ? parsed.floorName
                : fallback.floorName;
              const bosses = UPPER_FLOOR_BOSSES[floorName] || UPPER_FLOOR_BOSSES['2층'];
              bossName = bosses.includes(parsed.bossName) ? parsed.bossName : bosses[0];
            }
            tabStates[tabId] = {
              floorName,
              bossName,
              rewardName: typeof parsed.rewardName === 'string' ? parsed.rewardName : fallback.rewardName,
              rewardQty: parsed.rewardQty !== undefined && parsed.rewardQty !== null
                ? String(parsed.rewardQty)
                : fallback.rewardQty,
              rewardGrade: UPPER_GRADE_META[parsed.rewardGrade] ? parsed.rewardGrade : '전설',
              rewardType: ['레시피', '상자', '장비'].includes(parsed.rewardType) ? parsed.rewardType : '레시피',
              equipSlot: ['모자', '목도리', '장갑', '신발', '반지', '목걸이'].includes(parsed.equipSlot) ? parsed.equipSlot : '모자',
              boxQty: ['1', '2', '3'].includes(String(parsed.boxQty)) ? String(parsed.boxQty) : '1',
              rewardList: Array.isArray(parsed.rewardList) ? parsed.rewardList : [],
              activeRewardId: typeof parsed.activeRewardId === 'string' ? parsed.activeRewardId : '',
              distributor: MEMBER_OPTIONS.includes(parsed.distributor) ? parsed.distributor : MEMBER_OPTIONS[0],
              removeWinner: Boolean(parsed.removeWinner),
              muted: Boolean(parsed.muted),
              groupHistory: parsed.groupHistory !== undefined ? Boolean(parsed.groupHistory) : true,
              participants: parsed.participants.map(p => ({
                id: p.id || uid(),
                name: String(p.name ?? ''),
                damage: parseDamage(p.damage)
              })),
              history: Array.isArray(parsed.history) ? parsed.history : []
            };
          }
        } catch {}
      }

      function loadState() {
        loadTabState('boss');
        loadTabState('upper');
        try {
          const savedTab = localStorage.getItem(ACTIVE_TAB_KEY);
          if (savedTab === 'boss' || savedTab === 'upper') {
            activeTab = savedTab;
          }
        } catch {}
        state = tabStates[activeTab];
      }

      function switchTab(tabId) {
        if (isSpinning) {
          showToast('룰렛이 회전 중일 때는 탭을 전환할 수 없습니다.', 'err');
          return;
        }
        if (tabId !== 'boss' && tabId !== 'upper') return;
        activeTab = tabId;
        state = tabStates[activeTab];
        currentAngle = 0;
        saveState(activeTab);
        renderAll();
        el.spinStatus.textContent = `[${TAB_META[activeTab].label}] 참여자의 딜량(지분율)에 정확히 비례해 당첨 확률이 적용됩니다.`;
      }

      /* ---------------------------------- 슬라이스 계산 ---------------------------------- */

      function getSlices() {
        const valid = state.participants
          .map((p, idx) => ({
            id: p.id,
            name: (p.name || '이름없음').trim(),
            damage: parseDamage(p.damage),
            color: SLICE_PALETTE[idx % SLICE_PALETTE.length]
          }))
          .filter(p => p.damage > 0);

        const totalDamage = valid.reduce((sum, p) => sum + p.damage, 0);
        if (totalDamage <= 0) return { slices: [], totalDamage: 0 };

        let cursor = 0;
        const slices = valid.map(p => {
          const share = p.damage / totalDamage;
          const arc = share * Math.PI * 2;
          const slice = {
            ...p,
            share,
            sharePct: share * 100,
            startAngle: cursor,
            endAngle: cursor + arc
          };
          cursor += arc;
          return slice;
        });

        return { slices, totalDamage };
      }

      // 12시 포인터(-Math.PI / 2) 아래에 위치한 슬라이스 인덱스 계산
      function getSliceIndexAtPointer(rotationAngle, slices) {
        if (!slices.length) return -1;
        const TWO_PI = Math.PI * 2;
        const pointerAngle = -Math.PI / 2;
        let rel = (pointerAngle - rotationAngle) % TWO_PI;
        if (rel < 0) rel += TWO_PI;

        for (let i = 0; i < slices.length; i++) {
          if (rel >= slices[i].startAngle && rel < slices[i].endAngle) {
            return i;
          }
        }
        return slices.length - 1;
      }

      /* ---------------------------------- 캔버스 룰렛 그리기 ---------------------------------- */

      function resizeCanvas() {
        const stage = el.wheelCanvas.parentElement;
        const size = Math.max(240, Math.min(stage.clientWidth, 470));
        const dpr = Math.min(window.devicePixelRatio || 1, 2);
        el.wheelCanvas.width = size * dpr;
        el.wheelCanvas.height = size * dpr;
        ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
        drawWheel(size);
      }

      function drawWheel(sizeOverride) {
        const size = sizeOverride || el.wheelCanvas.getBoundingClientRect().width || 420;
        const cx = size / 2;
        const cy = size / 2;
        const outerR = size / 2 - 12;
        const { slices } = getSlices();

        ctx.clearRect(0, 0, size, size);

        // 외곽 베젤
        ctx.save();
        ctx.beginPath();
        ctx.arc(cx, cy, outerR + 8, 0, Math.PI * 2);
        const rimGrad = ctx.createLinearGradient(0, 0, size, size);
        rimGrad.addColorStop(0, '#475569');
        rimGrad.addColorStop(0.5, '#1e293b');
        rimGrad.addColorStop(1, '#334155');
        ctx.fillStyle = rimGrad;
        ctx.fill();
        ctx.lineWidth = 2;
        ctx.strokeStyle = 'rgba(251, 191, 36, 0.45)';
        ctx.stroke();
        ctx.restore();

        if (slices.length === 0) {
          ctx.save();
          ctx.beginPath();
          ctx.arc(cx, cy, outerR, 0, Math.PI * 2);
          ctx.fillStyle = '#0f172a';
          ctx.fill();
          ctx.fillStyle = '#64748b';
          ctx.font = '600 14px Pretendard, sans-serif';
          ctx.textAlign = 'center';
          ctx.textBaseline = 'middle';
          ctx.fillText('딜량이 입력된 참여자를 추가해 주세요', cx, cy + 52);
          ctx.restore();
          return;
        }

        // 룰렛 조각 렌더링
        ctx.save();
        ctx.translate(cx, cy);
        ctx.rotate(currentAngle);

        slices.forEach((s) => {
          // 부채꼴
          ctx.beginPath();
          ctx.moveTo(0, 0);
          ctx.arc(0, 0, outerR, s.startAngle, s.endAngle);
          ctx.closePath();
          ctx.fillStyle = s.color;
          ctx.fill();

          // 조각 경계선
          ctx.lineWidth = slices.length > 24 ? 1 : 2;
          ctx.strokeStyle = 'rgba(7, 11, 20, 0.72)';
          ctx.stroke();

          // 안쪽 은은한 음영 그라데이션
          const arcSpan = s.endAngle - s.startAngle;
          if (arcSpan > 0.085) {
            const midAngle = (s.startAngle + s.endAngle) / 2;
            ctx.save();
            ctx.rotate(midAngle);
            ctx.textAlign = 'right';
            ctx.textBaseline = 'middle';

            // 닉네임 길이 자르기
            const maxChars = arcSpan > 0.45 ? 10 : 7;
            const label = s.name.length > maxChars ? s.name.slice(0, maxChars - 1) + '…' : s.name;
            const fontSize = Math.max(10, Math.min(15, outerR * 0.072, arcSpan * 28));

            ctx.font = `800 ${fontSize}px Pretendard, sans-serif`;
            ctx.shadowColor = 'rgba(0, 0, 0, 0.75)';
            ctx.shadowBlur = 4;
            ctx.fillStyle = '#ffffff';

            const showPct = arcSpan >= 0.22;
            ctx.fillText(label, outerR - 16, showPct ? -fontSize * 0.48 : 0);

            if (showPct) {
              ctx.font = `700 ${Math.max(9.5, fontSize - 2.5)}px Pretendard, sans-serif`;
              ctx.fillStyle = 'rgba(255, 255, 255, 0.9)';
              ctx.fillText(`${s.sharePct.toFixed(1)}%`, outerR - 16, fontSize * 0.58);
            }
            ctx.restore();
          }
        });

        // 중앙 안쪽 링
        ctx.beginPath();
        ctx.arc(0, 0, 32, 0, Math.PI * 2);
        ctx.fillStyle = 'rgba(7, 11, 20, 0.55)';
        ctx.fill();

        ctx.restore();

        // 외곽 고정 장식 못(핀)
        const pinCount = Math.min(24, Math.max(12, slices.length * 2));
        for (let i = 0; i < pinCount; i++) {
          const a = (i / pinCount) * Math.PI * 2;
          const px = cx + Math.cos(a) * (outerR + 4);
          const py = cy + Math.sin(a) * (outerR + 4);
          ctx.beginPath();
          ctx.arc(px, py, 2.4, 0, Math.PI * 2);
          ctx.fillStyle = i % 2 === 0 ? '#fcd34d' : '#94a3b8';
          ctx.fill();
        }
      }

      /* ---------------------------------- 룰렛 회전 애니메이션 ---------------------------------- */

      function spinWheel() {
        if (isSpinning) return;
        const { slices } = getSlices();
        if (slices.length < 1) {
          showToast('딜량이 0보다 큰 참여자를 1명 이상 추가해 주세요.', 'err');
          return;
        }
        if (activeTab === 'upper') {
          const list = Array.isArray(state.rewardList) ? state.rewardList : [];
          if (list.length === 0) {
            showToast('보상 목록에 보상을 1개 이상 추가한 뒤 룰렛을 돌려주세요.', 'err');
            return;
          }
          const activeItem = list.find(item => item.id === state.activeRewardId);
          if (!activeItem) {
            showToast('보상 목록에서 룰렛으로 돌릴 보상을 선택해 주세요.', 'err');
            return;
          }
        }

        ensureAudio();
        isSpinning = true;
        updateControlsDisabled();

        const startAngle = currentAngle;
        const extraTurns = 6 + Math.floor(Math.random() * 4); // 6~9바퀴
        const randomOffset = Math.random() * Math.PI * 2;
        const targetAngle = startAngle + extraTurns * Math.PI * 2 + randomOffset;
        const duration = 4500 + Math.random() * 900; // 4.5~5.4초
        const startTime = performance.now();

        lastSliceIndex = getSliceIndexAtPointer(startAngle, slices);
        el.spinStatus.textContent = '두근두근... 지분 비례 룰렛이 돌아가는 중입니다!';

        // easeOutQuart 기반 부드러운 감속
        function easeOutQuart(t) {
          return 1 - Math.pow(1 - t, 4);
        }

        function frame(now) {
          const elapsed = now - startTime;
          const progress = Math.min(1, elapsed / duration);
          const eased = easeOutQuart(progress);
          currentAngle = startAngle + (targetAngle - startAngle) * eased;

          drawWheel();

          const currentSlice = getSliceIndexAtPointer(currentAngle, slices);
          if (currentSlice !== lastSliceIndex) {
            lastSliceIndex = currentSlice;
            playTickSound(1 - progress);
            // 포인터 튕김 효과
            el.wheelPointer.classList.remove('tick');
            void el.wheelPointer.offsetWidth;
            el.wheelPointer.classList.add('tick');
            setTimeout(() => el.wheelPointer.classList.remove('tick'), 65);
          }

          if (progress < 1) {
            requestAnimationFrame(frame);
          } else {
            currentAngle = targetAngle % (Math.PI * 2);
            drawWheel();
            isSpinning = false;
            const winIdx = getSliceIndexAtPointer(currentAngle, slices);
            const winner = slices[winIdx];
            handleWinner(winner);
          }
        }

        requestAnimationFrame(frame);
      }

      function handleWinner(winner) {
        if (!winner) {
          updateControlsDisabled();
          return;
        }

        playWinFanfare();

        const rewardNameTrimmed = String(state.rewardName || '').trim();
        const rewardQtyTrimmed = String(state.rewardQty ?? '').trim() || '1';
        const formattedReward = getFormattedReward(activeTab, state);
        const bossTag = activeTab === 'upper'
          ? [state.floorName, state.bossName].filter(Boolean).join(' ')
          : '';
        const nowStr = new Date().toLocaleTimeString('ko-KR', {
          hour: '2-digit',
          minute: '2-digit',
          second: '2-digit'
        });

        // 기록 추가
        const record = {
          round: state.history.length + 1,
          winnerId: winner.id,
          name: winner.name,
          damage: winner.damage,
          sharePct: winner.sharePct,
          reward: formattedReward,
          rewardName: rewardNameTrimmed,
          rewardQty: activeTab === 'upper' ? rewardQtyTrimmed : '',
          bossTag,
          distributor: state.distributor || MEMBER_OPTIONS[0],
          time: nowStr
        };
        state.history.unshift(record);

        // 당첨자 제외 옵션 처리
        let removedMsg = '';
        if (state.removeWinner) {
          state.participants = state.participants.filter(p => p.id !== winner.id);
          removedMsg = '※ 옵션에 따라 당첨자를 룰렛에서 제외했습니다.';
        }

        // 격전지 상층: 추첨 완료된 보상은 보상 목록에서 제외하고 다음 보상으로 자동 전환
        if (activeTab === 'upper' && Array.isArray(state.rewardList) && state.activeRewardId) {
          const prevIdx = state.rewardList.findIndex(item => item.id === state.activeRewardId);
          state.rewardList = state.rewardList.filter(item => item.id !== state.activeRewardId);
          if (state.rewardList.length > 0) {
            const nextIdx = prevIdx >= 0 ? Math.min(prevIdx, state.rewardList.length - 1) : 0;
            const nextItem = state.rewardList[nextIdx];
            state.activeRewardId = nextItem.id;
            state.rewardName = nextItem.name;
            state.rewardQty = nextItem.qty || '1';
          } else {
            state.activeRewardId = '';
          }
        }

        saveState();
        renderAll();

        // 하단 상태 배너 메시지
        const hasUpperReward = activeTab === 'upper' && Boolean(formattedReward);
        const rewardSuffix = activeTab === 'upper'
          ? (hasUpperReward ? ` — 보상: ${formattedReward}` : '')
          : (formattedReward ? ` — 보상: ${formattedReward}` : '');
        el.spinStatus.textContent = `🎉 당첨: ${winner.name} (${winner.sharePct.toFixed(1)}%)${rewardSuffix}`;

        // 당첨 모달 표시
        const winnerRewardTag = document.getElementById('winnerRewardTag');
        if (formattedReward) {
          winnerRewardTag.classList.remove('hidden');
          winnerRewardTag.textContent = `🎁 ${formattedReward}`;
        } else {
          winnerRewardTag.classList.add('hidden');
          winnerRewardTag.textContent = '';
        }
        document.getElementById('winnerNameDisplay').textContent = winner.name;
        document.getElementById('winnerShareDisplay').textContent = `${winner.sharePct.toFixed(2)}%`;
        document.getElementById('winnerDamageDisplay').textContent = fmt(winner.damage);
        document.getElementById('winnerNote').textContent = removedMsg;
        openModal('winnerModal');
      }

      /* ---------------------------------- 렌더링 ---------------------------------- */

      function updateControlsDisabled() {
        const { slices } = getSlices();
        el.btnSpin.disabled = isSpinning || slices.length === 0;
        el.btnSpin.textContent = isSpinning ? '회전 중...' : '룰렛 돌리기 (SPIN)';
      }

      function renderParticipants() {
        const { totalDamage } = getSlices();
        const activeCount = state.participants.filter(p => parseDamage(p.damage) > 0).length;
        el.statCount.textContent = `${activeCount}명 / 총 ${state.participants.length}명`;
        el.statTotalDamage.textContent = fmt(totalDamage);

        if (state.participants.length === 0) {
          el.participantList.innerHTML = `
            <div class="empty-state">
              아직 참여자가 없습니다.<br/>
              <strong>+ 추가</strong> 또는 <strong>📋 일괄 붙여넣기</strong>로 등록해 주세요.
            </div>`;
          return;
        }

        el.participantList.innerHTML = state.participants.map((p, idx) => {
          const dmg = parseDamage(p.damage);
          const pct = totalDamage > 0 && dmg > 0 ? (dmg / totalDamage) * 100 : 0;
          const color = SLICE_PALETTE[idx % SLICE_PALETTE.length];
          return `
            <div class="participant-row" data-id="${escapeHtml(p.id)}" data-idx="${idx}">
              <span class="color-swatch" style="background:${color};"></span>
              <input class="row-input" type="text" data-field="name" value="${escapeHtml(p.name)}" placeholder="닉네임" />
              <input class="row-input row-input-dmg" type="text" inputmode="numeric" data-field="damage" value="${fmt(dmg)}" />
              <span class="row-share">${pct.toFixed(1)}%</span>
              <button class="btn btn-rose-ghost" type="button" data-action="remove" title="삭제">✕</button>
            </div>`;
        }).join('');
      }

      function getHistoryBossKey(h) {
        if (h && h.bossTag) return String(h.bossTag).trim();
        const match = String(h?.reward || '').match(/^\[([^\]]+)\]/);
        return match ? match[1].trim() : '';
      }

      function getHistoryTimeSlotKey(timeStr) {
        const s = String(timeStr || '').trim();
        if (!s) return '';
        const periodMatch = s.match(/^(오전|오후)\s*(\d{1,2}):(\d{2})/);
        if (periodMatch) {
          return `${periodMatch[1]} ${periodMatch[2].padStart(2, '0')}시`;
        }
        const hmsMatch = s.match(/^(\d{1,2}):(\d{2})/);
        if (hmsMatch) {
          const hour = parseInt(hmsMatch[1], 10);
          const period = hour < 12 ? '오전' : '오후';
          const h12 = String(hour % 12 === 0 ? 12 : hour % 12).padStart(2, '0');
          return `${period} ${h12}시`;
        }
        return s;
      }

      function renderHistory() {
        if (el.btnToggleGroupHistory) {
          el.btnToggleGroupHistory.textContent = '📦 묶어보기 ON';
          el.btnToggleGroupHistory.className = 'btn btn-indigo';
        }

        if (state.history.length === 0) {
          el.historyBody.innerHTML = `
            <tr>
              <td colspan="6" style="text-align:center; padding:24px; color:#64748b; font-size:12px;">
                아직 추첨 기록이 없습니다.
              </td>
            </tr>`;
          return;
        }

        const groupedMap = new Map();
        state.history.forEach(h => {
          const nameKey = h.name || '이름없음';
          const bossKey = getHistoryBossKey(h);
          const timeSlotKey = getHistoryTimeSlotKey(h.time);
          const key = `${nameKey}||${bossKey}||${timeSlotKey}`;
          if (!groupedMap.has(key)) {
            groupedMap.set(key, {
              name: nameKey,
              bossKey,
              timeSlotKey,
              rounds: [],
              rewards: [],
              distributors: new Set(),
              sharePct: Number(h.sharePct) || 0,
              lastTime: h.time || ''
            });
          }
          const g = groupedMap.get(key);
          g.rounds.push(`#${h.round}`);
          if (h.reward) g.rewards.push(h.reward);
          g.distributors.add(h.distributor || state.distributor || '-');
        });

        el.historyBody.innerHTML = Array.from(groupedMap.values()).map(g => {
          const roundText = `${g.rounds.length}건`;
          const rewardHtml = g.rewards.length > 0
            ? g.rewards.map(r => `<div style="margin-bottom:2px;">• ${escapeHtml(r)}</div>`).join('')
            : '-';
          const distText = Array.from(g.distributors).join(', ');
          const timeLabel = g.timeSlotKey ? `${g.timeSlotKey} (${g.lastTime})` : g.lastTime;
          return `
            <tr>
              <td><span class="round-badge" title="${escapeHtml(g.rounds.join(', '))}">${escapeHtml(roundText)}</span></td>
              <td style="font-weight:700; color:#fff;">${escapeHtml(g.name)}</td>
              <td style="color:#fcd34d; font-size:12px; line-height:1.45;">${rewardHtml}</td>
              <td style="color:#cbd5e1; font-size:12px;">${escapeHtml(distText)}</td>
              <td style="text-align:right; color:#a5b4fc; font-weight:700; font-variant-numeric:tabular-nums;">${g.sharePct.toFixed(1)}%</td>
              <td style="text-align:right; color:#94a3b8; font-size:11px; font-variant-numeric:tabular-nums;">${escapeHtml(timeLabel)}</td>
            </tr>`;
        }).join('');
      }

      function renderUpperBossOptions(floorName, selectedBoss) {
        const bosses = UPPER_FLOOR_BOSSES[floorName] || UPPER_FLOOR_BOSSES['2층'];
        el.upperBossSelect.innerHTML = bosses
          .map(b => `<option value="${escapeHtml(b)}">${escapeHtml(b)}</option>`)
          .join('');
        el.upperBossSelect.value = bosses.includes(selectedBoss) ? selectedBoss : bosses[0];
        return el.upperBossSelect.value;
      }

      function renderUpperFloorDynamicOptions(floorName) {
        const cfg = getUpperFloorConfig(floorName);

        // 소환권 선택 옵션 갱신
        el.upperTicketSelect.innerHTML = cfg.tickets
          .map(t => `<option value="${escapeHtml(t)}">${escapeHtml(t)}</option>`)
          .join('');
        if (!cfg.tickets.includes(state.rewardName)) {
          state.rewardName = cfg.tickets[0];
        }
        el.upperTicketSelect.value = state.rewardName;

        // 등급 선택 옵션 갱신
        el.upperGradeSelect.innerHTML = cfg.grades
          .map(g => `<option value="${escapeHtml(g)}" style="color:${UPPER_GRADE_META[g].color};">${escapeHtml(g)}</option>`)
          .join('');
        if (!cfg.grades.includes(state.rewardGrade)) {
          state.rewardGrade = cfg.grades[0];
        }
        el.upperGradeSelect.value = state.rewardGrade;
        applyGradeSelectColor();

        // 분류 선택 옵션 갱신
        el.upperTypeSelect.innerHTML = cfg.types
          .map(t => `<option value="${escapeHtml(t)}">${escapeHtml(t)}</option>`)
          .join('');
        if (!cfg.types.includes(state.rewardType)) {
          state.rewardType = cfg.types[0];
        }
        el.upperTypeSelect.value = state.rewardType;

        // 장비 부위 옵션 갱신
        el.upperEquipSlotSelect.innerHTML = cfg.equipSlots
          .map(s => `<option value="${escapeHtml(s)}">${escapeHtml(s)}</option>`)
          .join('');
        if (!cfg.equipSlots.includes(state.equipSlot)) {
          state.equipSlot = cfg.equipSlots[0];
        }
        el.upperEquipSlotSelect.value = state.equipSlot;

        // 장비 부위 / 상자 개수 칸 표시 여부
        const showSlot = state.rewardType === '장비';
        const showBoxQty = cfg.hasBoxQty && state.rewardType === '상자';
        el.upperEquipSlotField.classList.toggle('hidden', !showSlot);
        el.upperBoxQtyField.classList.toggle('hidden', !showBoxQty);
        el.upperSelectorGrid.classList.toggle('has-slot', showSlot || showBoxQty);
        el.upperBoxQtySelect.value = ['1', '2', '3'].includes(String(state.boxQty)) ? String(state.boxQty) : '1';
      }

      function renderUpperRewardList() {
        const list = Array.isArray(state.rewardList) ? state.rewardList : [];
        el.upperRewardListCount.textContent = `${list.length}개`;
        if (list.length === 0) {
          el.upperRewardListChips.innerHTML = '<span style="font-size:11px; color:#64748b;">레시피 또는 장비를 선택해 보상 목록에 추가하세요.</span>';
          return;
        }
        el.upperRewardListChips.innerHTML = list.map(item => {
          const meta = UPPER_GRADE_META[item.grade] || UPPER_GRADE_META['일반'];
          const isActive = state.activeRewardId === item.id;
          const label = item.grade
            ? (item.type === '장비' && item.slot
              ? `${item.grade} ${item.slot}`
              : `${item.grade} ${item.type}`)
            : (item.name || item.type);
          const qtyText = item.qty ? ` x${item.qty}` : '';
          return `
            <span class="reward-chip ${isActive ? 'active' : ''}" data-reward-id="${escapeHtml(item.id)}" style="color:${item.grade ? meta.color : '#e2e8f0'};">
              <span>${escapeHtml(label)}${escapeHtml(qtyText)}</span>
              <span class="reward-chip-del" data-del-reward="${escapeHtml(item.id)}" title="삭제">✕</span>
            </span>`;
        }).join('');
      }

      function applyGradeSelectColor() {
        const grade = state.rewardGrade || '전설';
        const meta = UPPER_GRADE_META[grade] || UPPER_GRADE_META['일반'];
        el.upperGradeSelect.className = `input grade-select ${meta.className}`;
        el.upperGradeSelect.style.color = meta.color;
      }

      function renderHeaderAndSettings() {
        const isUpper = activeTab === 'upper';

        // 탭 버튼 활성 표시
        el.tabBtnBoss.className = isUpper ? 'tab-btn' : 'tab-btn active';
        el.tabBtnUpper.className = isUpper ? 'tab-btn active-upper' : 'tab-btn';

        // 카드 제목 및 보상 입력 필드 토글
        el.settingsCardTitle.textContent = TAB_META[activeTab].title;
        el.bossRewardFields.classList.toggle('hidden', isUpper);
        el.upperRewardFields.classList.toggle('hidden', !isUpper);

        if (isUpper) {
          const validFloor = UPPER_FLOOR_OPTIONS.includes(state.floorName)
            ? state.floorName
            : SAMPLE_DATA_BY_TAB.upper.floorName;
          state.floorName = validFloor;
          el.upperFloorSelect.value = validFloor;
          state.bossName = renderUpperBossOptions(validFloor, state.bossName);
          renderUpperFloorDynamicOptions(validFloor);
          el.upperTicketQty.value = state.rewardQty;

          renderUpperRewardList();
        } else {
          el.rewardName.value = state.rewardName;
        }

        const formattedReward = getFormattedReward(activeTab, state);
        if (formattedReward) {
          el.rewardBannerTop.classList.remove('hidden');
          el.rewardPreviewText.textContent = formattedReward;
        } else {
          el.rewardBannerTop.classList.add('hidden');
          el.rewardPreviewText.textContent = '';
        }

        el.removeWinner.checked = state.removeWinner;
        el.btnMute.textContent = state.muted ? '🔇 효과음 꺼짐' : '🔊 효과음 켜짐';

        // 분배자 및 참여자 선택 드롭다운 갱신
        const memberHtml = MEMBER_OPTIONS
          .map(name => `<option value="${escapeHtml(name)}">${escapeHtml(name)}</option>`)
          .join('');
        if (el.distributorSelect.innerHTML !== memberHtml) {
          el.distributorSelect.innerHTML = memberHtml;
        }
        if (el.participantSelect.innerHTML !== memberHtml) {
          el.participantSelect.innerHTML = memberHtml;
        }
        state.distributor = MEMBER_OPTIONS.includes(state.distributor) ? state.distributor : MEMBER_OPTIONS[0];
        el.distributorSelect.value = state.distributor;
      }

      function renderAll() {
        renderHeaderAndSettings();
        renderParticipants();
        renderHistory();
        drawWheel();
        updateControlsDisabled();
      }

      /* ---------------------------------- 모달 제어 ---------------------------------- */

      function openModal(id) {
        const modal = document.getElementById(id);
        if (modal) modal.classList.add('open');
      }

      function closeModal(id) {
        const modal = document.getElementById(id);
        if (modal) modal.classList.remove('open');
      }

      /* ---------------------------------- 이벤트 바인딩 ---------------------------------- */

      function bindEvents() {
        window.addEventListener('resize', resizeCanvas);

        // 모달 닫기 버튼 및 배경 클릭
        document.querySelectorAll('[data-close]').forEach(btn => {
          btn.addEventListener('click', () => closeModal(btn.getAttribute('data-close')));
        });
        document.querySelectorAll('.modal-backdrop').forEach(backdrop => {
          backdrop.addEventListener('click', (e) => {
            if (e.target === backdrop) backdrop.classList.remove('open');
          });
        });

        // 탭 전환
        el.tabBtnBoss.addEventListener('click', () => switchTab('boss'));
        el.tabBtnUpper.addEventListener('click', () => switchTab('upper'));

        // 격전지 상층 층 선택
        el.upperFloorSelect.addEventListener('change', (e) => {
          const newFloor = e.target.value;
          state.floorName = UPPER_FLOOR_OPTIONS.includes(newFloor) ? newFloor : '2층';
          state.bossName = renderUpperBossOptions(state.floorName, '');
          renderUpperFloorDynamicOptions(state.floorName);
          const formatted = getFormattedReward('upper', state);
          el.rewardBannerTop.classList.toggle('hidden', !formatted);
          el.rewardPreviewText.textContent = formatted;
          saveState();
        });

        // 격전지 상층 보스 선택
        el.upperBossSelect.addEventListener('change', (e) => {
          state.bossName = e.target.value;
          const formatted = getFormattedReward('upper', state);
          el.rewardBannerTop.classList.toggle('hidden', !formatted);
          el.rewardPreviewText.textContent = formatted;
          saveState();
        });

        // 격전지 상층 소환권 선택
        el.upperTicketSelect.addEventListener('change', (e) => {
          const cfg = getUpperFloorConfig(state.floorName);
          state.rewardName = cfg.tickets.includes(e.target.value) ? e.target.value : cfg.tickets[0];
          saveState();
        });

        // 격전지 상층 소환권 개수 입력
        el.upperTicketQty.addEventListener('input', (e) => {
          state.rewardQty = e.target.value;
          saveState();
        });

        // 격전지 상층 소환권 참여자 인원 수 균등 배분
        el.btnAddUpperTicket.addEventListener('click', () => {
          const cfg = getUpperFloorConfig(state.floorName);
          const ticketName = cfg.tickets.includes(el.upperTicketSelect.value)
            ? el.upperTicketSelect.value
            : cfg.tickets[0];
          const totalQty = parseInt(String(el.upperTicketQty.value ?? '').trim(), 10);
          if (!Number.isFinite(totalQty) || totalQty <= 0) {
            showToast('배분할 소환권 개수를 1 이상의 숫자로 입력해 주세요.', 'err');
            return;
          }
          const members = state.participants.filter(p => String(p.name || '').trim() !== '' || parseDamage(p.damage) > 0);
          const count = members.length;
          if (count === 0) {
            showToast('소환권을 배분할 참여자를 1명 이상 추가해 주세요.', 'err');
            return;
          }

          const each = Math.floor(totalQty / count);
          const remainder = totalQty % count;
          const floor = String(state.floorName || '').trim();
          const boss = String(state.bossName || '').trim();
          const tag = [floor, boss].filter(Boolean).join(' ');
          const prefix = tag ? `[${tag}] ` : '';
          const summary = remainder > 0
            ? `${prefix}${ticketName} 총 ${totalQty}개 → 1인당 ${each}개 (나머지 ${remainder}개)`
            : `${prefix}${ticketName} 총 ${totalQty}개 → 1인당 ${each}개`;

          const nowStr = new Date().toLocaleTimeString('ko-KR', {
            hour: '2-digit',
            minute: '2-digit',
            second: '2-digit'
          });
          const bossTag = [state.floorName, state.bossName].filter(Boolean).join(' ');

          state.history.unshift({
            round: state.history.length + 1,
            winnerId: '',
            name: `전원 균등 배분 (${count}명)`,
            damage: 0,
            sharePct: 100 / count,
            reward: summary,
            rewardName: ticketName,
            rewardQty: String(totalQty),
            bossTag,
            distributor: state.distributor || MEMBER_OPTIONS[0],
            time: nowStr
          });

          saveState();
          renderHistory();
          el.spinStatus.textContent = `⚖️ ${summary}`;
          showToast(`${ticketName} ${totalQty}개를 ${count}명에게 균등 배분했습니다.`);
        });

        // 격전지 상층 등급 선택
        el.upperGradeSelect.addEventListener('change', (e) => {
          const cfg = getUpperFloorConfig(state.floorName);
          state.rewardGrade = cfg.grades.includes(e.target.value) ? e.target.value : cfg.grades[0];
          applyGradeSelectColor();
          saveState();
        });

        // 격전지 상층 분류(레시피/상자/장비) 선택
        el.upperTypeSelect.addEventListener('change', (e) => {
          const cfg = getUpperFloorConfig(state.floorName);
          state.rewardType = cfg.types.includes(e.target.value) ? e.target.value : cfg.types[0];
          const showSlot = state.rewardType === '장비';
          const showBoxQty = cfg.hasBoxQty && state.rewardType === '상자';
          el.upperEquipSlotField.classList.toggle('hidden', !showSlot);
          el.upperBoxQtyField.classList.toggle('hidden', !showBoxQty);
          el.upperSelectorGrid.classList.toggle('has-slot', showSlot || showBoxQty);
          saveState();
        });

        // 격전지 상층 장비 부위 선택
        el.upperEquipSlotSelect.addEventListener('change', (e) => {
          const cfg = getUpperFloorConfig(state.floorName);
          state.equipSlot = cfg.equipSlots.includes(e.target.value) ? e.target.value : cfg.equipSlots[0];
          saveState();
        });

        // 격전지 상층 상자 개수 선택 (1~3)
        el.upperBoxQtySelect.addEventListener('change', (e) => {
          state.boxQty = ['1', '2', '3'].includes(e.target.value) ? e.target.value : '1';
          saveState();
        });

        // 격전지 상층 보상 목록에 추가 (상자는 선택 개수, 그 외는 1개 고정)
        el.btnAddUpperReward.addEventListener('click', () => {
          if (!Array.isArray(state.rewardList)) state.rewardList = [];
          const cfg = getUpperFloorConfig(state.floorName);
          const grade = cfg.grades.includes(state.rewardGrade) ? state.rewardGrade : cfg.grades[0];
          const type = cfg.types.includes(state.rewardType) ? state.rewardType : cfg.types[0];
          const slot = type === '장비'
            ? (cfg.equipSlots.includes(state.equipSlot) ? state.equipSlot : cfg.equipSlots[0])
            : '';
          const qty = (type === '상자' && cfg.hasBoxQty) ? (['1', '2', '3'].includes(String(state.boxQty)) ? String(state.boxQty) : '1') : '1';
          const itemLabel = type === '장비' ? `${grade} ${slot}` : `${grade} ${type}`;
          const newItem = {
            id: uid(),
            grade,
            type,
            slot,
            qty,
            name: itemLabel
          };
          state.rewardList.push(newItem);
          state.activeRewardId = newItem.id;
          state.rewardName = itemLabel;
          state.rewardQty = qty;
          saveState();
          renderHeaderAndSettings();
          showToast(`[${itemLabel} x ${qty}] 보상 목록에 추가했습니다.`);
        });

        // 격전지 상층 보상 목록 칩 클릭 (선택 / 삭제)
        el.upperRewardListChips.addEventListener('click', (e) => {
          const delBtn = e.target.closest('[data-del-reward]');
          if (delBtn) {
            e.stopPropagation();
            const delId = delBtn.getAttribute('data-del-reward');
            state.rewardList = (state.rewardList || []).filter(item => item.id !== delId);
            if (state.activeRewardId === delId) {
              state.activeRewardId = '';
            }
            saveState();
            renderUpperRewardList();
            return;
          }
          const chip = e.target.closest('[data-reward-id]');
          if (!chip) return;
          const id = chip.getAttribute('data-reward-id');
          const found = (state.rewardList || []).find(item => item.id === id);
          if (!found) return;
          state.activeRewardId = found.id;
          state.rewardName = found.name;
          state.rewardQty = found.qty || '1';
          saveState();
          renderHeaderAndSettings();
        });

        // 당첨자 제외 옵션
        el.removeWinner.addEventListener('change', (e) => {
          state.removeWinner = e.target.checked;
          saveState();
        });

        // 효과음 토글
        el.btnMute.addEventListener('click', () => {
          state.muted = !state.muted;
          saveState();
          renderHeaderAndSettings();
          showToast(state.muted ? '효과음이 꺼졌습니다.' : '효과음이 켜졌습니다.');
        });

        // 샘플 불러오기
        document.getElementById('btnLoadSample').addEventListener('click', () => {
          if (isSpinning) return;
          const sample = SAMPLE_DATA_BY_TAB[activeTab];
          if (activeTab === 'upper') {
            state.floorName = sample.floorName;
            state.bossName = sample.bossName;
          }
          state.rewardName = sample.rewardName;
          state.rewardQty = sample.rewardQty;
          state.removeWinner = sample.removeWinner;
          state.participants = sample.participants.map(p => ({ ...p, id: uid() }));
          saveState();
          renderAll();
          showToast(`[${TAB_META[activeTab].label}] 샘플 데이터를 불러왔습니다.`);
        });

        // 참여자 선택 추가
        document.getElementById('btnAddRow').addEventListener('click', () => {
          const selectedName = el.participantSelect.value || MEMBER_OPTIONS[0];
          state.participants.push({ id: uid(), name: selectedName, damage: 100000 });
          saveState();
          renderAll();
          el.participantList.scrollTop = el.participantList.scrollHeight;
          showToast(`${selectedName}님을 참여자 목록에 추가했습니다.`);
        });

        // 분배자 선택
        el.distributorSelect.addEventListener('change', (e) => {
          state.distributor = MEMBER_OPTIONS.includes(e.target.value) ? e.target.value : MEMBER_OPTIONS[0];
          saveState();
          showToast(`분배자: ${state.distributor}`);
        });

        // 딜량 순 정렬
        document.getElementById('btnSortDamage').addEventListener('click', () => {
          if (isSpinning) return;
          state.participants.sort((a, b) => parseDamage(b.damage) - parseDamage(a.damage));
          saveState();
          renderAll();
          showToast('딜량 높은 순으로 정렬했습니다.');
        });

        // 참여자 전체 비우기
        document.getElementById('btnClearParticipants').addEventListener('click', () => {
          if (isSpinning) return;
          state.participants = [];
          saveState();
          renderAll();
          showToast('참여자 목록을 비웠습니다.');
        });

        // 참여자 목록 위임 이벤트
        el.participantList.addEventListener('input', (e) => {
          const row = e.target.closest('.participant-row');
          if (!row) return;
          const id = row.getAttribute('data-id');
          const item = state.participants.find(p => p.id === id);
          if (!item) return;

          const field = e.target.getAttribute('data-field');
          if (field === 'name') {
            item.name = e.target.value;
          } else if (field === 'damage') {
            item.damage = parseDamage(e.target.value);
          }

          saveState();
          // 포커스 유지를 위해 지분율 텍스트와 캔버스만 즉시 갱신
          const { totalDamage } = getSlices();
          const activeCount = state.participants.filter(p => parseDamage(p.damage) > 0).length;
          el.statCount.textContent = `${activeCount}명 / 총 ${state.participants.length}명`;
          el.statTotalDamage.textContent = fmt(totalDamage);

          el.participantList.querySelectorAll('.participant-row').forEach(r => {
            const rid = r.getAttribute('data-id');
            const p = state.participants.find(x => x.id === rid);
            const pct = totalDamage > 0 && p && parseDamage(p.damage) > 0
              ? (parseDamage(p.damage) / totalDamage) * 100
              : 0;
            const shareEl = r.querySelector('.row-share');
            if (shareEl) shareEl.textContent = `${pct.toFixed(1)}%`;
          });

          drawWheel();
          updateControlsDisabled();
        });

        el.participantList.addEventListener('blur', (e) => {
          if (e.target.getAttribute('data-field') === 'damage') {
            e.target.value = fmt(parseDamage(e.target.value));
          }
        }, true);

        el.participantList.addEventListener('click', (e) => {
          const btn = e.target.closest('[data-action="remove"]');
          if (!btn || isSpinning) return;
          const row = btn.closest('.participant-row');
          const id = row.getAttribute('data-id');
          state.participants = state.participants.filter(p => p.id !== id);
          saveState();
          renderAll();
        });

        // 룰렛 돌리기
        el.btnSpin.addEventListener('click', spinWheel);

        // 기록 비우기
        document.getElementById('btnClearHistory').addEventListener('click', () => {
          state.history = [];
          saveState();
          renderHistory();
          showToast('추첨 기록을 비웠습니다.');
        });

        // 일괄 붙여넣기 모달
        document.getElementById('btnOpenBulk').addEventListener('click', () => {
          if (isSpinning) return;
          openModal('bulkModal');
          document.getElementById('bulkTextarea').focus();
        });

        document.getElementById('btnApplyBulk').addEventListener('click', () => {
          const text = document.getElementById('bulkTextarea').value.trim();
          if (!text) {
            closeModal('bulkModal');
            return;
          }
          const replace = document.getElementById('bulkReplace').checked;
          const parsed = [];

          text.split(/\r?\n/).forEach(line => {
            const trimmed = line.trim();
            if (!trimmed) return;
            const match = trimmed.match(/^(.+?)[\s,\t]+([0-9.,]+(?:억|만|조|[kKmMbB])?)$/);
            if (match) {
              parsed.push({
                id: uid(),
                name: match[1].trim(),
                damage: parseDamage(match[2])
              });
            }
          });

          if (parsed.length === 0) {
            showToast('인식된 참여자가 없습니다. "닉네임 딜량" 형식을 확인해 주세요.', 'err');
            return;
          }

          state.participants = replace ? parsed : state.participants.concat(parsed);
          document.getElementById('bulkTextarea').value = '';
          saveState();
          renderAll();
          closeModal('bulkModal');
          showToast(`${parsed.length}명의 참여자를 등록했습니다.`);
        });

        // 공유 코드 모달
        document.getElementById('btnOpenShare').addEventListener('click', () => {
          const payload = {
            tab: activeTab,
            floorName: activeTab === 'upper' ? state.floorName : undefined,
            bossName: activeTab === 'upper' ? state.bossName : undefined,
            rewardName: state.rewardName,
            rewardQty: activeTab === 'upper' ? state.rewardQty : undefined,
            rewardGrade: activeTab === 'upper' ? state.rewardGrade : undefined,
            rewardType: activeTab === 'upper' ? state.rewardType : undefined,
            equipSlot: activeTab === 'upper' ? state.equipSlot : undefined,
            rewardList: activeTab === 'upper' ? state.rewardList : undefined,
            distributor: state.distributor,
            removeWinner: state.removeWinner,
            participants: state.participants.map(p => ({ name: p.name, damage: parseDamage(p.damage) }))
          };
          document.getElementById('shareCodeOut').value = encodeShareCode(payload);
          document.getElementById('shareCodeIn').value = '';
          openModal('shareModal');
        });

        document.getElementById('btnCopyShare').addEventListener('click', () => {
          copyText(document.getElementById('shareCodeOut').value, '공유 코드가 복사되었습니다.');
        });

        document.getElementById('btnLoadShare').addEventListener('click', () => {
          const code = document.getElementById('shareCodeIn').value.trim();
          if (!code) {
            showToast('불러올 공유 코드를 입력해 주세요.', 'err');
            return;
          }
          try {
            const data = decodeShareCode(code);
            if (!data || !Array.isArray(data.participants)) {
              throw new Error('invalid');
            }
            if (activeTab === 'upper') {
              if (UPPER_FLOOR_OPTIONS.includes(data.floorName)) {
                state.floorName = data.floorName;
              }
              const validBosses = UPPER_FLOOR_BOSSES[state.floorName] || UPPER_FLOOR_BOSSES['2층'];
              state.bossName = validBosses.includes(data.bossName) ? data.bossName : validBosses[0];
              if (UPPER_GRADE_META[data.rewardGrade]) state.rewardGrade = data.rewardGrade;
              if (UPPER_TYPE_OPTIONS.includes(data.rewardType)) state.rewardType = data.rewardType;
              if (UPPER_EQUIP_SLOTS.includes(data.equipSlot)) state.equipSlot = data.equipSlot;
              if (Array.isArray(data.rewardList)) state.rewardList = data.rewardList;
            }
            state.rewardName = typeof data.rewardName === 'string' ? data.rewardName : state.rewardName;
            if (activeTab === 'upper' && data.rewardQty !== undefined && data.rewardQty !== null) {
              state.rewardQty = String(data.rewardQty);
            }
            if (MEMBER_OPTIONS.includes(data.distributor)) {
              state.distributor = data.distributor;
            }
            state.removeWinner = Boolean(data.removeWinner);
            state.participants = data.participants.map(p => ({
              id: uid(),
              name: String(p.name ?? ''),
              damage: parseDamage(p.damage)
            }));
            saveState();
            renderAll();
            closeModal('shareModal');
            showToast(`[${TAB_META[activeTab].label}] 공유 코드에서 데이터를 불러왔습니다.`);
          } catch {
            showToast('유효하지 않은 공유 코드입니다.', 'err');
          }
        });
      }

      /* ---------------------------------- 초기화 ---------------------------------- */

      loadState();
      renderAll();
      resizeCanvas();
      bindEvents();
    })();
  </script>
</body>
</html>
