<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Synth Wiggle</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;700&family=IBM+Plex+Mono:wght@400;500;600&display=swap');

  :root {
    /* ── Synth Wiggle palette: Braun-style monochrome — silver, black, grey ── */
    --bg: #D7D7D3;
    --panel: #ECEBE7;
    --panel-recessed: #C0BFBA;
    --screen-bg: #121212;
    --ink: #171715;
    --ink-dim: #77766F;
    --line: #A7A69F;
    --line-strong: #8B8A82;
    --charcoal: #35342F;
    --charcoal-hover: #454339;
    --charcoal-active: #26251F;
    --silver-tint: #DAD9D3;
    --on-dark: #F1F0EA;

    --radius: 14px;
    --radius-sm: 9px;
    --font-display: 'Space Grotesk', 'IBM Plex Mono', sans-serif;
    --font-mono: 'IBM Plex Mono', 'Courier New', monospace;

    /* legacy aliases (referenced by a couple of inline styles) */
    --text: var(--ink);
    --text-dim: var(--ink-dim);
    --border: var(--line);
    --border-active: var(--line-strong);
    --green: var(--ink);
    --green-dim: var(--ink);
    --red: var(--ink);
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    background: var(--bg);
    color: var(--ink);
    font-family: var(--font-mono);
    min-height: 100vh;
    padding: 2rem;
    font-size: 13px;
    line-height: 1.6;
  }

  header {
    display: flex;
    align-items: flex-end;
    justify-content: space-between;
    gap: 1.5rem;
    padding-bottom: 1.1rem;
    border-bottom: 2px solid var(--ink);
  }

  .wordmark {
    font-family: var(--font-display);
    font-weight: 700;
    font-size: 2rem;
    letter-spacing: -0.01em;
    text-transform: uppercase;
    color: var(--ink);
    line-height: 1;
  }

  .wordmark .dot { color: var(--ink); }

  .model-tag {
    font-family: var(--font-mono);
    font-size: 0.62rem;
    letter-spacing: 0.16em;
    text-transform: uppercase;
    color: var(--ink-dim);
    text-align: right;
    line-height: 1.7;
  }
  .model-tag strong { color: var(--ink); font-weight: 600; }

  .header-right {
    display: flex;
    align-items: center;
    gap: 0.9rem;
  }

  .logo-badge {
    width: 72px;
    height: 72px;
    flex-shrink: 0;
    border: 1px solid var(--line);
    border-radius: 8px;
    object-fit: cover;
    display: block;
  }

  .ruler {
    height: 7px;
    margin-bottom: 1.75rem;
    background-image: repeating-linear-gradient(
      to right,
      var(--line-strong) 0,
      var(--line-strong) 1px,
      transparent 1px,
      transparent 8px
    );
    background-position: top;
    opacity: 0.55;
  }

  /* ─── MAIN LAYOUT ─────────────────────────────────────────── */
  .app-layout {
    display: flex;
    gap: 1.75rem;
    align-items: flex-start;
  }

  .left-panel {
    flex: 1;
    min-width: 0;
    display: flex;
    flex-direction: column;
    gap: 1.1rem;
  }

  .right-panel {
    width: 330px;
    flex-shrink: 0;
    display: flex;
    flex-direction: column;
    gap: 1.1rem;
  }

  /* ─── PREVIEWS ────────────────────────────────────────────── */
  .previews {
    display: none;
    grid-template-columns: 1fr 1fr;
    gap: 1.1rem;
  }
  .previews.visible { display: grid; }

  .preview-panel {
    background: var(--panel);
    border: 1px solid var(--line);
    border-radius: var(--radius);
    overflow: hidden;
  }
  .preview-label {
    padding: 0.5rem 0.85rem;
    font-size: 0.62rem;
    letter-spacing: 0.14em;
    color: var(--ink-dim);
    background: var(--panel-recessed);
    border-bottom: 1px solid var(--line);
    text-transform: uppercase;
    display: flex;
    align-items: center;
    justify-content: space-between;
  }
  .preview-panel canvas,
  .preview-panel img {
    display: block;
    width: 100%;
    max-height: 350px;
    object-fit: contain;
    background: var(--screen-bg);
  }

  /* ─── SPLAT MODE TOGGLE ──────────────────────────────── */
  .splat-mode-toggle {
    display: none;
    gap: 0.4rem;
    align-items: center;
  }
  .splat-mode-toggle.visible { display: flex; }
  .splat-mode-btn {
    background: none;
    border: none;
    cursor: pointer;
    font-family: var(--font-mono);
    font-size: 0.62rem;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--ink-dim);
    padding: 0 0.2rem;
  }
  .splat-mode-btn.active { color: var(--ink); font-weight: 600; }
  .splat-mode-btn:hover:not(.active):not(.disabled) { color: var(--ink); }
  .splat-mode-btn.disabled { pointer-events: none; opacity: 0.35; }

  /* ─── GIF PREVIEW ─────────────────────────────────────────── */
  .gif-preview-panel {
    display: none;
    background: var(--panel);
    border: 1px solid var(--line);
    border-radius: var(--radius);
    overflow: hidden;
  }
  .gif-preview-panel.visible { display: block; }

  .gif-preview-panel .preview-label {
    display: flex;
    align-items: center;
    justify-content: space-between;
  }

  .gif-preview-panel img,
  .gif-preview-panel canvas,
  .gif-preview-panel video {
    display: block;
    width: 100%;
    max-height: 500px;
    object-fit: contain;
    background: var(--screen-bg);
  }

  /* ─── UPLOAD BUTTONS ──────────────────────────────────────── */
  .upload-section {
    display: flex;
    flex-direction: column;
    gap: 0.55rem;
  }

  .upload-btn {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    background: var(--panel);
    border: 1px solid var(--line);
    color: var(--ink);
    padding: 0.7rem 0.9rem;
    font-family: var(--font-mono);
    font-size: 0.7rem;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    cursor: pointer;
    transition: transform 0.12s, box-shadow 0.12s, border-color 0.12s, color 0.12s;
    width: 100%;
    text-align: left;
    border-radius: var(--radius-sm);
  }
  .upload-btn:hover {
    border-color: var(--line-strong);
    transform: translateY(-1px);
    box-shadow: 0 3px 10px rgba(32, 30, 23, 0.08);
  }
  .upload-btn.loaded {
    border-color: var(--ink);
    color: var(--ink);
    background: var(--silver-tint);
    font-weight: 600;
  }
  .upload-btn.loaded .label-text::before {
    content: '● ';
    font-size: 0.6em;
  }
  .upload-btn .label-text {
    flex: 1;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }
  .upload-btn input { display: none; }

  #depthSourceBtn { display: flex; }
  /* ─── TWEAKPANE CONTAINER ─────────────────────────────────── */
  #tweakpane-container {
    width: 100%;
    --tp-base-background-color: transparent;
    --tp-base-shadow-color: rgba(23, 23, 21, 0.1);
    --tp-button-background-color: var(--charcoal);
    --tp-button-background-color-active: var(--charcoal-active);
    --tp-button-background-color-focus: var(--charcoal-active);
    --tp-button-background-color-hover: var(--charcoal-hover);
    --tp-button-foreground-color: var(--on-dark);
    --tp-container-background-color: var(--panel);
    --tp-groove-foreground-color: var(--line);
    --tp-input-background-color: var(--panel-recessed);
    --tp-input-background-color-active: #AEADA6;
    --tp-input-background-color-focus: #ADACA5;
    --tp-input-background-color-hover: #C7C6C0;
    --tp-input-foreground-color: var(--ink);
    --tp-label-foreground-color: var(--ink-dim);
    --tp-monitor-background-color: var(--panel-recessed);
    --tp-monitor-foreground-color: var(--ink);
    --tp-base-border-radius: 8px;
    --tp-font-family: var(--font-mono);
  }
  /* Override Tweakpane border colors to match our theme */
  #tweakpane-container .tp-dfwv {
    width: 100% !important;
    border: 1px solid var(--line);
    border-radius: var(--radius);
    overflow: hidden;
  }

  /* ─── GENERATE BUTTON (tactile pressed-key treatment) ───────── */
  button#generateBtn {
    background: var(--charcoal);
    border: none;
    color: var(--on-dark);
    padding: 0.95rem 1.8rem;
    font-family: var(--font-display);
    font-weight: 700;
    font-size: 0.9rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    cursor: pointer;
    border-radius: 999px;
    width: 100%;
    box-shadow: 0 3px 0 var(--charcoal-active), 0 8px 16px rgba(23, 23, 21, 0.22);
    transition: transform 0.1s, box-shadow 0.1s, background 0.1s;
  }
  button#generateBtn:hover:not(:disabled) {
    background: var(--charcoal-hover);
    transform: translateY(-1px);
    box-shadow: 0 4px 0 var(--charcoal-active), 0 10px 20px rgba(23, 23, 21, 0.28);
  }
  button#generateBtn:active:not(:disabled) {
    transform: translateY(2px);
    box-shadow: 0 1px 0 var(--charcoal-active);
  }
  button#generateBtn:disabled {
    background: var(--panel-recessed);
    color: var(--ink-dim);
    box-shadow: none;
    cursor: not-allowed;
  }

  button#downloadBtn {
    background: transparent;
    border: 1.5px solid var(--ink);
    color: var(--ink);
    padding: 0.4rem 1rem;
    font-family: var(--font-mono);
    font-size: 0.65rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    cursor: pointer;
    transition: all 0.12s;
    width: auto;
    border-radius: 999px;
  }
  button#downloadBtn:hover:not(:disabled) {
    background: var(--ink);
    color: var(--bg);
  }

  /* ─── STATUS / PROGRESS ───────────────────────────────────── */
  .status {
    font-size: 0.72rem;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    color: var(--ink-dim);
  }
  .status.working { color: var(--ink-dim); font-style: italic; }
  .status.done { color: var(--ink); font-weight: 700; }
  .status.error {
    display: inline-block;
    color: var(--on-dark);
    background: var(--ink);
    font-weight: 600;
    padding: 0.15em 0.55em;
    border-radius: 4px;
  }

  .progress-track {
    width: 100%;
    height: 3px;
    background: var(--line);
    border-radius: 2px;
    display: none;
  }
  .progress-track.visible { display: block; }
  .progress-fill {
    height: 100%;
    background: var(--charcoal);
    border-radius: 2px;
    transition: width 0.1s;
  }

  /* ─── NOTE ────────────────────────────────────────────────── */
  .note {
    background: var(--panel);
    border: 1px solid var(--line);
    border-radius: var(--radius-sm);
    padding: 0.85rem 1.05rem;
    color: var(--ink-dim);
    font-size: 0.72rem;
    line-height: 1.7;
  }
  .note a { color: var(--ink); font-weight: 600; text-decoration: underline; }
  .note a:hover { color: var(--ink-dim); }

  .clear-link {
    color: var(--ink);
    font-size: 0.62rem;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    text-decoration: none;
    cursor: pointer;
  }
  .clear-link:hover { text-decoration: underline; }

  @media (max-width: 800px) {
    .app-layout {
      flex-direction: column;
    }
    .right-panel {
      width: 100%;
    }
    .previews.visible { grid-template-columns: 1fr; }
  }

  /* ─── SHARP SPLASH (first-run download + how-to) ──────────── */
  .upload-btn:disabled { opacity: 0.45; cursor: not-allowed; transform: none; box-shadow: none; }
  #savePlyLink { margin: -0.15rem 0 0 0.2rem; }

  .sharp-overlay {
    position: fixed; inset: 0; z-index: 1000;
    display: none; padding: 1.5rem; overflow: auto;
    background: rgba(18, 18, 18, 0.74);
  }
  .sharp-overlay.open { display: flex; }
  .sharp-card {
    margin: auto;
    width: min(780px, 100%);
    background: var(--panel);
    border: 1px solid var(--line-strong);
    border-radius: var(--radius);
    box-shadow: 0 18px 50px rgba(0, 0, 0, 0.35);
    overflow: hidden;
  }
  .sharp-top {
    display: flex; align-items: flex-end; justify-content: space-between; gap: 1rem;
    padding: 1.1rem 1.4rem 0.95rem;
    border-bottom: 2px solid var(--ink);
  }
  .sharp-title {
    font-family: var(--font-display); font-weight: 700;
    font-size: 1.55rem; letter-spacing: -0.01em; line-height: 1;
  }
  .sharp-sub { font-size: 0.68rem; line-height: 1.55; color: var(--ink-dim); text-align: right; }
  .sharp-progress {
    padding: 1.1rem 1.4rem 1rem;
    background: var(--panel-recessed);
    border-bottom: 1px solid var(--line);
  }
  .sharp-stage { font-family: var(--font-display); font-weight: 500; font-size: 1.05rem; margin-bottom: 0.65rem; }
  .sharp-bar { height: 6px; background: var(--line); border-radius: 3px; overflow: hidden; }
  .sharp-bar > i { display: block; height: 100%; width: 0; background: var(--charcoal); transition: width 0.15s linear; }
  .sharp-bar.indeterminate > i { width: 32%; transition: none; animation: sharp-slide 1.4s ease-in-out infinite; }
  @keyframes sharp-slide { from { transform: translateX(-110%); } to { transform: translateX(320%); } }
  @media (prefers-reduced-motion: reduce) {
    .sharp-bar.indeterminate > i { animation: none; width: 100%; opacity: 0.45; }
  }
  .sharp-meta { display: flex; justify-content: space-between; gap: 1rem; margin-top: 0.55rem; min-height: 1.2em; font-size: 0.68rem; color: var(--ink-dim); }
  .sharp-body { display: grid; grid-template-columns: 1fr 1fr; }
  .sharp-col { padding: 1.1rem 1.4rem 1.2rem; }
  .sharp-col + .sharp-col { border-left: 1px solid var(--line); }
  .sharp-col h3 { font-family: var(--font-display); font-size: 0.95rem; font-weight: 700; margin-bottom: 0.65rem; }
  .sharp-col ul, .sharp-col ol { font-size: 0.72rem; line-height: 1.65; }
  .sharp-col ol { margin-left: 1.15rem; }
  .sharp-col li { margin-bottom: 0.5rem; }
  .sharp-col ul { list-style: none; }
  .sharp-col ul li { padding-left: 1.5rem; position: relative; }
  .sharp-col ul li::before { position: absolute; left: 0; top: 0; font-weight: 700; width: 1.2rem; text-align: center; }
  .sharp-col ul li[data-state="ok"]::before   { content: "✓"; }
  .sharp-col ul li[data-state="bad"]::before  { content: "✕"; }
  .sharp-col ul li[data-state="warn"]::before { content: "!"; }
  .sharp-col ul li[data-state="info"]::before { content: "–"; color: var(--ink-dim); }
  .sharp-col ul li[data-state="bad"] { font-weight: 600; }
  .sharp-foot {
    display: flex; align-items: center; justify-content: space-between; gap: 1rem;
    padding: 0.7rem 1.4rem; background: var(--panel-recessed); border-top: 1px solid var(--line);
    font-size: 0.64rem; color: var(--ink-dim);
  }
  .sharp-foot .btns { display: flex; gap: 0.5rem; flex-shrink: 0; }
  .sharp-btn {
    background: transparent; border: 1.5px solid var(--ink); color: var(--ink);
    padding: 0.32rem 0.9rem; border-radius: 999px; cursor: pointer;
    font-family: var(--font-mono); font-size: 0.62rem; letter-spacing: 0.08em; text-transform: uppercase;
  }
  .sharp-btn:hover { background: var(--ink); color: var(--bg); }
  .sharp-btn:focus-visible { outline: 2px solid var(--ink); outline-offset: 2px; }
  @media (max-width: 700px) {
    .sharp-body { grid-template-columns: 1fr; }
    .sharp-col + .sharp-col { border-left: none; border-top: 1px solid var(--line); }
    .sharp-top { flex-direction: column; align-items: flex-start; }
    .sharp-foot { flex-direction: column; align-items: flex-start; }
    .sharp-sub { text-align: left; }
  }

  .sharp-diag { margin-top: 0.8rem; padding-top: 0.7rem; border-top: 1px solid var(--line); font-family: var(--font-mono); font-size: 0.62rem; line-height: 1.6; white-space: pre-wrap; word-break: break-word; color: var(--ink); user-select: text; }
  .sharp-diag[hidden] { display: none; }
</style>
</head>
<body>

<header>
  <div class="wordmark">SYNTH WIGGLE</div>
  <div class="header-right">
    <div class="model-tag">MODEL <strong>SW&ndash;01</strong><br>IMAGE &rarr; MOTION</div>
    <img class="logo-badge" src="./assets/halftone-press_riso.svg" alt="logo">
  </div>
</header>
<div class="ruler" aria-hidden="true"></div>

<div class="app-layout">
  <!-- LEFT PANEL: previews, GIF, status -->
  <div class="left-panel">
    <div class="previews" id="previews">
      <div class="preview-panel">
        <div class="preview-label">source</div>
        <canvas id="srcCanvas"></canvas>
      </div>
      <div class="preview-panel">
        <div class="preview-label">
          <span id="depthPaneLabel">depth (luminance)</span>
          <div class="splat-mode-toggle" id="splatModeToggle">
            <button class="splat-mode-btn active" id="splatDepthBtn">[depth]</button>
            <button class="splat-mode-btn" id="splat3DBtn">[3D]</button>
          </div>
        </div>
        <canvas id="depthCanvas"></canvas>
      </div>
    </div>

    <div class="gif-preview-panel" id="livePreviewPanel">
      <div class="preview-label"><span>live preview</span></div>
      <canvas id="livePreviewCanvas"></canvas>
    </div>

    <div class="gif-preview-panel" id="gifPreviewPanel">
      <div class="preview-label">
        <span>output</span>
        <button class="download-btn" id="downloadBtn" onclick="downloadGif()">DOWNLOAD</button>
      </div>
      <img id="gifPreview" alt="generated wigglegram">
      <video id="videoPreview" autoplay loop muted playsinline style="display:none"></video>
    </div>

    <div class="status" id="status">load an image to begin</div>
    <div class="progress-track" id="progressTrack">
      <div class="progress-fill" id="progressFill" style="width:0%"></div>
    </div>

    <div class="note">
      depth is estimated automatically in your browser (Depth Anything V2, ~25MB one-time model download).
      bright pixels = near (unless inverted). you can also supply your own grayscale depth map or a .ply splat
      via the Depth Source button. for real 3D parallax, <b>Generate 3D Splat (SHARP)</b> builds a splat from your
      photo right in the browser (needs Chrome/Edge with WebGPU; one-time model download).
    </div>

    <details id="mlsharpHelp" style="display:none; margin-top:0.5rem; border-left: 2px solid var(--border-active); padding: 0.75rem 1rem; color: var(--text-dim); font-size: 0.72rem; line-height: 1.7;">
      <summary style="cursor:pointer; color: var(--text); letter-spacing:0.06em;">ml-sharp: how to produce a splat</summary>
      <pre style="margin-top:0.5rem; font-size:0.68rem; line-height:1.8; white-space:pre-wrap; color: var(--text-dim);">git clone https://github.com/apple/ml-sharp
cd ml-sharp
pip install -e .
sharp predict -i your_image.jpg -o output/</pre>
      <div style="margin-top:0.4rem;">produces <code>output/your_image.ply</code>. upload the .ply via the Depth Source button to load it.</div>
    </details>
  </div>

  <!-- RIGHT PANEL: uploads, tweakpane, generate -->
  <div class="right-panel">
    <div class="upload-section">
      <label class="upload-btn" id="sourceUploadBtn">
        <span class="label-text">Upload Source Image</span>
        <input type="file" id="fileInput" accept="image/*">
      </label>
      <label class="upload-btn" id="depthSourceBtn">
        <span class="label-text">Upload Depth Source (optional)</span>
        <a href="#" id="clearDepthSourceLink" class="clear-link" style="display:none" onclick="clearDepthSource(event)">[clear]</a>
        <input type="file" id="depthSourceInput" accept="image/*,.ply">
      </label>
      <button class="upload-btn" id="sharpBtn" disabled>
        <span class="label-text">Generate 3D Splat (SHARP)</span>
      </button>
      <a href="#" id="savePlyLink" class="clear-link" style="display:none">[save .ply]</a>
      <a href="#" id="sharpDiagLink" class="clear-link" style="display:none; margin: -0.15rem 0 0 0.2rem">[output info]</a>
      <button class="upload-btn" id="companionBtn" style="display:none" onclick="generateSplatViaCompanion()">
        <span class="label-text">Generate Splat (local companion)</span>
      </button>
    </div>

    <div id="tweakpane-container"></div>

    <div style="display:flex; flex-direction:column; gap:0.5rem;">
      <button id="generateBtn" disabled onclick="generate()">GENERATE</button>
    </div>
  </div>
</div>

<!-- SHARP splash: shown while the model downloads / starts / runs -->
<div class="sharp-overlay" id="sharpOverlay" role="dialog" aria-modal="true" aria-labelledby="sharpTitle">
  <div class="sharp-card">
    <div class="sharp-top">
      <div class="sharp-title" id="sharpTitle">Building your 3D splat</div>
      <div class="sharp-sub">Apple SHARP, running on your own GPU<br>nothing about your photo is uploaded</div>
    </div>
    <div class="sharp-progress" aria-live="polite">
      <div class="sharp-stage" id="sharpStage">Starting…</div>
      <div class="sharp-bar indeterminate" id="sharpBar"><i id="sharpBarFill"></i></div>
      <div class="sharp-meta"><span id="sharpMetaL"></span><span id="sharpMetaR"></span></div>
      <pre class="sharp-diag" id="sharpDiag" hidden></pre>
    </div>
    <div class="sharp-body">
      <div class="sharp-col">
        <h3>Before you wait</h3>
        <ul id="sharpChecks"></ul>
      </div>
      <div class="sharp-col">
        <h3>How Synth Wiggle works</h3>
        <ol>
          <li>Your photo is already loaded. SHARP turns it into a 3D splat, which takes a few seconds once the model is ready.</li>
          <li>In the splat view, turn on <b>unlock rotate</b> and drag to frame the shot. Use <b>pick pivot</b> and click the subject you want the wiggle to orbit; <b>zoom</b> and the X/Y offsets fine-tune it.</li>
          <li><b>Swing angle</b> sets how far the camera wiggles, <b>frames</b> and <b>speed</b> set the loop feel, and <b>sharpness</b> softens or crisps the splats.</li>
          <li>Press <b>Generate</b> for a GIF or video. <b>[save .ply]</b> keeps the splat for other viewers.</li>
        </ol>
      </div>
    </div>
    <div class="sharp-foot">
      <span id="sharpFine">SHARP’s weights are released by Apple under a research-use licence.</span>
      <span class="btns">
        <button type="button" class="sharp-btn" id="sharpClearCache">clear cached model</button>
        <button type="button" class="sharp-btn" id="sharpCancel">hide</button>
      </span>
    </div>
  </div>
</div>

<script type="importmap">
{
  "imports": {
    "three": "https://cdn.jsdelivr.net/npm/three@0.169.0/build/three.module.js",
    "@mkkellogg/gaussian-splats-3d": "https://cdn.jsdelivr.net/npm/@mkkellogg/gaussian-splats-3d/build/gaussian-splats-3d.module.js"
  }
}
</script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gif.js/0.2.0/gif.js"></script>
<script type="module">
  // ─── GLOBAL ERROR HANDLER ─────────────────────────────────────────────────
  window.addEventListener('unhandledrejection', (e) => {
    console.error('Unhandled rejection:', e.reason);
    const statusEl = document.getElementById('status');
    if (statusEl) statusEl.textContent = 'Error: ' + (e.reason?.message || String(e.reason));
  });

  // ─── TWEAKPANE IMPORT ───────────────────────────────────────────────────────
  const Tweakpane = await import('https://cdn.jsdelivr.net/npm/tweakpane@4.0.5/dist/tweakpane.min.js');

  // ─── PARAMS ─────────────────────────────────────────────────────────────────
  const PARAMS = {
    mode: 'orbit',
    baseline: 6.5,
    views: 3,
    frameDelay: 100,
    fov: 45,
    bokehCoc: 0,
    focusDist: 0.5,
    lightWrap: 0,
    chromaticAberr: 0,
    outputWidth: 800,
    invertDepth: false,
    splatZoom: 1.0,
    splatSwingAngle: 5,
    splatOffsetX: 0,
    splatOffsetY: 0,
    splatKernel2DSize: 0.3,
    splatFocalAdjustment: 6.0,
    splatAntialiased: false,
    splatUnlocked: false,
    format: 'gif',
    flashEnabled: false,
    flashIntensity: 1.0,
    flashFalloff: 8.0,
    flashWarmth: 0.3,
    flashVignette: 1.0,
  };

  // ─── STATE ──────────────────────────────────────────────────────────────────
  let srcImageData = null;
  let srcFile = null;
  let activeDepthSource = null;
  let blueNoise = null;
  let gifBlobUrl = null;
  let gifWorkerUrl = null;
  let pivotPickArmed = false; // true while waiting for the next click on the splat canvas

  // Tweakpane UI references (rebuilt on context change)
  let motionFolder = null;
  let motionBinding = null;
  let fovBinding = null;
  let depthFolder = null;
  let splatFolder = null;
  let flashFolder = null;
  let unlockBinding = null;

  // ─── BLUE NOISE LOADER ──────────────────────────────────────────────────────
  (async function loadBlueNoise() {
    try {
      const resp = await fetch('./assets/LDR_LLL1_0.png');
      if (!resp.ok) throw new Error('not found');
      const blob = await resp.blob();
      const bmp = await createImageBitmap(blob);
      const c = document.createElement('canvas');
      c.width = 64; c.height = 64;
      const ctx = c.getContext('2d');
      ctx.drawImage(bmp, 0, 0);
      const px = ctx.getImageData(0, 0, 64, 64).data;
      blueNoise = new Float32Array(64 * 64);
      for (let i = 0; i < 64 * 64; i++) blueNoise[i] = px[i * 4] / 255;
    } catch (e) {
      console.warn('blue noise load failed, using white noise fallback', e);
      blueNoise = new Float32Array(64 * 64);
      for (let i = 0; i < 64 * 64; i++) blueNoise[i] = Math.random();
    }
  })();

  // ─── TWEAKPANE SETUP ───────────────────────────────────────────────────────
  function setupTweakpane() {
    const pane = new Tweakpane.Pane({
      container: document.getElementById('tweakpane-container'),
      title: 'control',
    });

    // ── Motion (always visible) ──
    motionFolder = pane.addFolder({ title: '01 · MOTION' });

    // motion amount binding — disposed and recreated on context change
    motionBinding = motionFolder.addBinding(PARAMS, 'baseline', {
      label: 'baseline',
      min: 1, max: 15, step: 0.5,
    });

    fovBinding = motionFolder.addBinding(PARAMS, 'fov', {
      label: 'fov',
      min: 20, max: 80, step: 1,
    });

    motionFolder.addBinding(PARAMS, 'views', {
      label: 'frames',
      min: 1, max: 20, step: 1,
    });

    motionFolder.addBinding(PARAMS, 'frameDelay', {
      label: 'speed (ms/frame)',
      min: 30, max: 200, step: 10,
    });

    // ── Depth map (hidden until a depth image is loaded) ──
    depthFolder = pane.addFolder({ title: '02 · DEPTH' });
    depthFolder.hidden = true;

    depthFolder.addBinding(PARAMS, 'mode', {
      label: 'effect mode',
      options: { orbit: 'orbit', parallax: 'parallax', warp: 'warp' },
    }).on('change', (ev) => {
      updateMotionBinding(ev.value, false);
    });

    depthFolder.addBinding(PARAMS, 'invertDepth', { label: 'invert depth' })
      .on('change', () => {
        if (activeDepthSource && !(activeDepthSource instanceof SplatDepthSource)) {
          activeDepthSource.renderToPane(document.getElementById('depthCanvas'));
        }
      });

    // ── Splat (hidden until a splat is loaded) ──
    splatFolder = pane.addFolder({ title: '03 · SPLAT' });
    splatFolder.hidden = true;

    splatFolder.addBinding(PARAMS, 'splatZoom', {
      label: 'zoom',
      min: 0.1, max: 3.0, step: 0.05,
    }).on('change', (ev) => {
      if (activeDepthSource instanceof SplatDepthSource) {
        activeDepthSource.repositionCamera(ev.value);
      }
    });

    splatFolder.addBinding(PARAMS, 'splatOffsetX', {
      label: 'X offset',
      min: -2.0, max: 2.0, step: 0.05,
    }).on('change', () => {
      if (activeDepthSource instanceof SplatDepthSource) {
        activeDepthSource.repositionCamera(PARAMS.splatZoom);
      }
    });

    splatFolder.addBinding(PARAMS, 'splatOffsetY', {
      label: 'Y offset',
      min: -2.0, max: 2.0, step: 0.05,
    }).on('change', () => {
      if (activeDepthSource instanceof SplatDepthSource) {
        activeDepthSource.repositionCamera(PARAMS.splatZoom);
      }
    });

    unlockBinding = splatFolder.addBinding(PARAMS, 'splatUnlocked', {
      label: 'unlock rotate',
    }).on('change', (ev) => {
      if (!(activeDepthSource instanceof SplatDepthSource)) return;
      if (ev.value) {
        activeDepthSource.enableManualOrbit();
      } else {
        activeDepthSource.disableManualOrbit();
      }
    });

    splatFolder.addButton({ title: 'pick pivot (click splat)' }).on('click', () => {
      if (!(activeDepthSource instanceof SplatDepthSource) || !activeDepthSource._glCanvas) return;
      pivotPickArmed = true;
      activeDepthSource._glCanvas.style.cursor = 'crosshair';
      setStatus('click on the splat to set the rotation pivot...', 'working');
    });

    splatFolder.addButton({ title: 'reset pivot (auto)' }).on('click', () => {
      if (!(activeDepthSource instanceof SplatDepthSource) || !activeDepthSource.file) return;
      const src = activeDepthSource;
      const canvas = src._originalCanvas;
      if (canvas) {
        PARAMS.splatOffsetX = 0;
        PARAMS.splatOffsetY = 0;
        setStatus('resetting pivot...', 'working');
        src.load(src.file, canvas);
      }
    });

    splatFolder.addBinding(PARAMS, 'splatFocalAdjustment', {
      label: 'sharpness',
      min: 0.25, max: 10.0, step: 0.05,
    }).on('change', () => scheduleSplatQualityReload());

    // Flash and Optics controls removed for simplicity — the underlying
    // effects (flashEnabled=false, bokehCoc=0, lightWrap=0, chromaticAberr=0)
    // stay at their neutral defaults, which are no-ops in the pipeline, so no
    // other code needed to change. flashFolder/opticsFolder stay unset.

    // ── Output (always visible) ──
    const outputFolder = pane.addFolder({ title: '04 · OUTPUT' });

    outputFolder.addBinding(PARAMS, 'outputWidth', {
      label: 'output width',
      min: 200, max: 3000, step: 100,
    });

    outputFolder.addBinding(PARAMS, 'format', {
      label: 'format',
      options: { gif: 'gif', 'video (webm/mp4)': 'video' },
    });

    // Any parameter change refreshes the live preview (no-op in splat mode)
    pane.on('change', () => schedulePreviewRebuild());
  }

  // Splat kernel/focal/antialiasing settings are baked into the GS3D Viewer at
  // construction time, so tweaking them means tearing down and reloading the
  // splat scene. Debounced so dragging a slider doesn't reload on every tick.
  let splatQualityReloadTimer = null;
  function scheduleSplatQualityReload() {
    if (!(activeDepthSource instanceof SplatDepthSource) || !activeDepthSource.file) return;
    if (splatQualityReloadTimer) clearTimeout(splatQualityReloadTimer);
    splatQualityReloadTimer = setTimeout(() => {
      const src = activeDepthSource;
      const canvas = src._originalCanvas;
      if (src instanceof SplatDepthSource && canvas) {
        setStatus('applying splat quality settings...', 'working');
        src.load(src.file, canvas);
      }
    }, 400);
  }

  function updateMotionBinding(effectMode, isSplat) {
    if (motionBinding) {
      motionBinding.dispose();
      motionBinding = null;
    }
    if (fovBinding) {
      fovBinding.hidden = (effectMode === 'parallax' || effectMode === 'warp');
    }
    // Reset baseline to sensible range for mode
    if (!isSplat) {
      if (effectMode === 'orbit' || effectMode === 'warp') {
        if (PARAMS.baseline > 15) PARAMS.baseline = effectMode === 'orbit' ? 6.5 : 3;
      }
      // parallax accepts up to 60, no reset needed
    }
    if (isSplat) {
      motionBinding = motionFolder.addBinding(PARAMS, 'splatSwingAngle', {
        label: 'swing angle °',
        min: 1, max: 20, step: 0.5,
      });
    } else if (effectMode === 'parallax') {
      motionBinding = motionFolder.addBinding(PARAMS, 'baseline', {
        label: 'parallax shift',
        min: 3, max: 60, step: 1,
      });
    } else if (effectMode === 'warp') {
      motionBinding = motionFolder.addBinding(PARAMS, 'baseline', {
        label: 'amplitude °',
        min: 1, max: 15, step: 0.5,
      });
    } else {
      // orbit and fallback share the same binding
      motionBinding = motionFolder.addBinding(PARAMS, 'baseline', {
        label: 'baseline',
        min: 1, max: 15, step: 0.5,
      });
    }
  }


  // Draw a normalized depth array to a canvas as grayscale
  function drawDepthToCanvas(canvas, depth, width, height) {
    canvas.width = width;
    canvas.height = height;
    const ctx = canvas.getContext('2d');
    const img = ctx.createImageData(width, height);
    for (let i = 0; i < depth.length; i++) {
      const v = Math.round(depth[i] * 255);
      img.data[i * 4] = v;
      img.data[i * 4 + 1] = v;
      img.data[i * 4 + 2] = v;
      img.data[i * 4 + 3] = 255;
    }
    ctx.putImageData(img, 0, 0);
  }

  // Classic wigglegram sampling: `views` discrete viewpoints evenly spaced
  // across the baseline, played ping-pong (1-2-3-2-...) so the loop is seamless.
  // positions are normalized offsets in [-1, 1]; seq indexes into them.
  function buildViewSequence() {
    const n = Math.max(2, Math.round(PARAMS.views));
    const positions = Array.from({ length: n }, (_, v) => -1 + (2 * v) / (n - 1));
    const seq = Array.from({ length: n }, (_, v) => v);
    for (let v = n - 2; v >= 1; v--) seq.push(v);
    return { positions, seq };
  }

  // Shared 2D frame synthesis for depth-map sources. t is the normalized
  // viewpoint offset in [-1, 1].
  async function captureDepthMapFrame(t, mode, params, scaledSrc, scaledDepth) {
    const xOffset = params.baseline * t;
    const width = scaledSrc.width;
    const height = scaledSrc.height;
    let colorData;

    // Apply the flash to the source BEFORE warping so the lighting moves with
    // the subject; lighting the warped frame with the unwarped depth map tears
    // bright/dark fringes at depth edges as the view swings.
    const litSrc = applyFlash2D(scaledSrc.data, scaledDepth, width, height);

    if (mode === 'orbit') {
      colorData = generateFrameOrbit(litSrc, scaledDepth, xOffset, width, height);
    } else if (mode === 'warp') {
      colorData = generateFrameWarp(litSrc, scaledDepth, xOffset, width, height);
    } else {
      colorData = generateFrameParallax(litSrc, scaledDepth, xOffset, width, height);
    }

    return {
      colorData,
      depthArray: scaledDepth,
      width,
      height,
    };
  }

  class LuminanceDepthSource {
    constructor(srcImageData) {
      this.srcImageData = srcImageData;
    }

    renderToPane(canvas) {
      const depth = getDepthMap(this.srcImageData);
      drawDepthToCanvas(canvas, depth, this.srcImageData.width, this.srcImageData.height);
    }

    captureFrame(...args) { return captureDepthMapFrame(...args); }
  }

  class ImageDepthSource {
    constructor(depthImageData) {
      this.depthImageData = depthImageData;
    }

    renderToPane(canvas) {
      const width = canvas.width || this.depthImageData.width;
      const height = canvas.height || this.depthImageData.height;
      canvas.width = width;
      canvas.height = height;

      const rawCanvas = document.createElement('canvas');
      rawCanvas.width = this.depthImageData.width;
      rawCanvas.height = this.depthImageData.height;
      rawCanvas.getContext('2d').putImageData(this.depthImageData, 0, 0);

      const scaledCanvas = document.createElement('canvas');
      scaledCanvas.width = width;
      scaledCanvas.height = height;
      const scaledCtx = scaledCanvas.getContext('2d');
      scaledCtx.drawImage(rawCanvas, 0, 0, width, height);
      const scaledDepthData = scaledCtx.getImageData(0, 0, width, height);

      const invert = PARAMS.invertDepth;
      const smoothR = Math.min(PARAMS.bokehCoc, 4);
      let depth = computeLuminanceDepth(scaledDepthData, invert);
      depth = boxBlur(depth, width, height, smoothR);
      depth = boxBlur(depth, width, height, smoothR);

      drawDepthToCanvas(canvas, depth, width, height);
    }

    captureFrame(...args) { return captureDepthMapFrame(...args); }
  }

  // Parse ml-sharp PLY sidecar elements (extrinsic camera pose, intrinsic K
  // matrix, image size). Returns null for PLYs without them. Reads only the
  // header and the small tail elements — never the vertex block.
  async function parseSharpPlyMeta(file) {
    try {
      const headBuf = await file.slice(0, 4096).arrayBuffer();
      const headText = new TextDecoder().decode(headBuf);
      const endIdx = headText.indexOf('end_header');
      if (endIdx < 0) return null;
      const header = headText.slice(0, endIdx);
      if (!header.includes('element extrinsic') || !header.includes('element intrinsic')) return null;
      if (!header.includes('binary_little_endian')) return null;

      const sizeOf = { float: 4, double: 8, uint: 4, int: 4, ushort: 2, short: 2, uchar: 1, char: 1 };
      const elements = [];
      let cur = null;
      for (const raw of header.split('\n')) {
        const line = raw.trim();
        const em = line.match(/^element (\w+) (\d+)$/);
        if (em) { cur = { name: em[1], count: +em[2], rowBytes: 0 }; elements.push(cur); continue; }
        const pm = line.match(/^property (\w+) \w+$/);
        if (pm && cur) cur.rowBytes += sizeOf[pm[1]] || 4;
      }

      let offset = endIdx + 'end_header'.length + 1; // past trailing newline
      const byteOffsets = {};
      for (const el of elements) {
        byteOffsets[el.name] = offset;
        offset += el.count * el.rowBytes;
      }

      const readFloats = async (name, n) => {
        const start = byteOffsets[name];
        const buf = await file.slice(start, start + n * 4).arrayBuffer();
        return Array.from(new Float32Array(buf));
      };
      const extrinsic = await readFloats('extrinsic', 16);
      const intrinsic = await readFloats('intrinsic', 9);
      const sizeBuf = await file.slice(byteOffsets.image_size, byteOffsets.image_size + 8).arrayBuffer();
      const imageSize = Array.from(new Uint32Array(sizeBuf));

      // Only handle identity extrinsic (ml-sharp predicts in the source
      // camera's frame, so this is the normal case).
      const identity = [1,0,0,0, 0,1,0,0, 0,0,1,0, 0,0,0,1];
      const isIdentity = extrinsic.every((v, i) => Math.abs(v - identity[i]) < 1e-4);
      if (!isIdentity) return null;

      const fy = intrinsic[4];
      const imgH = imageSize[1];
      const fovDeg = (fy > 0 && imgH > 0) ? (2 * Math.atan((imgH / 2) / fy) * 180 / Math.PI) : null;
      return { fovDeg };
    } catch (e) {
      console.warn('parseSharpPlyMeta failed:', e);
      return null;
    }
  }

  class SplatDepthSource {
    constructor() {
      this.file = null;
      this.viewer = null;
      this.camera = null;
      this.renderer = null;
      this.basePos = null;
      this._sceneCenter = null;
      this.oscId = null;
      this._originalCanvas = null;
      this._glCanvas = null;
      this._lastMode = null;
      this._lastParams = null;
      this._compositor = null;
      this._THREE = null;
      // Free-orbit ("unlock rotate") state
      this._manualActive = false;
      this._manualAzimuth = 0;
      this._manualElevation = 0;
      this._manualDistance = null;
      this._manualRafId = null;
      this._manualListeners = null;
      this._wasManual = false;
    }

    stopOscillation() {
      if (this.oscId) { cancelAnimationFrame(this.oscId); this.oscId = null; }
    }

    // Orbit target: scene center plus any user pivot offset (same target used
    // by the auto-swing positionCamera()) so manual orbit and pivot picking
    // stay consistent with each other.
    _getOrbitTarget() {
      const sc = this._sceneCenter;
      return {
        x: (sc ? sc.x : 0) + PARAMS.splatOffsetX,
        y: (sc ? sc.y : 0) + PARAMS.splatOffsetY,
        z: sc ? sc.z : 0,
      };
    }

    positionCameraManual() {
      const t = this._getOrbitTarget();
      const dist = this._manualDistance || (this._autoFitDist || 3.0) * PARAMS.splatZoom;
      const az = this._manualAzimuth;
      const el = this._manualElevation;
      this.camera.position.set(
        t.x + dist * Math.cos(el) * Math.sin(az),
        t.y + dist * Math.sin(el),
        t.z + dist * Math.cos(el) * Math.cos(az)
      );
      this.camera.lookAt(t.x, t.y, t.z);
    }

    _startManualRenderLoop() {
      if (this._manualRafId) cancelAnimationFrame(this._manualRafId);
      const tick = () => {
        if (!this._manualActive) return;
        this.positionCameraManual();
        this._renderWithFlash();
        this._manualRafId = requestAnimationFrame(tick);
      };
      this._manualRafId = requestAnimationFrame(tick);
    }

    // Drag-to-orbit with the mouse; wheel to dolly in/out. Starts from
    // wherever the camera currently is so unlocking never causes a jump cut.
    enableManualOrbit() {
      if (this._manualActive || !this.camera || !this._glCanvas) return;
      this.stopOscillation();
      this._manualActive = true;

      const t = this._getOrbitTarget();
      const dx = this.camera.position.x - t.x;
      const dy = this.camera.position.y - t.y;
      const dz = this.camera.position.z - t.z;
      const dist = Math.sqrt(dx * dx + dy * dy + dz * dz) || (this._autoFitDist || 3.0);
      this._manualDistance = dist;
      this._manualAzimuth = Math.atan2(dx, dz);
      this._manualElevation = Math.asin(Math.max(-1, Math.min(1, dy / dist)));

      const canvas = this._glCanvas;
      canvas.style.cursor = 'grab';
      let dragging = false, lastX = 0, lastY = 0;

      const onDown = (e) => {
        dragging = true;
        lastX = e.clientX; lastY = e.clientY;
        canvas.style.cursor = 'grabbing';
        e.preventDefault();
      };
      const onMove = (e) => {
        if (!dragging) return;
        const dx2 = e.clientX - lastX;
        const dy2 = e.clientY - lastY;
        lastX = e.clientX; lastY = e.clientY;
        this._manualAzimuth -= dx2 * 0.006;
        this._manualElevation = Math.max(-1.45, Math.min(1.45, this._manualElevation + dy2 * 0.006));
      };
      const onUp = () => { dragging = false; canvas.style.cursor = 'grab'; };
      const onWheel = (e) => {
        e.preventDefault();
        this._manualDistance = Math.max(0.05, this._manualDistance * (1 + e.deltaY * 0.001));
      };

      canvas.addEventListener('pointerdown', onDown);
      window.addEventListener('pointermove', onMove);
      window.addEventListener('pointerup', onUp);
      canvas.addEventListener('wheel', onWheel, { passive: false });
      this._manualListeners = { onDown, onMove, onUp, onWheel };

      this._startManualRenderLoop();
    }

    disableManualOrbit() {
      if (!this._manualActive) return;
      this._manualActive = false;
      if (this._manualRafId) { cancelAnimationFrame(this._manualRafId); this._manualRafId = null; }
      const canvas = this._glCanvas;
      if (canvas && this._manualListeners) {
        canvas.removeEventListener('pointerdown', this._manualListeners.onDown);
        window.removeEventListener('pointermove', this._manualListeners.onMove);
        window.removeEventListener('pointerup', this._manualListeners.onUp);
        canvas.removeEventListener('wheel', this._manualListeners.onWheel);
      }
      this._manualListeners = null;
      if (canvas) canvas.style.cursor = '';
      // Freeze wherever the user ended up as the new swing baseline
      if (this.camera) this.basePos = this.camera.position.clone();
      this.startOscillation(this._lastMode || PARAMS.mode, this._lastParams || PARAMS);
    }

    // Called by the export pipeline: pause whichever camera driver is active
    // (auto-swing or free-orbit) without discarding manual-orbit state, so
    // generation always shoots from the current viewpoint.
    pauseForCapture() {
      this._wasManual = this._manualActive;
      if (this._manualActive) {
        if (this.camera) this.basePos = this.camera.position.clone();
        if (this._manualRafId) { cancelAnimationFrame(this._manualRafId); this._manualRafId = null; }
      } else {
        this.stopOscillation();
      }
    }

    resumeAfterCapture() {
      if (this._wasManual && this._manualActive) {
        this._startManualRenderLoop();
      } else if (!this._wasManual) {
        this.startOscillation(this._lastMode || PARAMS.mode, this._lastParams || PARAMS);
      }
    }

    // Hide the 3D view without unloading the splat (for the [depth]/[3D] toggle)
    deactivate() {
      this.stopOscillation();
      if (this._manualRafId) { cancelAnimationFrame(this._manualRafId); this._manualRafId = null; }
      if (this._glCanvas) this._glCanvas.style.display = 'none';
      if (this._originalCanvas) this._originalCanvas.style.display = '';
    }

    reactivate() {
      if (this._originalCanvas) this._originalCanvas.style.display = 'none';
      if (this._glCanvas) this._glCanvas.style.display = '';
      if (this._manualActive) {
        this._startManualRenderLoop();
      } else {
        this.startOscillation(this._lastMode || PARAMS.mode, this._lastParams || PARAMS);
      }
    }

    dispose() {
      this.stopOscillation();
      if (this._manualRafId) { cancelAnimationFrame(this._manualRafId); this._manualRafId = null; }
      if (this._glCanvas && this._manualListeners) {
        this._glCanvas.removeEventListener('pointerdown', this._manualListeners.onDown);
        window.removeEventListener('pointermove', this._manualListeners.onMove);
        window.removeEventListener('pointerup', this._manualListeners.onUp);
        this._glCanvas.removeEventListener('wheel', this._manualListeners.onWheel);
        this._manualListeners = null;
      }
      if (this._glCanvas && this._glCanvas.parentElement) {
        this._glCanvas.parentElement.removeChild(this._glCanvas);
      }
      this._glCanvas = null;
      if (this._originalCanvas) {
        this._originalCanvas.style.display = '';
        this._originalCanvas = null;
      }
      if (this._compositor) {
        this._compositor.renderTarget.dispose();
        this._compositor.material.dispose();
        this._compositor.quad.geometry.dispose();
        this._compositor = null;
      }
      if (this.viewer) { try { this.viewer.dispose(); } catch(e) {} this.viewer = null; }
      if (this.renderer) { this.renderer.dispose(); this.renderer = null; }
    }

    _ensureCompositor(w, h) {
      const THREE = this._THREE;
      if (!THREE || !this.renderer) return;
      if (this._compositor && this._compositor.width === w && this._compositor.height === h) return;
      if (this._compositor) {
        this._compositor.renderTarget.dispose();
        this._compositor.material.dispose();
        this._compositor.quad.geometry.dispose();
        this._compositor.scene.remove(this._compositor.scene.children[0]);
      }
      const depthTexture = new THREE.DepthTexture(w, h);
      depthTexture.type = THREE.UnsignedIntType;
      const renderTarget = new THREE.WebGLRenderTarget(w, h, { depthTexture, depthBuffer: true });
      const material = new THREE.ShaderMaterial({
        uniforms: {
          tDiffuse: { value: renderTarget.texture },
          tDepth: { value: depthTexture },
          cameraNear: { value: this.camera.near },
          cameraFar: { value: this.camera.far },
          flashEnabled: { value: false },
          flashIntensity: { value: 1.0 },
          flashFalloff: { value: 4.0 },
          flashWarmth: { value: 0.0 },
          flashVignette: { value: 1.0 },
          texelSize: { value: new THREE.Vector2(1 / w, 1 / h) },
        },
        vertexShader: `
          varying vec2 vUv;
          void main() {
            vUv = uv;
            gl_Position = vec4(position.xy, 0.0, 1.0);
          }
        `,
        fragmentShader: `
          uniform sampler2D tDiffuse;
          uniform sampler2D tDepth;
          uniform float cameraNear;
          uniform float cameraFar;
          uniform bool flashEnabled;
          uniform float flashIntensity;
          uniform float flashFalloff;
          uniform float flashWarmth;
          uniform float flashVignette;
          uniform vec2 texelSize;
          varying vec2 vUv;

          float linearizeDepth(float z) {
            float zNdc = z * 2.0 - 1.0;
            return (2.0 * cameraNear * cameraFar) / (cameraFar + cameraNear - zNdc * (cameraFar - cameraNear));
          }

          void main() {
            vec4 color = texture2D(tDiffuse, vUv);
            if (!flashEnabled) {
              gl_FragColor = color;
              return;
            }
            float depth = texture2D(tDepth, vUv).x;
            float dist = linearizeDepth(depth);
            float falloff = clamp(1.0 - dist / max(flashFalloff, 0.001), 0.0, 1.0);
            falloff = pow(falloff, 1.5);
            vec2 centered = vUv - 0.5;
            float vignette = clamp(1.0 - dot(centered, centered) * 1.5 * flashVignette, 0.0, 1.0);
            float light = falloff * vignette;
            // Flash exposure: lit areas boosted, unlit areas fall toward black.
            // strength fades the whole effect in over intensity 0..1 so 0 = no-op.
            float strength = clamp(flashIntensity, 0.0, 1.0);
            float ambient = 0.18;
            float exposure = mix(1.0, mix(ambient, 1.0 + flashIntensity, light), strength);
            vec3 warmColor = vec3(1.0 + flashWarmth * 0.25, 1.0, 1.0 - flashWarmth * 0.25);
            vec3 warm = mix(vec3(1.0), warmColor, light * strength);
            vec3 lit = color.rgb * exposure * warm;
            gl_FragColor = vec4(lit, color.a);
          }
        `,
      });
      const quad = new THREE.Mesh(new THREE.PlaneGeometry(2, 2), material);
      const scene = new THREE.Scene();
      scene.add(quad);
      const camera = new THREE.OrthographicCamera(-1, 1, 1, -1, 0, 1);
      this._compositor = { width: w, height: h, renderTarget, material, scene, camera, quad };
    }

    _ensurePickTarget(w, h) {
      const THREE = this._THREE;
      if (!THREE || !this.renderer) return;
      if (this._pickTarget && this._pickTarget.width === w && this._pickTarget.height === h) return;
      if (this._pickTarget) {
        this._pickTarget.depthRenderTarget.dispose();
        this._pickTarget.packTarget.dispose();
        this._pickTarget.material.dispose();
      }
      const depthTexture = new THREE.DepthTexture(w, h);
      depthTexture.type = THREE.UnsignedIntType;
      const depthRenderTarget = new THREE.WebGLRenderTarget(w, h, { depthTexture, depthBuffer: true });
      const packTarget = new THREE.WebGLRenderTarget(w, h);
      const material = new THREE.ShaderMaterial({
        uniforms: { tDepth: { value: depthTexture } },
        vertexShader: `
          varying vec2 vUv;
          void main() { vUv = uv; gl_Position = vec4(position.xy, 0.0, 1.0); }
        `,
        // Packs the raw depth-buffer value (0..1) into 16 bits across the R/G
        // channels so it survives an 8-bit-per-channel readPixels roundtrip.
        fragmentShader: `
          uniform sampler2D tDepth;
          varying vec2 vUv;
          void main() {
            float d = texture2D(tDepth, vUv).x;
            float shifted = d * 65535.0;
            float hi = floor(shifted / 256.0);
            float lo = shifted - hi * 256.0;
            gl_FragColor = vec4(hi / 255.0, lo / 255.0, 0.0, 1.0);
          }
        `,
      });
      const quad = new THREE.Mesh(new THREE.PlaneGeometry(2, 2), material);
      const pickScene = new THREE.Scene();
      pickScene.add(quad);
      const pickCamera = new THREE.OrthographicCamera(-1, 1, 1, -1, 0, 1);
      this._pickTarget = { width: w, height: h, depthRenderTarget, packTarget, material, pickScene, pickCamera };
    }

    // Reads the splat's depth at a canvas-space click point and converts it to
    // a world position, then re-centers the orbit pivot there WITHOUT moving
    // the camera — so the swing starts pivoting around whatever you clicked.
    pickPivotAt(clientX, clientY) {
      if (!this.viewer || !this.camera || !this.renderer || !this._THREE || !this._glCanvas) return;
      const THREE = this._THREE;
      const rect = this._glCanvas.getBoundingClientRect();
      const w = this._glCanvas.width;
      const h = this._glCanvas.height;
      const px = Math.max(0, Math.min(w - 1, Math.floor((clientX - rect.left) / rect.width * w)));
      const py = Math.max(0, Math.min(h - 1, Math.floor((clientY - rect.top) / rect.height * h)));

      this._ensurePickTarget(w, h);
      const { depthRenderTarget, packTarget, pickScene, pickCamera } = this._pickTarget;

      // Render the splats with real depth writes so the depth texture is populated
      const splatMat = this.viewer.splatMesh && this.viewer.splatMesh.material;
      this.renderer.setRenderTarget(depthRenderTarget);
      if (splatMat) splatMat.depthWrite = true;
      this.viewer.update();
      this.viewer.render();
      if (splatMat) splatMat.depthWrite = false;

      // Pack that depth into a target we can actually read back
      this.renderer.setRenderTarget(packTarget);
      this.renderer.render(pickScene, pickCamera);

      const buf = new Uint8Array(4);
      this.renderer.readRenderTargetPixels(packTarget, px, h - 1 - py, 1, 1, buf);
      this.renderer.setRenderTarget(null);

      const rawDepth = (buf[0] * 256 + buf[1]) / 65535;
      if (rawDepth > 0.9995) {
        setStatus('no splat there \u2014 click on a visible part of the subject', 'error');
        return;
      }

      const ndcX = (px / w) * 2 - 1;
      const ndcY = -((py / h) * 2 - 1);
      const ndcZ = rawDepth * 2 - 1;
      const worldPos = new THREE.Vector3(ndcX, ndcY, ndcZ).unproject(this.camera);

      const dist = this.camera.position.distanceTo(worldPos);
      this._sceneCenter = worldPos.clone();
      PARAMS.splatOffsetX = 0;
      PARAMS.splatOffsetY = 0;
      this._autoFitDist = dist / (PARAMS.splatZoom || 1);
      this.camera.lookAt(worldPos);
      this.basePos = this.camera.position.clone();
      if (this._lastMode) this.startOscillation(this._lastMode, this._lastParams);
      setStatus('pivot set', 'done');
    }

    _renderWithFlash() {
      if (!PARAMS.flashEnabled) {
        // Flash off: render directly to canvas (preserves MSAA and color output).
        this.renderer.setRenderTarget(null);
        this.viewer.update();
        this.viewer.render();
        return;
      }
      const w = this.renderer.domElement.width;
      const h = this.renderer.domElement.height;
      this._ensureCompositor(w, h);
      if (!this._compositor) {
        // Fallback: no compositor available, render straight to canvas.
        this.renderer.setRenderTarget(null);
        this.viewer.update();
        this.viewer.render();
        return;
      }
      const { renderTarget, material, scene, camera } = this._compositor;
      material.uniforms.flashEnabled.value = !!PARAMS.flashEnabled;
      material.uniforms.flashIntensity.value = PARAMS.flashIntensity;
      // Falloff is expressed in multiples of the camera-to-subject distance so
      // the same slider value works regardless of the splat's scene scale.
      material.uniforms.flashFalloff.value = PARAMS.flashFalloff * (this._autoFitDist || 3.0) * PARAMS.splatZoom;
      material.uniforms.flashWarmth.value = PARAMS.flashWarmth;
      material.uniforms.flashVignette.value = PARAMS.flashVignette;

      this.renderer.setRenderTarget(renderTarget);
      // Splats are alpha-blended and don't write depth by default, which leaves
      // the depth texture at the far plane; force depth writes for this pass so
      // the flash falloff has real per-pixel distances.
      const splatMat = this.viewer.splatMesh && this.viewer.splatMesh.material;
      if (splatMat) splatMat.depthWrite = true;
      this.viewer.update();
      this.viewer.render();
      if (splatMat) splatMat.depthWrite = false;

      this.renderer.setRenderTarget(null);
      this.renderer.render(scene, camera);
    }

    async load(file, paneCanvas) {
      this.stopOscillation();
      if (this.viewer) { try { this.viewer.dispose(); } catch(e) {} this.viewer = null; }
      if (this.renderer) { this.renderer.dispose(); this.renderer = null; }
      if (this._compositor) {
        this._compositor.renderTarget.dispose();
        this._compositor.material.dispose();
        this._compositor.quad.geometry.dispose();
        this._compositor = null;
      }

      this.file = file;

      // ml-sharp PLYs embed the source camera; null for generic splats
      const meta = await parseSharpPlyMeta(file);
      if (meta) console.log('[SplatDepthSource] ml-sharp camera meta:', meta);

      setStatus('loading splat libraries...', 'working');
      let THREE, GS3D;
      try {
        THREE = await import('three');
        this._THREE = THREE;
        GS3D = await import('@mkkellogg/gaussian-splats-3d');
      } catch (err) {
        console.error('splat library load failed:', err);
        setStatus('failed to load splat libraries — check console', 'error');
        return;
      }

      const container = paneCanvas.parentElement;
      const w = (container ? container.clientWidth : paneCanvas.clientWidth) || 800;
      const srcAspect = (typeof srcImageData !== 'undefined' && srcImageData) ? srcImageData.height / srcImageData.width : 0.6;
      const h = Math.max(Math.round(w * srcAspect), 300);
      if (this._originalCanvas && this._originalCanvas !== paneCanvas) {
        this._originalCanvas.style.display = '';
      }
      const glCanvas = document.createElement('canvas');
      glCanvas.width = w;
      glCanvas.height = h;
      glCanvas.style.cssText = 'display:block;width:100%;background:#000;';
      paneCanvas.style.display = 'none';
      if (this._glCanvas && this._glCanvas.parentElement) {
        this._glCanvas.parentElement.removeChild(this._glCanvas);
      }
      if (container) {
        container.appendChild(glCanvas);
      }
      this._originalCanvas = paneCanvas;
      this._glCanvas = glCanvas;

      glCanvas.addEventListener('click', (e) => {
        if (!pivotPickArmed) return;
        pivotPickArmed = false;
        glCanvas.style.cursor = '';
        this.pickPivotAt(e.clientX, e.clientY);
      });

      let renderer, camera, viewer;
      try {
        renderer = new THREE.WebGLRenderer({ canvas: glCanvas, antialias: true, preserveDrawingBuffer: true });
        renderer.setSize(w, h, false);
        camera = new THREE.PerspectiveCamera(60, w / h, 0.1, 500);
        camera.position.set(0, 0, 5);
        viewer = new GS3D.Viewer({
          selfDrivenMode: false,
          useBuiltInControls: false,
          sharedMemoryForWorkers: false,
          ignoreDevicePixelRatio: true,
          kernel2DSize: PARAMS.splatKernel2DSize,
          focalAdjustment: PARAMS.splatFocalAdjustment,
          antialiased: PARAMS.splatAntialiased,
          renderer,
          camera,
        });
      } catch (err) {
        if (this._glCanvas && this._glCanvas.parentElement) {
          this._glCanvas.parentElement.removeChild(this._glCanvas);
        }
        this._glCanvas = null;
        if (this._originalCanvas) {
          this._originalCanvas.style.display = '';
          this._originalCanvas = null;
        }
        console.error('splat viewer init failed:', err);
        setStatus('splat viewer init failed — check console', 'error');
        return;
      }

      const format = GS3D.SceneFormat?.Ply ?? 2;
      const blobUrl = URL.createObjectURL(file);
      setStatus('loading splat scene...', 'working');
      try {
        await viewer.addSplatScene(blobUrl, { format, splatAlphaRemovalThreshold: 5, rotation: [1, 0, 0, 0] });
        const splatMesh = viewer.getSplatMesh();
        // Poll until GS3D worker delivers splat data via update() loop
        let pollMs = 0;
        while (splatMesh.getSplatCount() === 0 && pollMs < 5000) {
          await new Promise(r => setTimeout(r, 100));
          viewer.update();
          pollMs += 100;
        }
        if (pollMs > 0) console.log('[SplatDepthSource] waited ' + pollMs + 'ms for splat data');
        let center = new THREE.Vector3(0, 0, 0);

        // Sample splat world-space positions
        const pts = [];
        const splatCount = splatMesh.getSplatCount();
        if (splatCount > 0) {
          try {
            const step = Math.max(1, Math.floor(splatCount / 500));
            for (let i = 0; i < splatCount; i += step) {
              const p = new THREE.Vector3();
              splatMesh.getSplatCenter(i, p, true);
              pts.push(p);
            }
          } catch(e) {
            console.warn('Could not sample splat positions:', e);
          }
        }

        let autoFitDist = 3.0; // fallback if no better estimate
        if (meta && pts.length > 0) {
          // ml-sharp splats live in the source photo's camera frame: the
          // original camera is at the origin looking along the Z axis. Center
          // the wiggle on the optical axis at the subject's depth (median z of
          // the points nearest the axis) — at zoom 1 this reproduces the source
          // photo's framing exactly.
          if (meta.fovDeg) {
            camera.fov = meta.fovDeg;
            camera.updateProjectionMatrix();
          }
          const byRadial = pts.slice().sort((a, b) => (a.x*a.x + a.y*a.y) - (b.x*b.x + b.y*b.y));
          const inner = byRadial.slice(0, Math.max(8, byRadial.length >> 2));
          const zs = inner.map(p => p.z).sort((a, b) => a - b);
          const zMed = zs[zs.length >> 1];
          center.set(0, 0, zMed);
          autoFitDist = Math.abs(zMed) || 3.0;
        } else if (pts.length > 0) {
          // Generic PLY: robust bbox (outliers filtered at 3x RMS from centroid)
          const centroid = new THREE.Vector3();
          for (const p of pts) centroid.add(p);
          centroid.divideScalar(pts.length);
          let sumSq = 0;
          for (const p of pts) sumSq += p.distanceToSquared(centroid);
          const maxDist = Math.max(Math.sqrt(sumSq / pts.length) * 3, 0.01);
          const bbox = new THREE.Box3();
          let inlierSumY = 0, inlierCount = 0;
          for (const p of pts) {
            if (p.distanceTo(centroid) <= maxDist) {
              bbox.expandByPoint(p);
              inlierSumY += p.y;
              inlierCount++;
            }
          }
          if (!bbox.isEmpty()) {
            bbox.getCenter(center);
            // Mean Y of inliers beats bbox midpoint (skewed by sparse sky splats)
            if (inlierCount > 0) center.y = inlierSumY / inlierCount;
            const sphere = new THREE.Sphere();
            bbox.getBoundingSphere(sphere);
            if (sphere.radius > 0) {
              const fovRad = (Math.PI / 180) * camera.fov;
              autoFitDist = sphere.radius / Math.sin(fovRad / 2);
            }
          }
        } else {
          console.warn('SplatDepthSource: no splat samples, using fallback autoFitDist=3.0');
        }
        this._autoFitDist = autoFitDist;
        const distance = autoFitDist * PARAMS.splatZoom;
        camera.position.set(center.x, center.y, center.z + distance);
        camera.lookAt(center.x, center.y, center.z);
        this.basePos = camera.position.clone();
        this._sceneCenter = center.clone();
        console.log('[SplatDepthSource] camera auto-fit: center=(' + center.x.toFixed(3) + ',' + center.y.toFixed(3) + ',' + center.z.toFixed(3) + ') autoFitDist=' + autoFitDist.toFixed(3) + ' distance=' + distance.toFixed(3) + ' camFov=' + camera.fov.toFixed(1));
      } catch (err) {
        if (this._glCanvas && this._glCanvas.parentElement) {
          this._glCanvas.parentElement.removeChild(this._glCanvas);
        }
        this._glCanvas = null;
        if (this._originalCanvas) {
          this._originalCanvas.style.display = '';
          this._originalCanvas = null;
        }
        console.error('splat scene load failed:', err);
        setStatus('failed to load .ply: ' + err.message, 'error');
        URL.revokeObjectURL(blobUrl);
        return;
      }
      URL.revokeObjectURL(blobUrl);

      this.viewer = viewer;
      this.camera = camera;
      this.renderer = renderer;
      this.basePos = camera.position.clone();

      setStatus('splat loaded', 'done');
      if (this._glCanvas) this._glCanvas.style.display = '';
      PARAMS.splatUnlocked = false;
      if (unlockBinding) unlockBinding.refresh();
      this.startOscillation(PARAMS.mode, PARAMS);
    }

    repositionCamera(zoomMultiplier) {
      if (!this.camera) return;
      const center = this._sceneCenter || { x: 0, y: 0, z: 0 };
      const distance = (this._autoFitDist || 3.0) * zoomMultiplier;
      this.camera.position.set(center.x + PARAMS.splatOffsetX, center.y + PARAMS.splatOffsetY, center.z + distance);
      this.camera.lookAt(center.x + PARAMS.splatOffsetX, center.y + PARAMS.splatOffsetY, center.z);
      this.basePos = this.camera.position.clone();
      if (this._lastMode && this._lastParams) {
        this.startOscillation(this._lastMode, this._lastParams);
      }
    }

    positionCamera(mode, angle, params) {
      // Orbit around the look-at target (scene center + user offset) so the
      // swing stays centered on what the camera is pointed at.
      const sc = this._sceneCenter;
      const tx = (sc ? sc.x : 0) + PARAMS.splatOffsetX;
      const ty = (sc ? sc.y : 0) + PARAMS.splatOffsetY;
      const tz = sc ? sc.z : 0;
      const dist = this.basePos
        ? Math.hypot(this.basePos.x - tx, this.basePos.y - ty, this.basePos.z - tz)
        : (this._autoFitDist || 3.0);
      this.camera.position.x = tx + Math.sin(angle) * dist;
      this.camera.position.y = this.basePos ? this.basePos.y : ty;
      this.camera.position.z = tz + Math.cos(angle) * dist;
      this.camera.lookAt(tx, ty, tz);
    }

    startOscillation(mode, params) {
      this.stopOscillation();
      if (!this.viewer || !this.camera) return;
      this._lastMode = mode;
      this._lastParams = params;
      // Smooth sine sweep for the live view; the generated output snaps
      // between discrete views (see buildViewSequence).
      const startTime = performance.now();
      const tick = () => {
        const t = (performance.now() - startTime) / 1000;
        const angle = Math.sin(t * Math.PI / 2) * (PARAMS.splatSwingAngle * Math.PI / 180);
        this.positionCamera(mode, angle, params);
        this._renderWithFlash();
        this.oscId = requestAnimationFrame(tick);
      };
      this.oscId = requestAnimationFrame(tick);
    }

    async captureFrame(t, mode, params, scaledSrc, scaledDepth) {
      if (!this.viewer || !this.camera || !this.renderer) return null;

      const w = this.renderer.domElement.width;
      const h = this.renderer.domElement.height;

      const angle = t * (PARAMS.splatSwingAngle * Math.PI / 180);
      this.positionCamera(mode, angle, params);

      // Settle splat sort worker before capture (6 ticks). rAF doesn't fire
      // in hidden tabs, so race it against a timeout to avoid hanging.
      for (let i = 0; i < 6; i++) {
        this.viewer.update();
        await new Promise(r => {
          const raf = requestAnimationFrame(() => { clearTimeout(tid); r(); });
          const tid = setTimeout(() => { cancelAnimationFrame(raf); r(); }, 60);
        });
      }

      // Render color (with flash compositing) to default framebuffer
      this._renderWithFlash();

      // Read color pixels (WebGL reads bottom-to-top, needs flip)
      const gl = this.renderer.getContext();
      const colorPixelsRaw = new Uint8ClampedArray(w * h * 4);
      gl.readPixels(0, 0, w, h, gl.RGBA, gl.UNSIGNED_BYTE, colorPixelsRaw);

      // Flip colorPixels vertically
      const colorData = new Uint8ClampedArray(w * h * 4);
      for (let y = 0; y < h; y++) {
        const srcRow = (h - 1 - y) * w * 4;
        const dstRow = y * w * 4;
        colorData.set(colorPixelsRaw.subarray(srcRow, srcRow + w * 4), dstRow);
      }

      // No bokeh depth in 3D mode — the splat renderer handles perspective correctly.
      const depthArray = new Float32Array(w * h);

      return { colorData, depthArray, width: w, height: h };
    }
  }

  try {
    setupTweakpane();
    console.log('[wigglegram] tweakpane ready');

  // ─── FILE UPLOAD HANDLERS ──────────────────────────────────────────────────
  document.getElementById('fileInput').addEventListener('change', (e) => {
    if (e.target.files[0]) loadSourceImage(e.target.files[0]);
  });
  document.getElementById('splatDepthBtn').addEventListener('click', switchToDepthView);
  document.getElementById('splat3DBtn').addEventListener('click', switchTo3DView);
  console.log('[wigglegram] event listeners registered');

  document.getElementById('depthSourceInput').addEventListener('change', (e) => {
    const file = e.target.files[0];
    if (!file || !srcImageData) return;

    const depthSourceBtn = document.getElementById('depthSourceBtn');
    const depthPaneCanvas = document.getElementById('depthCanvas');

    if (file.name.toLowerCase().endsWith('.ply')) {
      loadSplatFile(file);
      return;
    }

    const img = new Image();
    img.onload = () => {
      const sw = srcImageData.width;
      const sh = srcImageData.height;
      const tmp = document.createElement('canvas');
      tmp.width = sw;
      tmp.height = sh;
      const ctx = tmp.getContext('2d');
      ctx.drawImage(img, 0, 0, sw, sh);
      const imageData = ctx.getImageData(0, 0, sw, sh);
      disposeSplat();
      activeDepthSource = new ImageDepthSource(imageData);
      activeDepthSource.renderToPane(depthPaneCanvas);
      if (depthFolder) depthFolder.hidden = false;
      if (splatFolder) splatFolder.hidden = true;
      if (flashFolder) flashFolder.hidden = false;
      updateMotionBinding(PARAMS.mode, false);
      document.getElementById('splatModeToggle').classList.add('visible');
      document.getElementById('splatDepthBtn').classList.add('active');
      document.getElementById('splatDepthBtn').classList.remove('disabled');
      document.getElementById('splat3DBtn').classList.remove('active');
      document.getElementById('splat3DBtn').classList.add('disabled');
      updateDepthPaneLabel('depth (custom: ' + file.name + ')');
      depthSourceBtn.querySelector('.label-text').textContent = file.name;
      depthSourceBtn.classList.add('loaded');
      schedulePreviewRebuild();
    };
    img.src = URL.createObjectURL(file);
  });

  // ─── IMAGE LOADING ─────────────────────────────────────────────────────────
  } catch (initErr) {
    console.error('Module initialization error:', initErr);
    const statusEl = document.getElementById('status');
    if (statusEl) statusEl.textContent = 'Init error: ' + (initErr?.message || String(initErr));
  }

  function loadSourceImage(file) {
    srcFile = file;
    const img = new Image();
    img.onload = () => {
      try {
        const canvas = document.getElementById('srcCanvas');
        canvas.width = img.width;
        canvas.height = img.height;
        const ctx = canvas.getContext('2d');
        ctx.drawImage(img, 0, 0);
        srcImageData = ctx.getImageData(0, 0, img.width, img.height);
        disposeSplat();
        activeDepthSource = new LuminanceDepthSource(srcImageData);
        if (splatFolder) splatFolder.hidden = true;
        if (flashFolder) flashFolder.hidden = false;
        if (depthFolder) depthFolder.hidden = true;
        document.getElementById('splatModeToggle').classList.remove('visible');
        activeDepthSource.renderToPane(document.getElementById('depthCanvas'));
        updateMotionBinding(PARAMS.mode, false);
        updateDepthPaneLabel('depth (luminance)');

        document.getElementById('previews').classList.add('visible');
        document.getElementById('generateBtn').disabled = false;
        { const sb = document.getElementById('sharpBtn'); if (sb && !sharpBusy) sb.disabled = false; }

        // Update source upload button
        const btn = document.getElementById('sourceUploadBtn');
        btn.classList.add('loaded');
        btn.querySelector('.label-text').textContent = file.name;

        // Reset depth upload button
        const depthBtn = document.getElementById('depthSourceBtn');
        depthBtn.classList.remove('loaded');
        depthBtn.querySelector('.label-text').textContent = 'Upload Depth Source (optional)';
        document.getElementById('depthSourceInput').value = '';

        setStatus('ready  \u00b7  ' + img.width + '\u00d7' + img.height, '');

        schedulePreviewRebuild();
        estimateAIDepth(canvas);
      } catch(err) {
        console.error('loadSourceImage onload error:', err);
      }
    };
    img.src = URL.createObjectURL(file);
  }

  // \u2500\u2500\u2500 SPLAT FILE LOADING (shared by upload handler and companion) \u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500
  // The [depth]/[3D] toggle keeps both sources alive: splatSource holds the
  // loaded splat while a depth-map view is showing, savedDepthSource holds the
  // depth-map source while the 3D view is showing.
  let splatSource = null;
  let savedDepthSource = null;
  let savedDepthLabel = 'depth (luminance)';

  function disposeSplat() {
    if (activeDepthSource instanceof SplatDepthSource) activeDepthSource.dispose();
    if (splatSource && splatSource !== activeDepthSource) {
      try { splatSource.dispose(); } catch (e) {}
    }
    splatSource = null;
    savedDepthSource = null;
  }

  function loadSplatFile(file) {
    const depthSourceBtn = document.getElementById('depthSourceBtn');
    const depthPaneCanvas = document.getElementById('depthCanvas');
    // Remember the current depth-map source so [depth] can switch back to it
    if (!(activeDepthSource instanceof SplatDepthSource)) {
      savedDepthSource = activeDepthSource;
      savedDepthLabel = document.getElementById('depthPaneLabel').textContent;
    }
    updateDepthPaneLabel('splat (loading...)');
    depthSourceBtn.querySelector('.label-text').textContent = file.name;
    depthSourceBtn.classList.add('loaded');
    if (splatSource) { try { splatSource.dispose(); } catch (e) {} }
    const splatSrc = new SplatDepthSource();
    splatSource = splatSrc;
    activeDepthSource = splatSrc;
    hidePreview();
    setStatus('loading splat...', 'working');
    splatSrc.load(file, depthPaneCanvas).then(() => {
      updateDepthPaneLabel('splat (3D)');
      document.getElementById('splatModeToggle').classList.add('visible');
      const depthBtn = document.getElementById('splatDepthBtn');
      depthBtn.classList.remove('active');
      depthBtn.classList.toggle('disabled', !savedDepthSource);
      document.getElementById('splat3DBtn').classList.add('active');
      document.getElementById('splat3DBtn').classList.remove('disabled');
      if (depthFolder) depthFolder.hidden = true;
      if (splatFolder) splatFolder.hidden = false;
      if (flashFolder) flashFolder.hidden = false;
      updateMotionBinding(null, true);
    }).catch(err => {
      console.error('splat load error:', err);
      setStatus('splat load failed \u2014 check console', 'error');
    });
  }

  function switchToDepthView() {
    if (!(activeDepthSource instanceof SplatDepthSource) || !savedDepthSource) return;
    pivotPickArmed = false;
    activeDepthSource.deactivate();
    activeDepthSource = savedDepthSource;
    activeDepthSource.renderToPane(document.getElementById('depthCanvas'));
    if (depthFolder) depthFolder.hidden = !(activeDepthSource instanceof ImageDepthSource);
    if (splatFolder) splatFolder.hidden = true;
    if (flashFolder) flashFolder.hidden = false;
    updateMotionBinding(PARAMS.mode, false);
    updateDepthPaneLabel(savedDepthLabel);
    document.getElementById('splatDepthBtn').classList.add('active');
    document.getElementById('splat3DBtn').classList.remove('active');
    schedulePreviewRebuild();
  }

  function switchTo3DView() {
    if (!splatSource || activeDepthSource === splatSource) return;
    savedDepthSource = activeDepthSource;
    savedDepthLabel = document.getElementById('depthPaneLabel').textContent;
    activeDepthSource = splatSource;
    splatSource.reactivate();
    hidePreview();
    if (depthFolder) depthFolder.hidden = true;
    if (splatFolder) splatFolder.hidden = false;
    if (flashFolder) flashFolder.hidden = false;
    updateMotionBinding(null, true);
    updateDepthPaneLabel('splat (3D)');
    document.getElementById('splatDepthBtn').classList.remove('active');
    document.getElementById('splat3DBtn').classList.add('active');
  }

  // \u2500\u2500\u2500 ML-SHARP COMPANION (local splat generation server) \u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500
  // Run `python wigglegram-companion.py` alongside the app; when detected, a
  // "Generate Splat" button appears that turns the source photo into a .ply.
  const COMPANION_URL = 'http://127.0.0.1:8765';
  let companionBusy = false;
  let companionAvailable = false;

  (async function detectCompanion() {
    try {
      const ctrl = new AbortController();
      const timer = setTimeout(() => ctrl.abort(), 2000);
      const resp = await fetch(COMPANION_URL + '/health', { signal: ctrl.signal });
      clearTimeout(timer);
      const info = await resp.json();
      if (info.ok) {
        companionAvailable = true;
        document.getElementById('companionBtn').style.display = '';
        console.log('[wigglegram] companion detected (device: ' + info.device + ') \u2014 DA3 depth + ml-sharp splats enabled');
      }
    } catch (e) {
      // companion not running \u2014 button stays hidden, depth uses in-browser model
    }
  })();

  // Companion DA3 depth: returns ImageData at source resolution, or null
  async function companionDepth(srcCanvas) {
    const blob = await new Promise(r => srcCanvas.toBlob(r, 'image/png'));
    const resp = await fetch(COMPANION_URL + '/depth', {
      method: 'POST',
      headers: { 'Content-Type': 'image/png' },
      body: blob,
    });
    if (!resp.ok) throw new Error('companion depth error ' + resp.status);
    const bmp = await createImageBitmap(await resp.blob());
    const c = document.createElement('canvas');
    c.width = srcCanvas.width;
    c.height = srcCanvas.height;
    const ctx = c.getContext('2d');
    ctx.drawImage(bmp, 0, 0, c.width, c.height);
    return ctx.getImageData(0, 0, c.width, c.height);
  }

  window.generateSplatViaCompanion = async function() {
    if (!srcFile || companionBusy) {
      if (!srcFile) setStatus('load a source image first', 'error');
      return;
    }
    companionBusy = true;
    const btn = document.getElementById('companionBtn');
    btn.disabled = true;
    btn.querySelector('.label-text').textContent = 'Generating splat... (~1 min)';
    setStatus('generating splat via ml-sharp...', 'working');
    try {
      const resp = await fetch(COMPANION_URL + '/predict', {
        method: 'POST',
        headers: { 'Content-Type': srcFile.type || 'image/jpeg' },
        body: srcFile,
      });
      if (!resp.ok) {
        let msg = 'companion error ' + resp.status;
        try { msg = (await resp.json()).error || msg; } catch (e2) {}
        throw new Error(msg);
      }
      const blob = await resp.blob();
      const baseName = srcFile.name.replace(/\.[^.]+$/, '');
      loadSplatFile(new File([blob], baseName + '.ply'));
    } catch (err) {
      console.error('companion splat generation failed:', err);
      setStatus('splat generation failed: ' + err.message, 'error');
    } finally {
      companionBusy = false;
      btn.disabled = false;
      btn.querySelector('.label-text').textContent = 'Generate Splat (local companion)';
    }
  };

  // ─── SHARP IN-BROWSER (ONNX Runtime Web + WebGPU) ──────────────────────────
  // Photo → Apple SHARP (single-image 3D Gaussian splat) entirely on the user's
  // GPU, then handed to loadSplatFile() exactly like an uploaded ml-sharp .ply.
  // Weights come straight from Hugging Face and are kept in Cache Storage.
  // Test switches via the page address, e.g.  ?ort=1.27.0&opt=basic&df=1&variant=fp32
  //   ort=<x.y.z>   onnxruntime-web version     opt=disabled|basic|extended|all   graph optimisation
  //   df=<number>   force the disparity_factor   variant=fp16|fp32                 force the model file
  const sharpQuery = new URLSearchParams(location.search);
  const sharpOpt = ['disabled', 'basic', 'extended', 'all'].includes(sharpQuery.get('opt')) ? sharpQuery.get('opt') : 'all';
  const sharpOrtVer = /^\d+\.\d+\.\d+(-[\w.]+)?$/.test(sharpQuery.get('ort') || '') ? sharpQuery.get('ort') : '1.27.0';
  const sharpDfForce = Number(sharpQuery.get('df')) > 0 ? Number(sharpQuery.get('df')) : null;
  const sharpVariantForce = ['fp16', 'fp32'].includes(sharpQuery.get('variant')) ? sharpQuery.get('variant') : null;
  const SHARP = {
    ORT_VERSION: sharpOrtVer, // default matches the working demo lockfile; override with ?ort=
    HF_BASE: 'https://huggingface.co/sentiantai/sharp-onnx-webgpu-weights/resolve/main/',
    VARIANTS: {
      fp16: { graph: 'sharp_web_predictor_fp16.onnx', sizeLabel: '1.2 GB', approxBytes: 1.2e9 },
      fp32: { graph: 'sharp_web_predictor.onnx',      sizeLabel: '2.5 GB', approxBytes: 2.5e9 },
    },
    CACHE_NAME: 'synthwiggle-sharp-v1',
    SIZE: 1536,        // model's fixed square input
    FOCAL_MM_35: 30,   // ml-sharp's default when a photo has no focal-length metadata
  };
  let sharpSession = null;
  let sharpSessionKey = null;
  let sharpOrt = null;
  let sharpBusy = false;
  let sharpDownloading = false;
  let sharpAbort = null;
  let sharpPlyFile = null;
  let sharpLastReport = '';
  let sharpMeta = {};
  const $s = (id) => document.getElementById(id);
  const sharpYield = () => new Promise((r) => setTimeout(r, 0));

  // ── half-float helpers (fp16 models may want / return float16 tensors) ──
  const _hf32 = new Float32Array(1);
  const _hi32 = new Int32Array(_hf32.buffer);
  function toHalfBits(val) {
    _hf32[0] = val;
    const x = _hi32[0];
    let bits = (x >> 16) & 0x8000;
    let m = (x >> 12) & 0x07ff;
    const e = (x >> 23) & 0xff;
    if (e < 103) return bits;
    if (e > 142) { bits |= 0x7c00; bits |= ((e === 255) ? 0 : 1) && (x & 0x007fffff); return bits; }
    if (e < 113) { m |= 0x0800; bits |= (m >> (114 - e)) + ((m >> (113 - e)) & 1); return bits; }
    bits |= ((e - 112) << 10) | (m >> 1);
    bits += m & 1;
    return bits;
  }
  let _halfTable = null;
  function halfTable() {
    if (_halfTable) return _halfTable;
    _halfTable = new Float32Array(65536);
    for (let h = 0; h < 65536; h++) {
      const s = (h & 0x8000) ? -1 : 1, e = (h >> 10) & 0x1f, f = h & 0x03ff;
      _halfTable[h] = e === 0 ? s * Math.pow(2, -14) * (f / 1024)
        : e === 31 ? (f ? NaN : s * Infinity)
        : s * Math.pow(2, e - 15) * (1 + f / 1024);
    }
    return _halfTable;
  }

  // ── splash UI ──
  function sharpOpen(open) { $s('sharpOverlay').classList.toggle('open', open); }
  function sharpStage(text) { $s('sharpStage').textContent = text; }
  function sharpProgress(frac, left, right) {
    const bar = $s('sharpBar'), fill = $s('sharpBarFill');
    if (frac == null) { bar.classList.add('indeterminate'); fill.style.width = ''; }
    else { bar.classList.remove('indeterminate'); fill.style.width = (Math.max(0, Math.min(1, frac)) * 100) + '%'; }
    $s('sharpMetaL').textContent = left || '';
    $s('sharpMetaR').textContent = right || '';
  }
  function sharpDiag(text) {
    const el = $s('sharpDiag');
    el.textContent = text || '';
    el.hidden = !text;
  }
  function sharpSetCancelLabel(text) { $s('sharpCancel').textContent = text; }
  function sharpRenderChecks(cap) {
    const v = cap.f16 ? SHARP.VARIANTS.fp16 : SHARP.VARIANTS.fp32;
    const items = [];
    items.push(cap.webgpu
      ? { state: 'ok', text: 'WebGPU found' + (cap.adapterName ? ' (' + cap.adapterName + ')' : '') + '.' }
      : { state: 'bad', text: 'No WebGPU. This step needs Chrome or Edge on a desktop computer, kept up to date. Check chrome://gpu; on Linux you may also need chrome://flags/#enable-unsafe-webgpu.' });
    if (cap.webgpu) {
      items.push(cap.f16
        ? { state: 'ok', text: 'Half-precision shaders supported, so the smaller ' + v.sizeLabel + ' model is used.' }
        : { state: 'warn', text: 'Your GPU has no half-precision shaders, so the larger ' + v.sizeLabel + ' model is needed. It wants 8 GB+ of RAM and may fail on weaker machines.' });
    }
    items.push({ state: 'info', text: 'The download happens once. The model is kept in your browser cache, so later runs start in seconds.' });
    items.push({ state: 'info', text: 'Your photo stays on your computer. Only the model file comes from Hugging Face.' });
    items.push({ state: 'info', text: 'Keep this tab open and in front while it works, and close other heavy tabs if you can.' });
    const ul = $s('sharpChecks');
    ul.innerHTML = '';
    for (const it of items) {
      const li = document.createElement('li');
      li.dataset.state = it.state;
      li.textContent = it.text;
      ul.appendChild(li);
    }
  }

  // ── capability detection ──
  async function sharpDetect() {
    const out = { webgpu: false, f16: false, adapterName: '', reason: '' };
    if (!navigator.gpu) { out.reason = 'navigator.gpu is not defined'; return out; }
    try {
      const adapter = await navigator.gpu.requestAdapter();
      if (!adapter) { out.reason = 'no GPU adapter'; return out; }
      out.webgpu = true;
      out.f16 = adapter.features.has('shader-f16');
      let info = adapter.info || null;
      if (!info && adapter.requestAdapterInfo) { try { info = await adapter.requestAdapterInfo(); } catch (e) {} }
      if (info) out.adapterName = [info.vendor, info.architecture].filter(Boolean).join(' ');
    } catch (e) { out.reason = e.message || String(e); }
    return out;
  }

  // ── download with progress + Cache Storage ──
  async function sharpFetchBytes(url, label, signal, onProgress) {
    let cache = null;
    try { if ('caches' in window) cache = await caches.open(SHARP.CACHE_NAME); } catch (e) {}
    if (cache) {
      const hit = await cache.match(url);
      if (hit) {
        onProgress({ cached: true, loaded: 0, total: 0, label });
        return new Uint8Array(await hit.arrayBuffer());
      }
    }
    const resp = await fetch(url, { signal });
    if (!resp.ok) throw new Error('Download failed (' + resp.status + ') for ' + label);
    const total = Number(resp.headers.get('content-length')) || 0;
    const reader = resp.body.getReader();
    let out = total ? new Uint8Array(total) : null;
    const chunks = [];
    let loaded = 0;
    const t0 = performance.now();
    for (;;) {
      const { done, value } = await reader.read();
      if (done) break;
      if (out) out.set(value, loaded); else chunks.push(value);
      loaded += value.length;
      onProgress({ cached: false, loaded, total, label, mbps: loaded / 1e6 / Math.max(0.001, (performance.now() - t0) / 1000) });
    }
    if (!out) {
      out = new Uint8Array(loaded);
      let o = 0;
      for (const c of chunks) { out.set(c, o); o += c.length; }
    } else if (loaded !== total) {
      throw new Error('Download incomplete for ' + label + ' (' + loaded + ' of ' + total + ' bytes)');
    }
    if (cache) {
      try { await cache.put(url, new Response(out, { headers: { 'Content-Type': 'application/octet-stream' } })); }
      catch (e) { console.warn('[sharp] could not cache ' + label + ' (it will re-download next time):', e); }
    }
    return out;
  }

  // ── ONNX Runtime Web (loaded lazily, only when SHARP is used) ──
  async function sharpLoadOrt() {
    if (sharpOrt) return sharpOrt;
    const base = 'https://cdn.jsdelivr.net/npm/onnxruntime-web@' + SHARP.ORT_VERSION + '/dist/';
    const ort = await import(base + 'ort.webgpu.min.mjs');
    ort.env.wasm.wasmPaths = base;
    ort.env.wasm.numThreads = 1; // GitHub Pages isn't cross-origin isolated
    sharpOrt = ort;
    return ort;
  }

  // The .onnx graph records the filename of its external-data sidecar; find it
  // instead of guessing so a renamed upload doesn't break loading.
  function sharpFindDataName(graphBytes) {
    const txt = new TextDecoder('latin1').decode(graphBytes);
    const m = txt.match(/[A-Za-z0-9_.\-]+\.onnx\.data/);
    return m ? m[0] : null;
  }

  const fmtMB = (b) => (b / 1e6).toFixed(b >= 1e8 ? 0 : 1) + ' MB';
  function fmtEta(sec) {
    if (!isFinite(sec) || sec < 0) return '';
    if (sec < 90) return Math.max(1, Math.round(sec)) + ' s left';
    return Math.round(sec / 60) + ' min left';
  }

  async function sharpGetSession(cap, signal) {
    const key = sharpVariantForce || (cap.f16 ? 'fp16' : 'fp32');
    if (sharpSession && sharpSessionKey === key) return sharpSession;
    const v = SHARP.VARIANTS[key];

    sharpStage('Loading the ONNX runtime…');
    sharpProgress(null, '', '');
    const ort = await sharpLoadOrt();

    sharpDownloading = true;
    sharpSetCancelLabel('cancel');
    let graph, data;
    try {
      graph = await sharpFetchBytes(SHARP.HF_BASE + v.graph, 'model graph', signal, () => {});
      data = await sharpFetchBytes(SHARP.HF_BASE + v.graph + '.data', 'model weights', signal, (p) => {
        if (p.cached) {
          sharpStage('Loading the model from your browser cache…');
          sharpProgress(null, 'cached from an earlier run', '');
          return;
        }
        const total = p.total || v.approxBytes;
        sharpStage('Downloading the SHARP model (' + v.sizeLabel + ', first run only)');
        const eta = p.mbps > 0 ? fmtEta((total - p.loaded) / (p.mbps * 1e6)) : '';
        sharpProgress(p.loaded / total, fmtMB(p.loaded) + ' of ' + fmtMB(total),
          (p.mbps ? p.mbps.toFixed(1) + ' MB/s' : '') + (eta ? '  ·  ' + eta : ''));
      });
    } finally {
      sharpDownloading = false;
      sharpSetCancelLabel('hide');
    }

    sharpStage('Starting the model on your GPU (the first start can take a minute)…');
    sharpProgress(null, '', '');
    await sharpYield();
    const dataName = sharpFindDataName(graph) || (v.graph + '.data');
    let session;
    try {
      session = await ort.InferenceSession.create(graph, {
        executionProviders: ['webgpu'],
        externalData: [{ path: dataName, data }],
        graphOptimizationLevel: sharpOpt,
      });
    } catch (e) {
      throw new Error('Could not start the model: ' + (e && e.message ? e.message : e));
    }
    console.log('[sharp] session ready (' + key + ') inputs:', session.inputNames, 'outputs:', session.outputNames);
    sharpSession = session;
    sharpSessionKey = key;
    const inMeta = (n) => {
      try {
        const md = session.inputMetadata;
        const arr = Array.isArray(md) ? md : Object.values(md || {});
        const m = arr.find((x) => x && x.name === n);
        return n + (m && m.type ? '(' + m.type + ')' : '');
      } catch (e) { return n; }
    };
    sharpMeta = {
      variant: key, ort: SHARP.ORT_VERSION, opt: sharpOpt,
      adapter: cap.adapterName || 'unknown', f16: cap.f16,
      inputs: session.inputNames.map(inMeta).join(', '),
      forced: [sharpVariantForce && 'variant', sharpDfForce && 'df', sharpQuery.get('ort') && 'ort', sharpQuery.get('opt') && 'opt'].filter(Boolean),
    };
    return session;
  }

  // ── pre-processing: photo → 1536×1536 CHW float [0,1] ──
  function sharpPrepareImage(srcCanvas) {
    const S = SHARP.SIZE;
    const c = document.createElement('canvas');
    c.width = S; c.height = S;
    const ctx = c.getContext('2d', { willReadFrequently: true });
    ctx.imageSmoothingEnabled = true;
    ctx.imageSmoothingQuality = 'high';
    ctx.drawImage(srcCanvas, 0, 0, S, S);
    const px = ctx.getImageData(0, 0, S, S).data;
    const plane = S * S;
    const chw = new Float32Array(3 * plane);
    for (let i = 0; i < plane; i++) {
      chw[i] = px[i * 4] / 255;
      chw[plane + i] = px[i * 4 + 1] / 255;
      chw[2 * plane + i] = px[i * 4 + 2] / 255;
    }
    return chw;
  }

  // ── inference ──
  async function sharpRun(session, ort, chw, disparity) {
    const S = SHARP.SIZE;
    const names = session.inputNames;
    const imgName = names.find((n) => /image/i.test(n)) || names[0];
    const dispName = names.find((n) => /disp/i.test(n)) || names[1];
    const metaType = (name) => {
      try {
        const md = session.inputMetadata;
        const arr = Array.isArray(md) ? md : Object.values(md || {});
        const m = arr.find((x) => x && x.name === name);
        return m && m.isTensor ? m.type : null;
      } catch (e) { return null; }
    };
    const mk = (half, f32, dims) => {
      if (!half) return new ort.Tensor('float32', f32, dims);
      const bits = new Uint16Array(f32.length);
      for (let i = 0; i < f32.length; i++) bits[i] = toHalfBits(f32[i]);
      return new ort.Tensor('float16', bits, dims);
    };
    const build = (half) => ({
      [imgName]: mk(half, chw, [1, 3, S, S]),
      [dispName]: mk(half, Float32Array.of(disparity), [1]),
    });
    const hintHalf = metaType(imgName) === 'float16';
    try {
      return await session.run(build(hintHalf));
    } catch (e) {
      if (!hintHalf && /float16|half|data ?type|unexpected/i.test(String(e && e.message))) {
        console.warn('[sharp] float32 input rejected, retrying as float16:', e);
        return await session.run(build(true));
      }
      throw e;
    }
  }

  async function sharpReadTensor(t) {
    const d = await t.getData();
    if (t.type === 'float16') {
      if (typeof Float16Array !== 'undefined' && d instanceof Float16Array) return Float32Array.from(d);
      const tab = halfTable();
      const out = new Float32Array(d.length);
      for (let i = 0; i < d.length; i++) out[i] = tab[d[i]];
      return out;
    }
    return d instanceof Float32Array ? d : Float32Array.from(d);
  }

  // [1,N,C] / [N,C] / [1,C,N] / [C,N] → channel count, point count, channel-first?
  function sharpShape(dims) {
    const sq = Array.from(dims).filter((x) => x !== 1);
    if (sq.length <= 1) return { C: 1, N: sq.length ? sq[0] : 1, chanFirst: false };
    const [p, q] = sq;
    return p < q ? { C: p, N: q, chanFirst: true } : { C: q, N: p, chanFirst: false };
  }
  function sharpInterleave(data, shape) {
    if (!shape.chanFirst) return data;
    const { C, N } = shape;
    const out = new Float32Array(C * N);
    for (let c = 0; c < C; c++) for (let i = 0; i < N; i++) out[i * C + c] = data[c * N + i];
    return out;
  }

  function sharpStats(arr, stride, offset) {
    stride = stride || 1; offset = offset || 0;
    let min = Infinity, max = -Infinity, sum = 0, n = 0, bad = 0;
    for (let i = offset; i < arr.length; i += stride) {
      const v = arr[i];
      if (!Number.isFinite(v)) { bad++; continue; }
      if (v < min) min = v;
      if (v > max) max = v;
      sum += v; n++;
    }
    return { min, max, mean: n ? sum / n : NaN, bad, n };
  }

  async function sharpReadOutputs(session, results) {
    const names = session.outputNames;
    const want = {
      pos:  [/mean|position|xyz/i, 3],
      scl:  [/singular|scale/i, 3],
      quat: [/quat|rot/i, 4],
      col:  [/colou?r|rgb/i, 3],
      opa:  [/opac|alpha/i, 1],
    };
    const shapeOf = (n) => sharpShape(results[n].dims);
    const map = {};
    for (const k of Object.keys(want)) {
      const n = names.find((nm) => want[k][0].test(nm) && shapeOf(nm).C === want[k][1] && !Object.values(map).includes(nm));
      if (n) map[k] = n;
    }
    // fallback: assign leftovers by channel count, then (3-channel) by value statistics
    let fallback = false;
    const unresolved = Object.keys(want).filter((k) => !map[k]);
    if (unresolved.length) {
      fallback = true;
      const free = names.filter((n) => !Object.values(map).includes(n));
      for (const k of ['quat', 'opa']) {
        if (map[k]) continue;
        const c = free.filter((n) => shapeOf(n).C === want[k][1] && !Object.values(map).includes(n));
        if (c.length === 1) map[k] = c[0];
      }
      const need3 = ['pos', 'scl', 'col'].filter((k) => !map[k]);
      const cand = free.filter((n) => shapeOf(n).C === 3 && !Object.values(map).includes(n));
      if (need3.length && need3.length === cand.length) {
        const info = [];
        for (const n of cand) {
          const d = sharpInterleave(await sharpReadTensor(results[n]), shapeOf(n));
          const st = sharpStats(d);
          info.push({ n, st, absMean: Math.abs(st.mean) });
        }
        const take = (k, pickFn) => {
          if (!need3.includes(k) || !info.length) return;
          const best = info.reduce((a, b) => (pickFn(b) > pickFn(a) ? b : a));
          map[k] = best.n; info.splice(info.indexOf(best), 1);
        };
        take('pos', (x) => x.st.max - x.st.min);          // widest spread (signed x/y, depth)
        take('scl', (x) => -x.absMean);                   // smallest magnitude
        take('col', (x) => x.st.mean);                    // whatever is left
      }
    }
    const still = Object.keys(want).filter((k) => !map[k]);
    if (still.length) {
      const desc = names.map((n) => n + ' [' + results[n].dims.join('×') + ']').join(', ');
      throw new Error('Unexpected model outputs: ' + desc);
    }
    const out = { map, fallback };
    for (const k of Object.keys(want)) out[k] = sharpInterleave(await sharpReadTensor(results[map[k]]), shapeOf(map[k]));
    out.N = out.opa.length;
    const lens = { pos: out.pos.length / 3, scl: out.scl.length / 3, quat: out.quat.length / 4, col: out.col.length / 3, opa: out.opa.length };
    for (const k of Object.keys(lens)) if (lens[k] !== out.N) throw new Error('Model outputs disagree on splat count: ' + JSON.stringify(lens));
    console.log('[sharp] output mapping' + (fallback ? ' (fallback by shape/statistics)' : '') + ':', map);
    return out;
  }

  // Work out each output's convention from the numbers themselves, so a model
  // export that already applied (or skipped) a transform still gives a valid PLY.
  function sharpCalibrate(o) {
    const st = {
      posX: sharpStats(o.pos, 3, 0), posY: sharpStats(o.pos, 3, 1), posZ: sharpStats(o.pos, 3, 2),
      scl: sharpStats(o.scl), quat: sharpStats(o.quat), col: sharpStats(o.col), opa: sharpStats(o.opa),
    };
    const cal = { opaMode: 'prob', sclMode: 'linear', colMode: 'srgbenc', notes: [], stats: st };
    if (st.opa.min < -0.01 || st.opa.max > 1.01) { cal.opaMode = 'logit'; cal.notes.push('opacity values are outside 0–1, treated as logits'); }
    if (st.scl.min < 0) { cal.sclMode = 'log'; cal.notes.push('scale values are negative, treated as log-scales'); }
    if (st.col.max > 1.5 && st.col.max <= 256 && st.col.min >= -0.01) { cal.colMode = 'byte'; cal.notes.push('colours look like 0–255, rescaled'); }
    else if (st.col.min < -0.2 && st.col.max > 1.05) { cal.colMode = 'sh'; cal.notes.push('colours look like SH coefficients, written as-is'); }
    return cal;
  }

  // ── post-processing: SHARP's NDC Gaussians → metric splat (INRIA-style PLY) ──
  // With the identity extrinsics SHARP predicts in, ml-sharp's unprojection is a
  // per-axis scale M = diag(W/2f, H/2f, 1) applied to positions and covariances.
  // Covariances are re-decomposed (eigen) into new scales + rotation.
  const SH_C0 = 0.28209479177387814;
  const srgbEnc = (c) => {
    c = c < 0 ? 0 : c > 1 ? 1 : c;
    return c <= 0.0031308 ? 12.92 * c : 1.055 * Math.pow(c, 1 / 2.4) - 0.055;
  };

  async function sharpBuildVertices(out, W, H, fpx, cal, onProgress) {
    const N = out.opa.length;
    const sx = W / (2 * fpx), sy = H / (2 * fpx);
    const vtx = new Float32Array(N * 14);
    const a = new Float64Array(9), v = new Float64Array(9);
    const PAIRS = [[0, 1], [0, 2], [1, 2]];
    const { pos, scl, quat, col, opa } = out;
    cal = cal || { opaMode: 'prob', sclMode: 'linear', colMode: 'srgbenc' };
    let bad = 0;

    for (let i = 0; i < N; i++) {
      if ((i & 0xffff) === 0 && i > 0) { if (onProgress) onProgress(i / N); await sharpYield(); }

      let s0 = scl[3 * i], s1 = scl[3 * i + 1], s2 = scl[3 * i + 2];
      if (cal.sclMode === 'log') { s0 = Math.exp(s0); s1 = Math.exp(s1); s2 = Math.exp(s2); }
      let qw = quat[4 * i], qx = quat[4 * i + 1], qy = quat[4 * i + 2], qz = quat[4 * i + 3];
      const px = pos[3 * i], py = pos[3 * i + 1], pz = pos[3 * i + 2];
      const c0 = col[3 * i], c1 = col[3 * i + 1], c2 = col[3 * i + 2];
      const op0 = opa[i];

      // non-finite anywhere → write an invisible placeholder instead of poisoning the file
      if (!Number.isFinite(px + py + pz + s0 + s1 + s2 + qw + qx + qy + qz + c0 + c1 + c2 + op0)) {
        bad++;
        const o = i * 14;
        vtx[o + 6] = -30; vtx[o + 7] = vtx[o + 8] = vtx[o + 9] = -13.8; vtx[o + 10] = 1;
        continue;
      }
      s0 = Math.max(s0, 1e-8); s1 = Math.max(s1, 1e-8); s2 = Math.max(s2, 1e-8);

      // quaternion (w,x,y,z) → rotation matrix R
      const qn = Math.hypot(qw, qx, qy, qz) || 1;
      qw /= qn; qx /= qn; qy /= qn; qz /= qn;
      const R00 = 1 - 2 * (qy * qy + qz * qz), R01 = 2 * (qx * qy - qw * qz), R02 = 2 * (qx * qz + qw * qy);
      const R10 = 2 * (qx * qy + qw * qz), R11 = 1 - 2 * (qx * qx + qz * qz), R12 = 2 * (qy * qz - qw * qx);
      const R20 = 2 * (qx * qz - qw * qy), R21 = 2 * (qy * qz + qw * qx), R22 = 1 - 2 * (qx * qx + qy * qy);

      // C = R diag(s²) Rᵀ, then Σ' = M C Mᵀ
      const t0 = s0 * s0, t1 = s1 * s1, t2 = s2 * s2;
      const C00 = R00 * R00 * t0 + R01 * R01 * t1 + R02 * R02 * t2;
      const C01 = R00 * R10 * t0 + R01 * R11 * t1 + R02 * R12 * t2;
      const C02 = R00 * R20 * t0 + R01 * R21 * t1 + R02 * R22 * t2;
      const C11 = R10 * R10 * t0 + R11 * R11 * t1 + R12 * R12 * t2;
      const C12 = R10 * R20 * t0 + R11 * R21 * t1 + R12 * R22 * t2;
      const C22 = R20 * R20 * t0 + R21 * R21 * t1 + R22 * R22 * t2;
      a[0] = sx * sx * C00; a[1] = sx * sy * C01; a[2] = sx * C02;
      a[3] = a[1];          a[4] = sy * sy * C11; a[5] = sy * C12;
      a[6] = a[2];          a[7] = a[5];          a[8] = C22;

      // Jacobi eigen-decomposition of the symmetric 3×3
      v[0] = 1; v[1] = 0; v[2] = 0; v[3] = 0; v[4] = 1; v[5] = 0; v[6] = 0; v[7] = 0; v[8] = 1;
      for (let sweep = 0; sweep < 8; sweep++) {
        const off = a[1] * a[1] + a[2] * a[2] + a[5] * a[5];
        const dg = a[0] * a[0] + a[4] * a[4] + a[8] * a[8];
        if (off <= 1e-20 * dg) break;
        for (let pi = 0; pi < 3; pi++) {
          const p = PAIRS[pi][0], q = PAIRS[pi][1];
          const apq = a[p * 3 + q];
          if (apq === 0) continue;
          const theta = (a[q * 3 + q] - a[p * 3 + p]) / (2 * apq);
          const t = (theta >= 0 ? 1 : -1) / (Math.abs(theta) + Math.sqrt(theta * theta + 1));
          const c = 1 / Math.sqrt(t * t + 1), s = t * c;
          for (let k = 0; k < 3; k++) { const x = a[k * 3 + p], y = a[k * 3 + q]; a[k * 3 + p] = c * x - s * y; a[k * 3 + q] = s * x + c * y; }
          for (let k = 0; k < 3; k++) { const x = a[p * 3 + k], y = a[q * 3 + k]; a[p * 3 + k] = c * x - s * y; a[q * 3 + k] = s * x + c * y; }
          for (let k = 0; k < 3; k++) { const x = v[k * 3 + p], y = v[k * 3 + q]; v[k * 3 + p] = c * x - s * y; v[k * 3 + q] = s * x + c * y; }
        }
      }
      const det = v[0] * (v[4] * v[8] - v[5] * v[7]) - v[1] * (v[3] * v[8] - v[5] * v[6]) + v[2] * (v[3] * v[7] - v[4] * v[6]);
      if (det < 0) { v[2] = -v[2]; v[5] = -v[5]; v[8] = -v[8]; }

      const m00 = v[0], m01 = v[1], m02 = v[2], m10 = v[3], m11 = v[4], m12 = v[5], m20 = v[6], m21 = v[7], m22 = v[8];
      const tr = m00 + m11 + m22;
      let w, x, y, z;
      if (tr > 0) { const s = Math.sqrt(tr + 1) * 2; w = 0.25 * s; x = (m21 - m12) / s; y = (m02 - m20) / s; z = (m10 - m01) / s; }
      else if (m00 > m11 && m00 > m22) { const s = Math.sqrt(1 + m00 - m11 - m22) * 2; w = (m21 - m12) / s; x = 0.25 * s; y = (m01 + m10) / s; z = (m02 + m20) / s; }
      else if (m11 > m22) { const s = Math.sqrt(1 + m11 - m00 - m22) * 2; w = (m02 - m20) / s; x = (m01 + m10) / s; y = 0.25 * s; z = (m12 + m21) / s; }
      else { const s = Math.sqrt(1 + m22 - m00 - m11) * 2; w = (m10 - m01) / s; x = (m02 + m20) / s; y = (m12 + m21) / s; z = 0.25 * s; }
      const rn = Math.hypot(w, x, y, z) || 1;

      const o = i * 14;
      vtx[o] = px * sx;
      vtx[o + 1] = py * sy;
      vtx[o + 2] = pz;
      if (cal.colMode === 'sh') { vtx[o + 3] = c0; vtx[o + 4] = c1; vtx[o + 5] = c2; }
      else {
        const k = cal.colMode === 'byte' ? 1 / 255 : 1;
        vtx[o + 3] = (srgbEnc(c0 * k) - 0.5) / SH_C0;
        vtx[o + 4] = (srgbEnc(c1 * k) - 0.5) / SH_C0;
        vtx[o + 5] = (srgbEnc(c2 * k) - 0.5) / SH_C0;
      }
      if (cal.opaMode === 'logit') vtx[o + 6] = Math.max(-30, Math.min(30, op0));
      else { const op = Math.min(1 - 1e-6, Math.max(1e-6, op0)); vtx[o + 6] = Math.log(op / (1 - op)); }
      vtx[o + 7] = 0.5 * Math.log(Math.max(a[0], 1e-20));
      vtx[o + 8] = 0.5 * Math.log(Math.max(a[4], 1e-20));
      vtx[o + 9] = 0.5 * Math.log(Math.max(a[8], 1e-20));
      vtx[o + 10] = w / rn; vtx[o + 11] = x / rn; vtx[o + 12] = y / rn; vtx[o + 13] = z / rn;
    }
    return { vtx, bad };
  }

  // Human-readable output check, plus a verdict on whether the splat is likely invisible.
  function sharpSummarize(out, cal, built) {
    const { vtx, bad } = built;
    const N = vtx.length / 14;
    const f = (x) => !Number.isFinite(x) ? String(x) : (x !== 0 && (Math.abs(x) >= 1000 || Math.abs(x) < 0.001)) ? x.toExponential(2) : x.toFixed(3);
    const rng = (s) => '[' + f(s.min) + ' … ' + f(s.max) + ']';
    const st = cal.stats;
    let visible = 0, lum = 0, zMin = Infinity, zMax = -Infinity, nonFinite = 0;
    const LOGIT_VISIBLE = Math.log(0.1 / 0.9);
    for (let i = 0; i < N; i++) {
      const o = i * 14;
      if (!Number.isFinite(vtx[o] + vtx[o + 1] + vtx[o + 2] + vtx[o + 3] + vtx[o + 6] + vtx[o + 7] + vtx[o + 10])) nonFinite++;
      if (vtx[o + 6] > LOGIT_VISIBLE) {
        visible++;
        lum += 0.5 + SH_C0 * (vtx[o + 3] + vtx[o + 4] + vtx[o + 5]) / 3;
        const z = vtx[o + 2];
        if (z < zMin) zMin = z;
        if (z > zMax) zMax = z;
      }
    }
    const meanLum = visible ? lum / visible : 0;
    const lines = [
      'splats ' + N + '  ·  non-finite inputs replaced ' + bad + '  ·  non-finite outputs ' + nonFinite,
      'position x ' + rng(st.posX) + '  y ' + rng(st.posY) + '  z ' + rng(st.posZ),
      'scale ' + rng(st.scl) + ' (' + cal.sclMode + ')',
      'opacity ' + rng(st.opa) + ' (' + cal.opaMode + ')  ·  visible ' + (100 * visible / N).toFixed(1) + '%',
      'colour ' + rng(st.col) + ' (' + cal.colMode + ')  ·  mean brightness of visible ' + meanLum.toFixed(3),
      'model outputs: ' + Object.entries(out.map).map(([k, n]) => k + '=' + n).join(', ') + (out.fallback ? ' (matched by shape)' : ''),
    ];
    if (cal.notes.length) lines.push('adjusted: ' + cal.notes.join('; '));
    // raw model outputs before any conversion: NaN / +Inf / -Inf / zero counts per tensor
    const cnt = (arr) => { let nan = 0, pi = 0, ni = 0, z = 0; for (let i = 0; i < arr.length; i++) { const x = arr[i]; if (x !== x) nan++; else if (x === Infinity) pi++; else if (x === -Infinity) ni++; else if (x === 0) z++; } return nan + '/' + pi + '/' + ni + '/' + z + ' of ' + arr.length; };
    lines.push('raw NaN/+Inf/-Inf/zero:  pos ' + cnt(out.pos) + '  scale ' + cnt(out.scl) + '  quat ' + cnt(out.quat) + '  colour ' + cnt(out.col) + '  opacity ' + cnt(out.opa));
    lines.push('first splat raw: pos ' + Array.from(out.pos.subarray(0, 3)).map(f).join(' ') + '  scale ' + Array.from(out.scl.subarray(0, 3)).map(f).join(' ') + '  quat ' + Array.from(out.quat.subarray(0, 4)).map(f).join(' ') + '  opacity ' + f(out.opa[0]));
    if (sharpMeta.variant) {
      lines.push('run: ' + sharpMeta.variant + ' model  ·  ORT ' + sharpMeta.ort + '  ·  optimisation ' + sharpMeta.opt + '  ·  disparity factor ' + f(sharpMeta.df) + '  ·  gpu ' + sharpMeta.adapter + (sharpMeta.f16 ? ' (shader-f16)' : ' (no shader-f16)'));
      lines.push('model inputs: ' + sharpMeta.inputs + (sharpMeta.forced && sharpMeta.forced.length ? '   [overridden: ' + sharpMeta.forced.join(', ') + ']' : ''));
    }
    const reasons = [];
    if (bad / N > 0.01) reasons.push('over 1% of splats had NaN/Infinity values');
    if (nonFinite > 0) reasons.push('the converted splat still contains NaN/Infinity');
    if (visible / N < 0.02) reasons.push('almost every splat is transparent');
    else if (meanLum < 0.03) reasons.push('visible splats are almost black');
    else if (!(zMax > 0)) reasons.push('no splat is in front of the camera');
    if (reasons.length) lines.push('to experiment, add to the page address, e.g.  ?ort=1.27.0   ?opt=basic   ?opt=disabled   ?df=1   (combine with &)');
    return { text: lines.join('\n'), suspicious: reasons.length > 0, reasons };
  }

  // ml-sharp-compatible PLY: vertex block + extrinsic / intrinsic / image_size
  // elements, which parseSharpPlyMeta() reads to recover the source FOV.
  function sharpMakePlyBlob(vtx, W, H, fpx) {
    const N = vtx.length / 14;
    const header = 'ply\nformat binary_little_endian 1.0\nelement vertex ' + N + '\n' +
      'property float x\nproperty float y\nproperty float z\n' +
      'property float f_dc_0\nproperty float f_dc_1\nproperty float f_dc_2\n' +
      'property float opacity\n' +
      'property float scale_0\nproperty float scale_1\nproperty float scale_2\n' +
      'property float rot_0\nproperty float rot_1\nproperty float rot_2\nproperty float rot_3\n' +
      'element extrinsic 16\nproperty float extrinsic\n' +
      'element intrinsic 9\nproperty float intrinsic\n' +
      'element image_size 2\nproperty uint image_size\n' +
      'end_header\n';
    const tail = new ArrayBuffer((16 + 9 + 2) * 4);
    const dv = new DataView(tail);
    let off = 0;
    const ext = [1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1];
    for (const e of ext) { dv.setFloat32(off, e, true); off += 4; }
    const K = [fpx, 0, W / 2, 0, fpx, H / 2, 0, 0, 1];
    for (const k of K) { dv.setFloat32(off, k, true); off += 4; }
    dv.setUint32(off, W, true); off += 4;
    dv.setUint32(off, H, true);
    return new Blob([header, vtx, tail], { type: 'application/octet-stream' });
  }

  // ── orchestration ──
  async function generateSplatInBrowser() {
    if (sharpBusy) { sharpOpen(true); return; }
    if (!srcFile || !srcImageData) { setStatus('load a source image first', 'error'); return; }
    sharpBusy = true;
    sharpAbort = new AbortController();
    const btn = $s('sharpBtn');
    btn.disabled = true;
    sharpOpen(true);
    sharpSetCancelLabel('hide');
    sharpDiag('');
    sharpStage('Checking your browser…');
    sharpProgress(null, '', '');
    try {
      const cap = await sharpDetect();
      sharpRenderChecks(cap);
      if (!cap.webgpu) {
        sharpStage('WebGPU isn’t available in this browser');
        sharpProgress(0, 'The 3D splat step needs it.', 'Depth-map mode still works without it.');
        sharpSetCancelLabel('close');
        setStatus('WebGPU not available — depth-map mode still works', 'error');
        console.warn('[sharp] WebGPU unavailable:', cap.reason);
        return;
      }
      const session = await sharpGetSession(cap, sharpAbort.signal);

      sharpStage('Reading your photo…');
      sharpProgress(null, '', '');
      await sharpYield();
      const canvas = $s('srcCanvas');
      const W = canvas.width, H = canvas.height;
      const fpx = SHARP.FOCAL_MM_35 * Math.hypot(W, H) / Math.hypot(36, 24);
      const chw = sharpPrepareImage(canvas);

      sharpStage('Predicting the 3D scene…');
      sharpProgress(null, 'usually a few seconds once the model is warm', '');
      await sharpYield();
      const t0 = performance.now();
      const dfUsed = sharpDfForce || fpx / W;
      sharpMeta.df = dfUsed;
      const results = await sharpRun(session, sharpOrt, chw, dfUsed);
      console.log('[sharp] inference ' + Math.round(performance.now() - t0) + ' ms; outputs:',
        Object.fromEntries(Object.entries(results).map(([k, t]) => [k, t.type + ' [' + t.dims.join('×') + ']'])));

      sharpStage('Converting to a splat…');
      sharpProgress(0, '', '');
      const outs = await sharpReadOutputs(session, results);
      const cal = sharpCalibrate(outs);
      const built = await sharpBuildVertices(outs, W, H, fpx, cal, (f) => sharpProgress(f, Math.round(f * 100) + '%', ''));
      const report = sharpSummarize(outs, cal, built);
      sharpLastReport = report.text;
      console.log('[sharp] output check\n' + report.text);
      const ply = sharpMakePlyBlob(built.vtx, W, H, fpx);

      const base = srcFile.name.replace(/\.[^.]+$/, '');
      sharpPlyFile = new File([ply], base + '.ply', { type: 'application/octet-stream' });
      sharpStage('Done. Loading the splat…');
      sharpProgress(1, '', '');
      $s('savePlyLink').style.display = '';
      $s('sharpDiagLink').style.display = '';
      loadSplatFile(sharpPlyFile);
      if (report.suspicious) {
        sharpStage('The model output looks wrong');
        sharpProgress(0, report.reasons.join('; ') + '.', '');
        sharpDiag(report.text);
        sharpSetCancelLabel('close');
        setStatus('splat built, but the output check failed — see the splash', 'error');
      } else {
        setTimeout(() => sharpOpen(false), 600);
      }
    } catch (err) {
      if (err && err.name === 'AbortError') {
        sharpOpen(false);
        setStatus('model download cancelled', '');
      } else {
        console.error('[sharp] failed:', err);
        sharpStage('Something went wrong');
        sharpProgress(0, String(err && err.message ? err.message : err), '');
        sharpSetCancelLabel('close');
        setStatus('splat generation failed — see the splash message / console', 'error');
      }
    } finally {
      sharpBusy = false;
      sharpDownloading = false;
      sharpAbort = null;
      btn.disabled = !srcFile;
    }
  }

  $s('sharpBtn').addEventListener('click', generateSplatInBrowser);
  $s('sharpCancel').addEventListener('click', () => {
    if (sharpDownloading && sharpAbort) sharpAbort.abort();
    else sharpOpen(false);
  });
  $s('sharpClearCache').addEventListener('click', async () => {
    try {
      if (sharpSession && sharpSession.release) { try { await sharpSession.release(); } catch (e) {} }
      sharpSession = null; sharpSessionKey = null;
      const ok = 'caches' in window ? await caches.delete(SHARP.CACHE_NAME) : false;
      $s('sharpFine').textContent = ok ? 'Cached model cleared. The next run will download it again.' : 'No cached model found.';
    } catch (e) { $s('sharpFine').textContent = 'Could not clear the cache: ' + (e.message || e); }
  });
  $s('sharpDiagLink').addEventListener('click', (e) => {
    e.preventDefault();
    if (sharpBusy) { sharpOpen(true); return; }
    sharpStage('Output check from the last run');
    sharpProgress(1, '', '');
    sharpDiag(sharpLastReport || 'No run yet.');
    sharpSetCancelLabel('close');
    sharpOpen(true);
  });
  $s('savePlyLink').addEventListener('click', (e) => {
    e.preventDefault();
    if (!sharpPlyFile) return;
    const url = URL.createObjectURL(sharpPlyFile);
    const a = document.createElement('a');
    a.href = url; a.download = sharpPlyFile.name;
    document.body.appendChild(a); a.click(); a.remove();
    setTimeout(() => URL.revokeObjectURL(url), 5000);
  });


  // \u2500\u2500\u2500 AI DEPTH ESTIMATION (Depth Anything V2 Small via transformers.js) \u2500\u2500\u2500\u2500\u2500
  let depthEstimator = null;       // lazily created pipeline, reused across images
  let depthEstimatorFailed = false; // don't retry after a hard failure
  let depthRequestId = 0;          // stale-result guard

  async function getDepthEstimator() {
    if (depthEstimator) return depthEstimator;
    const { pipeline } = await import('https://cdn.jsdelivr.net/npm/@huggingface/transformers@3.4.0');
    const hasWebGPU = !!navigator.gpu;
    depthEstimator = await pipeline('depth-estimation', 'onnx-community/depth-anything-v2-small', {
      device: hasWebGPU ? 'webgpu' : 'wasm',
      dtype: hasWebGPU ? 'fp16' : 'q8',
      progress_callback: (p) => {
        if (p.status === 'progress' && p.file && p.file.endsWith('.onnx')) {
          setStatus('downloading depth model  ' + Math.round(p.progress) + '%', 'working');
        }
      },
    });
    return depthEstimator;
  }

  async function estimateAIDepth(srcCanvas) {
    if (depthEstimatorFailed) return;
    const requestId = ++depthRequestId;
    // Remember which source we're estimating for; only apply if still current
    const forSource = activeDepthSource;

    // Prefer companion DA3 depth (much better quality than the in-browser model)
    if (companionAvailable) {
      try {
        setStatus('estimating depth (DA3)...', 'working');
        const depthImg = await companionDepth(srcCanvas);
        if (requestId !== depthRequestId || activeDepthSource !== forSource) return;
        applyEstimatedDepth(depthImg, 'depth (DA3)');
        return;
      } catch (err) {
        console.warn('companion depth failed, falling back to in-browser model:', err);
        if (requestId !== depthRequestId || activeDepthSource !== forSource) return;
      }
    }

    try {
      const estimator = await getDepthEstimator();
      if (requestId !== depthRequestId) return;

      setStatus('estimating depth (AI)...', 'working');
      const blob = await new Promise(r => srcCanvas.toBlob(r, 'image/png'));
      const blobUrl = URL.createObjectURL(blob);
      let result;
      try {
        result = await estimator(blobUrl);
      } finally {
        URL.revokeObjectURL(blobUrl);
      }

      // Discard if the user changed the image or picked a custom depth/splat meanwhile
      if (requestId !== depthRequestId || activeDepthSource !== forSource) return;

      // RawImage (single channel, bright = near) \u2192 RGBA ImageData
      const d = result.depth;
      const depthImg = new ImageData(d.width, d.height);
      for (let i = 0; i < d.width * d.height; i++) {
        const v = d.data[i];
        depthImg.data[i * 4] = v;
        depthImg.data[i * 4 + 1] = v;
        depthImg.data[i * 4 + 2] = v;
        depthImg.data[i * 4 + 3] = 255;
      }
      applyEstimatedDepth(depthImg, 'depth (AI)');
    } catch (err) {
      console.error('AI depth estimation failed:', err);
      depthEstimatorFailed = true;
      if (requestId === depthRequestId && activeDepthSource === forSource) {
        setStatus('AI depth unavailable \u2014 using luminance', '');
      }
    }
  }

  function applyEstimatedDepth(depthImg, label) {
    activeDepthSource = new ImageDepthSource(depthImg);
    activeDepthSource.renderToPane(document.getElementById('depthCanvas'));
    if (depthFolder) depthFolder.hidden = false;
    updateMotionBinding(PARAMS.mode, false);
    updateDepthPaneLabel(label);
    setStatus(label.replace('depth (', '').replace(')', '') + ' depth ready', 'done');
    schedulePreviewRebuild();
  }

  function updateDepthPaneLabel(text) {
    const label = document.getElementById('depthPaneLabel');
    const clearLink = document.getElementById('clearDepthSourceLink');
    if (label) label.textContent = text;
    if (clearLink) clearLink.style.display = text === 'depth (luminance)' ? 'none' : 'inline';
  }

  window.clearDepthSource = function(e) {
    e.preventDefault();
    if (!srcImageData) return;

    disposeSplat();
    if (splatFolder) splatFolder.hidden = true;
    if (flashFolder) flashFolder.hidden = false;
    if (depthFolder) depthFolder.hidden = true;
    document.getElementById('splatModeToggle').classList.remove('visible');
    activeDepthSource = new LuminanceDepthSource(srcImageData);
    activeDepthSource.renderToPane(document.getElementById('depthCanvas'));
    updateDepthPaneLabel('depth (luminance)');

    const depthSourceBtn = document.getElementById('depthSourceBtn');
    depthSourceBtn.querySelector('.label-text').textContent = 'Upload Depth Source (optional)';
    depthSourceBtn.classList.remove('loaded');
    document.getElementById('depthSourceInput').value = '';
    schedulePreviewRebuild();
  };

  // ─── CIRCULAR DISC BOKEH ───────────────────────────────────────────────────
  function circularDiscBokeh(srcData, depth, focusDist, cocScale, width, height) {
    if (cocScale <= 0) return srcData;
    const out = new Uint8ClampedArray(srcData.length);
    const noise = blueNoise || null;
    const nSize = 64;

    for (let y = 0; y < height; y++) {
      for (let x = 0; x < width; x++) {
        const idx = y * width + x;
        const R = cocScale * Math.abs(depth[idx] - focusDist);

        if (R < 0.5) {
          const si = idx * 4;
          out[si] = srcData[si]; out[si+1] = srcData[si+1];
          out[si+2] = srcData[si+2]; out[si+3] = srcData[si+3];
          continue;
        }

        const Ri = Math.ceil(R);
        let rSum = 0, gSum = 0, bSum = 0, count = 0;
        const R2 = R * R;

        const ni = ((y % nSize) * nSize + (x % nSize));
        const jitter = noise ? noise[ni] : Math.random();

        for (let dy = -Ri; dy <= Ri; dy++) {
          const sy = y + dy;
          if (sy < 0 || sy >= height) continue;
          for (let dx = -Ri; dx <= Ri; dx++) {
            const dist2 = dx * dx + dy * dy;
            const threshold = R2 + jitter * R;
            if (dist2 > threshold) continue;

            const sx = x + dx;
            if (sx < 0 || sx >= width) continue;

            const si = (sy * width + sx) * 4;
            rSum += srcData[si]; gSum += srcData[si+1]; bSum += srcData[si+2];
            count++;
          }
        }

        const di = idx * 4;
        if (count > 0) {
          out[di] = rSum / count; out[di+1] = gSum / count;
          out[di+2] = bSum / count; out[di+3] = 255;
        } else {
          out[di] = srcData[di]; out[di+1] = srcData[di+1];
          out[di+2] = srcData[di+2]; out[di+3] = srcData[di+3];
        }
      }
    }
    return out;
  }

  // ─── SYNTHETIC FLASH (2D DEPTH-MAP MODE) ───────────────────────────────────
  // Same exposure model as the splat-mode composite shader: near pixels get
  // boosted, far pixels fall toward an ambient floor, with a radial vignette
  // and a warmth tint where the flash lands. depth is normalized [0,1], 1 = near.
  function applyFlash2D(frameData, depth, width, height) {
    if (!PARAMS.flashEnabled) return frameData;
    const strength = Math.min(Math.max(PARAMS.flashIntensity, 0), 1);
    if (strength === 0) return frameData;
    // Map the falloff slider (1..20; in 3D mode, multiples of subject
    // distance) onto a depth-response exponent: low = light hugs the nearest
    // surfaces, high = reaches deep into the scene.
    const gamma = 20 / Math.max(PARAMS.flashFalloff, 1);
    const warmth = PARAMS.flashWarmth;
    const ambient = 0.18;
    const boost = 1 + PARAMS.flashIntensity;
    const out = new Uint8ClampedArray(frameData.length);
    for (let y = 0; y < height; y++) {
      const ny = y / height - 0.5;
      for (let x = 0; x < width; x++) {
        const i = y * width + x;
        const nx = x / width - 0.5;
        const vignette = Math.max(0, 1 - (nx * nx + ny * ny) * 1.5 * PARAMS.flashVignette);
        const light = Math.pow(depth[i], gamma) * vignette;
        const exposure = 1 + strength * (ambient + (boost - ambient) * light - 1);
        const wAmt = light * strength * warmth * 0.25;
        const p = i * 4;
        out[p]     = frameData[p]     * exposure * (1 + wAmt);
        out[p + 1] = frameData[p + 1] * exposure;
        out[p + 2] = frameData[p + 2] * exposure * (1 - wAmt);
        out[p + 3] = frameData[p + 3];
      }
    }
    return out;
  }

  // ─── LIGHT WRAP (EDGE BLENDING) ────────────────────────────────────────────
  function applyLightWrap(frameData, depth, radius, width, height) {
    if (radius <= 0) return frameData;
    const out = new Uint8ClampedArray(frameData);

    const grad = new Float32Array(width * height);
    for (let y = 1; y < height - 1; y++) {
      for (let x = 1; x < width - 1; x++) {
        const i = y * width + x;
        const gx = -depth[i - width - 1] + depth[i - width + 1]
                  - 2*depth[i - 1] + 2*depth[i + 1]
                  - depth[i + width - 1] + depth[i + width + 1];
        const gy = -depth[i - width - 1] - 2*depth[i - width] - depth[i - width + 1]
                  + depth[i + width - 1] + 2*depth[i + width] + depth[i + width + 1];
        grad[i] = Math.sqrt(gx * gx + gy * gy);
      }
    }

    const threshold = 0.05;
    const ri = Math.ceil(radius);

    for (let y = 0; y < height; y++) {
      for (let x = 0; x < width; x++) {
        const i = y * width + x;
        if (grad[i] < threshold) continue;

        const centerDepth = depth[i];
        let bgR = 0, bgG = 0, bgB = 0, bgCount = 0;
        for (let dy = -ri; dy <= ri; dy++) {
          const sy = y + dy;
          if (sy < 0 || sy >= height) continue;
          for (let dx = -ri; dx <= ri; dx++) {
            if (dx === 0 && dy === 0) continue;
            const sx = x + dx;
            if (sx < 0 || sx >= width) continue;
            const dist = Math.sqrt(dx * dx + dy * dy);
            if (dist > radius) continue;

            const ni = sy * width + sx;
            if (depth[ni] < centerDepth - 0.02) {
              const si = ni * 4;
              const falloff = 1 - dist / radius;
              bgR += frameData[si] * falloff;
              bgG += frameData[si+1] * falloff;
              bgB += frameData[si+2] * falloff;
              bgCount += falloff;
            }
          }
        }

        if (bgCount > 0) {
          const di = i * 4;
          const strength = Math.min(grad[i] / 0.3, 1.0) * 0.5;
          out[di]   = out[di]   * (1 - strength) + (bgR / bgCount) * strength;
          out[di+1] = out[di+1] * (1 - strength) + (bgG / bgCount) * strength;
          out[di+2] = out[di+2] * (1 - strength) + (bgB / bgCount) * strength;
        }
      }
    }
    return out;
  }

  // ─── CHROMATIC ABERRATION ──────────────────────────────────────────────────
  // t is the normalized viewpoint offset in [-1, 1]
  function applyChromaticAberration(frameData, k, t, width, height) {
    if (k <= 0) return frameData;
    const out = new Uint8ClampedArray(frameData);
    const rShift = k * t;
    const bShift = -k * t;

    for (let y = 0; y < height; y++) {
      for (let x = 0; x < width; x++) {
        const di = (y * width + x) * 4;

        const rSrcX = x - rShift;
        const rX0 = Math.floor(rSrcX);
        const rFrac = rSrcX - rX0;
        const rX1 = rX0 + 1;
        if (rX0 >= 0 && rX1 < width) {
          const s0 = (y * width + rX0) * 4;
          const s1 = (y * width + rX1) * 4;
          out[di] = frameData[s0] * (1 - rFrac) + frameData[s1] * rFrac;
        } else if (rX0 >= 0 && rX0 < width) {
          out[di] = frameData[(y * width + rX0) * 4];
        }

        const bSrcX = x - bShift;
        const bX0 = Math.floor(bSrcX);
        const bFrac = bSrcX - bX0;
        const bX1 = bX0 + 1;
        if (bX0 >= 0 && bX1 < width) {
          const s0 = (y * width + bX0) * 4 + 2;
          const s1 = (y * width + bX1) * 4 + 2;
          out[di+2] = frameData[s0] * (1 - bFrac) + frameData[s1] * bFrac;
        } else if (bX0 >= 0 && bX0 < width) {
          out[di+2] = frameData[(y * width + bX0) * 4 + 2];
        }
      }
    }
    return out;
  }

  // ─── DEPTH COMPUTATION ─────────────────────────────────────────────────────
  function computeLuminanceDepth(imageData, invert) {
    const { data, width, height } = imageData;
    const depth = new Float32Array(width * height);
    for (let i = 0; i < width * height; i++) {
      const r = data[i * 4], g = data[i * 4 + 1], b = data[i * 4 + 2];
      depth[i] = (0.299 * r + 0.587 * g + 0.114 * b) / 255;
    }
    if (invert) for (let i = 0; i < depth.length; i++) depth[i] = 1 - depth[i];
    return depth;
  }

  function boxBlur(data, width, height, r) {
    if (r <= 0) return data;
    const temp = new Float32Array(data.length);
    const out = new Float32Array(data.length);
    const ri = Math.floor(r);

    for (let y = 0; y < height; y++) {
      for (let x = 0; x < width; x++) {
        let s = 0;
        for (let dx = -ri; dx <= ri; dx++) {
          s += data[y * width + Math.max(0, Math.min(width - 1, x + dx))];
        }
        temp[y * width + x] = s / (2 * ri + 1);
      }
    }
    for (let y = 0; y < height; y++) {
      for (let x = 0; x < width; x++) {
        let s = 0;
        for (let dy = -ri; dy <= ri; dy++) {
          s += temp[Math.max(0, Math.min(height - 1, y + dy)) * width + x];
        }
        out[y * width + x] = s / (2 * ri + 1);
      }
    }
    return out;
  }

  // ─── DEPTH BLUR STACK ──────────────────────────────────────────────────────
  function gaussianBlurRGBA(srcData, width, height, radius) {
    if (radius < 0.5) return new Uint8ClampedArray(srcData);
    const ri = Math.round(radius);
    const temp = new Uint8ClampedArray(srcData.length);
    const out = new Uint8ClampedArray(srcData.length);
    for (let y = 0; y < height; y++) {
      for (let x = 0; x < width; x++) {
        let r = 0, g = 0, b = 0, count = 0;
        for (let dx = -ri; dx <= ri; dx++) {
          const sx = Math.max(0, Math.min(width - 1, x + dx));
          const si = (y * width + sx) * 4;
          r += srcData[si]; g += srcData[si + 1]; b += srcData[si + 2]; count++;
        }
        const di = (y * width + x) * 4;
        temp[di] = r / count; temp[di + 1] = g / count; temp[di + 2] = b / count; temp[di + 3] = srcData[di + 3];
      }
    }
    for (let y = 0; y < height; y++) {
      for (let x = 0; x < width; x++) {
        let r = 0, g = 0, b = 0, count = 0;
        for (let dy = -ri; dy <= ri; dy++) {
          const sy = Math.max(0, Math.min(height - 1, y + dy));
          const si = (sy * width + x) * 4;
          r += temp[si]; g += temp[si + 1]; b += temp[si + 2]; count++;
        }
        const di = (y * width + x) * 4;
        out[di] = r / count; out[di + 1] = g / count; out[di + 2] = b / count; out[di + 3] = srcData[di + 3];
      }
    }
    return out;
  }

  function buildDepthBlurredSrc(srcData, depth, width, height, maxRadius) {
    if (maxRadius < 1) return srcData;
    const NUM_LEVELS = 5;
    const stack = [];
    for (let level = 0; level < NUM_LEVELS; level++) {
      const r = (level / (NUM_LEVELS - 1)) * maxRadius;
      stack.push(gaussianBlurRGBA(srcData, width, height, r));
    }
    const out = new Uint8ClampedArray(srcData.length);
    for (let i = 0; i < width * height; i++) {
      const d = depth[i];
      const fLevel = d * (NUM_LEVELS - 1);
      const lo = Math.floor(fLevel);
      const hi = Math.min(NUM_LEVELS - 1, lo + 1);
      const t = fLevel - lo;
      const si = i * 4;
      out[si]     = stack[lo][si]     * (1 - t) + stack[hi][si]     * t;
      out[si + 1] = stack[lo][si + 1] * (1 - t) + stack[hi][si + 1] * t;
      out[si + 2] = stack[lo][si + 2] * (1 - t) + stack[hi][si + 2] * t;
      out[si + 3] = 255;
    }
    return out;
  }

  function getDepthMap(imageData) {
    const invert = PARAMS.invertDepth;
    const smoothR = Math.min(PARAMS.bokehCoc, 4);
    let d = computeLuminanceDepth(imageData, invert);
    d = boxBlur(d, imageData.width, imageData.height, smoothR);
    d = boxBlur(d, imageData.width, imageData.height, smoothR);
    return d;
  }
  // ─── FRAME GENERATION ──────────────────────────────────────────────────────
  const NUM_DEPTH_PASSES = 32;

  // Counting-sort pixel indices into depth buckets so painter's-algorithm
  // splatting scans the image once instead of once per depth pass.
  // Stable sort keeps row-major order within each bucket.
  function bucketPixelsByDepth(depth) {
    const n = depth.length;
    const offsets = new Uint32Array(NUM_DEPTH_PASSES + 1);
    const bucket = new Uint8Array(n);
    for (let i = 0; i < n; i++) {
      let b = (depth[i] * NUM_DEPTH_PASSES) | 0;
      if (b > NUM_DEPTH_PASSES - 1) b = NUM_DEPTH_PASSES - 1;
      bucket[i] = b;
      offsets[b + 1]++;
    }
    for (let b = 0; b < NUM_DEPTH_PASSES; b++) offsets[b + 1] += offsets[b];
    const indices = new Uint32Array(n);
    const cursor = offsets.slice(0, NUM_DEPTH_PASSES);
    for (let i = 0; i < n; i++) indices[cursor[bucket[i]]++] = i;
    return { indices, offsets };
  }

  // Fill disocclusion holes by extending the background side. Holes are
  // horizontal runs of pixels no source pixel landed on; what's revealed there
  // physically belongs to the farther surface, so each run is filled from the
  // boundary pixel whose SOURCE depth is farther (smaller value; 1 = near).
  // Filling whole runs handles arbitrarily wide holes.
  function fillDisocclusions(out, written, srcIdxMap, depth, width, height) {
    for (let y = 0; y < height; y++) {
      const row = y * width;
      let x = 0;
      while (x < width) {
        if (written[row + x]) { x++; continue; }
        let end = x;
        while (end < width && !written[row + end]) end++;
        const li = x > 0 ? row + x - 1 : -1;
        const ri = end < width ? row + end : -1;
        let src;
        if (li >= 0 && ri >= 0) {
          src = depth[srcIdxMap[li]] <= depth[srcIdxMap[ri]] ? li : ri;
        } else {
          src = li >= 0 ? li : ri;
        }
        if (src >= 0) {
          const si = src * 4;
          for (let xi = x; xi < end; xi++) {
            const di = (row + xi) * 4;
            out[di]     = out[si];
            out[di + 1] = out[si + 1];
            out[di + 2] = out[si + 2];
            out[di + 3] = 255;
          }
        }
        x = end;
      }
    }
  }

  function generateFrameParallax(srcData, depth, xOffset, width, height) {
    const out = new Uint8ClampedArray(srcData.buffer.slice(0, width * height * 4));
    const written = new Uint8Array(width * height);
    const srcIdxMap = new Uint32Array(width * height);
    const { indices, offsets } = bucketPixelsByDepth(depth);

    for (let pass = 0; pass < NUM_DEPTH_PASSES; pass++) {
      for (let k = offsets[pass]; k < offsets[pass + 1]; k++) {
        const idx = indices[k];
        const x = idx % width;
        const y = (idx / width) | 0;
        const d = depth[idx];
        const dstX = Math.round(x + (d - 0.5) * xOffset);
        if (dstX < 0 || dstX >= width) continue;
        const si = idx * 4;
        const dst = y * width + dstX;
        const di = dst * 4;
        out[di]     = srcData[si];
        out[di + 1] = srcData[si + 1];
        out[di + 2] = srcData[si + 2];
        out[di + 3] = 255;
        written[dst] = 1;
        srcIdxMap[dst] = idx;
      }
    }

    fillDisocclusions(out, written, srcIdxMap, depth, width, height);
    return out;
  }

  function generateFrameWarp(srcData, depth, xOffset, width, height) {
    const out = new Uint8ClampedArray(width * height * 4);
    for (let y = 0; y < height; y++) {
      for (let x = 0; x < width; x++) {
        const d = depth[y * width + x];
        const srcX = Math.max(0, Math.min(width - 1, Math.round(x - (d - 0.5) * xOffset)));
        const si = (y * width + srcX) * 4;
        const di = (y * width + x) * 4;
        out[di]     = srcData[si];
        out[di + 1] = srcData[si + 1];
        out[di + 2] = srcData[si + 2];
        out[di + 3] = 255;
      }
    }
    return out;
  }

  function generateFrameOrbit(srcData, depth, baselineCm, width, height) {
    const tx = baselineCm / 100;
    const fovDeg = PARAMS.fov;
    const fx = width / (2 * Math.tan((fovDeg / 2) * Math.PI / 180));

    const zNear = 1.0, zFar = 10.0;
    const Zf = (zNear + zFar) / 2;

    const out = new Uint8ClampedArray(srcData.buffer.slice(0, width * height * 4));
    const written = new Uint8Array(width * height);
    const srcIdxMap = new Uint32Array(width * height);
    const { indices, offsets } = bucketPixelsByDepth(depth);

    for (let pass = NUM_DEPTH_PASSES - 1; pass >= 0; pass--) {
      for (let k = offsets[pass]; k < offsets[pass + 1]; k++) {
        const idx = indices[k];
        const x = idx % width;
        const y = (idx / width) | 0;
        const dn = depth[idx];

        const Z = zFar - dn * (zFar - zNear);
        const shift = tx * fx * (1 / Zf - 1 / Z);
        const dstX = Math.round(x + shift);

        if (dstX < 0 || dstX >= width) continue;

        const si = idx * 4;
        const dst = y * width + dstX;
        const di = dst * 4;
        out[di]     = srcData[si];
        out[di + 1] = srcData[si + 1];
        out[di + 2] = srcData[si + 2];
        out[di + 3] = 255;
        written[dst] = 1;
        srcIdxMap[dst] = idx;
      }
    }

    fillDisocclusions(out, written, srcIdxMap, depth, width, height);
    return out;
  }

  // ─── STATUS ────────────────────────────────────────────────────────────────
  function setStatus(msg, type) {
    const el = document.getElementById('status');
    el.textContent = msg;
    el.className = 'status ' + (type || '');
  }

  function setProgress(pct) {
    const track = document.getElementById('progressTrack');
    const fill = document.getElementById('progressFill');
    if (pct >= 0) {
      track.classList.add('visible');
      fill.style.width = pct + '%';
    } else {
      track.classList.remove('visible');
      fill.style.width = '0%';
    }
  }

  // ─── GIF PREVIEW / DOWNLOAD ────────────────────────────────────────────────
  let outputExtension = 'gif';

  window.downloadGif = function() {
    if (!gifBlobUrl) return;
    const a = document.createElement('a');
    a.href = gifBlobUrl;
    a.download = 'synth-wiggle.' + outputExtension;
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);
  };

  function showOutputPreview(blob, extension) {
    // Revoke old blob URL
    if (gifBlobUrl) URL.revokeObjectURL(gifBlobUrl);
    gifBlobUrl = URL.createObjectURL(blob);
    outputExtension = extension;

    const panel = document.getElementById('gifPreviewPanel');
    const img = document.getElementById('gifPreview');
    const video = document.getElementById('videoPreview');
    const isVideo = extension !== 'gif';
    img.style.display = isVideo ? 'none' : '';
    video.style.display = isVideo ? '' : 'none';
    if (isVideo) {
      video.src = gifBlobUrl;
      img.removeAttribute('src');
    } else {
      img.src = gifBlobUrl;
      video.removeAttribute('src');
    }
    panel.classList.add('visible');
    document.getElementById('generateBtn').disabled = false;
  }

  // Clean up on page unload
  window.addEventListener('beforeunload', () => {
    if (gifBlobUrl) URL.revokeObjectURL(gifBlobUrl);
  });

  // ─── SCALED INPUT PREP (shared by pipeline and live preview) ───────────────
  // Downscales the source to targetWidth and computes the matching depth map
  // and depth-blurred source. cocScale is in pixels at the target resolution.
  function prepareScaledInputs(targetWidth, cocScale) {
    let width = srcImageData.width;
    let height = srcImageData.height;
    let scaledSrc = srcImageData;

    if (width > targetWidth) {
      const scale = targetWidth / width;
      width = Math.round(srcImageData.width * scale);
      height = Math.round(srcImageData.height * scale);

      const tmp = document.createElement('canvas');
      tmp.width = width; tmp.height = height;
      const ctx = tmp.getContext('2d');
      ctx.drawImage(document.getElementById('srcCanvas'), 0, 0, width, height);
      scaledSrc = ctx.getImageData(0, 0, width, height);
    }

    // Compute depth at scaled resolution from activeDepthSource
    const invert = PARAMS.invertDepth;
    let depth;
    if (activeDepthSource instanceof ImageDepthSource) {
      const rawCanvas = document.createElement('canvas');
      rawCanvas.width = activeDepthSource.depthImageData.width;
      rawCanvas.height = activeDepthSource.depthImageData.height;
      rawCanvas.getContext('2d').putImageData(activeDepthSource.depthImageData, 0, 0);
      const tmp = document.createElement('canvas');
      tmp.width = width; tmp.height = height;
      const ctx = tmp.getContext('2d');
      ctx.drawImage(rawCanvas, 0, 0, width, height);
      const scaledDepthData = ctx.getImageData(0, 0, width, height);
      depth = computeLuminanceDepth(scaledDepthData, invert);
    } else {
      // LuminanceDepthSource: compute from scaled source
      depth = computeLuminanceDepth(scaledSrc, invert);
    }
    const depthSmoothR = Math.min(cocScale, 4);
    depth = boxBlur(depth, width, height, depthSmoothR);
    depth = boxBlur(depth, width, height, depthSmoothR);

    // Pre-blur source proportional to depth (background blurs, foreground stays sharp)
    const blurredSrcData = buildDepthBlurredSrc(scaledSrc.data, depth, width, height, cocScale);
    return { width, height, depth, blurredSrc: { data: blurredSrcData, width, height } };
  }

  // ─── LIVE PREVIEW (2D depth-map modes only) ────────────────────────────────
  const PREVIEW_WIDTH = 420;
  let previewGeneration = 0;
  let previewTimer = null;
  let previewDebounce = null;

  function stopPreviewLoop() {
    if (previewTimer) { clearInterval(previewTimer); previewTimer = null; }
  }

  function hidePreview() {
    previewGeneration++;
    stopPreviewLoop();
    document.getElementById('livePreviewPanel').classList.remove('visible');
  }

  function startPreviewLoop(frames, width, height) {
    stopPreviewLoop();
    const canvas = document.getElementById('livePreviewCanvas');
    canvas.width = width;
    canvas.height = height;
    const ctx = canvas.getContext('2d');
    let i = 0;
    ctx.putImageData(frames[0], 0, 0);
    previewTimer = setInterval(() => {
      i = (i + 1) % frames.length;
      ctx.putImageData(frames[i], 0, 0);
    }, PARAMS.frameDelay);
  }

  async function rebuildPreview() {
    if (!srcImageData || activeDepthSource instanceof SplatDepthSource) {
      hidePreview();
      return;
    }
    const gen = ++previewGeneration;
    const forSource = activeDepthSource;

    // Effects that are specified in output pixels get scaled to preview size
    const outScale = Math.min(1, PREVIEW_WIDTH / Math.min(srcImageData.width, PARAMS.outputWidth));
    const cocScale = PARAMS.bokehCoc * outScale;
    const wrapRadius = PARAMS.lightWrap * outScale;

    const { width, height, depth, blurredSrc } = prepareScaledInputs(PREVIEW_WIDTH, cocScale);
    const { positions, seq } = buildViewSequence();
    const viewFrames = [];
    for (const t of positions) {
      if (gen !== previewGeneration || activeDepthSource !== forSource) return;
      const { colorData } = await captureDepthMapFrame(t, PARAMS.mode, PARAMS, blurredSrc, depth);
      let px = applyLightWrap(colorData, depth, wrapRadius, width, height);
      px = circularDiscBokeh(px, depth, PARAMS.focusDist, cocScale, width, height);
      px = applyChromaticAberration(px, PARAMS.chromaticAberr, t, width, height);
      viewFrames.push(new ImageData(px, width, height));
      await new Promise(r => setTimeout(r, 0));
    }
    if (gen !== previewGeneration || activeDepthSource !== forSource) return;
    startPreviewLoop(seq.map(v => viewFrames[v]), width, height);
    document.getElementById('livePreviewPanel').classList.add('visible');
  }

  function schedulePreviewRebuild() {
    if (previewDebounce) clearTimeout(previewDebounce);
    previewDebounce = setTimeout(() => { rebuildPreview(); }, 250);
  }

  // ─── PIPELINE ──────────────────────────────────────────────────────────────
  async function runPipeline(targetWidth) {
    if (!srcImageData) return;

    setStatus('starting...', 'working');
    setProgress(0);

    const generateBtn = document.getElementById('generateBtn');
    generateBtn.disabled = true;

    const { positions, seq } = buildViewSequence();
    const numFrames = seq.length;
    const frameDelay = PARAMS.frameDelay;
    const cocScale = PARAMS.bokehCoc;
    const focusDist = PARAMS.focusDist;
    const wrapRadius = PARAMS.lightWrap;
    const caStrength = PARAMS.chromaticAberr;

    setStatus('scaling image...', 'working');
    setProgress(0);

    const isSplat3D = activeDepthSource instanceof SplatDepthSource;

    if (isSplat3D && !activeDepthSource.viewer) {
      setStatus('splat not fully loaded yet — please wait', 'error');
      generateBtn.disabled = false;
      return;
    }
    let width, height, depth, blurredSrc;
    let origW = 800, origH = 480;

    if (!isSplat3D) {
      ({ width, height, depth, blurredSrc } = prepareScaledInputs(targetWidth, cocScale));
    } else {
      // For splat: resize to target width for capture, then restore after encoding
      origW = activeDepthSource.renderer ? activeDepthSource.renderer.domElement.width : 800;
      origH = activeDepthSource.renderer ? activeDepthSource.renderer.domElement.height : 480;
      const scale = targetWidth / origW;
      width = targetWidth;
      height = Math.round(origH * scale);
      activeDepthSource.renderer.setSize(width, height, false);
      depth = null;
      blurredSrc = null;
    }

    const isVideo = PARAMS.format === 'video';
    let gif = null;

    if (!isVideo) {
      setStatus('loading gif encoder...', 'working');

      // Fetch gif.js worker as blob (cached across runs)
      if (!gifWorkerUrl) {
        try {
          const resp = await fetch('https://cdnjs.cloudflare.com/ajax/libs/gif.js/0.2.0/gif.worker.js');
          const code = await resp.text();
          gifWorkerUrl = URL.createObjectURL(new Blob([code], { type: 'application/javascript' }));
        } catch(e) {
          setStatus('could not load gif encoder: ' + e.message, 'error');
          generateBtn.disabled = false;
          return;
        }
      }

      gif = new GIF({
        workers: 2,
        quality: 8,
        workerScript: gifWorkerUrl,
        width: width,
        height: height,
        repeat: 0
      });
    }

    // Pause whichever splat camera driver is active (auto-swing or free-orbit)
    if (isSplat3D) activeDepthSource.pauseForCapture();

    const frameCanvas = document.createElement('canvas');
    frameCanvas.width = width;
    frameCanvas.height = height;
    const fCtx = frameCanvas.getContext('2d');
    const videoFrames = [];

    // Capture each distinct viewpoint once...
    const viewImages = [];
    for (let v = 0; v < positions.length; v++) {
      const t = positions[v];
      const { colorData, depthArray, width: fw, height: fh } =
        await activeDepthSource.captureFrame(t, PARAMS.mode, PARAMS, blurredSrc, depth);

      let framePixels = applyLightWrap(colorData, depthArray, wrapRadius, fw, fh);
      framePixels = circularDiscBokeh(framePixels, depthArray, focusDist, cocScale, fw, fh);
      framePixels = applyChromaticAberration(framePixels, caStrength, t, fw, fh);

      const imgData = fCtx.createImageData(fw, fh);
      imgData.data.set(framePixels);
      viewImages.push(imgData);

      const pct = Math.round(((v + 1) / positions.length) * 50);
      setStatus(`building views  ${v + 1}/${positions.length}`, 'working');
      setProgress(pct);

      await new Promise(r => setTimeout(r, 0));
    }

    // ...then assemble the ping-pong frame sequence from them
    for (const v of seq) {
      if (isVideo) {
        videoFrames.push(viewImages[v]);
      } else {
        fCtx.putImageData(viewImages[v], 0, 0);
        gif.addFrame(frameCanvas, { delay: frameDelay, copy: true });
      }
    }

    const finishRun = (blob, extension) => {
      showOutputPreview(blob, extension);

      if (isSplat3D && activeDepthSource && activeDepthSource.renderer && (width !== origW || height !== origH)) {
        activeDepthSource.renderer.setSize(origW, origH, false);
      }

      // Resume whichever splat camera driver was active before capture
      if (isSplat3D && activeDepthSource instanceof SplatDepthSource) {
        activeDepthSource.resumeAfterCapture();
      }

      const kb = Math.round(blob.size / 1024);
      setStatus(`done  \u00b7  ${width}\u00d7${height}  \u00b7  ${numFrames}f  \u00b7  ${kb}kb  \u00b7  .${extension}`, 'done');
      setProgress(-1);
      // generateBtn is enabled by showOutputPreview()
    };

    if (isVideo) {
      try {
        setStatus('recording video...', 'working');
        const { blob, extension } = await encodeVideo(videoFrames, width, height, frameDelay);
        finishRun(blob, extension);
      } catch (err) {
        console.error('video encoding error:', err);
        setStatus('video encoding failed \u2014 check console', 'error');
        setProgress(-1);
        generateBtn.disabled = false;
      }
      return;
    }

    gif.on('progress', p => {
      setProgress(50 + Math.round(p * 50));
      setStatus(`encoding  ${Math.round(p * 100)}%`, 'working');
    });

    gif.on('error', (err) => {
      console.error('GIF encoding error:', err);
      setStatus('GIF encoding failed — check console', 'error');
      setProgress(-1);
      generateBtn.disabled = false;
    });

    gif.on('finished', blob => finishRun(blob, 'gif'));

    gif.render();
  }

  // \u2500\u2500\u2500 VIDEO ENCODING (MediaRecorder over a canvas stream) \u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500\u2500
  async function encodeVideo(frames, width, height, frameDelay) {
    const candidates = [
      { mime: 'video/mp4;codecs=avc1.42E01E', extension: 'mp4' },
      { mime: 'video/webm;codecs=vp9', extension: 'webm' },
      { mime: 'video/webm', extension: 'webm' },
    ];
    const choice = candidates.find(c => window.MediaRecorder && MediaRecorder.isTypeSupported(c.mime));
    if (!choice) throw new Error('MediaRecorder video encoding not supported in this browser');

    const canvas = document.createElement('canvas');
    canvas.width = width;
    canvas.height = height;
    const ctx = canvas.getContext('2d');
    ctx.putImageData(frames[0], 0, 0);

    const stream = canvas.captureStream(0);
    const track = stream.getVideoTracks()[0];
    const recorder = new MediaRecorder(stream, { mimeType: choice.mime, videoBitsPerSecond: 8000000 });
    const chunks = [];
    recorder.ondataavailable = e => { if (e.data.size) chunks.push(e.data); };
    const stopped = new Promise((resolve, reject) => {
      recorder.onstop = resolve;
      recorder.onerror = e => reject(e.error || new Error('recorder error'));
    });

    // Recording happens in real time: replay the loop enough times for a ~3s+ clip
    const loopMs = frames.length * frameDelay;
    const loops = Math.max(3, Math.ceil(3000 / loopMs));
    const totalFrames = loops * frames.length;

    recorder.start();
    for (let i = 0; i < totalFrames; i++) {
      ctx.putImageData(frames[i % frames.length], 0, 0);
      if (track.requestFrame) track.requestFrame();
      else if (stream.requestFrame) stream.requestFrame();
      setProgress(50 + Math.round((i / totalFrames) * 50));
      await new Promise(r => setTimeout(r, frameDelay));
    }
    recorder.stop();
    await stopped;
    track.stop();

    return { blob: new Blob(chunks, { type: choice.mime.split(';')[0] }), extension: choice.extension };
  }

  window.generate = async function() {
    await runPipeline(PARAMS.outputWidth);
  };
</script>
</body>
</html>
