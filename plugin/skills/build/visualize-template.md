# Viewer template

The HTML template of the viewer page: the text between the ```` ```html ```` line and the last ```` ``` ```` line.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Mirror</title>
<style>
/* MIRROR:TOKENS:START */
/* Colors and fonts. Edit a value here. A rebuild keeps this block. Keep the variable names.
   :root holds the light theme and the fonts. :root[data-theme="dark"] holds the dark colors.
   --bg: page background. --surface, --panel, --border: card fill, top bar and sidebar fill, borders.
   --text, --muted: main text, secondary text. --accent: focus and search matches.
   --project, --flow: the logo, and the badge and selection color of flows and pages.
   --tab-1 ... --tab-5: color of each project, in order. The 6th project uses --tab-1 again.
   --added, --changed, --removed: marks and line colors on a feature review page.
   --font, --mono: text font, code font. Inter and JetBrains Mono when installed, else the system fonts. Nothing loads from the network. */
:root {
  --bg: #fafafa;  --surface: #ffffff;  --panel: #ffffff;  --border: #e4e4e7;
  --text: #09090b;  --muted: #52525b;  --accent: #09090b;
  --project: #09090b;  --flow: #2563eb;
  --tab-1: #2563eb;  --tab-2: #7c3aed;  --tab-3: #059669;  --tab-4: #db2777;  --tab-5: #ea580c;
  --added: #16a34a;  --changed: #eab308;  --removed: #dc2626;
  --font: Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", sans-serif;
  --mono: "JetBrains Mono", ui-monospace, "SF Mono", "Cascadia Code", Consolas, monospace;
}
:root[data-theme="dark"] {
  --bg: #09090b;  --surface: #18181b;  --panel: #111113;  --border: #27272a;
  --text: #fafafa;  --muted: #a1a1aa;  --accent: #fafafa;
  --project: #fafafa;  --flow: #60a5fa;
  --tab-1: #60a5fa;  --tab-2: #a78bfa;  --tab-3: #34d399;  --tab-4: #f472b6;  --tab-5: #fb923c;
  --added: #22c55e;  --changed: #facc15;  --removed: #f87171;
}
/* MIRROR:TOKENS:END */
* { box-sizing: border-box; }
html, body { margin: 0; height: 100%; }
body { background: var(--bg); color: var(--text); font: 15px/1.5 var(--font); display: flex; flex-direction: column; overflow: hidden; -webkit-font-smoothing: antialiased; }
button, input { font: inherit; color: inherit; }
/* Top bar */
.top { flex: none; display: flex; align-items: center; gap: 14px; height: 56px; padding: 0 12px 0 16px; background: var(--panel); border-bottom: 1px solid var(--border); z-index: 3; }
.brand { display: flex; align-items: baseline; gap: 10px; min-width: 0; }
.brand h1 { margin: 0; font-size: 16px; font-weight: 650; white-space: nowrap; }
.brand h1::before { content: ""; display: inline-block; width: 12px; height: 12px; border-radius: 4px; margin-right: 9px; vertical-align: -1px; background: linear-gradient(135deg, var(--project), var(--flow)); }
.meta { color: var(--muted); font-size: 13px; white-space: nowrap; }
.search { position: relative; flex: 1; max-width: 480px; margin: 0 auto; }
.search input { width: 100%; height: 36px; font-size: 14px; padding: 0 56px 0 36px; border: 1px solid var(--border); border-radius: 10px; background: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='16' height='16' fill='none' stroke='%23888' stroke-width='2' stroke-linecap='round'%3E%3Ccircle cx='7' cy='7' r='5'/%3E%3Cpath d='m11 11 3.5 3.5'/%3E%3C/svg%3E") no-repeat 12px 50%, var(--bg); outline: none; }
.search input:focus { border-color: var(--accent); box-shadow: 0 0 0 3px color-mix(in srgb, var(--accent) 18%, transparent); }
.search .count { position: absolute; right: 12px; top: 50%; transform: translateY(-50%); pointer-events: none; }
.tools { display: flex; align-items: center; gap: 6px; }
.btn { display: inline-flex; align-items: center; justify-content: center; gap: 6px; height: 34px; min-width: 34px; padding: 0 12px; border: 1px solid transparent; border-radius: 10px; background: color-mix(in srgb, var(--text) 6%, var(--surface)); font-size: 14px; font-weight: 500; cursor: pointer; white-space: nowrap; }
.btn:hover { background: color-mix(in srgb, var(--text) 11%, var(--surface)); }
.btn.icon { padding: 0; width: 34px; }
.btn svg { width: 16px; height: 16px; }
#menu { display: none; }
button:focus-visible, a:focus-visible, .demo [data-action]:focus-visible { outline: 2px solid var(--accent); outline-offset: 1px; }
/* Sidebar and reading pane */
.shell { position: relative; flex: 1; min-height: 0; display: grid; grid-template-columns: var(--side-w, 290px) minmax(0, 1fr); }
/* Drag the line between the sidebar and the pane to change the sidebar width. */
#resize { position: absolute; top: 0; bottom: 0; left: calc(var(--side-w, 290px) - 4px); width: 8px; z-index: 2; cursor: col-resize; touch-action: none; }
#resize::after { content: ""; position: absolute; top: 0; bottom: 0; left: 3px; width: 2px; border-radius: 2px; background: transparent; transition: background .15s; }
#resize:hover::after, #resize.on::after, #resize:focus-visible::after { background: var(--flow); }
#resize:focus-visible { outline: none; }
body.resizing { cursor: col-resize; user-select: none; }
body.resizing #view { pointer-events: none; }
#side { overflow: auto; padding: 12px 10px 60px; background: color-mix(in srgb, var(--text) 3%, var(--panel)); border-right: 1px solid var(--border); }
#view { position: relative; overflow: auto; padding: 28px 40px 120px; }
/* The zoom of the pane only. --zoom is set on #view by the zoom buttons. */
#view > * { zoom: var(--zoom, 1); }
.zoom { display: flex; align-items: center; gap: 2px; }
.zoom .btn { font-variant-numeric: tabular-nums; }
.zoom #zoom-reset { min-width: 58px; padding: 0 8px; font-size: 13px; }
.zoom .btn:disabled { opacity: .4; cursor: default; }
.rbar { margin: 2px 4px 12px; padding: 10px 12px; border: 1px solid var(--border); border-radius: 10px; background: var(--bg); font-size: 13px; }
.rbar .btn { width: 100%; height: 30px; font-size: 13px; }
.rbar .btn[aria-pressed="true"] { color: var(--flow); background: color-mix(in srgb, var(--flow) 14%, var(--surface)); }
.mark { flex: none; display: inline-block; width: 8px; height: 8px; border-radius: 50%; background: var(--c); }
.tp + .tp { margin-top: 14px; }
.tproj, .titem { display: flex; align-items: center; gap: 8px; width: 100%; border: 0; border-radius: 8px; background: none; text-align: left; cursor: pointer; }
.tproj { --c: var(--tab-1); padding: 7px 8px; font-weight: 650; }
.tproj .pdot { flex: none; width: 10px; height: 10px; border-radius: 3px; background: var(--c); }
.tproj small { color: var(--muted); font-size: 12px; font-weight: 500; }
.tproj .mark, .titem .mark { margin-left: auto; }
.tprow { display: flex; align-items: center; }
.tprow .tproj { min-width: 0; }
.tfold { flex: none; width: 18px; height: 30px; padding: 0; border: 0; border-radius: 6px; background: none; color: var(--muted); cursor: pointer; }
.tfold:hover { color: var(--text); background: color-mix(in srgb, var(--text) 5%, transparent); }
.tfold::before { content: "\25be"; display: inline-block; font-size: 11px; transition: transform .15s; }
.tfold[aria-expanded="false"]::before { transform: rotate(-90deg); }
.tgroup { display: flex; align-items: center; gap: 6px; width: calc(100% - 12px); margin: 12px 0 2px 12px; padding: 3px 8px 3px 2px; border: 0; border-radius: 6px; background: none; font-size: 12.5px; font-weight: 600; color: var(--muted); text-align: left; cursor: pointer; }
.tgroup:hover { color: var(--text); background: color-mix(in srgb, var(--text) 5%, transparent); }
.tgroup::before { content: "\25be"; width: 12px; font-size: 11px; text-align: center; transition: transform .15s; }
.tgroup[aria-expanded="false"]::before { transform: rotate(-90deg); }
.tgroup small { font-weight: 500; }
.tgroup .mark { margin-left: auto; }
.titem { padding: 6px 8px 6px 26px; border-radius: 10px; color: var(--text); }
.tproj:hover, .titem:hover { background: color-mix(in srgb, var(--text) 6%, transparent); }
.tproj.on, .titem.on { background: var(--surface); color: var(--text); box-shadow: 0 1px 3px rgb(0 0 0 / .08), 0 0 0 1px color-mix(in srgb, var(--text) 6%, transparent); }
.tb { flex: none; min-width: 40px; margin-right: 2px; padding: 2px 4px; border-radius: 6px; text-align: center; font: 650 10px var(--mono); letter-spacing: .02em; color: var(--muted); background: color-mix(in srgb, var(--text) 7%, transparent); }
.titem.on .tb { color: var(--flow); background: color-mix(in srgb, var(--flow) 14%, transparent); }
.te { flex: 1; min-width: 0; font: 13px var(--mono); overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.te small { margin-left: 6px; font: 12px var(--font); color: var(--muted); }
.titem.st-removed .te { text-decoration: line-through; opacity: .65; }
/* Review pages: a check beside each flow or page, and the read filter. */
.trow { display: flex; align-items: center; gap: 2px; }
.trow .titem { flex: 1; min-width: 0; }
.titem.read:not(.on) .te, .titem.read:not(.on) .tb { opacity: .55; }
.tcheck { flex: none; display: grid; place-items: center; width: 26px; height: 26px; padding: 0; border: 0; border-radius: 8px; background: none; color: var(--muted); cursor: pointer; }
.tcheck::before { content: ""; width: 14px; height: 14px; border: 1.5px solid color-mix(in srgb, var(--text) 30%, transparent); border-radius: 50%; background: no-repeat 50% 50% / 10px 10px; transition: background-color .15s, border-color .15s; }
.tcheck:hover { background: color-mix(in srgb, var(--text) 6%, transparent); }
.tcheck:hover::before { border-color: var(--added); }
.tcheck[aria-pressed="true"]::before { border-color: var(--added); background-color: var(--added); background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 10 10' fill='none' stroke='white' stroke-width='1.8' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpath d='m2 5.2 2 2 4-4.4'/%3E%3C/svg%3E"); }
.rfilter { display: flex; gap: 2px; margin-bottom: 6px; padding: 2px; border-radius: 10px; background: color-mix(in srgb, var(--text) 5%, transparent); }
.rfilter button { flex: 1; height: 26px; padding: 0 6px; border: 0; border-radius: 8px; background: none; color: var(--muted); font-size: 12.5px; font-weight: 500; cursor: pointer; white-space: nowrap; }
.rfilter button:hover { color: var(--text); }
.rfilter button[aria-pressed="true"] { background: var(--surface); color: var(--text); box-shadow: 0 1px 2px rgb(0 0 0 / .08); }
.tnone { margin: 16px 12px; color: var(--muted); font-size: 14px; }
/* A flow, a page or a project in the pane */
.doc { max-width: 920px; margin: 0 auto; }
.crumb { display: flex; align-items: center; gap: 6px; font-size: 13px; color: var(--muted); }
.crumb button { padding: 0; border: 0; background: none; color: inherit; cursor: pointer; }
.crumb button:hover { color: var(--text); text-decoration: underline; }
.dtitle { display: flex; align-items: center; flex-wrap: wrap; gap: 10px 12px; margin: 8px 0 2px; }
.dtitle h2 { margin: 0; font: 650 24px/1.3 var(--mono); letter-spacing: -.01em; overflow-wrap: anywhere; }
.doc.proj .dtitle h2 { font: 700 30px/1.2 var(--font); letter-spacing: -.02em; }
.doc.st-removed .dtitle h2 { text-decoration: line-through; }
.badge { flex: none; padding: 3px 8px; border-radius: 6px; font: 700 12px var(--mono); letter-spacing: .03em; color: var(--flow); background: color-mix(in srgb, var(--flow) 13%, transparent); }
.kind { padding: 2px 10px; border-radius: 999px; font-size: 12px; font-weight: 700; letter-spacing: .06em; text-transform: uppercase; color: var(--surface); background: var(--c); }
.dname { color: var(--muted); font-size: 14px; }
.chip { display: inline-block; padding: 1px 9px; border-radius: 999px; font-size: 13px; font-weight: 700; letter-spacing: .03em; color: color-mix(in srgb, var(--c) 75%, var(--text)); background: color-mix(in srgb, var(--c) 16%, transparent); }
.toc { position: sticky; top: calc(-28px / var(--zoom, 1)); z-index: 1; display: flex; flex-wrap: wrap; gap: 2px; margin: 18px 0 0; padding: 8px 0; background: var(--bg); }
.toc button { padding: 6px 14px; border: 0; border-radius: 10px; background: color-mix(in srgb, var(--text) 5%, transparent); color: var(--muted); font-weight: 500; cursor: pointer; }
.toc button:hover { color: var(--flow); background: color-mix(in srgb, var(--flow) 12%, transparent); }
.toc small { margin-left: 4px; font-size: 12px; }
.ftabs { gap: 4px; border-bottom: 1px solid var(--border); padding-bottom: 0; }
.ftabs button { display: inline-flex; align-items: center; gap: 6px; margin-bottom: -1px; border-radius: 10px 10px 0 0; border-bottom: 2px solid transparent; background: none; }
.ftabs button[aria-selected="true"] { color: var(--flow); font-weight: 600; border-bottom-color: var(--flow); background: color-mix(in srgb, var(--flow) 8%, transparent); }
.part { margin-top: 30px; scroll-margin-top: 64px; }
.part > h3 { display: flex; align-items: center; gap: 10px; margin: 0 0 10px; font-size: 12px; font-weight: 700; letter-spacing: .08em; text-transform: uppercase; color: var(--muted); }
.part > h3::after { content: ""; flex: 1; height: 1px; background: var(--border); }
.fhead { display: inline-flex; align-items: center; gap: 6px; margin-left: -18px; padding: 2px 6px 2px 0; border: 0; border-radius: 6px; background: none; font: inherit; letter-spacing: inherit; text-transform: inherit; color: inherit; cursor: pointer; }
.fhead::before { content: "\25be"; width: 12px; font-size: 11px; text-align: center; transition: transform .15s; }
.fhead[aria-expanded="false"]::before { transform: rotate(-90deg); }
.fhead:hover { color: var(--text); }
.part.shut > h3 { margin-bottom: 0; }
.part.lead { margin-top: 14px; }
.part.bare { margin-top: 22px; }
.part.lead .db { font-size: 17px; color: color-mix(in srgb, var(--text) 85%, var(--muted)); }
.doc.proj .part.lead .db > p { max-width: 72ch; font-size: 18px; color: var(--text); }
.cards { display: grid; grid-template-columns: repeat(auto-fill, minmax(270px, 1fr)); gap: 10px; }
.card { display: flex; flex-direction: column; gap: 6px; padding: 12px 14px; border: 1px solid var(--border); border-radius: 10px; background: var(--surface); text-align: left; cursor: pointer; transition: border-color .15s, box-shadow .15s; }
.card:hover { border-color: color-mix(in srgb, var(--flow) 60%, var(--border)); box-shadow: 0 4px 14px rgb(0 0 0 / .06); }
.card .ch { display: flex; align-items: center; gap: 8px; min-width: 0; }
.card .ch .te { font-size: 14px; font-weight: 600; }
.card .cs { color: var(--muted); font-size: 13.5px; display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; }
.card.st-added, .card.st-changed, .card.st-removed { border-left: 4px solid var(--c); }
.card.st-removed .te { text-decoration: line-through; }
.gname { margin: 22px 0 8px; font-size: 13px; font-weight: 650; color: var(--muted); }
.gname.shut { margin-bottom: 0; }
.flash { animation: flash 1.2s ease-out; }
@keyframes flash { from { box-shadow: 0 0 0 4px color-mix(in srgb, var(--flow) 55%, transparent); } }
@media (prefers-reduced-motion: reduce) { .flash { animation: none; } .card, #side, .tgroup::before, .tfold::before, .fhead::before { transition: none; } }
/* Text of a part */
.db { font-size: 16px; line-height: 1.6; }
.db > :first-child { margin-top: 0; }
.fold > summary { margin: 18px 0 6px; font-size: 13px; font-weight: 700; text-transform: uppercase; letter-spacing: .06em; color: var(--muted); }
/* Text parts read as a document: clear headings, callouts for the key sections. */
.db h4, .db h5, .db h6 { margin: 24px 0 8px; font-size: 17px; font-weight: 700; letter-spacing: -.01em; color: var(--text); }
.db > h4:first-child, .db > h5:first-child, .db > h6:first-child, .db > .mchips + h4, .db > .mchips + h5 { margin-top: 0; }
.db h5.h-q::before { content: "\26A0\FE0E  "; color: var(--changed); }
.db > ul, .db .callout > ul { display: grid; gap: 5px; margin: 0; }
.db .bk { font-weight: 600; }
.db .callout { padding: 10px 14px; border-radius: 8px; border-left: 3px solid var(--c); background: color-mix(in srgb, var(--c) 9%, transparent); }
.db .callout > p { margin: 0; }
.db .callout > p + p, .db .callout > p + ul { margin-top: 6px; }
.db .c-goal { --c: var(--flow); }
.db .c-non { --c: var(--muted); }
.db .c-q { --c: var(--changed); }
.db ul.checks, .db ul.nums { list-style: none; padding: 0; }
.db ul.checks > li, .db ul.nums > li { display: flex; gap: 10px; }
.db ul.checks > li::before { content: ""; flex: none; width: 14px; height: 14px; margin-top: 5px; border: 1.5px solid var(--muted); border-radius: 4px; }
.db ul.nums { counter-reset: n; }
.db ul.nums > li { counter-increment: n; }
.db ul.nums > li::before { content: counter(n); flex: none; width: 20px; height: 20px; margin-top: 2px; border-radius: 50%; display: grid; place-items: center; font: 600 11px var(--mono); color: var(--flow); background: color-mix(in srgb, var(--flow) 13%, transparent); }
.db .mchips { display: flex; flex-wrap: wrap; gap: 6px; margin: 0 0 18px; }
.db .mchip { display: inline-flex; flex-wrap: wrap; align-items: center; gap: 4px 6px; padding: 3px 10px; border-radius: 999px; font-size: 13px; color: var(--muted); background: color-mix(in srgb, var(--text) 6%, transparent); }
.db .mchip b { color: var(--text); font-weight: 600; }
.fold { border-top: 1px solid var(--border); }
.fold:last-of-type { border-bottom: 1px solid var(--border); }
.fold > summary { margin: 0; padding: 11px 0; list-style: none; cursor: pointer; display: flex; align-items: center; gap: 8px; }
.fold > summary::-webkit-details-marker { display: none; }
.fold > summary::before { content: "\25b8"; font-size: 12px; transition: transform .15s; }
.fold[open] > summary::before { transform: rotate(90deg); }
.fold > summary:hover { color: var(--text); }
.fold > div { padding-bottom: 10px; }
.db code { font: .9em var(--mono); padding: 1px 5px; border: 1px solid var(--border); border-radius: 5px; background: var(--surface); }
.db pre { padding: 12px; overflow: auto; border: 1px solid var(--border); border-radius: 8px; background: var(--surface); }
.db pre code { padding: 0; border: 0; background: none; font-size: 13px; line-height: 1.6; }
.db pre { position: relative; }
/* Thin scrollbars that show only the thumb, in the sidebar, the pane and code blocks. */
* { scrollbar-width: thin; scrollbar-color: color-mix(in srgb, var(--muted) 35%, transparent) transparent; }
::-webkit-scrollbar { width: 6px; height: 6px; }
::-webkit-scrollbar-track { background: transparent; }
::-webkit-scrollbar-thumb { border-radius: 3px; background: color-mix(in srgb, var(--muted) 35%, transparent); }
::-webkit-scrollbar-thumb:hover { background: color-mix(in srgb, var(--muted) 60%, transparent); }
.db pre[data-lang]::after { content: attr(data-lang); position: absolute; top: 6px; right: 10px; font: 600 11px var(--mono); letter-spacing: .04em; text-transform: uppercase; color: var(--muted); opacity: .7; }
.db .exl { margin: 14px 0 6px; font: 600 12px var(--mono); color: var(--muted); }
.db .jk { color: var(--tab-1); }
.db .js { color: var(--tab-3); }
.db .jn { color: var(--tab-5); }
.db .jl { color: var(--tab-2); }
.db ul, .db ol { padding-left: 20px; }
.db .list { padding: 0; }
.db a { color: var(--flow); }
.shot { display: block; margin: 4px 0; }
.demo svg { display: block; width: 100%; height: auto; border: 1px solid var(--border); border-radius: 10px; box-shadow: 0 6px 24px rgb(0 0 0 / .06); }
.demo [data-action] { cursor: pointer; outline: none; filter: drop-shadow(0 0 3px color-mix(in srgb, var(--flow) 45%, transparent)); }
.demo [data-action]:hover, .demo [data-action]:focus-visible, .demo [data-action].hot { filter: drop-shadow(0 0 6px var(--flow)); }
/* A page design with its actions beside it, and a line from each control to its action */
.dlink { position: relative; display: grid; grid-template-columns: minmax(0, 1fr) 220px; gap: 0 56px; align-items: start; }
.dacts { display: grid; gap: 8px; margin: 4px 0; padding: 0; list-style: none; }
.dact { display: block; width: 100%; padding: 10px 12px; border: 0; border-radius: 12px; background: color-mix(in srgb, var(--text) 5%, var(--surface)); color: var(--text); font: inherit; font-size: 14px; font-weight: 600; text-align: left; cursor: pointer; }
.dact small { display: block; margin-top: 2px; color: var(--muted); font: 12px var(--mono); overflow-wrap: anywhere; }
.dact.free { font-weight: 500; color: var(--muted); }
.dact:hover, .dact.hot { color: var(--flow); background: color-mix(in srgb, var(--flow) 12%, var(--surface)); }
.dwires { position: absolute; inset: 0; width: 100%; height: 100%; overflow: visible; pointer-events: none; }
.dwires path { fill: none; stroke: var(--flow); stroke-width: 1.5; opacity: .45; }
.dwires circle { fill: var(--flow); opacity: .7; }
.dwires .hot { opacity: 1; stroke-width: 2.5; }
.uivs { display: inline-flex; flex-wrap: wrap; gap: 3px; margin: 0 0 10px; padding: 3px; border: 1px solid var(--border); border-radius: 10px; background: var(--surface); }
.uivs button { display: inline-flex; align-items: center; gap: 6px; padding: 5px 12px; border: 0; border-radius: 7px; background: none; color: var(--muted); font: 500 13.5px var(--font); cursor: pointer; }
.uivs button[aria-selected="true"] { color: var(--flow); font-weight: 600; background: color-mix(in srgb, var(--flow) 13%, transparent); }
.uvnote { margin: -2px 0 12px; color: var(--muted); font-size: 14px; }
.uvnote b { color: var(--text); font-weight: 600; }
/* The variations of the components of a view, under its demo: a box per component, with a colored
   stripe on its left, and a row of cards in it */
.vars { margin: 8px 0 18px; }
.db .vhead { display: flex; align-items: center; gap: 6px; margin: 18px 0 10px; font-size: 13px; font-weight: 600; text-transform: uppercase; letter-spacing: .05em; color: var(--muted); }
.vcomp { margin: 0 0 12px; padding: 14px 16px 16px 18px; border: 1px solid var(--border); border-left: 4px solid var(--c, var(--tab-1)); border-radius: 14px; background: var(--surface); }
.vcomp:nth-child(5n+2) { --c: var(--tab-2); }
.vcomp:nth-child(5n+3) { --c: var(--tab-3); }
.vcomp:nth-child(5n+4) { --c: var(--tab-4); }
.vcomp:nth-child(5n+5) { --c: var(--tab-5); }
.vcomp > p { margin: 0 0 10px; color: var(--muted); font-size: 14px; }
.vcomp > p code { color: var(--text); font-weight: 600; }
.vrow { display: flex; flex-wrap: wrap; gap: 10px; }
.vcard { display: flex; flex-direction: column; margin: 0; border: 1px solid var(--border); border-radius: 12px; background: color-mix(in srgb, var(--text) 4%, var(--surface)); overflow: hidden; }
.vcard .vpic { display: grid; place-items: center; min-width: 120px; min-height: 64px; padding: 12px 16px; background: #ffffff; border-bottom: 1px solid var(--border); }
.vcard .vpic svg { display: block; width: 100%; height: auto; }
.vcard figcaption { padding: 6px 12px 7px; color: var(--muted); font-size: 13px; text-align: center; }
.vcard.st-changed { outline: 2px solid var(--changed); outline-offset: -1px; }
.vsheet { position: absolute; left: -10000px; top: 0; visibility: hidden; }
.dver { display: flex; align-items: center; gap: 4px; margin: 4px 0 12px; }
.dver button { padding: 4px 12px; border: 1px solid var(--border); border-radius: 999px; background: var(--surface); color: var(--muted); font: inherit; font-size: 13.5px; cursor: pointer; }
.dver button.on { border-color: var(--changed); color: var(--text); background: color-mix(in srgb, var(--changed) 16%, transparent); }
.dver span { margin-left: 8px; color: var(--muted); font-size: 13.5px; }
.dwas:not([hidden]) { display: grid; grid-template-columns: minmax(0, 1fr) 220px; gap: 0 56px; }
.hint { margin: 8px 0 16px; color: var(--muted); font-size: 13.5px; }
.call { padding: 0 6px; border: 0; border-radius: 8px; background: color-mix(in srgb, var(--flow) 10%, transparent); color: var(--flow); font: 14px var(--mono); cursor: pointer; }
.call:hover { background: color-mix(in srgb, var(--flow) 20%, transparent); }
.shot img { display: block; max-width: 100%; max-height: 70vh; border: 1px solid var(--border); border-radius: 10px; background: var(--surface); }
.db table { width: 100%; border-collapse: collapse; margin: 8px 0; font-size: 15px; }
.db th, .db td { padding: 7px 10px; border-bottom: 1px solid var(--border); text-align: left; vertical-align: top; }
.db th { font-size: 12px; text-transform: uppercase; letter-spacing: .05em; color: var(--muted); }
.list { list-style: none; margin: 0; padding: 0; border: 1px solid var(--border); border-radius: 12px; background: var(--surface); }
.list li { display: flex; gap: 12px; padding: 12px 14px; border-bottom: 1px solid var(--border); scroll-margin: 80px; }
.list > li:last-child { border-bottom: 0; }
.list > li:first-child { border-radius: 12px 12px 0 0; }
.list > li:last-child { border-radius: 0 0 12px 12px; }
.list li > div { flex: 1; min-width: 0; }
.details { margin: 4px 0 0; padding-left: 18px; color: color-mix(in srgb, var(--text) 82%, var(--muted)); }
.list .details li { display: list-item; padding: 2px 0; border: 0; }
.list .n { flex: none; display: grid; place-items: center; width: 26px; height: 26px; border-radius: 50%; font-size: 13px; font-weight: 700; color: var(--flow); background: color-mix(in srgb, var(--flow) 12%, transparent); }
.list .st-added { background: color-mix(in srgb, var(--added) 12%, transparent); box-shadow: inset 3px 0 0 var(--added); }
.list .st-changed { background: color-mix(in srgb, var(--changed) 14%, transparent); box-shadow: inset 3px 0 0 var(--changed); }
.list .st-removed { opacity: .65; text-decoration: line-through; background: color-mix(in srgb, var(--removed) 9%, transparent); box-shadow: inset 3px 0 0 var(--removed); }
.list li.match { background: color-mix(in srgb, var(--accent) 9%, transparent); }
.list li.current { box-shadow: inset 0 0 0 2px var(--accent); }
.diff { margin: 0; padding: 4px 0; line-height: 1.55; overflow-wrap: anywhere; }
.diff span, .diff del, .diff ins { display: block; padding: 1px 8px; border-radius: 4px; }
.diff .dh { margin-top: 10px; font-size: 13px; font-weight: 700; text-transform: uppercase; letter-spacing: .05em; color: var(--muted); }
.diff .dl { position: relative; padding-left: calc(28px + var(--ind, 0) * 18px); }
.diff .dl > i { position: absolute; left: calc(10px + var(--ind, 0) * 18px); font-style: normal; color: var(--muted); }
.diff .dc { font: 14px var(--mono); white-space: pre-wrap; }
.diff del { text-decoration: line-through; color: var(--removed); background: color-mix(in srgb, var(--removed) 9%, transparent); box-shadow: inset 3px 0 0 var(--removed); }
.diff ins { text-decoration: none; background: color-mix(in srgb, var(--added) 13%, transparent); box-shadow: inset 3px 0 0 var(--added); }
/* A changed line paired with its old line: only the changed words are marked. */
.diff del.w { text-decoration: none; color: inherit; }
.diff mark { color: inherit; border-radius: 3px; padding: 0 1px; }
.diff del mark { text-decoration: line-through; color: var(--removed); background: color-mix(in srgb, var(--removed) 24%, transparent); }
.diff ins mark { background: color-mix(in srgb, var(--added) 32%, transparent); }
.empty, .empty-state { color: var(--muted); }
.empty-state { padding: 40px; }
/* Review comments */
#comments { display: none; }
body.review #comments { display: inline-flex; }
#comments.has { color: var(--flow); background: color-mix(in srgb, var(--flow) 14%, var(--surface)); }
.cm { position: relative; padding-right: 36px; }
.cbtn { position: absolute; top: 6px; right: 4px; width: 26px; height: 26px; padding: 0; border: 0; border-radius: 8px; background: color-mix(in srgb, var(--text) 6%, var(--surface)); color: var(--muted); font-size: 14px; line-height: 1; cursor: pointer; opacity: 0; }
.cm:hover > .cbtn, .cm > .cbtn:focus-visible, .cm.has > .cbtn { opacity: 1; }
.cm.has > .cbtn { color: var(--surface); background: var(--flow); }
.cnote { display: block; margin: 6px 0 4px; padding: 8px 10px; border-left: 3px solid var(--flow); border-radius: 6px; background: color-mix(in srgb, var(--flow) 8%, var(--surface)); color: var(--text); font: 15px/1.45 var(--font); text-decoration: none; white-space: pre-wrap; cursor: pointer; }
.list > li.cnote { display: block; margin: 0; padding: 8px 14px 8px 52px; border-left: 0; border-radius: 0; }
.cnote textarea { display: block; width: 100%; min-height: 72px; padding: 6px 8px; border: 1px solid var(--border); border-radius: 6px; background: var(--surface); resize: vertical; font: inherit; color: inherit; }
.cnote .cact { display: flex; gap: 6px; margin-top: 6px; }
.cnote .cact .btn { height: 30px; font-size: 13px; }
#toast { position: fixed; left: 50%; bottom: 24px; transform: translateX(-50%); padding: 8px 14px; border-radius: 10px; background: var(--text); color: var(--bg); font-size: 14px; opacity: 0; pointer-events: none; transition: opacity .2s; z-index: 5; }
#toast.on { opacity: 1; }
/* Narrow screens: the sidebar slides in from the left. */
@media (max-width: 860px) {
  .dlink, .dwas:not([hidden]) { grid-template-columns: minmax(0, 1fr); gap: 12px; }
  .dwires { display: none; }
  .fhead { margin-left: 0; }
  #menu { display: inline-flex; }
  .top { gap: 8px; padding: 0 8px; }
  .top .meta { display: none; }
  .shell { grid-template-columns: minmax(0, 1fr); }
  #resize { display: none; }
  #side { position: fixed; top: 56px; bottom: 0; left: 0; width: min(300px, 86vw); z-index: 4; transform: translateX(-105%); transition: transform .2s; box-shadow: 0 10px 40px rgb(0 0 0 / .2); }
  body.nav #side { transform: none; }
  #view { padding: 20px 16px 100px; }
  .dtitle h2 { font-size: 20px; }
  .toc { top: calc(-20px / var(--zoom, 1)); }
}
@media (max-width: 560px) {
  .brand h1 { font-size: 0; }
  .brand h1::before { margin: 0; }
  #comments span { display: none; }
  .zoom { display: none; }
}
</style>
</head>
<body>
<header class="top">
  <button class="btn icon" id="menu" aria-label="Show the flows" aria-expanded="false" aria-controls="side"><svg viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"><path d="M2 4h12M2 8h12M2 12h12"/></svg></button>
  <div class="brand"><h1 id="title">Mirror</h1><span class="meta" id="meta"></span></div>
  <div class="search">
    <input id="q" type="search" placeholder="Search flows, steps, code  ( / )" aria-label="Search" autocomplete="off">
    <span class="meta count" id="qcount"></span>
  </div>
  <div class="tools">
    <div class="zoom" role="group" aria-label="Zoom the page">
      <button class="btn icon" id="zoom-out" title="Zoom out  ( - )" aria-label="Zoom out"><svg viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"><path d="M3.5 8h9"/></svg></button>
      <button class="btn" id="zoom-reset" title="Reset the zoom  ( 0 )" aria-label="Reset the zoom">100%</button>
      <button class="btn icon" id="zoom-in" title="Zoom in  ( + )" aria-label="Zoom in"><svg viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"><path d="M3.5 8h9M8 3.5v9"/></svg></button>
    </div>
    <button class="btn" id="comments" title="Copy all comments, to paste them to Claude">&#x1F4AC; <span>Copy comments</span></button>
    <button class="btn icon" id="theme" title="Toggle light / dark" aria-label="Toggle light or dark theme"><svg viewBox="0 0 16 16" fill="currentColor"><path d="M8 1.5a6.5 6.5 0 1 0 0 13 6.5 6.5 0 0 0 0-13Zm0 1.5v10a5 5 0 0 1 0-10Z"/></svg></button>
  </div>
</header>
<div class="shell">
  <nav id="side" aria-label="Projects, flows and pages"></nav>
  <div id="resize" role="separator" aria-orientation="vertical" aria-controls="side" aria-label="Sidebar width" aria-valuemin="200" tabindex="0" title="Drag to change the width. Double-click to reset."></div>
  <main id="view"></main>
</div>
<div id="toast" role="status" aria-live="polite"></div>
<script type="application/json" id="mirror-data">{"generated":"","title":"Mirror","projects":[]}</script>
<script id="mirror-app">
(function () {
  'use strict';

  function esc(s) {
    return String(s).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;');
  }

  function inline(s) {
    return esc(s)
      .replace(/`([^`]+)`/g, function (m, t) { return '<code>' + t + '</code>'; })
      .replace(/\*\*([^*]+)\*\*/g, function (m, t) { return '<strong>' + t + '</strong>'; })
      // A link: an https link opens in a new tab. Other links show only their text.
      .replace(/\[([^\]]+)\]\(([^)\s]+)\)/g, function (m, text, url) {
        return /^https:\/\//.test(url) ? '<a href="' + url + '" target="_blank" rel="noopener">' + text + '</a>' : text;
      });
  }

  // A code block. A `json` block that parses is indented with two spaces and colored: keys,
  // strings, numbers, and true, false and null. Other blocks show as they are.
  function codeHtml(src, lang) {
    var cls = lang ? ' data-lang="' + esc(lang) + '"' : '';
    if (lang !== 'json') return '<pre' + cls + '><code>' + esc(src) + '</code></pre>';
    var pretty;
    try { pretty = JSON.stringify(JSON.parse(src), null, 2); } catch (e) { return '<pre' + cls + '><code>' + esc(src) + '</code></pre>'; }
    var re = /("(?:\\.|[^"\\])*")(\s*:)?|\b(true|false|null)\b|-?\d+(?:\.\d+)?(?:[eE][+-]?\d+)?/g, html = '', at = 0, m;
    while ((m = re.exec(pretty))) {
      html += esc(pretty.slice(at, m.index));
      var k = m[1] ? (m[2] ? 'jk' : 'js') : m[3] ? 'jl' : 'jn';
      html += '<span class="' + k + '">' + esc(m[1] || m[0]) + '</span>' + (m[2] ? esc(m[2]) : '');
      at = re.lastIndex;
    }
    return '<pre' + cls + '><code>' + html + esc(pretty.slice(at)) + '</code></pre>';
  }

  // The sections that show as a callout box, and the lists with their own markers.
  var CALLOUT = { 'context': 'goal', 'goal': 'goal', 'non-goal': 'non', 'open questions': 'q' };
  var LISTS = { 'acceptance criteria': 'checks', 'constraints': 'nums' };

  // A bullet as HTML. A short name before `: ` shows in bold, like `Header: the shop name`.
  function bulletHtml(s) {
    var m = /^([^:`*[\]]{1,28}):\s+(.*)$/.exec(s);
    return m ? '<strong class="bk">' + inline(m[1]) + ':</strong> ' + inline(m[2]) : inline(s);
  }

  // A button that opens a flow or page of the mirror.
  function callButton(id, mark) {
    return '<button type="button" class="call" data-goto="' + id + '" title="Open ' + id + '">' + id + mark + '</button>';
  }

  // A header line like `**Relates to:** `api/get-order``, as a chip. Each flow or page in it
  // is a button that opens it.
  function chipLine(name, value) {
    var v = inline(value).replace(/<code>([a-z0-9_-]+\/[a-z0-9_.-]+)<\/code>/gi, function (m, id) { return callButton(id, ''); });
    return '<span class="mchip"><b>' + inline(name) + '</b> ' + v + '</span>';
  }

  // Headings, bullet and numbered lists, tables, code fences, paragraphs. Input is escaped first.
  // Context, Goal, Non-goal and Open questions show in a callout box. Acceptance criteria show
  // as checkboxes, and Constraints as numbers. Header lines like `**Relates to:** …` are chips.
  // folds: when given, each `#` or `##` section becomes a closed <details>; folds[i] true opens section i.
  function renderMd(text, folds) {
    var out = [], list = null, code = null, lang = '', sec = -1, box = false, lcls = '';
    function closeList() {
      if (list) { out.push(list === 'table' ? '</tbody></table>' : list === 'chips' ? '</div>' : '</' + list + '>'); list = null; }
    }
    function openList(tag) {
      if (list === tag) return;
      closeList();
      list = tag;
      out.push(tag === 'chips' ? '<div class="mchips">' : '<' + tag + (tag === 'ul' && lcls ? ' class="' + lcls + '"' : '') + '>');
    }
    function closeBox() { if (box) { closeList(); out.push('</div>'); box = false; } }
    function cells(line, tag) {
      return '<tr>' + line.trim().replace(/^\||\|$/g, '').split('|').map(function (c) {
        return '<' + tag + '>' + inline(c.trim()) + '</' + tag + '>';
      }).join('') + '</tr>';
    }
    String(text || '').split(/\r?\n/).forEach(function (line) {
      var m;
      if (code !== null) {
        if (/^```/.test(line)) { out.push(codeHtml(code.join('\n'), lang)); code = null; }
        else code.push(line);
        return;
      }
      if (/^\s*\|/.test(line)) {
        if (/^\s*\|[\s:|-]+\|\s*$/.test(line)) return; // separator row
        if (list === 'table') { out.push(cells(line, 'td')); return; }
        closeList();
        list = 'table';
        out.push('<table><thead>' + cells(line, 'th') + '</thead><tbody>');
        return;
      }
      if (/^```/.test(line)) { closeList(); code = []; lang = line.replace(/^```/, '').trim().toLowerCase(); return; }
      if ((m = /^\*\*([^*]+?):\*\*\s*(.*)$/.exec(line))) { openList('chips'); out.push(chipLine(m[1], m[2])); return; }
      if ((m = /^(#{1,6})\s+(.*)$/.exec(line))) {
        closeList();
        closeBox();
        if (folds && m[1].length <= 2) {
          if (sec >= 0) out.push('</div></details>');
          sec++;
          out.push('<details class="fold" data-fold="' + sec + '"' + (folds[sec] ? ' open' : '') + '><summary>' + inline(m[2]) + '</summary><div>');
          return;
        }
        var lv = Math.min(m[1].length + 3, 6), t = m[2].trim().toLowerCase(), kind = CALLOUT[t];
        lcls = LISTS[t] || '';
        out.push('<h' + lv + (kind ? ' class="h-' + kind + '"' : '') + '>' + inline(m[2]) + '</h' + lv + '>');
        if (kind) { out.push('<div class="callout c-' + kind + '">'); box = true; }
        return;
      }
      if ((m = /^\s*[-*]\s+(.*)$/.exec(line))) { openList('ul'); out.push('<li>' + bulletHtml(m[1]) + '</li>'); return; }
      if ((m = /^\s*\d+\.\s+(.*)$/.exec(line))) { openList('ol'); out.push('<li>' + inline(m[1]) + '</li>'); return; }
      closeList();
      // The label line of an example block, like `Example (201):`.
      if (/^Example\b.*:$/.test(line.trim())) { out.push('<p class="exl">' + inline(line.trim().replace(/:$/, '')) + '</p>'); return; }
      if (line.trim()) out.push('<p>' + inline(line) + '</p>');
    });
    closeList();
    if (code !== null) out.push(codeHtml(code.join('\n'), lang));
    closeBox();
    if (sec >= 0) out.push('</div></details>');
    return out.join('');
  }

  // The first plain paragraph of a markdown text: the short definition shown on a row.
  function summary(md) {
    var out = [];
    String(md || '').split(/\r?\n/).some(function (line) {
      var s = line.trim();
      if (!s || /^(#|[-*]\s|\d+\.\s|\||```)/.test(s)) return out.length > 0;
      out.push(s);
      return false;
    });
    return out.join(' ');
  }

  var BADGE = { http: 'HTTP', main: 'MAIN', message: 'MSG', schedule: 'CRON', page: 'PAGE' };
  var STATUS = { added: 1, changed: 1, removed: 1 };

  // One project as rows: the project, its flows, and the steps of each flow.
  function model(p) {
    var pn = { key: p.id, type: 'project', title: p.id, label: p.id, sub: p.kind || '', badge: 'PROJECT', status: p.status || null, item: p };
    var all = [pn];
    var flows = (p.flows || []).map(function (f) {
      var key = p.id + '/' + f.id;
      var fn = { key: key, type: f.kind === 'page' ? 'page' : 'flow', title: f.id, label: f.id, sub: f.entry || '',
        badge: BADGE[f.trigger] || '', status: f.status || null, item: f };
      fn.unit = typeof f.actions === 'string' ? 'action' : 'step';
      all.push(fn);
      fn.steps = (f.steps || []).map(function (s, i) {
        var sn = { key: key + '#' + i, type: 'step', title: s.n + '. ' + s.text, label: s.title || s.text, num: s.n, sub: '',
          status: s.status || null, item: s, parent: f, parentKey: key };
        all.push(sn);
        return sn;
      });
      return fn;
    });
    return { project: pn, flows: flows, groups: groups(flows), all: all };
  }

  // Flows by the group of their frontmatter, in order of first use. Flows without a group go last.
  function groups(flows) {
    var out = [], by = {}, other = [];
    flows.forEach(function (f) {
      var g = String(f.item.group || '').trim();
      if (!g) { other.push(f); return; }
      if (!by[g]) out.push(by[g] = { name: g, flows: [] });
      by[g].flows.push(f);
    });
    if (other.length) out.push({ name: out.length ? 'other' : '', flows: other });
    return out;
  }

  function statusClass(n) { return STATUS[n.status] ? ' st-' + n.status : ''; }

  // The bullets of an action as HTML, with the label of each (`Call:`, `Then:`, `Fail:`).
  function actionDetails(details) {
    var d = details || [];
    return d.length ? '<ul class="details">' + d.map(function (x) {
      var m = /^(Call|Then|Fail):\s*(.*)$/.exec(x);
      var h = m ? inline(m[2]) : inline(x);
      // A call to a flow of the mirror (`project/flow`) links to that flow.
      if (m && m[1] === 'Call') h = h.replace(/^<code>([a-z0-9_-]+\/[a-z0-9_.-]+)<\/code>/i, function (m, id) { return callButton(id, ' \u2197'); });
      return '<li>' + (m ? '<span class="meta">' + m[1] + '</span> ' + h : h) + '</li>';
    }).join('') + '</ul>' : '';
  }

  function matches(n, q) {
    q = String(q || '').trim().toLowerCase();
    if (!q) return false;
    return [n.title, n.sub, n.item && n.item.trigger].join('\n').toLowerCase().indexOf(q) >= 0;
  }

  // True when a project, or a flow or step in it, has a review status.
  function hasChanges(p) {
    return !!STATUS[p.status] || (p.flows || []).some(function (f) {
      return !!STATUS[f.status] || (f.steps || []).some(function (s) { return !!STATUS[s.status]; });
    });
  }

  // Line diff of two texts as HTML: old lines in <del>, new lines in <ins>, same lines in <span>.
  // An old line and the new line that replaced it are paired, and only the words that changed in
  // them are marked, in <mark>.
  // ponytail: O(n*m) LCS table, fine for doc-sized texts; use Myers if docs grow to thousands of lines.
  function diffHtml(a, b) {
    a = String(a || '').split(/\r?\n/); b = String(b || '').split(/\r?\n/);
    var n = a.length, m = b.length, ops = [], i, j, k, from;
    var t = lcs(a, b);
    for (i = 0, j = 0; i < n || j < m;) {
      if (i < n && j < m && a[i] === b[j]) { ops.push({ tag: 'span', s: a[i] }); i++; j++; }
      else if (j < m && (i === n || t[i][j + 1] >= t[i + 1][j])) ops.push({ tag: 'ins', s: b[j++] });
      else ops.push({ tag: 'del', s: a[i++] });
    }
    // In each run of changed lines, show the old lines first, then the new ones.
    for (i = 0; i < ops.length;) {
      if (ops[i].tag === 'span') { i++; continue; }
      var dels = [], inss = [];
      for (j = i; j < ops.length && ops[j].tag !== 'span'; j++) (ops[j].tag === 'del' ? dels : inss).push(ops[j]);
      // Pair each old line with the most alike new line after the last pair, when one is alike enough.
      // ponytail: many lines on both sides would mean many word diffs; then pair the k-th with the k-th.
      var many = dels.length * inss.length > 400;
      for (k = 0, from = 0; k < dels.length; k++) {
        var best = null, at = -1;
        for (var q = many ? k : from; q < (many ? k + 1 : inss.length) && q < inss.length; q++) {
          var r = wordDiff(dels[k], inss[q]);
          if (r && (!best || r.score > best.score)) { best = r; at = q; }
        }
        if (best) { dels[k].w = best.a; inss[at].w = best.b; from = at + 1; }
      }
      ops.splice.apply(ops, [i, j - i].concat(dels, inss));
      i = j;
    }
    var out = [], fence = false;
    ops.forEach(function (o) {
      var r = diffLine(o.s, fence, o.w);
      if (/^\s*```/.test(o.s)) fence = !fence;
      out.push('<' + o.tag + (o.w ? (r.cls ? r.cls.replace(/"$/, ' w"') : ' class="w"') : r.cls) + (r.style || '') + '>' + (r.html || ' ') + '</' + o.tag + '>');
    });
    return '<div class="diff">' + out.join('') + '</div>';
  }

  // The LCS length table of two lists: t[i][j] is the longest common part of a[i..] and b[j..].
  function lcs(a, b) {
    var n = a.length, m = b.length, t = [], i, j;
    for (i = n; i >= 0; i--) {
      t[i] = [];
      for (j = m; j >= 0; j--) t[i][j] = i === n || j === m ? 0 : a[i] === b[j] ? t[i + 1][j + 1] + 1 : Math.max(t[i + 1][j], t[i][j + 1]);
    }
    return t;
  }

  // Word diff of an old line and a new line. When enough of the line stayed, returns `a` and `b`:
  // the two texts with the changed words between \uE000 and \uE001, and `score`: the part that
  // stayed, 0 to 1. The markdown marker at the start of a line (indent, `#`, `-`, `1.`, `|`) is
  // left out, so the line keeps its shape. A word is a code span, a name like `order.paid` or
  // `items[].id`, a run of spaces, or one other character.
  var WORD = /`[^`]*`|\s+|[\w\u00C0-\uFFFF]+(?:(?:[.\/:-]|\[\]\.?)[\w\u00C0-\uFFFF]+)*|[^\s\w\u00C0-\uFFFF]/g;
  var LEAD = /^\s*(?:#{1,6}\s+|(?:[-*]|\d+\.)\s+|\|)?/;
  function wordDiff(d, n) {
    var pa = LEAD.exec(d.s)[0], pb = LEAD.exec(n.s)[0];
    var a = d.s.slice(pa.length).match(WORD) || [], b = n.s.slice(pb.length).match(WORD) || [];
    if (!a.length || !b.length || a.length * b.length > 40000) return null;
    var t = lcs(a, b), i = 0, j = 0, x = [], y = [], same = 0, size = 0;
    while (i < a.length || j < b.length) {
      if (i < a.length && j < b.length && a[i] === b[j]) { x.push([a[i], 0]); y.push([b[j], 0]); if (/\S/.test(a[i])) same += a[i].length; i++; j++; }
      else if (j < b.length && (i === a.length || t[i][j + 1] >= t[i + 1][j])) y.push([b[j++], 1]);
      else x.push([a[i++], 1]);
    }
    a.concat(b).forEach(function (w) { if (/\S/.test(w)) size += w.length; });
    // Mostly rewritten: show the whole lines as changed, not a scatter of marks.
    if (!size || same * 2 / size < 0.4) return null;
    return { a: pa + marked(x), b: pb + marked(y), score: same * 2 / size };
  }

  // Words joined, a run of changed words between \uE000 and \uE001. A space between two changed
  // words is in the run; a space at its edge is not.
  function marked(ws) {
    for (var k = 0; k < ws.length; k++) {
      if (ws[k][1] || !/^\s+$/.test(ws[k][0])) continue;
      var p = k - 1, q = k + 1;
      while (q < ws.length && /^\s+$/.test(ws[q][0])) q++;
      if (p >= 0 && q < ws.length && ws[p][1] && ws[q][1]) ws[k][1] = 1;
    }
    var out = '', on = false;
    ws.forEach(function (w, k) {
      var ch = w[1] && !(/^\s+$/.test(w[0]) && (!ws[k - 1] || !ws[k - 1][1] || !ws[k + 1] || !ws[k + 1][1]));
      if (ch && !on) { out += '\uE000'; on = true; }
      if (!ch && on) { out += '\uE001'; on = false; }
      out += w[0];
    });
    return out + (on ? '\uE001' : '');
  }

  // HTML with \uE000 and \uE001 turned into <mark> and </mark>. A mark never crosses a tag: it
  // closes before the tag and opens again after it. Inside a tag the two characters are dropped.
  function marks(html) {
    var on = false;
    return html.split(/(<[^>]*>)/).map(function (part, k) {
      if (k % 2) {
        if (/\uE000/.test(part)) on = true;
        if (/\uE001/.test(part)) on = part.lastIndexOf('\uE000') > part.lastIndexOf('\uE001');
        return part.replace(/[\uE000\uE001]/g, '');
      }
      var s = (on ? '<mark>' : '') + part.replace(/[\uE000\uE001]/g, function (c) { on = c === '\uE000'; return on ? '<mark>' : '</mark>'; });
      return on ? s + '</mark>' : s;
    }).join('').replace(/<mark><\/mark>/g, '');
  }

  // One markdown line of a diff as HTML: a heading, a list item, a code or table line, or text.
  // `w`, when given, is the same line with its changed words marked (see wordDiff).
  function diffLine(s, fence, w) {
    var m, v = w === undefined ? s : w;
    if (fence || /^\s*(```|\|)/.test(s)) return { cls: ' class="dc"', html: marks(esc(v)) };
    if ((m = /^#{1,6}\s+(.*)$/.exec(s))) return { cls: ' class="dh"', html: marks(inline(v.slice(s.length - m[1].length))) };
    if ((m = /^(\s*)([-*]|\d+\.)\s+(.*)$/.exec(s))) {
      return { cls: ' class="dl"', style: ' style="--ind:' + Math.floor(m[1].length / 2) + '"',
        html: '<i>' + (/\d/.test(m[2]) ? esc(m[2]) : '•') + '</i>' + marks(inline(v.slice(s.length - m[3].length))) };
    }
    return { cls: '', html: marks(inline(v)) };
  }

  // The text of a part. `input` and `output` come from `flow.md`. Older data has no `input`,
  // `output` or `contract`, only `boundary`: the contract is the boundary, and `input` and
  // `output` are its example blocks before and after the `## Output` heading.
  function partSource(it, tab) {
    if (tab === 'contract') return it.contract !== undefined ? it.contract : it.boundary;
    if (tab !== 'input' && tab !== 'output') return it[tab];
    if (it[tab] !== undefined) return it[tab];
    var b = (it.contract !== undefined ? it.contract : it.boundary) || '', m = /^##[ \t]+Output\b.*$/m.exec(b);
    return examples(tab === 'input' ? (m ? b.slice(0, m.index) : b) : (m ? b.slice(m.index) : ''));
  }

  // Each fenced block of a markdown text, with its `Example …:` label line when it has one.
  function examples(md) {
    var lines = String(md || '').split(/\r?\n/), out = [], label = null;
    for (var i = 0; i < lines.length; i++) {
      var l = lines[i];
      if (/^Example\b.*:$/.test(l.trim())) { label = l.trim(); continue; }
      if (/^\s*```/.test(l)) {
        var j = i + 1;
        while (j < lines.length && !/^\s*```\s*$/.test(lines[j])) j++;
        out.push((label ? label + '\n\n' : '') + lines.slice(i, j + 1).join('\n'));
        label = null;
        i = j;
      } else if (l.trim()) label = null;
    }
    return out.join('\n\n');
  }

  // The tabs of a flow or a page, one per file. A flow: the flow itself (its input, steps and
  // output), its full contract, and its rules. A page: its UI when it has a design picture, its
  // actions, its design, and its rules. A project has no tabs.
  function flowTabs(n) {
    var rules = { id: 'rules', label: 'Rules', parts: ['rules'] };
    if (n.type === 'flow') {
      return [{ id: 'flow', label: 'Flow', parts: ['input', 'steps', 'output'] }, { id: 'contract', label: 'Contract', parts: ['contract'] }, rules];
    }
    if (n.type !== 'page') return null;
    var ui = n.item.designSvg || n.item.designImage ? [{ id: 'ui', label: 'UI', parts: ['ui'] }] : [];
    return ui.concat([{ id: 'actions', label: 'Actions', parts: [n.unit === 'action' ? 'actions' : 'steps'] },
      { id: 'design', label: 'Design', parts: ['design'] }, rules]);
  }

  // The wireframes of a page: the main view (name '') from `design.svg`, then each variant from
  // `design-<name>.svg`.
  var UIV = '';
  function uiViews(it) { return [{ name: '', svg: it.designSvg }].concat(it.designVariants || []); }
  function viewSvg(it, name) {
    if (!it) return undefined;
    if (!name) return it.designSvg;
    var v = (it.designVariants || []).filter(function (x) { return x.name === name; })[0];
    return v ? v.svg : undefined;
  }
  function viewLabel(name) { return name ? name.charAt(0).toUpperCase() + name.slice(1).replace(/-/g, ' ') : 'Main'; }
  // When a variant shows: its bullet in `## Variants` of design.md, like ``- `guest`: the user is not signed in.``
  function variantNote(it, name) {
    if (!name) return '';
    var m = new RegExp('^\\s*[-*]\\s+`' + name.replace(/[^a-z0-9_-]/gi, '') + '`:\\s*(.+)$', 'mi').exec(it.design || '');
    return m ? m[1].trim() : '';
  }
  // The variations sheet of a view: `variations.svg` for the main view, `variations-<variant>.svg`
  // for a variant. Each `<g data-variation="<Component>: <variation>">` in it becomes a card.
  function varSvg(it, name) {
    var v = it && (it.designVariations || []).filter(function (x) { return x.name === (name || ''); })[0];
    return v ? v.svg : undefined;
  }
  function varChanged(it, name) {
    return !!it.old && it.old.designVariations !== undefined && varSvg(it.old, name) !== varSvg(it, name);
  }
  // The text of a component in `## Components` of design.md, like ``- `Button`: primary for "Pay".``
  function componentNote(it, comp) {
    var m = new RegExp('^\\s*[-*]\\s+`' + comp.replace(/[^a-z0-9_-]/gi, '') + '`:\\s*(.+)$', 'mi').exec(it.design || '');
    return m ? m[1].trim() : '';
  }

  // True when a view of the page changed on a review page.
  function viewChanged(it, name) {
    if (!it.old) return false;
    if (!name) return it.old.designSvg !== undefined && it.old.designSvg !== it.designSvg;
    return it.old.designVariants !== undefined && viewSvg(it.old, name) !== viewSvg(it, name);
  }

  // True when a part of a tab changed on a review page.
  function tabChanged(n, t) {
    var it = n.item;
    return t.parts.some(function (p) {
      if (p === 'ui') return uiViews(it).some(function (v) { return viewChanged(it, v.name) || varChanged(it, v.name); }) ||
        (!!it.old && it.old.designVariations !== undefined && (it.old.designVariations || []).some(function (v) { return varSvg(it, v.name) === undefined; })) ||
        (!!it.old && it.old.designVariants !== undefined && (it.old.designVariants || []).some(function (v) { return viewSvg(it, v.name) === undefined; }));
      if (p === 'steps' || p === 'actions') return (n.steps || []).some(function (s) { return !!STATUS[s.status]; });
      return !!it.old && tabText(Object.assign({}, it, it.old), p) !== tabText(it, p);
    });
  }

  // The text of a row tab, as the diff compares it. The definition tab also holds the frontmatter.
  function tabText(it, tab) {
    if (tab !== 'definition' || it.trigger === undefined) return partSource(it, tab) || '';
    return ['trigger: ' + (it.trigger || ''), 'entry: ' + (it.entry || ''), 'group: ' + (it.group || ''), '', it.definition || ''].join('\n');
  }

  function rowTabs(n) {
    // A page with a design picture shows it first, as its UI.
    var ui = n.item && (n.item.designSvg || n.item.designImage) ? ['ui'] : [];
    return n.type === 'project' ? ['definition'] : n.type === 'page' ? ['definition'].concat(ui, [n.unit === 'action' ? 'actions' : 'steps', 'design', 'rules'])
      : ['definition', 'input', 'steps', 'output', 'contract', 'rules'];
  }


  // The bullets under a step header. Old data has no details: its text holds them.
  function detailsHtml(s) {
    var d = s.details || [];
    return d.length ? '<ul class="details">' + d.map(function (x) { return '<li>' + inline(x) + '</li>'; }).join('') + '</ul>' : '';
  }

  function body(n, tab, folds) {
    var it = n.item;
    if (tab === 'steps' || tab === 'actions') {
      var steps = it.steps || [], act = tab === 'actions', tag = act ? 'ul' : 'ol';
      return steps.length ? '<' + tag + ' class="list">' + steps.map(function (s, i) {
        return '<li data-key="' + esc(n.key + '#' + i) + '"' + (STATUS[s.status] ? ' class="st-' + s.status + '"' : '') + '><span class="n">' + (act ? '•' : esc(s.n)) + '</span><div><strong>' +
          inline(s.title || s.text) + '</strong>' + (act ? actionDetails(s.details) : detailsHtml(s)) + '</div></li>';
      }).join('') + '</' + tag + '>' : '<p class="empty">' + (act ? 'No actions.' : 'No steps.') + '</p>';
    }
    // The UI part shows the design picture. An SVG shows its actions beside it, with a line from
    // each control to its action. A page with variants shows a bar of its views above it.
    var vname = viewSvg(it, UIV) !== undefined ? UIV : '', svg = viewSvg(it, vname), views = uiViews(it);
    var shot = tab !== 'ui' ? '' : svg ? '<div class="dlink"><div class="shot demo" data-demo="' + esc(n.key) + '" data-view="' + esc(vname) + '"></div>' +
      '<ul class="dacts" aria-label="Actions"></ul><svg class="dwires" aria-hidden="true"></svg></div>' +
      '<p class="hint">Each line links a part of the page to its action. Click either one to follow it. A call opens the backend flow.</p>' : designImageHtml(it.designImage);
    // A changed design on a review page: a switch between the new design and the old one.
    if (shot && svg && viewChanged(it, vname) && viewSvg(it.old, vname) !== undefined) {
      shot = '<div class="dver" role="group" aria-label="Design version"><button type="button" class="on" data-dver="after" aria-pressed="true">After</button>' +
        '<button type="button" data-dver="before" aria-pressed="false">Before</button><span>The design changed.</span></div>' +
        '<div class="dwas" hidden><div class="shot demo was" data-demo-old="' + esc(n.key) + '" data-view="' + esc(vname) + '"></div></div><div class="dnow">' + shot + '</div>';
    }
    if (shot && svg && varSvg(it, vname) !== undefined) {
      shot += '<h4 class="vhead">Variations' + (varChanged(it, vname) ? markHtml('changed', 'Changed') : '') + '</h4>' +
        '<div class="vars" data-vars="' + esc(n.key) + '" data-view="' + esc(vname) + '"></div>';
    }
    if (tab === 'ui' && svg && views.length > 1) {
      var note = variantNote(it, vname);
      shot = '<div class="uivs" role="tablist" aria-label="Views of the page">' + views.map(function (v) {
        return '<button type="button" role="tab" data-uiv="' + esc(v.name) + '" aria-selected="' + (v.name === vname) + '">' +
          esc(viewLabel(v.name)) + (viewChanged(it, v.name) || varChanged(it, v.name) ? markHtml('changed', 'Changed') : '') + '</button>';
      }).join('') + '</div>' + (note ? '<p class="uvnote"><b>' + esc(viewLabel(vname)) + ':</b> ' + inline(note) + '</p>' : '') + shot;
    }
    // A changed item keeps its old values in `old`: show the changed lines of this tab.
    if (it.old) {
      var before = tabText(Object.assign({}, it, it.old), tab), after = tabText(it, tab);
      if (before !== after) return shot + diffHtml(before, after);
    }
    var src = partSource(it, tab);
    return shot + (src ? renderMd(src, null) : shot ? '' : '<p class="empty">' + (tab === 'input' || tab === 'output' ? 'No example.' : 'Nothing here yet.') + '</p>');
  }

  // A relative path or an https URL. A click opens the full image.
  function designImageHtml(src) {
    if (!src || /^(?!https:)[a-z][a-z0-9+.-]*:/i.test(src) || /^\/\//.test(src)) return '';
    return '<a class="shot" href="' + esc(src) + '" target="_blank" rel="noopener"><img src="' + esc(src) + '" alt="Design" loading="lazy"></a>';
  }

  // The path of a flow, and its name when another flow of the project has the same path.
  function pathHtml(n, flows) {
    var p = badgeOf(n).path, dup = (flows || []).some(function (f) { return f !== n && badgeOf(f).path === p; });
    return esc(p) + (dup ? '<small>' + esc(n.label) + '</small>' : '');
  }

  // The badge and the title of a flow or page: an HTTP flow shows its method and path.
  function badgeOf(n) {
    var m = n.item.trigger === 'http' && /^([A-Z]+)\s+(.+)$/.exec(n.sub || '');
    if (m) return { badge: m[1], path: m[2] };
    return { badge: n.badge || (n.type === 'page' ? 'PAGE' : 'FLOW'), path: n.sub || n.label };
  }

  function chipHtml(n) {
    return STATUS[n.status] ? '<span class="chip" style="--c: var(--' + n.status + ')">' + n.status + '</span>' : '';
  }

  function markHtml(status, title) {
    return STATUS[status] ? '<span class="mark" style="--c: var(--' + status + ')" title="' + esc(title || status) + '"></span>' : '';
  }

  // True when a flow or one of its steps has a review status.
  function flowChanged(f) {
    return !!STATUS[f.status] || f.steps.some(function (s) { return !!STATUS[s.status]; });
  }

  // The header of a section that folds. key: its key in shut. open: false for a closed section.
  function foldHead(key, open, label) {
    return '<button type="button" class="fhead" data-fold-sec="' + esc(key) + '" aria-expanded="' + open + '">' + label + '</button>';
  }

  function partLabel(tab) { return tab === 'ui' ? 'UI' : tab.charAt(0).toUpperCase() + tab.slice(1); }

  // One part of a flow or page: a heading and its text. The definition is the lead, with no heading.
  // A part is always open: its heading is a label, not a fold button.
  // bare: true for the only part of a tab. The tab names it, so it has no heading.
  function partHtml(n, tab, folds, bare) {
    var text = body(n, tab, folds), lead = tab === 'definition' && text.indexOf('class="diff"') < 0, count = (tab === 'steps' || tab === 'actions') ? (n.item.steps || []).length : 0;
    return '<section class="part' + (lead ? ' lead' : '') + (bare ? ' bare' : '') + '" data-part="' + tab + '">' +
      (lead || bare ? '' : '<h3>' + partLabel(tab) + (count ? ' <small>' + count + '</small>' : '') + '</h3>') +
      '<div class="db">' + text + '</div></section>';
  }

  // A flow or page as a document: its title, its definition, a bar of tabs, then the parts of
  // the open tab. Each tab shows one file.
  // group: the group name of the flow, shown in the path above the title.
  // ftab: the id of the open tab. shut is not used: the parts do not fold.
  function flowHtml(n, group, shut, ftab, uiv) {
    UIV = uiv || '';
    var b = badgeOf(n), parts = rowTabs(n), pid = n.key.split('/')[0], tabs = flowTabs(n);
    var kind = n.type === 'page' ? 'page' : (n.item.trigger || 'flow') + ' flow';
    var cur = tabs && (tabs.filter(function (t) { return t.id === ftab; })[0] || tabs[0]);
    var rest = tabs ? '<nav class="toc ftabs" role="tablist" aria-label="Views">' + tabs.map(function (t) {
      return '<button type="button" role="tab" data-ftab="' + t.id + '" aria-selected="' + (t === cur) + '">' + t.label +
        (tabChanged(n, t) ? markHtml('changed', 'Has changes') : '') + '</button>';
    }).join('') + '</nav>' + cur.parts.map(function (t) { return partHtml(n, t, null, cur.parts.length === 1); }).join('')
      : '<nav class="toc" aria-label="Parts">' + parts.slice(1).map(function (t) {
        return '<button type="button" data-part="' + t + '">' + partLabel(t) + '</button>';
      }).join('') + '</nav>' + parts.slice(1).map(function (t) { return partHtml(n, t); }).join('');
    return '<article class="doc' + statusClass(n) + '" data-row="' + esc(n.key) + '">' +
      '<div class="crumb"><button type="button" data-go="' + esc(pid) + '">' + esc(pid) + '</button>' +
      (group ? '<span aria-hidden="true">/</span><span>' + esc(group) + '</span>' : '') + '</div>' +
      '<div class="dtitle"><span class="badge">' + esc(b.badge) + '</span><h2>' + esc(b.path) + '</h2>' + chipHtml(n) + '</div>' +
      '<div class="dname">' + esc(n.label) + ' · ' + esc(kind) + '</div>' +
      partHtml(n, 'definition') + rest + '</article>';
  }

  // A flow or page as a card in a project overview. A click opens it. flows: all flows of the project.
  function cardHtml(n, flows) {
    var b = badgeOf(n);
    return '<button type="button" class="card' + statusClass(n) + '" data-go="' + esc(n.key) + '"' +
      (STATUS[n.status] ? ' style="--c: var(--' + n.status + ')"' : '') + '>' +
      '<span class="ch"><span class="badge">' + esc(b.badge) + '</span><span class="te">' + pathHtml(n, flows) + '</span>' + chipHtml(n) + '</span>' +
      '<span class="cs">' + inline(summary(n.item.definition) || n.label) + '</span></button>';
  }

  // A project as a document: its definition, its changes on a review page, then all its flows.
  // m: the model of the project. folds: the open sections of its definition. pi: its index, for its color.
  // shut(key): true for each closed section or group. Keys: `<project>#changes`, `<project>#flows`, `<project>>group`.
  function projectHtml(m, folds, pi, shut) {
    var n = m.project, changed = m.flows.filter(flowChanged);
    function card(f) { return cardHtml(f, m.flows); }
    function closed(key) { return !!shut && shut(key); }
    function sec(key, label, inner) {
      var c = closed(key);
      return '<section class="part' + (c ? ' shut' : '') + '"><h3>' + foldHead(key, !c, label) + '</h3>' + (c ? '' : inner) + '</section>';
    }
    return '<article class="doc proj' + statusClass(n) + '" data-row="' + esc(n.key) + '" style="--c: var(--tab-' + ((pi || 0) % 5 + 1) + ')">' +
      '<div class="dtitle"><h2>' + esc(n.label) + '</h2>' + (n.sub ? '<span class="kind">' + esc(n.sub) + '</span>' : '') + chipHtml(n) + '</div>' +
      partHtml(n, 'definition', folds) +
      (changed.length ? sec(n.key + '#changes', 'Changes <small>' + changed.length + '</small>', '<div class="cards">' + changed.map(card).join('') + '</div>') : '') +
      sec(n.key + '#flows', (m.flows.some(function (f) { return f.type === 'page'; }) ? 'Pages and flows' : 'Flows') + ' <small>' + m.flows.length + '</small>',
        m.flows.length ? m.groups.map(function (g) {
          var gk = n.key + '>' + g.name, c = !!g.name && closed(gk);
          return (g.name ? '<h4 class="gname' + (c ? ' shut' : '') + '">' + foldHead(gk, !c, esc(g.name) + (c ? ' <small>' + g.flows.length + '</small>' : '')) + '</h4>' : '') +
            (c ? '' : '<div class="cards">' + g.flows.map(card).join('') + '</div>');
        }).join('') : '<p class="empty">No flows yet.</p>') + '</article>';
  }

  // The sidebar: each project, then its flows by group. keep(f): true for each flow to show.
  // sel: the key of the open project or flow. shut(key): true for each closed group. A closed
  // group shows only its header, with a mark when a flow in it changed.
  // read(f): on a review page, true or false for a changed flow (checked as reviewed or not), and null
  // for a flow without changes, which gets no check. Without read, no checks.
  function treeHtml(models, sel, keep, shut, read) {
    return models.map(function (m, i) {
      var p = m.project, flows = m.flows.filter(keep);
      if (!flows.length && !keep(null, p)) return '';
      // A closed project shows only its own row. Its key: `side:<project>`.
      var pk = 'side:' + p.key, pclosed = !!shut && shut(pk);
      return '<div class="tp"><div class="tprow"><button type="button" class="tfold" data-group="' + esc(pk) + '" aria-expanded="' + !pclosed + '" aria-label="' +
        (pclosed ? 'Open ' : 'Close ') + esc(p.label) + '"></button><button type="button" class="tproj' + (sel === p.key ? ' on' : '') + '" data-go="' + esc(p.key) + '" style="--c: var(--tab-' + (i % 5 + 1) + ')">' +
        '<span class="pdot"></span><span>' + esc(p.label) + '</span>' + (p.sub ? '<small>' + esc(p.sub) + '</small>' : '') +
        markHtml(hasChanges(p.item) || (pclosed && flows.some(flowChanged)) ? 'changed' : null, 'Has changes') + '</button></div>' +
        (pclosed ? '' : groups(flows).map(function (g) {
          var gk = p.key + '/' + g.name, closed = !!g.name && !!shut && shut(gk, g);
          var head = g.name ? '<button type="button" class="tgroup" data-group="' + esc(gk) + '" aria-expanded="' + !closed + '">' + esc(g.name) +
            (closed ? ' <small>' + g.flows.length + '</small>' + markHtml(g.flows.some(flowChanged) ? 'changed' : null, 'Has changes') : '') + '</button>' : '';
          return head + (closed ? '' : g.flows.map(function (f) {
            var b = badgeOf(f), st = STATUS[f.status] ? f.status : flowChanged(f) ? 'changed' : null;
            var done = read ? read(f) : null;
            var item = '<button type="button" class="titem' + statusClass(f) + (sel === f.key ? ' on' : '') + (done ? ' read' : '') + '" data-go="' + esc(f.key) + '" title="' + esc(f.sub || f.label) + ' (' + esc(f.label) + ')">' +
              '<span class="tb">' + esc(b.badge) + '</span><span class="te">' + pathHtml(f, m.flows) + '</span>' + markHtml(st) + '</button>';
            if (done === null) return item;
            return '<div class="trow">' + item + '<button type="button" class="tcheck" data-read="' + esc(f.key) + '" aria-pressed="' + done + '" aria-label="' +
              (done ? 'Mark as not reviewed: ' : 'Mark as reviewed: ') + esc(f.label) + '" title="' + (done ? 'Reviewed. Click to mark as not reviewed.' : 'Mark as reviewed') + '"></button></div>';
          }).join(''));
        }).join('')) + '</div>';
    }).join('');
  }

  // All review comments as one markdown text, to paste to Claude. The mirror:change skill reads it.
  // page: the file name of the review page. list: { where, quote, text }, in page order.
  function commentsText(page, list) {
    return ['# Mirror review comments', '', 'Page: ' + page, ''].concat(list.map(function (c, i) {
      return '## ' + (i + 1) + '. ' + c.where + '\n\n' + String(c.quote).split('\n').map(function (q) { return '> ' + q; }).join('\n') +
        '\n\n' + String(c.text).trim() + '\n';
    })).join('\n');
  }

  globalThis.MirrorViewer = { esc: esc, renderMd: renderMd, summary: summary, model: model, groups: groups, matches: matches, hasChanges: hasChanges,
    diffHtml: diffHtml, actionDetails: actionDetails, badgeOf: badgeOf, flowHtml: flowHtml, flowTabs: flowTabs, projectHtml: projectHtml, treeHtml: treeHtml,
    commentsText: commentsText };
  if (typeof document === 'undefined') return;

  // ---- Browser only below ----

  // sel: the key of the open project or flow. hits: the search matches in all projects.
  // ftab: the open tab of the open flow or page. '' opens its first tab. uiv: the open view of
  // the UI tab of a page, '' for the main view.
  var state = { sel: '', ftab: '', uiv: '', models: [], q: '', hits: [], hit: -1, changedOnly: false, folds: {}, shut: {}, comments: {}, ckeys: [], editing: null, draft: '', zoom: 1, sideWidth: 290, read: {}, readFilter: 'all' };

  function $(id) { return document.getElementById(id); }
  function sel(attr, value) { return '[' + attr + '="' + String(value).replace(/["\\]/g, '\\$&') + '"]'; }

  // ---- Theme ----

  var media = window.matchMedia ? window.matchMedia('(prefers-color-scheme: dark)') : null;
  function savedTheme() { try { return localStorage.getItem('mirror-theme'); } catch (e) { return null; } }
  function applyTheme() {
    document.documentElement.setAttribute('data-theme', savedTheme() || (media && media.matches ? 'dark' : 'light'));
  }
  function toggleTheme() {
    var next = document.documentElement.getAttribute('data-theme') === 'dark' ? 'light' : 'dark';
    try { localStorage.setItem('mirror-theme', next); } catch (e) { /* private mode */ }
    applyTheme();
  }

  // ---- Sidebar width and pane zoom ----
  // Both are saved for all pages: mirror-side-width and mirror-zoom.

  var SIDE_MIN = 200, SIDE_DEFAULT = 290;
  var ZOOMS = [0.5, 0.67, 0.75, 0.8, 0.9, 1, 1.1, 1.25, 1.5, 1.75, 2];
  function saveSetting(key, value) {
    try { if (value == null) localStorage.removeItem(key); else localStorage.setItem(key, String(value)); } catch (e) { /* private mode */ }
  }
  function loadSetting(key) { try { return Number(localStorage.getItem(key)) || 0; } catch (e) { return 0; } }

  function sideMax() { return Math.max(SIDE_MIN, Math.min(640, Math.round(window.innerWidth * 0.6))); }
  function setSide(w, save) {
    w = Math.round(Math.min(sideMax(), Math.max(SIDE_MIN, w || SIDE_DEFAULT)));
    state.sideWidth = w;
    document.documentElement.style.setProperty('--side-w', w + 'px');
    $('resize').setAttribute('aria-valuenow', String(w));
    $('resize').setAttribute('aria-valuemax', String(sideMax()));
    if (save) saveSetting('mirror-side-width', w);
  }
  function initResize() {
    var bar = $('resize'), drag = null;
    setSide(loadSetting('mirror-side-width') || SIDE_DEFAULT, false);
    bar.addEventListener('pointerdown', function (e) {
      if (e.button !== 0) return;
      e.preventDefault();
      drag = { x: e.clientX, w: state.sideWidth };
      bar.setPointerCapture(e.pointerId);
      bar.classList.add('on');
      document.body.classList.add('resizing');
    });
    bar.addEventListener('pointermove', function (e) { if (drag) setSide(drag.w + e.clientX - drag.x, false); });
    function stop() {
      if (!drag) return;
      drag = null;
      bar.classList.remove('on');
      document.body.classList.remove('resizing');
      setSide(state.sideWidth, true);
    }
    bar.addEventListener('pointerup', stop);
    bar.addEventListener('pointercancel', stop);
    bar.addEventListener('dblclick', function () { setSide(SIDE_DEFAULT, false); saveSetting('mirror-side-width', null); });
    bar.addEventListener('keydown', function (e) {
      var step = e.shiftKey ? 64 : 16, w = { ArrowLeft: state.sideWidth - step, ArrowRight: state.sideWidth + step, Home: SIDE_MIN, End: sideMax() }[e.key];
      if (w == null) return;
      e.preventDefault();
      setSide(w, true);
    });
    // A smaller window can make the saved width too wide. Keep the saved width for a bigger window.
    window.addEventListener('resize', function () { setSide(loadSetting('mirror-side-width') || SIDE_DEFAULT, false); });
  }

  function setZoom(z, save) {
    var i = 0;
    ZOOMS.forEach(function (v, j) { if (Math.abs(v - z) < Math.abs(ZOOMS[i] - z)) i = j; });
    state.zoom = ZOOMS[i];
    $('view').style.setProperty('--zoom', String(state.zoom));
    $('zoom-reset').textContent = Math.round(state.zoom * 100) + '%';
    $('zoom-out').disabled = i === 0;
    $('zoom-in').disabled = i === ZOOMS.length - 1;
    if (save) saveSetting('mirror-zoom', state.zoom === 1 ? null : state.zoom);
    [].forEach.call($('view').querySelectorAll('.dlink'), drawWires);
  }
  function zoomBy(dir) { setZoom(ZOOMS[Math.max(0, Math.min(ZOOMS.length - 1, ZOOMS.indexOf(state.zoom) + dir))], true); }
  function initZoom() {
    var wheel = 0;
    setZoom(loadSetting('mirror-zoom') || 1, false);
    $('zoom-in').addEventListener('click', function () { zoomBy(1); });
    $('zoom-out').addEventListener('click', function () { zoomBy(-1); });
    $('zoom-reset').addEventListener('click', function () { setZoom(1, true); });
    // Ctrl or Cmd and the wheel over the pane zoom the pane, not the browser.
    $('view').addEventListener('wheel', function (e) {
      if (!e.ctrlKey && !e.metaKey) return;
      e.preventDefault();
      wheel += e.deltaY;
      if (Math.abs(wheel) < 40) return;
      zoomBy(wheel < 0 ? 1 : -1);
      wheel = 0;
    }, { passive: false });
  }

  // ---- Sidebar and pane ----

  function modelOf(key) {
    var pid = String(key).split('/')[0];
    return state.models.filter(function (m) { return m.project.key === pid; })[0] || null;
  }

  function flowByKey(key) {
    var m = modelOf(key);
    return m ? m.flows.filter(function (f) { return f.key === key; })[0] || null : null;
  }

  function exists(key) { var m = modelOf(key); return !!m && (m.project.key === key || !!flowByKey(key)); }

  // The first page to show: on a review page the first project with changes, else the first project.
  function home() {
    var m = state.models.filter(function (x) { return hasChanges(x.project.item); })[0] || state.models[0];
    return m ? m.project.key : '';
  }

  // A flow is in the sidebar when it matches the search and, with "Changes only", when it changed.
  // keep(null, project) says if a project with no such flow stays.
  function keep(f, p) {
    var q = state.q.trim();
    if (!f) return !q && (!state.changedOnly || hasChanges(p.item)) && (!isReview() || state.readFilter === 'all');
    if (state.changedOnly && !flowChanged(f)) return false;
    // Unread and Read show only the changed flows: only they have a check.
    if (isReview() && state.readFilter !== 'all' && (!flowChanged(f) || !!state.read[f.key] !== (state.readFilter === 'read'))) return false;
    return !q || matches(f, q) || f.steps.some(function (s) { return matches(s, q); });
  }

  // Review pages: the flows and pages that this viewer checked as reviewed, saved per page
  // under mirror-read:<path>. The filter shows all, the unread or the read ones.
  function isReview() { return document.body.classList.contains('review'); }
  function loadRead() {
    try { state.read = JSON.parse(localStorage.getItem('mirror-read:' + location.pathname) || '{}') || {}; } catch (e) { state.read = {}; }
  }
  function toggleRead(key) {
    if (state.read[key]) delete state.read[key]; else state.read[key] = 1;
    try { localStorage.setItem('mirror-read:' + location.pathname, JSON.stringify(state.read)); } catch (e) { /* private mode: keep them in memory */ }
    drawSide();
    var b = $('side').querySelector('.tcheck' + sel('data-read', key));
    if (b) b.focus();
  }

  // A closed group or section stays closed for this viewer. A group opens while a search runs, and
  // when you open a flow in it. You can still close the group of the open flow.
  function loadShut() {
    try { state.shut = JSON.parse(localStorage.getItem('mirror-groups:' + location.pathname) || '{}') || {}; } catch (e) { state.shut = {}; }
  }
  function setShut(key, on) {
    if (on) state.shut[key] = 1; else delete state.shut[key];
    try { localStorage.setItem('mirror-groups:' + location.pathname, JSON.stringify(state.shut)); } catch (e) { /* private mode */ }
  }
  // Open or close a section of the pane.
  function toggleSection(key) {
    setShut(key, !state.shut[key]);
    drawView();
    var b = $('view').querySelector(sel('data-fold-sec', key));
    if (b) b.focus({ preventScroll: true });
  }
  function toggleGroup(key) {
    setShut(key, !state.shut[key]);
    drawSide();
    var b = $('side').querySelector(sel('data-group', key));
    if (b) b.focus();
  }
  function shut(key) {
    return !!state.shut[key] && !state.q.trim();
  }
  // Open the project and the group that hold a flow, so the flow shows in the sidebar.
  function showGroup(key) {
    state.models.forEach(function (m) {
      if (m.flows.some(function (f) { return f.key === key; })) setShut('side:' + m.project.key, false);
      groups(m.flows).forEach(function (g) {
        if (g.name && g.flows.some(function (f) { return f.key === key; })) setShut(m.project.key + '/' + g.name, false);
      });
    });
  }

  // The reviewed count of all flows and pages, and the all / unread / read filter.
  function readHtml() {
    var all = 0, done = 0;
    state.models.forEach(function (m) { m.flows.forEach(function (f) { if (!flowChanged(f)) return; all++; if (state.read[f.key]) done++; }); });
    var pick = function (v, label) { return '<button type="button" data-read-filter="' + v + '" aria-pressed="' + (state.readFilter === v) + '">' + label + '</button>'; };
    return '<div class="rfilter" role="group" aria-label="Show">' + pick('all', 'All') + pick('unread', 'Unread ' + (all - done)) + pick('read', 'Read ' + done) + '</div>';
  }

  function drawSide() {
    var review = document.body.classList.contains('review'), html = '';
    if (review) {
      // The read filter and the changes-only switch. The buttons hold the counts.
      html += '<div class="rbar">' + readHtml() +
        '<button type="button" class="btn" id="changed-only" aria-pressed="' + state.changedOnly + '">Show changes only</button></div>';
    }
    var tree = treeHtml(state.models, state.sel, keep, shut, review ? function (f) { return flowChanged(f) ? !!state.read[f.key] : null; } : null);
    $('side').innerHTML = html + (tree || '<p class="tnone">' + (state.q.trim() ? 'No match.' : 'Nothing here.') + '</p>');
    var on = $('side').querySelector('.on');
    if (on && on.scrollIntoView) on.scrollIntoView({ block: 'nearest' });
  }

  function drawView() {
    var m = modelOf(state.sel);
    if (!m) {
      $('view').innerHTML = '<p class="empty-state">No projects yet. Run mirror:init.</p>';
      return;
    }
    var f = flowByKey(state.sel), group = f ? String(f.item.group || '').trim() : '';
    var closed = function (k) { return !!state.shut[k]; };
    $('view').innerHTML = f ? flowHtml(f, group, closed, state.ftab, state.uiv) : projectHtml(m, state.folds[m.project.key], state.models.indexOf(m), closed);
    // Mark the matching steps of this flow.
    state.hits.forEach(function (h, i) {
      if (h.type !== 'step' || h.parentKey !== state.sel) return;
      var e = $('view').querySelector('.db ' + sel('data-key', h.key));
      if (e) e.classList.add('match', i === state.hit ? 'current' : 'match');
    });
    fillDemos();
    decorate();
  }

  function draw() {
    drawSide();
    drawView();
    $('qcount').textContent = state.q.trim() ? (state.hits.length ? (state.hit + 1) + '/' + state.hits.length : '0') : '';
  }

  // Open a project or a flow. o.push: add a history entry, so that back returns here.
  // o.part: the part to scroll to. o.step: the key of a step or action to scroll to.
  function open(key, o) {
    o = o || {};
    if (!exists(key)) { if (o.push) toast(key + ' is not in this mirror.'); return; }
    try {
      if (o.push && state.sel) { history.replaceState(null, '', '#' + state.sel); history.pushState(null, '', '#' + key); }
      else history.replaceState(null, '', '#' + key);
    } catch (e) { /* file:// in some browsers */ }
    var same = key === state.sel;
    if (!same) { showGroup(key); state.ftab = ''; state.uiv = ''; }
    state.sel = key;
    state.editing = null;
    document.body.classList.remove('nav');
    $('menu').setAttribute('aria-expanded', 'false');
    draw();
    if (!same) $('view').scrollTop = 0;
    if (o.step) revealStep(o.step);
    else if (o.part) showPart(o.part);
  }

  // Scroll to a step or action of the open flow or page.
  function revealStep(key) {
    // Open the tab that holds the steps or the actions.
    var fk = key.split('#')[0], f = flowByKey(fk), redraw = false;
    ((f && flowTabs(f)) || []).forEach(function (t) {
      if ((t.parts.indexOf('steps') >= 0 || t.parts.indexOf('actions') >= 0) && state.ftab !== t.id) { state.ftab = t.id; redraw = true; }
    });
    if (redraw) drawView();
    reveal($('view').querySelector('.db ' + sel('data-key', key)));
  }

  // Scroll to a part of the open flow or page. It first opens the tab that holds the part.
  function showPart(tab) {
    var f = flowByKey(state.sel), tabs = f && flowTabs(f), redraw = false;
    (tabs || []).forEach(function (t) { if (t.parts.indexOf(tab) >= 0 && state.ftab !== t.id) { state.ftab = t.id; redraw = true; } });
    if (redraw) drawView();
    var e = $('view').querySelector('.part' + sel('data-part', tab));
    if (e) e.scrollIntoView({ block: 'start', behavior: 'smooth' });
  }

  // Open a view of the UI tab of the open page, and keep the focus on its button.
  function showView(name) {
    state.uiv = name;
    drawView();
    var b = $('view').querySelector('.uivs ' + sel('data-uiv', name));
    if (b) b.focus();
  }

  // Open a tab of the open flow, and keep the focus on its button.
  function showTab(id) {
    state.ftab = id;
    state.editing = null;
    drawView();
    var b = $('view').querySelector('.ftabs ' + sel('data-ftab', id));
    if (b) b.focus();
  }

  // ---- Page demos ----

  // An SVG design without scripts, event handlers or links, or null.
  function cleanSvg(text) {
    var doc = new DOMParser().parseFromString(String(text || ''), 'image/svg+xml'), svg = doc.documentElement;
    if (!svg || svg.nodeName !== 'svg' || doc.getElementsByTagName('parsererror').length) return null;
    [].slice.call(svg.querySelectorAll('script, foreignObject, iframe, object, embed, style')).forEach(function (e) { e.remove(); });
    [svg].concat([].slice.call(svg.querySelectorAll('*'))).forEach(function (el) {
      [].slice.call(el.attributes).forEach(function (a) { if (/^on|href$/i.test(a.name)) el.removeAttribute(a.name); });
    });
    svg.removeAttribute('width'); svg.removeAttribute('height');
    svg = document.importNode(svg, true);
    // A phone or a window design keeps its own width: it is not stretched to the pane.
    var vb = String(svg.getAttribute('viewBox') || '').trim().split(/[\s,]+/).map(Number);
    if (vb.length === 4 && vb[2] > 0) svg.style.maxWidth = vb[2] + 'px';
    return svg;
  }

  // Cut a variations sheet into one small picture per `data-variation` group, grouped by component.
  // A card is changed when its group is not in the old sheet, as the same markup.
  function fillVariations(box) {
    var f = flowByKey(box.getAttribute('data-vars')), view = box.getAttribute('data-view') || '';
    var svg = f && cleanSvg(varSvg(f.item, view));
    if (!svg) return;
    var old = f.item.old && f.item.old.designVariations !== undefined ? cleanSvg(varSvg(f.item.old, view)) : null, was = {};
    if (old) [].forEach.call(old.querySelectorAll('[data-variation]'), function (g) { was[g.getAttribute('data-variation')] = g.outerHTML; });
    var host = document.createElement('div');
    host.className = 'vsheet';
    host.appendChild(svg);
    document.body.appendChild(host);
    var comps = [], byComp = {};
    [].forEach.call(svg.querySelectorAll('[data-variation]'), function (g) {
      var label = g.getAttribute('data-variation'), i = label.indexOf(':');
      var comp = (i < 0 ? label : label.slice(0, i)).trim(), name = i < 0 ? 'default' : label.slice(i + 1).trim();
      var bb; try { bb = g.getBBox(); } catch (e) { return; }
      if (!bb || !bb.width) return;
      var pad = 6, pic = document.createElementNS('http://www.w3.org/2000/svg', 'svg');
      pic.setAttribute('viewBox', [bb.x - pad, bb.y - pad, bb.width + 2 * pad, bb.height + 2 * pad].join(' '));
      pic.setAttribute('font-family', svg.getAttribute('font-family') || 'ui-sans-serif, system-ui, sans-serif');
      pic.style.maxWidth = Math.round((bb.width + 2 * pad) * 0.75) + 'px';
      var c = g.cloneNode(true);
      c.removeAttribute('data-variation');
      [].forEach.call(c.querySelectorAll('[data-action]'), function (el) { el.removeAttribute('data-action'); });
      pic.appendChild(c);
      if (!byComp[comp]) { byComp[comp] = []; comps.push(comp); }
      byComp[comp].push({ name: name, pic: pic, changed: !!old && was[label] !== g.outerHTML });
    });
    host.remove();
    box.innerHTML = comps.map(function (comp, ci) {
      var note = componentNote(f.item, comp.split(/\s/)[0].replace(/`/g, ''));
      return '<div class="vcomp"><p><code>' + esc(comp) + '</code>' + (note ? ' ' + inline(note) : '') + '</p><div class="vrow">' +
        byComp[comp].map(function (v, vi) {
          return '<figure class="vcard' + (v.changed ? ' st-changed' : '') + '"><div class="vpic" data-vc="' + ci + '-' + vi + '"></div><figcaption>' + esc(v.name) + '</figcaption></figure>';
        }).join('') + '</div></div>';
    }).join('');
    comps.forEach(function (comp, ci) {
      byComp[comp].forEach(function (v, vi) { var p = box.querySelector('[data-vc="' + ci + '-' + vi + '"]'); if (p) p.appendChild(v.pic); });
    });
  }

  // Put the SVG of the open page in its Design part. Each part with data-action is a control.
  function fillDemos() {
    [].forEach.call($('view').querySelectorAll('[data-vars]'), fillVariations);
    [].forEach.call($('view').querySelectorAll('[data-demo-old]'), function (box) {
      var f = flowByKey(box.getAttribute('data-demo-old')), svg = f && f.item.old && cleanSvg(viewSvg(f.item.old, box.getAttribute('data-view') || ''));
      if (!svg) return;
      [].forEach.call(svg.querySelectorAll('[data-action]'), function (el) { el.removeAttribute('data-action'); });
      box.appendChild(svg);
      box.style.maxWidth = svg.style.maxWidth;
    });
    [].forEach.call($('view').querySelectorAll('[data-demo]'), function (box) {
      var f = flowByKey(box.getAttribute('data-demo')), svg = f && cleanSvg(viewSvg(f.item, box.getAttribute('data-view') || ''));
      if (!svg) return;
      [].forEach.call(svg.querySelectorAll('[data-action]'), function (el) {
        var t = demoTarget(f, el.getAttribute('data-action'));
        el.setAttribute('tabindex', '0');
        el.setAttribute('role', 'button');
        el.setAttribute('aria-label', el.getAttribute('data-action') + (t.key ? ': opens ' + t.key : ''));
        var tip = document.createElementNS('http://www.w3.org/2000/svg', 'title');
        tip.textContent = el.getAttribute('data-action') + (t.key ? ' \u2192 ' + t.key : '');
        el.insertBefore(tip, el.firstChild);
      });
      box.appendChild(svg);
      box.style.maxWidth = svg.style.maxWidth;
      var link = box.closest('.dlink');
      if (link) fillActions(link, f);
    });
  }

  // Show the new or the old design of a changed page.
  function showVersion(b) {
    var part = b.closest('.db'), old = b.getAttribute('data-dver') === 'before';
    [].forEach.call(part.querySelectorAll('[data-dver]'), function (x) {
      var on = x === b;
      x.classList.toggle('on', on);
      x.setAttribute('aria-pressed', String(on));
    });
    part.querySelector('.dwas').hidden = !old;
    part.querySelector('.dnow').hidden = old;
    if (!old) [].forEach.call(part.querySelectorAll('.dlink'), drawWires);
  }

  function actionName(x) { return String(x || '').replace(/\.$/, '').trim().toLowerCase(); }

  // The actions beside a design, each with where it goes. A grey action has no control in the design.
  function fillActions(link, f) {
    var used = {}, any = {};
    [].forEach.call(link.querySelectorAll('.demo [data-action]'), function (el) { used[actionName(el.getAttribute('data-action'))] = 1; });
    // The controls of all the views of the page. An action with a control in another view, but
    // not in this one, is not beside this view: the view does not use it.
    uiViews(f.item).forEach(function (v) {
      String(v.svg || '').replace(/data-action="([^"]*)"/g, function (m, x) {
        any[actionName(x.replace(/&quot;/g, '"').replace(/&amp;/g, '&'))] = 1;
        return m;
      });
    });
    // A removed action has no control: it is not beside the design.
    link.querySelector('.dacts').innerHTML = (f.item.steps || []).filter(function (s) {
      var name = actionName(String(s.title || s.text || '').replace(/\.$/, ''));
      return s.status !== 'removed' && (used[name] || !any[name]);
    }).map(function (s) {
      var name = String(s.title || s.text || '').replace(/\.$/, ''), t = demoTarget(f, name);
      return '<li><button type="button" class="dact' + (used[actionName(name)] ? '' : ' free') + '" data-act="' + esc(name) + '">' + esc(name) +
        (t.key ? '<small>\u2192 ' + esc(t.key) + '</small>' : '') + '</button></li>';
    }).join('');
    drawWires(link);
    if (window.ResizeObserver) new ResizeObserver(function () { drawWires(link); }).observe(link);
  }

  // A line from the right side of each control, out of the design, along its own lane in the gap,
  // then into its action. Each action has one lane, so two lines never run on top of each other.
  // Controls of one action share the lane, like a bus. Corners are round.
  function drawWires(link) {
    var base = link.getBoundingClientRect(), demo = link.querySelector('.demo'), wires = link.querySelector('.dwires');
    if (!base.width || !demo || !wires) return;
    // The pane can be zoomed: the boxes are in screen pixels, the lines are in page pixels.
    var k = base.width / (link.offsetWidth || base.width), edge = (demo.getBoundingClientRect().right - base.left) / k;
    var items = [].slice.call(link.querySelectorAll('.dact')), gap = items.length ? (items[0].getBoundingClientRect().left - base.left) / k - edge : 0;
    var groups = {}, list = [];
    [].forEach.call(link.querySelectorAll('.demo [data-action]'), function (el) {
      var name = actionName(el.getAttribute('data-action'));
      var item = items.filter(function (b) { return actionName(b.getAttribute('data-act')) === name; })[0];
      if (!item) return;
      var r = el.getBoundingClientRect(), q = item.getBoundingClientRect();
      var g = groups[name] || (groups[name] = { name: name, x2: (q.left - base.left) / k, y2: (q.top + q.height / 2 - base.top) / k, src: [] });
      if (!g.src.length) list.push(g);
      g.src.push({ x: (r.right - base.left) / k, y: (r.top + r.height / 2 - base.top) / k, h: r.height / k });
    });
    // Many controls of one action on one row, like the cards of a list: draw one line, from the
    // control on the right. The line would else run across the other cards.
    list.forEach(function (g) {
      g.src = g.src.filter(function (s) {
        return !g.src.some(function (o) { return o !== s && Math.abs(o.y - s.y) < 4 && o.x > s.x; });
      });
    });
    // Two controls of different actions on one row: move their lines apart, inside each control.
    var all = [];
    list.forEach(function (g) { g.src.forEach(function (s) { all.push({ s: s, g: g }); }); });
    all.sort(function (a, b) { return a.s.y - b.s.y; });
    for (var i = 1; i < all.length; i++) {
      var p = all[i - 1], c = all[i];
      if (c.g !== p.g && Math.abs(c.s.y - p.s.y) < 5) c.s.y = p.s.y + Math.min(6, Math.max(0, c.s.h / 2 - 3));
    }
    // One lane per action. An action whose span (from its top line to its bottom line) does not
    // touch another span can share that lane. Spans that touch get lanes from left to right in
    // the order of their target, so the lines do not cross in the gap.
    list.forEach(function (g) {
      var ys = g.src.map(function (s) { return s.y; }).concat(g.y2);
      g.lo = Math.min.apply(null, ys) - 6; g.hi = Math.max.apply(null, ys) + 6;
    });
    var lanes = [];
    list.slice().sort(function (a, b) { return a.y2 - b.y2; }).forEach(function (g) {
      for (var l = 0; l < lanes.length; l++) {
        if (lanes[l].every(function (o) { return o.hi < g.lo || o.lo > g.hi; })) break;
      }
      (lanes[l] = lanes[l] || []).push(g);
      g.lane = l;
    });
    var n = Math.max(lanes.length, 1), room = Math.max(gap - 16, 8), step = Math.min(10, room / n);
    var R = 6, out = '';
    function round(x1, y1, lx, y2, x2) {
      // From (x1, y1) right to the lane lx, down or up to y2, right to x2, with round corners.
      if (Math.abs(y2 - y1) < 1) return 'M' + x1 + ' ' + y1 + ' H' + x2;
      var d = y2 > y1 ? 1 : -1, r = Math.min(R, Math.abs(y2 - y1) / 2, lx - x1, x2 - lx);
      return 'M' + x1 + ' ' + y1 + ' H' + (lx - r) + ' Q' + lx + ' ' + y1 + ' ' + lx + ' ' + (y1 + d * r) +
        ' V' + (y2 - d * r) + ' Q' + lx + ' ' + y2 + ' ' + (lx + r) + ' ' + y2 + ' H' + x2;
    }
    list.forEach(function (g) {
      var lx = edge + 8 + (g.lane + 0.5) * step, a = ' data-wire="' + esc(g.name) + '"';
      g.src.forEach(function (s) {
        out += '<path' + a + ' d="' + round(s.x, s.y, Math.max(lx, s.x + 4), g.y2, g.x2) + '"/><circle' + a + ' cx="' + s.x + '" cy="' + s.y + '" r="3"/>';
      });
      out += '<circle' + a + ' cx="' + g.x2 + '" cy="' + g.y2 + '" r="3"/>';
    });
    wires.innerHTML = out;
  }

  // Light up a control, its action and the line between them.
  function lightWire(e, on) {
    var t = e.target.closest && e.target.closest('.dlink [data-action], .dlink .dact'), link = t && t.closest('.dlink');
    if (!link) return;
    var name = actionName(t.getAttribute('data-action') || t.getAttribute('data-act'));
    [].forEach.call(link.querySelectorAll('[data-action], .dact, [data-wire]'), function (x) {
      x.classList.toggle('hot', on && actionName(x.getAttribute('data-action') || x.getAttribute('data-act') || x.getAttribute('data-wire')) === name);
    });
  }

  // Where a control of a page demo goes: the flow of the first call of its action, else the page
  // that the action opens, else the action itself.
  function demoTarget(f, name) {
    var norm = function (x) { return String(x || '').replace(/\.$/, '').trim().toLowerCase(); };
    var i = -1, s = null;
    (f.item.steps || []).some(function (x, j) { if (norm(x.title || x.text) === norm(name)) { i = j; s = x; return true; } return false; });
    if (!s) return {};
    var d = s.details || [], m, k;
    for (k = 0; k < d.length; k++) {
      if ((m = /^Call:\s*`([a-z0-9_-]+\/[a-z0-9_.-]+)`/i.exec(d[k])) && flowByKey(m[1])) return { key: m[1] };
    }
    for (k = 0; k < d.length; k++) {
      if (!(m = /^Then:.*?\bopens?\s+`(\/[^`]*)`/i.exec(d[k]))) continue;
      var route = m[1].replace(/<[^>]+>|:[^/]+/g, '*');
      var page = modelOf(f.key).flows.filter(function (g) {
        return g.type === 'page' && String(g.item.entry || '').replace(/<[^>]+>|:[^/]+/g, '*') === route;
      })[0];
      if (page) return { key: page.key, tab: 'ui' };
    }
    return { action: i };
  }

  function followDemo(name) {
    var f = flowByKey(state.sel);
    if (!f) return;
    var t = demoTarget(f, name);
    if (t.key) { open(t.key, { push: true, part: t.tab }); return; }
    if (t.action === undefined) { toast('No action "' + name + '" in actions.md.'); return; }
    revealStep(f.key + '#' + t.action);
  }

  // ---- Review comments ----

  // Comments live in the browser, per page and per data: a rebuild with new data starts empty.
  function commentsStore() {
    var s = $('mirror-data').textContent, h = 5381, i;
    for (i = 0; i < s.length; i++) h = (h * 33 + s.charCodeAt(i)) | 0;
    return 'mirror-comments:' + location.pathname + ':' + (h >>> 0).toString(36);
  }
  function loadComments() {
    try { state.comments = JSON.parse(localStorage.getItem(commentsStore()) || '{}') || {}; } catch (e) { state.comments = {}; }
  }
  function saveComments() {
    try { localStorage.setItem(commentsStore(), JSON.stringify(state.comments)); } catch (e) { /* private mode: keep them in memory */ }
  }

  function commentList() {
    return Object.keys(state.comments).map(function (k) { return state.comments[k]; })
      .sort(function (a, b) { return a.pi - b.pi || a.fi - b.fi || a.seq - b.seq; });
  }

  function updateCommentsButton() {
    var n = commentList().length;
    $('comments').lastElementChild.textContent = n ? 'Copy comments (' + n + ')' : 'Copy comments';
    $('comments').classList.toggle('has', n > 0);
  }

  // The lines of a part that take a comment: each step or action, and each line of the
  // other parts (rules, definition, input, output, contract, design), also in a diff.
  function commentTargets(part, f, tab) {
    var db = part.querySelector('.db');
    if (!db) return [];
    if (tab === 'steps' || tab === 'actions') {
      return [].map.call(db.querySelectorAll('.list > li[data-key]'), function (el) {
        var s = f.item.steps[Number(el.getAttribute('data-key').split('#').pop())];
        return { el: el, quote: [s.title || s.text].concat(s.details || []).join('\n'),
          where: tab === 'actions' ? 'action "' + String(s.title || s.text).replace(/\.$/, '') + '"' : 'step ' + s.n };
      });
    }
    var sels = ':scope > p, :scope > ul > li, :scope > ol > li, :scope > table > tbody > tr, :scope > pre, :scope > .callout > p, :scope > .callout > ul > li, ' +
      ':scope > .callout > ol > li, :scope > .mchips > .mchip, .diff > span:not(.dh), .diff > ins, .diff > del';
    return [].filter.call(db.querySelectorAll(sels), function (el) { return el.textContent.trim(); }).map(function (el) {
      var t = el.tagName === 'TR' ? [].map.call(el.cells, function (c) { return c.textContent.trim(); }).join(' | ') : el.textContent.replace(/\s+/g, ' ').trim();
      var sec = section(el);
      // The input and output parts are the two ends of `flow.md`.
      var io = tab === 'input' || tab === 'output';
      return { el: el, quote: (el.tagName === 'INS' ? 'new: ' : el.tagName === 'DEL' ? 'old: ' : '') + t,
        where: (io ? 'flow' : tab) + (sec || io ? ', ' + (sec || partLabel(tab)) : '') };
    });
  }

  // The heading above a line in a part: a markdown heading, or a heading line of a diff. A line in
  // a callout box looks above the box.
  function section(el) {
    var e = /^(LI|TR)$/.test(el.tagName) ? el.closest('ul, ol, table') : el;
    while (e) {
      var prev = e.previousElementSibling;
      if (!prev && e.parentElement && e.parentElement.classList.contains('callout')) { e = e.parentElement; continue; }
      e = prev;
      if (e && (/^H[1-6]$/.test(e.tagName) || e.classList.contains('dh'))) return e.textContent.trim();
    }
    return '';
  }

  // Add a comment button, and the comment or its editor, to each line of each part of the open flow.
  function decorate() {
    state.ckeys = [];
    var f = flowByKey(state.sel), m = modelOf(state.sel);
    if (!document.body.classList.contains('review') || !f) return;
    var rk = f.key, fi = m.flows.indexOf(f), pi = state.models.indexOf(m);
    [].forEach.call($('view').querySelectorAll('.part[data-part]'), function (part) {
      var tab = part.getAttribute('data-part');
      commentTargets(part, f, tab).forEach(function (t) {
        var key = rk + '|' + tab + '|' + t.quote, id = state.ckeys.push({ key: key, pi: pi, fi: fi, where: rk + ', ' + t.where, quote: t.quote }) - 1;
        var c = state.comments[key], host = t.el.tagName === 'TR' ? t.el.lastElementChild : t.el;
        host.classList.add('cm');
        host.classList.toggle('has', !!c);
        var b = document.createElement('button');
        b.type = 'button'; b.className = 'cbtn'; b.textContent = '\u{1F4AC}';
        b.title = c ? 'Edit the comment' : 'Comment'; b.setAttribute('aria-label', b.title);
        b.setAttribute('data-cmt', id);
        host.appendChild(b);
        if (!c && state.editing !== key) return;
        var step = t.el.parentNode.classList.contains('list'), note = document.createElement(step ? 'li' : 'div');
        note.className = 'cnote';
        note.setAttribute('data-cmt', id);
        if (state.editing === key) {
          note.innerHTML = '<textarea aria-label="Comment" placeholder="What should change here?"></textarea><div class="cact">' +
            '<button type="button" class="btn" data-csave="' + id + '">Save</button><button type="button" class="btn" data-ccancel="1">Cancel</button>' +
            (c ? '<button type="button" class="btn" data-cdel="' + id + '">Delete</button>' : '') + '</div>';
          note.firstChild.value = state.draft;
        } else {
          note.textContent = c.text;
          note.title = 'Edit the comment';
        }
        if (!step && (host.tagName === 'LI' || host.tagName === 'TD')) host.appendChild(note);
        else t.el.parentNode.insertBefore(note, t.el.nextSibling);
      });
    });
    var ta = $('view').querySelector('.cnote textarea');
    if (ta) { ta.focus({ preventScroll: true }); ta.setSelectionRange(ta.value.length, ta.value.length); }
  }

  function editComment(id) {
    var k = state.ckeys[id];
    if (!k) return;
    state.editing = k.key;
    state.draft = state.comments[k.key] ? state.comments[k.key].text : '';
    drawView();
  }

  function saveComment(id, text) {
    var k = state.ckeys[id];
    if (!k) return;
    var old = state.comments[k.key];
    if (String(text).trim()) {
      state.comments[k.key] = { pi: k.pi, fi: k.fi, seq: old ? old.seq : Date.now(), where: k.where, quote: k.quote, text: String(text).trim() };
    } else delete state.comments[k.key];
    saveComments();
    closeEditor();
  }

  function closeEditor() {
    state.editing = null;
    state.draft = '';
    drawView();
    updateCommentsButton();
  }

  function toast(msg) {
    var t = $('toast');
    t.textContent = msg;
    t.classList.add('on');
    clearTimeout(toast.timer);
    toast.timer = setTimeout(function () { t.classList.remove('on'); }, 2600);
  }

  function copyText(s, done) {
    function fallback() {
      var t = document.createElement('textarea'), ok = false;
      t.value = s; t.setAttribute('readonly', ''); t.style.position = 'fixed'; t.style.opacity = '0';
      document.body.appendChild(t);
      t.select();
      try { ok = document.execCommand('copy'); } catch (e) { ok = false; }
      document.body.removeChild(t);
      done(ok);
    }
    if (navigator.clipboard && navigator.clipboard.writeText) navigator.clipboard.writeText(s).then(function () { done(true); }, fallback);
    else fallback();
  }

  function copyComments() {
    var list = commentList();
    if (!list.length) { toast('No comments yet. Open a flow and click \u{1F4AC} on a step or a rule.'); return; }
    var page = decodeURIComponent(location.pathname.split('/').pop() || 'review page');
    copyText(commentsText(page, list), function (ok) {
      toast(ok ? 'Copied ' + list.length + ' comment' + (list.length > 1 ? 's' : '') + '. Paste them to Claude.' : 'Could not copy. Your browser blocked the clipboard.');
    });
  }

  // Scroll an element into view and flash it.
  function reveal(e) {
    if (!e) return;
    e.scrollIntoView({ block: 'center', behavior: 'smooth' });
    e.classList.remove('flash');
    void e.offsetWidth;
    e.classList.add('flash');
  }

  // ---- Search ----

  // The sidebar shows the flows that match. Enter goes from match to match, in all projects.
  function search(q) {
    state.q = q;
    state.hits = q.trim() ? [].concat.apply([], state.models.map(function (m) {
      return m.all.filter(function (n) { return n.type !== 'project' && matches(n, q); });
    })) : [];
    state.hit = -1;
    if (state.hits.length) next(1);
    else draw();
  }

  function next(dir) {
    if (!state.hits.length) return;
    state.hit = (state.hit + dir + state.hits.length) % state.hits.length;
    var h = state.hits[state.hit], key = h.type === 'step' ? h.parentKey : h.key;
    if (key !== state.sel) open(key, { step: h.type === 'step' ? h.key : null });
    else {
      draw();
      if (h.type === 'step') revealStep(h.key); else reveal($('view').querySelector('.dtitle'));
    }
  }

  // ---- Wiring ----

  function fromHash() {
    var id = '';
    try { id = decodeURIComponent(location.hash.slice(1)); } catch (e) { /* bad hash */ }
    open(exists(id) ? id : state.sel || home());
  }

  function main() {
    applyTheme();
    if (media && media.addEventListener) media.addEventListener('change', applyTheme);
    state.data = JSON.parse($('mirror-data').textContent);
    state.models = (state.data.projects || []).map(model);
    document.body.classList.toggle('review', (state.data.projects || []).some(hasChanges));
    document.title = state.data.title || 'Mirror';
    $('title').textContent = state.data.title || 'Mirror';
    $('meta').textContent = state.data.generated ? 'generated ' + state.data.generated : '';
    loadComments();
    loadShut();
    loadRead();
    updateCommentsButton();
    initResize();
    initZoom();
    fromHash();

    $('side').addEventListener('click', function (e) {
      var b = e.target.closest('button');
      if (!b) return;
      if (b.id === 'changed-only') { state.changedOnly = !state.changedOnly; drawSide(); return; }
      if (b.hasAttribute('data-read')) { toggleRead(b.getAttribute('data-read')); return; }
      if (b.hasAttribute('data-read-filter')) { state.readFilter = b.getAttribute('data-read-filter'); drawSide(); return; }
      if (b.hasAttribute('data-group')) { toggleGroup(b.getAttribute('data-group')); return; }
      if (b.hasAttribute('data-go')) open(b.getAttribute('data-go'), { push: true });
    });
    $('view').addEventListener('click', function (e) {
      if (document.body.classList.contains('nav')) { document.body.classList.remove('nav'); $('menu').setAttribute('aria-expanded', 'false'); return; }
      var b = e.target.closest('button'), demo = e.target.closest('.demo [data-action]');
      if (demo) { followDemo(demo.getAttribute('data-action')); return; }
      if (!b) {
        var note = e.target.closest('.cnote[data-cmt]');
        if (note && !note.querySelector('textarea')) editComment(Number(note.getAttribute('data-cmt')));
        return;
      }
      if (b.hasAttribute('data-dver')) showVersion(b);
      else if (b.hasAttribute('data-act')) followDemo(b.getAttribute('data-act'));
      else if (b.hasAttribute('data-go')) open(b.getAttribute('data-go'), { push: true });
      else if (b.hasAttribute('data-goto')) open(b.getAttribute('data-goto'), { push: true });
      else if (b.hasAttribute('data-ftab')) showTab(b.getAttribute('data-ftab'));
      else if (b.hasAttribute('data-uiv')) showView(b.getAttribute('data-uiv'));
      else if (b.closest('.toc')) showPart(b.getAttribute('data-part'));
      else if (b.hasAttribute('data-fold-sec')) toggleSection(b.getAttribute('data-fold-sec'));
      else if (b.hasAttribute('data-cmt')) editComment(Number(b.getAttribute('data-cmt')));
      else if (b.hasAttribute('data-csave')) saveComment(Number(b.getAttribute('data-csave')), b.closest('.cnote').querySelector('textarea').value);
      else if (b.hasAttribute('data-cdel')) saveComment(Number(b.getAttribute('data-cdel')), '');
      else if (b.hasAttribute('data-ccancel')) closeEditor();
    });
    $('view').addEventListener('toggle', function (e) {
      var d = e.target, r = d.closest && d.closest('[data-row]');
      if (!r || !d.hasAttribute('data-fold')) return;
      var k = r.getAttribute('data-row');
      (state.folds[k] = state.folds[k] || {})[d.getAttribute('data-fold')] = d.open;
    }, true);
    $('view').addEventListener('mouseover', function (e) { lightWire(e, true); });
    $('view').addEventListener('mouseout', function (e) { lightWire(e, false); });
    $('view').addEventListener('focusin', function (e) { lightWire(e, true); });
    $('view').addEventListener('focusout', function (e) { lightWire(e, false); });
    $('view').addEventListener('input', function (e) { if (e.target.closest('.cnote')) state.draft = e.target.value; });
    $('view').addEventListener('keydown', function (e) {
      var note = e.target.tagName === 'TEXTAREA' && e.target.closest('.cnote');
      var demo = (e.key === 'Enter' || e.key === ' ') && e.target.closest && e.target.closest('.demo [data-action]');
      if (demo) { e.preventDefault(); followDemo(demo.getAttribute('data-action')); return; }
      if (!note) return;
      if (e.key === 'Escape') { e.preventDefault(); closeEditor(); }
      else if (e.key === 'Enter' && (e.ctrlKey || e.metaKey)) { e.preventDefault(); note.querySelector('[data-csave]').click(); }
    });
    // A hash like #api/create-order opens that flow. pushState does not fire hashchange; back does.
    window.addEventListener('hashchange', fromHash);
    window.addEventListener('popstate', fromHash);
    $('q').addEventListener('input', function (e) { search(e.target.value); });
    $('q').addEventListener('keydown', function (e) {
      if (e.key === 'Enter') { e.preventDefault(); next(e.shiftKey ? -1 : 1); }
      else if (e.key === 'Escape') { e.target.value = ''; search(''); e.target.blur(); }
    });
    $('menu').addEventListener('click', function () {
      var on = document.body.classList.toggle('nav');
      $('menu').setAttribute('aria-expanded', String(on));
    });
    $('theme').addEventListener('click', toggleTheme);
    $('comments').addEventListener('click', copyComments);
    document.addEventListener('keydown', function (e) {
      var typing = /^(INPUT|TEXTAREA)$/.test(document.activeElement && document.activeElement.tagName);
      if (e.key === '/' && !typing) { e.preventDefault(); $('q').focus(); }
      else if (!typing && !e.ctrlKey && !e.metaKey && !e.altKey && /^(\+|=|-|0)$/.test(e.key) && !(e.target.closest && e.target.closest('#resize'))) {
        e.preventDefault();
        if (e.key === '0') setZoom(1, true); else zoomBy(e.key === '-' ? -1 : 1);
      }
    });
  }

  main();
})();
</script>
</body>
</html>
```
