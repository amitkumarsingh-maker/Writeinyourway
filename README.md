# Writeinyourway
It is a platform in which you can write in your style by using a stylus or pen it is completely free and very easy to use
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <title>InkNote — Handwriting Notes</title>
  <style>
    :root {
      --bg: #f2f3f7;
      --surface: #ffffff;
      --surface-2: #f6f7fa;
      --border: #e3e6ee;
      --text: #1c1e24;
      --muted: #6c7280;
      --accent: #0068ff;
      --accent-soft: #e8f0fe;
      --danger: #d93025;
      --danger-soft: #fce8e6;
      --shadow-page: 0 8px 28px rgba(18, 28, 48, 0.09);
      --shadow-float: 0 10px 30px rgba(18, 28, 48, 0.14);
      --safe-top: env(safe-area-inset-top, 0px);
      --safe-bottom: env(safe-area-inset-bottom, 0px);
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: var(--bg);
      color: var(--text);
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      user-select: none;
    }

    button, input {
      font-family: inherit;
    }

    .app-shell {
      display: flex;
      flex-direction: column;
      width: 100%;
      height: 100vh;
      height: 100dvh;
      position: relative;
      overflow: hidden;
      padding-top: var(--safe-top);
    }

    /* ---------- Top Header (One UI Style) ---------- */
    .topbar {
      height: 56px;
      background: var(--bg);
      display: flex;
      align-items: center;
      gap: 4px;
      padding: 0 8px;
      flex-shrink: 0;
      z-index: 30;
      transition: transform 0.24s cubic-bezier(0.2, 0.8, 0.2, 1), opacity 0.2s ease;
    }

    .icon-btn {
      width: 40px;
      height: 40px;
      border-radius: 50%;
      border: none;
      background: transparent;
      color: var(--text);
      display: inline-flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      flex-shrink: 0;
      transition: background 0.15s, color 0.15s, opacity 0.15s;
    }

    .icon-btn:active { background: rgba(0, 0, 0, 0.07); }
    .icon-btn.active { background: var(--accent-soft); color: var(--accent); }
    .icon-btn:disabled { opacity: 0.3; pointer-events: none; }

    .icon-btn svg {
      width: 21px;
      height: 21px;
      stroke: currentColor;
      fill: none;
      stroke-width: 1.95;
      stroke-linecap: round;
      stroke-linejoin: round;
    }

    .title-wrap {
      flex: 1;
      min-width: 0;
      display: flex;
      align-items: center;
      gap: 6px;
      padding: 0 2px;
    }

    #noteTitle {
      flex: 1;
      min-width: 0;
      border: 1px solid transparent;
      border-radius: 12px;
      padding: 6px 8px;
      font-size: 16px;
      font-weight: 700;
      letter-spacing: -0.015em;
      color: var(--text);
      background: transparent;
      outline: none;
      user-select: text;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    #noteTitle:focus {
      background: var(--surface);
      border-color: var(--border);
    }

    .save-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: #18a957;
      flex-shrink: 0;
      transition: background 0.2s, transform 0.2s;
    }

    .save-dot.saving {
      background: #f59e0b;
      transform: scale(1.25);
    }

    /* ---------- Sub-bar (Floating Pills) ---------- */
    .subbar {
      height: 40px;
      background: var(--bg);
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0 12px 6px;
      gap: 8px;
      flex-shrink: 0;
      z-index: 25;
      transition: transform 0.24s cubic-bezier(0.2, 0.8, 0.2, 1), opacity 0.2s ease;
    }

    .pill-group {
      display: inline-flex;
      align-items: center;
      background: var(--surface);
      border: 1px solid rgba(0, 0, 0, 0.05);
      box-shadow: 0 2px 8px rgba(18, 28, 48, 0.06);
      border-radius: 999px;
      padding: 3px;
      gap: 2px;
      flex-shrink: 0;
    }

    .mini-btn {
      height: 26px;
      min-width: 26px;
      padding: 0 7px;
      border-radius: 999px;
      border: none;
      background: transparent;
      color: var(--text);
      font-size: 13px;
      font-weight: 600;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      white-space: nowrap;
    }

    .mini-btn:active { background: var(--surface-2); }
    .mini-btn:disabled { opacity: 0.32; pointer-events: none; }
    .mini-btn.add-page { color: var(--accent); background: var(--accent-soft); padding: 0 10px; }

    .pill-label {
      font-size: 12px;
      font-weight: 600;
      color: var(--muted);
      padding: 0 5px;
      min-width: 42px;
      text-align: center;
      white-space: nowrap;
    }

    /* ---------- Workspace & Multi-Layer Canvas ---------- */
    .workspace {
      flex: 1;
      overflow: auto;
      -webkit-overflow-scrolling: touch;
      padding: 8px 12px 104px;
      position: relative;
      transition: padding 0.2s ease, background 0.15s ease;
    }

    .workspace.adjusting {
      padding-bottom: 186px;
    }

    .workspace.drag-over {
      background: #e4edfc;
      box-shadow: inset 0 0 0 3px var(--accent);
    }

    .page-sheet {
      position: relative;
      margin: 0 auto;
      width: 100%;
      max-width: 800px;
      aspect-ratio: 800 / 1120;
      border-radius: 14px;
      box-shadow: var(--shadow-page);
      overflow: hidden;
      background: #ffffff;
    }

    .page-sheet canvas {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      display: block;
    }

    #paperCanvas { z-index: 1; pointer-events: none; }
    #imageCanvas { z-index: 2; pointer-events: none; }
    #inkCanvas   { z-index: 3; pointer-events: none; }
    #liveCanvas  { z-index: 4; touch-action: none; }

    .empty-hint {
      position: absolute;
      inset: 0;
      z-index: 5;
      pointer-events: none;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 6px;
      padding: 24px;
      text-align: center;
      opacity: 0.45;
      transition: opacity 0.25s ease;
    }

    .empty-hint.hidden { opacity: 0; }
    .empty-hint span { font-size: 15px; font-weight: 600; color: #5b6474; }
    .empty-hint small { font-size: 12px; color: #7b8494; }

    /* ---------- Focus Mode (Hide All Tools) ---------- */
    .app-shell.focus-mode .topbar {
      position: fixed;
      top: var(--safe-top);
      left: 0;
      right: 0;
      opacity: 0;
      transform: translateY(-120%);
      pointer-events: none;
    }

    .app-shell.focus-mode .subbar {
      position: fixed;
      top: calc(56px + var(--safe-top));
      left: 0;
      right: 0;
      opacity: 0;
      transform: translateY(-150%);
      pointer-events: none;
    }

    .app-shell.focus-mode .dock {
      opacity: 0;
      transform: translateX(-50%) translateY(150%);
      pointer-events: none;
    }

    .app-shell.focus-mode .workspace {
      padding: 12px 12px 24px;
    }

    .app-shell.focus-mode .adjust-chip {
      opacity: 0;
      pointer-events: none;
    }

    .focus-restore-btn {
      position: fixed;
      top: calc(12px + var(--safe-top));
      right: 12px;
      z-index: 90;
      height: 38px;
      padding: 0 13px;
      border-radius: 999px;
      border: 1px solid rgba(0, 0, 0, 0.08);
      background: rgba(255, 255, 255, 0.85);
      backdrop-filter: blur(10px);
      -webkit-backdrop-filter: blur(10px);
      color: var(--text);
      font-size: 12px;
      font-weight: 600;
      box-shadow: 0 4px 16px rgba(0, 0, 0, 0.14);
      display: none;
      align-items: center;
      gap: 6px;
      cursor: pointer;
    }

    .focus-restore-btn svg {
      width: 17px;
      height: 17px;
      stroke: currentColor;
      fill: none;
      stroke-width: 2;
      stroke-linecap: round;
      stroke-linejoin: round;
    }

    .app-shell.focus-mode .focus-restore-btn {
      display: inline-flex;
    }

    /* ---------- Floating Pill Tool Dock (One UI) ---------- */
    .dock {
      position: fixed;
      left: 50%;
      bottom: calc(14px + var(--safe-bottom));
      transform: translateX(-50%);
      background: rgba(255, 255, 255, 0.96);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border: 1px solid rgba(0, 0, 0, 0.06);
      border-radius: 32px;
      box-shadow: var(--shadow-float);
      padding: 6px 8px;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 2px;
      max-width: calc(100vw - 14px);
      z-index: 35;
      transition: transform 0.24s cubic-bezier(0.2, 0.8, 0.2, 1), opacity 0.2s ease;
    }

    .tool-btn {
      width: 40px;
      height: 44px;
      border-radius: 22px;
      border: none;
      background: transparent;
      color: var(--muted);
      display: inline-flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 2px;
      cursor: pointer;
      flex-shrink: 0;
      transition: background 0.15s, color 0.15s, transform 0.15s;
    }

    .tool-btn svg {
      width: 19px;
      height: 19px;
      stroke: currentColor;
      fill: none;
      stroke-width: 1.9;
      stroke-linecap: round;
      stroke-linejoin: round;
    }

    .tool-btn .tiny-label {
      font-size: 9px;
      font-weight: 600;
      line-height: 1;
    }

    .tool-btn.active {
      background: var(--accent-soft);
      color: var(--accent);
      transform: translateY(-2px);
    }

    .dock-divider {
      width: 1px;
      height: 26px;
      background: var(--border);
      margin: 0 3px;
      flex-shrink: 0;
    }

    .swatch-trigger {
      width: 36px;
      height: 44px;
      border-radius: 22px;
      border: 1.5px solid transparent;
      background: transparent;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      flex-shrink: 0;
    }

    .swatch-trigger.active {
      background: var(--surface-2);
      border-color: var(--border);
    }

    .color-dot-main {
      width: 23px;
      height: 23px;
      border-radius: 50%;
      border: 2px solid #fff;
      box-shadow: 0 0 0 1.5px rgba(28, 30, 36, 0.24);
    }

    .size-dot-preview {
      border-radius: 50%;
      background: var(--text);
    }

    /* ---------- Adjust Chip & Banner ---------- */
    .adjust-chip {
      position: fixed;
      top: calc(104px + var(--safe-top));
      right: 12px;
      z-index: 26;
      background: var(--text);
      color: #fff;
      border: none;
      border-radius: 999px;
      padding: 7px 13px;
      font-size: 12px;
      font-weight: 600;
      box-shadow: 0 4px 14px rgba(15, 22, 36, 0.24);
      cursor: pointer;
      display: none;
      align-items: center;
      gap: 5px;
    }

    .adjust-chip.show { display: inline-flex; }

    .adjust-banner {
      position: fixed;
      top: calc(102px + var(--safe-top));
      left: 50%;
      transform: translateX(-50%);
      z-index: 27;
      background: var(--accent);
      color: #fff;
      border-radius: 999px;
      padding: 6px 14px;
      font-size: 12px;
      font-weight: 600;
      box-shadow: 0 4px 14px rgba(0, 104, 255, 0.35);
      display: none;
      pointer-events: none;
      white-space: nowrap;
      max-width: calc(100vw - 24px);
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .adjust-banner.show { display: block; }

    /* ---------- Image Adjust Floating Bar ---------- */
    .image-adjust-bar {
      position: fixed;
      left: 50%;
      transform: translateX(-50%);
      bottom: calc(80px + var(--safe-bottom));
      width: min(500px, calc(100vw - 20px));
      border-radius: 24px;
      border: 1px solid rgba(0, 0, 0, 0.06);
      z-index: 45;
      background: var(--surface);
      box-shadow: 0 12px 34px rgba(0, 0, 0, 0.16);
      padding: 12px 14px;
      display: none;
      flex-direction: column;
      gap: 9px;
    }

    .image-adjust-bar.open { display: flex; }

    .img-adj-row {
      display: flex;
      align-items: center;
      gap: 6px;
      justify-content: space-between;
    }

    .img-adj-label { font-size: 12px; font-weight: 700; color: var(--muted); white-space: nowrap; }
    .img-adj-val { font-size: 12px; font-weight: 700; color: var(--text); min-width: 38px; text-align: right; }

    .adj-btn {
      flex: 1;
      min-width: 0;
      height: 36px;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: var(--surface-2);
      color: var(--text);
      font-size: 12px;
      font-weight: 600;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      padding: 0 5px;
      white-space: nowrap;
    }

    .adj-btn:active { background: var(--border); }
    .adj-btn:disabled { opacity: 0.4; pointer-events: none; }
    .adj-btn.danger { color: var(--danger); background: var(--danger-soft); border-color: #f5d0d0; }
    .adj-btn.primary { background: var(--accent); color: #fff; border-color: var(--accent); flex: 1.3; }

    /* ---------- Lasso Floating Bar ---------- */
    .lasso-bar {
      position: fixed;
      z-index: 50;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 16px;
      box-shadow: 0 10px 28px rgba(18, 28, 48, 0.18);
      padding: 6px;
      display: none;
      flex-direction: column;
      gap: 6px;
      max-width: calc(100vw - 16px);
    }

    .lasso-bar.open { display: flex; }
    .lasso-bar-row { display: flex; align-items: center; gap: 4px; }

    .lasso-btn {
      height: 32px;
      padding: 0 9px;
      border-radius: 9px;
      border: 1px solid var(--border);
      background: var(--surface-2);
      color: var(--text);
      font-size: 12px;
      font-weight: 600;
      cursor: pointer;
      white-space: nowrap;
    }

    .lasso-btn.danger { color: var(--danger); background: var(--danger-soft); border-color: #f5d0d0; }
    .lasso-btn.primary { background: var(--accent); color: #fff; border-color: var(--accent); }

    .lasso-swatch-row {
      display: none;
      align-items: center;
      justify-content: center;
      gap: 7px;
      padding: 4px 2px 2px;
      border-top: 1px solid var(--border);
    }

    .lasso-swatch-row.open { display: flex; }

    .lasso-swatch {
      width: 24px;
      height: 24px;
      border-radius: 50%;
      border: 2px solid #fff;
      box-shadow: 0 0 0 1.5px rgba(28, 30, 36, 0.24);
      cursor: pointer;
      padding: 0;
    }

    /* ---------- Popovers ---------- */
    .popover {
      position: fixed;
      background: var(--surface);
      border: 1px solid rgba(0, 0, 0, 0.06);
      border-radius: 24px;
      box-shadow: 0 14px 40px rgba(0, 0, 0, 0.18);
      padding: 16px;
      z-index: 60;
      display: none;
      width: min(326px, calc(100vw - 20px));
    }

    .popover.open { display: block; }

    #brushPopover {
      bottom: calc(82px + var(--safe-bottom));
      left: 50%;
      transform: translateX(-50%);
    }

    #imagePopover {
      top: calc(58px + var(--safe-top));
      right: 52px;
      width: min(268px, calc(100vw - 20px));
      padding: 10px;
    }

    #morePopover {
      top: calc(58px + var(--safe-top));
      right: 10px;
      width: min(272px, calc(100vw - 20px));
      padding: 14px;
    }

    .pop-section { margin-bottom: 12px; }
    .pop-section:last-child { margin-bottom: 0; }

    .pop-label {
      font-size: 11px;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      color: var(--muted);
      margin-bottom: 8px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .stroke-preview-box {
      height: 44px;
      border-radius: 12px;
      background: var(--surface-2);
      border: 1px solid var(--border);
      display: flex;
      align-items: center;
      justify-content: center;
      margin-bottom: 10px;
      overflow: hidden;
    }

    .swatch-row { display: flex; flex-wrap: wrap; gap: 9px; align-items: center; }

    .swatch-btn {
      width: 30px;
      height: 30px;
      border-radius: 50%;
      border: 2px solid #fff;
      box-shadow: 0 0 0 1.5px rgba(28, 30, 36, 0.22);
      cursor: pointer;
      padding: 0;
      transition: transform 0.12s;
    }

    .swatch-btn.selected { box-shadow: 0 0 0 2.5px var(--accent); transform: scale(1.1); }

    .custom-color-wrap {
      position: relative;
      width: 30px;
      height: 30px;
      border-radius: 50%;
      overflow: hidden;
      border: 2px solid #fff;
      box-shadow: 0 0 0 1.5px rgba(28, 30, 36, 0.22);
      background: conic-gradient(#ef4444, #f59e0b, #10b981, #3b82f6, #8b5cf6, #ef4444);
      cursor: pointer;
    }

    .custom-color-wrap input[type="color"] {
      position: absolute;
      inset: -6px;
      width: 44px;
      height: 44px;
      opacity: 0;
      cursor: pointer;
    }

    input[type="range"] { width: 100%; accent-color: var(--accent); cursor: pointer; height: 22px; }

    .seg-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 6px; }
    .seg-grid.cols-3 { grid-template-columns: repeat(3, 1fr); }

    .seg-btn {
      border: 1px solid var(--border);
      background: var(--surface-2);
      color: var(--text);
      border-radius: 10px;
      padding: 7px 4px;
      font-size: 12px;
      font-weight: 600;
      cursor: pointer;
    }

    .seg-btn.active { background: var(--accent-soft); color: var(--accent); border-color: var(--accent); }

    .menu-item {
      width: 100%;
      border: none;
      background: transparent;
      color: var(--text);
      border-radius: 11px;
      padding: 10px;
      font-size: 14px;
      font-weight: 500;
      display: flex;
      align-items: center;
      gap: 10px;
      cursor: pointer;
      text-align: left;
    }

    .menu-item:active { background: var(--surface-2); }
    .menu-item:disabled { opacity: 0.4; pointer-events: none; }
    .menu-item.danger { color: var(--danger); }

    .menu-item svg {
      width: 18px;
      height: 18px;
      stroke: currentColor;
      fill: none;
      stroke-width: 2;
      stroke-linecap: round;
      stroke-linejoin: round;
      flex-shrink: 0;
    }

    .menu-divider { height: 1px; background: var(--border); margin: 6px 0; }

    /* ---------- Notes Drawer ---------- */
    .drawer-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(15, 22, 36, 0.36);
      z-index: 70;
      display: none;
    }

    .drawer-backdrop.open { display: block; }

    .drawer {
      position: fixed;
      top: 0;
      bottom: 0;
      left: 0;
      width: min(320px, 86vw);
      background: var(--bg);
      border-top-right-radius: 24px;
      border-bottom-right-radius: 24px;
      box-shadow: 8px 0 36px rgba(0, 0, 0, 0.18);
      z-index: 80;
      transform: translateX(-100%);
      transition: transform 0.24s cubic-bezier(0.2, 0.8, 0.2, 1);
      display: flex;
      flex-direction: column;
      overflow: hidden;
      padding-top: var(--safe-top);
    }

    .drawer.open { transform: translateX(0); }

    .drawer-head {
      padding: 16px 18px 10px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .drawer-brand { font-size: 20px; font-weight: 700; letter-spacing: -0.02em; }

    .new-note-btn {
      margin: 4px 14px 12px;
      padding: 13px 16px;
      border-radius: 24px;
      border: none;
      background: var(--accent);
      color: #fff;
      font-size: 14px;
      font-weight: 600;
      box-shadow: 0 4px 14px rgba(0, 104, 255, 0.28);
      cursor: pointer;
    }

    .notes-list {
      flex: 1;
      overflow-y: auto;
      padding: 2px 12px 20px;
      display: flex;
   
