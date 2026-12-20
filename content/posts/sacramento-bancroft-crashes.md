---
title: "Sacramento St & Bancroft Way: Crash Records, Median Traps, and a 3D Simulator"
date: 2026-12-19T16:20:00-08:00
math: false
meta: true
categories: ["Data", "Berkeley"]
tags: ["berkeley", "traffic-safety", "vision-zero", "3d-simulation", "public-records"]
summary: "Merging a street-name split in Berkeley's crash database doubles Sacramento & Bancroft's visible count to 41 formal collisions (plus 6 pending 2026 CAD calls). Full analysis, AB 413 daylighting, median-trap protocols, an interactive dashboard, and a mobile-friendly WebGL 3D simulator."
---

<style>
.sb-launch-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
  gap: 0.9rem;
  width: 100%;
  max-width: 780px;
  margin: 1.4rem 0 1.8rem 0;
}
.sb-launch-card {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
  padding: 0.95rem 1.1rem;
  border: 1px solid #d8d2c0;
  border-radius: 10px;
  background: #f8f5ec;
  text-decoration: none !important;
  background-image: none !important;
  text-shadow: none !important;
  color: #111 !important;
  transition: border-color 0.18s ease, transform 0.15s ease, box-shadow 0.18s ease;
}
.sb-launch-card:hover {
  border-color: #a00000;
  transform: translateY(-1px);
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.06);
}
.sb-launch-card.primary {
  background: #1b1a17;
  border-color: #1b1a17;
  color: #fffff8 !important;
}
.sb-launch-card.primary:hover {
  background: #a00000;
  border-color: #a00000;
}
.sb-launch-eyebrow {
  font-family: "Gill Sans", "Gill Sans MT", Calibri, sans-serif;
  font-size: 0.72rem;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: #7a7466;
}
.sb-launch-card.primary .sb-launch-eyebrow {
  color: #e6d5b8;
}
.sb-launch-title {
  font-family: "Gill Sans", "Gill Sans MT", Calibri, sans-serif;
  font-size: 1.08rem;
  font-weight: 600;
  line-height: 1.25;
}
.sb-launch-desc {
  font-family: "Gill Sans", "Gill Sans MT", Calibri, sans-serif;
  font-size: 0.86rem;
  line-height: 1.35;
  color: #575248;
}
.sb-launch-card.primary .sb-launch-desc {
  color: #ddd8cc;
}

.sb-callout {
  width: 100%;
  max-width: 780px;
  box-sizing: border-box;
  margin: 1.3rem 0 1.6rem 0;
  padding: 0.95rem 1.2rem;
  border-left: 3px solid #a00000;
  background: #f8f5ec;
  border-radius: 0 8px 8px 0;
  font-size: 1.05rem;
  line-height: 1.55;
}
.sb-callout-title {
  font-family: "Gill Sans", "Gill Sans MT", Calibri, sans-serif;
  font-size: 0.78rem;
  font-weight: 700;
  letter-spacing: 0.07em;
  text-transform: uppercase;
  color: #a00000;
  margin-bottom: 0.45rem;
}
.sb-callout ol {
  width: 100% !important;
  margin: 0.25rem 0 0 0 !important;
  padding-left: 1.35rem !important;
}
.sb-callout li {
  margin-bottom: 0.45rem;
}
.sb-callout li:last-child {
  margin-bottom: 0;
}

.sb-table-wrap {
  width: 100%;
  max-width: 1080px;
  margin: 1.1rem 0 1.8rem 0;
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
  border: 1px solid #e3dccb;
  border-radius: 10px;
  background: #fffff8;
}
.sb-table {
  width: 100% !important;
  max-width: none !important;
  border-collapse: collapse;
  font-family: "Gill Sans", "Gill Sans MT", Calibri, sans-serif;
  font-size: 0.9rem;
  line-height: 1.38;
  margin: 0 !important;
}
.sb-table th {
  text-align: left;
  font-size: 0.74rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.055em;
  color: #6b6558;
  background: #f8f5ec;
  border-bottom: 1px solid #d8d2c0;
  padding: 0.65rem 0.75rem;
  white-space: nowrap;
}
.sb-table td {
  padding: 0.6rem 0.75rem;
  border-bottom: 1px solid #ece7da;
  vertical-align: top;
  color: #1c1b18;
}
.sb-table tbody tr:last-child td {
  border-bottom: none;
}
.sb-table tbody tr:hover td {
  background: rgba(248, 245, 236, 0.55);
}
.sb-table .num {
  text-align: right;
  font-variant-numeric: tabular-nums;
  white-space: nowrap;
}
.sb-table code {
  font-size: 0.82em;
  background: #f2ede0;
  padding: 0.08em 0.32em;
  border-radius: 3px;
}

.sb-chart-card {
  width: 100%;
  max-width: 900px;
  box-sizing: border-box;
  margin: 1.3rem 0 1.8rem 0;
  padding: 1rem 1.1rem 0.9rem 1.1rem;
  border: 1px solid #e3dccb;
  border-radius: 10px;
  background: #fffff8;
  position: relative;
}
.sb-chart-head {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 0.6rem;
  padding-bottom: 0.65rem;
  margin-bottom: 0.6rem;
  border-bottom: 1px solid #ece7da;
  font-family: "Gill Sans", "Gill Sans MT", Calibri, sans-serif;
}
.sb-chart-title {
  font-size: 0.94rem;
  font-weight: 600;
  color: #1c1b18;
}
.sb-chart-sub {
  font-size: 0.78rem;
  color: #7a7466;
}
.sb-toggle-group {
  display: inline-flex;
  gap: 0.35rem;
}
.sb-toggle-btn {
  font-family: "Gill Sans", "Gill Sans MT", Calibri, sans-serif;
  font-size: 0.78rem;
  padding: 0.25rem 0.65rem;
  border-radius: 5px;
  border: 1px solid #d8d2c0;
  background: transparent;
  color: #575248;
  cursor: pointer;
}
.sb-toggle-btn.active {
  background: #1b1a17;
  border-color: #1b1a17;
  color: #fffff8;
}
.sb-svg-wrap {
  width: 100%;
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
}
.sb-svg-wrap svg {
  display: block;
  width: 100%;
  min-width: 500px;
  height: auto;
  font-family: "Gill Sans", "Gill Sans MT", Calibri, sans-serif;
}
.sb-legend {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem 1rem;
  margin-top: 0.6rem;
  font-family: "Gill Sans", "Gill Sans MT", Calibri, sans-serif;
  font-size: 0.78rem;
  color: #575248;
}
.sb-legend-item {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
}
.sb-swatch {
  width: 10px;
  height: 10px;
  border-radius: 2px;
  display: inline-block;
}
.sb-tip {
  position: fixed;
  pointer-events: none;
  z-index: 9999;
  opacity: 0;
  transition: opacity 0.1s ease;
  background: #1b1a17;
  color: #fffff8;
  border-radius: 6px;
  padding: 0.45rem 0.65rem;
  font-family: "Gill Sans", "Gill Sans MT", Calibri, sans-serif;
  font-size: 0.78rem;
  line-height: 1.38;
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.22);
  max-width: 220px;
}

.sb-quote {
  border-left: 2px solid #d8d2c0;
  padding: 0.15rem 0 0.15rem 1rem;
  margin: 1rem 0;
  font-style: italic;
  color: #3a3731;
}

@media (max-width: 1000px) {
  .sb-launch-grid,
  .sb-callout,
  .sb-table-wrap,
  .sb-chart-card {
    max-width: 100%;
  }
  .sb-table {
    font-size: 0.84rem;
  }
  .sb-table th,
  .sb-table td {
    padding: 0.5rem 0.6rem;
  }
}
@media (max-width: 600px) {
  .sb-launch-grid {
    grid-template-columns: 1fr;
  }
  .sb-chart-card {
    padding: 0.85rem 0.75rem 0.75rem 0.75rem;
  }
}
</style>

Public collision records show a **persistent, high-severity, driver-driven safety hazard** at **Sacramento Street &amp; Bancroft Way** in Berkeley—one that did not disappear after the city installed Rectangular Rapid Flashing Beacons (RRFBs) following the 2014 death of 98-year-old Joseph Luft, and is actively flaring up again in late 2025–2026.{{< sidenote >}}Prepared December 19, 2026. Corridor: Sacramento Street (Vision Zero High-Injury Street, 17,000+ ADT) × Bancroft Way (two-way stop-controlled crossing with a ~22.3 ft / 6.8 m raised turf median).{{< /sidenote >}}

If you want to jump straight into the interactive tools—both designed for phones as well as desktop—open the satellite-grounded WebGL 3D simulator or the five-tab collision dashboard below.

<div class="sb-launch-grid">
  <a class="sb-launch-card primary" href="/sacramento-bancroft/simulator.html">
    <span class="sb-launch-eyebrow">Interactive WebGL · Mobile-Friendly</span>
    <span class="sb-launch-title">Launch 3D Accident Simulator →</span>
    <span class="sb-launch-desc">8 real-world &amp; corridor scenarios, corrected 2022 stroller arc, multi-car median trap &amp; Allston shark’s-teeth rule, ✗/✓ guidance, Day/Dusk/Night.</span>
  </a>
  <a class="sb-launch-card" href="/sacramento-bancroft/dashboard.html">
    <span class="sb-launch-eyebrow">5-Tab Data Explorer · Mobile-Friendly</span>
    <span class="sb-launch-title">Open Crash Dashboard →</span>
    <span class="sb-launch-desc">Filter all 41 formal BPD reports (2012–Oct 2026), mode/PCF breakdowns, pre/post-RRFB trends, hourly heatmaps, and 2026 CAD calls.</span>
  </a>
</div>

<div class="sb-callout">
  <div class="sb-callout-title">Two Hidden Findings in Berkeley’s Own Public Data</div>
  <ol>
    <li><strong>Street-name splitting bug:</strong> BPD’s Transparency Hub splits this intersection across <code>Bancroft Way &amp; Sacramento Street</code> (23 reports, 2018–2026) and <code>Bancroft Wy &amp; Sacramento Street</code> (18 reports, 2012–2019; +1 in 2011). Merging them doubles the visible crash count to <strong>41 (42 incl. 2011)</strong>—<strong>tied #5 on the entire Sacramento Street corridor</strong>, behind Ashby (130), University (84), Alcatraz (75), and Dwight (66).</li>
    <li><strong>Pending late-2026 crash surge:</strong> Because BPD takes up to ~3 months to publish reviewed reports, the official dashboard stops at <strong>Oct 1, 2026 (4 crashes)</strong>. Live BPD/BFD dispatch records (<code>berkeleycrime.com</code>) show <strong>6 additional distinct collision calls</strong> in 2026—including an <code>1181</code> Injury Accident on Dec 10, 2026 (1:44 PM) and an <code>1183</code> Unknown Injury Accident on Dec 19, 2026 (10:24 AM).</li>
  </ol>
</div>

## Executive summary

<div class="sb-table-wrap">
  <table class="sb-table" aria-label="Sacramento and Bancroft crash metrics compared with Berkeley and California">
    <thead>
      <tr>
        <th>Metric</th>
        <th class="num">Sacramento &amp; Bancroft</th>
        <th class="num">Berkeley Citywide</th>
        <th class="num">California Statewide</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><strong>Formal BPD Collisions (2012–Oct 1, 2026)</strong></td>
        <td class="num"><strong>41</strong> <em>(+1 in 2011)</em></td>
        <td class="num">15,320</td>
        <td class="num">—</td>
      </tr>
      <tr>
        <td><strong>Injury Rate (incl. Serious &amp; Fatal)</strong></td>
        <td class="num"><strong>53.7%</strong> <em>(62.5% in 2021–25)</em></td>
        <td class="num">48.0%</td>
        <td class="num">40.0%</td>
      </tr>
      <tr>
        <td><strong>Vulnerable Road User (Ped/Bike) Share</strong></td>
        <td class="num"><strong>29.3%</strong> <em>(5 Ped, 7 Bike)</em></td>
        <td class="num">16.0% <em>(7% Ped, 9% Bike)</em></td>
        <td class="num">—</td>
      </tr>
      <tr>
        <td><strong>Driver at Fault</strong></td>
        <td class="num"><strong>90.2%</strong> <em>(0.0% Pedestrian)</em></td>
        <td class="num">89.7% <em>(2012–26)</em></td>
        <td class="num">—</td>
      </tr>
      <tr>
        <td><strong>Peak Time Window (PT)</strong></td>
        <td class="num"><strong>10 AM – 2 PM (34.1%)</strong></td>
        <td class="num">5 PM rush hour</td>
        <td class="num">5 PM rush hour</td>
      </tr>
      <tr>
        <td><strong>2026 Activity (thru Dec 19, 2026)</strong></td>
        <td class="num"><strong>4 formal</strong> <em>(tied #12)</em> <strong>+ 6 CAD = 10</strong></td>
        <td class="num">622 formal YTD</td>
        <td class="num">—</td>
      </tr>
    </tbody>
  </table>
</div>

<div class="sb-chart-card" id="sb-timeline">
  <div class="sb-chart-head">
    <div>
      <div class="sb-chart-title">Collisions by Year (2012–Dec 19, 2026)</div>
      <div class="sb-chart-sub">41 formal BPD reports + 6 pending/CAD-only 2026 calls (dashed)</div>
    </div>
    <div class="sb-toggle-group" role="tablist" aria-label="Chart breakdown mode">
      <button type="button" class="sb-toggle-btn active" id="sb-btn-mode">By Mode</button>
      <button type="button" class="sb-toggle-btn" id="sb-btn-sev">By Severity</button>
    </div>
  </div>
  <div class="sb-svg-wrap" id="sb-svg-wrap"></div>
  <div class="sb-legend" id="sb-legend"></div>
</div>
<div class="sb-tip" id="sb-tip"></div>

<script>
(function () {
  var YEARS = [
    { y: 2012, Ped: 1, Bike: 1, MV: 0, Park: 0, FatalSer: 0, Inj: 1, None: 1, CAD: 0 },
    { y: 2013, Ped: 0, Bike: 2, MV: 2, Park: 1, FatalSer: 0, Inj: 3, None: 2, CAD: 0 },
    { y: 2014, Ped: 1, Bike: 1, MV: 1, Park: 0, FatalSer: 1, Inj: 1, None: 1, CAD: 0 },
    { y: 2015, Ped: 0, Bike: 1, MV: 2, Park: 2, FatalSer: 0, Inj: 2, None: 3, CAD: 0 },
    { y: 2016, Ped: 0, Bike: 0, MV: 0, Park: 0, FatalSer: 0, Inj: 0, None: 0, CAD: 0 },
    { y: 2017, Ped: 0, Bike: 0, MV: 0, Park: 1, FatalSer: 0, Inj: 0, None: 1, CAD: 0 },
    { y: 2018, Ped: 0, Bike: 0, MV: 1, Park: 2, FatalSer: 0, Inj: 1, None: 2, CAD: 0 },
    { y: 2019, Ped: 0, Bike: 0, MV: 1, Park: 1, FatalSer: 0, Inj: 0, None: 2, CAD: 0 },
    { y: 2020, Ped: 0, Bike: 0, MV: 0, Park: 0, FatalSer: 0, Inj: 0, None: 0, CAD: 0 },
    { y: 2021, Ped: 1, Bike: 0, MV: 1, Park: 0, FatalSer: 0, Inj: 1, None: 1, CAD: 0 },
    { y: 2022, Ped: 1, Bike: 2, MV: 4, Park: 1, FatalSer: 0, Inj: 6, None: 2, CAD: 0 },
    { y: 2023, Ped: 1, Bike: 0, MV: 1, Park: 0, FatalSer: 0, Inj: 1, None: 1, CAD: 0 },
    { y: 2024, Ped: 0, Bike: 0, MV: 1, Park: 2, FatalSer: 0, Inj: 1, None: 2, CAD: 0 },
    { y: 2025, Ped: 0, Bike: 0, MV: 1, Park: 0, FatalSer: 1, Inj: 0, None: 0, CAD: 0 },
    { y: 2026, Ped: 0, Bike: 0, MV: 3, Park: 1, FatalSer: 0, Inj: 3, None: 1, CAD: 6 }
  ];
  var view = "mode";
  var tip = document.getElementById("sb-tip");

  function draw() {
    var cats = view === "mode"
      ? [
          { k: "Ped", l: "Pedestrian", c: "#a00000" },
          { k: "Bike", l: "Bicycle", c: "#2b6cb0" },
          { k: "MV", l: "Motor Vehicle", c: "#4a463d" },
          { k: "Park", l: "Parked Vehicle", c: "#b3aa98" }
        ]
      : [
          { k: "FatalSer", l: "Fatal / Serious", c: "#a00000" },
          { k: "Inj", l: "Other / Possible Injury", c: "#c47d15" },
          { k: "None", l: "No Injury", c: "#b3aa98" }
        ];

    var W = 680, H = 228, pl = 28, pr = 12, pt = 28, pb = 30;
    var cw = W - pl - pr, ch = H - pt - pb, bw = cw / YEARS.length, maxV = 10;
    var g = "";
    for (var v = 0; v <= maxV; v += 2) {
      var y = pt + ch - (v / maxV) * ch;
      g += '<line x1="' + pl + '" y1="' + y + '" x2="' + (W - pr) + '" y2="' + y + '" stroke="' + (v ? '#e6e0d2' : '#9c9586') + '" stroke-dasharray="' + (v ? '3 3' : '') + '"/>';
      g += '<text x="' + (pl - 6) + '" y="' + (y + 4) + '" text-anchor="end" font-size="11.5" fill="#7a7466">' + v + '</text>';
    }
    var rx = pl + 4.5 * bw + bw / 2;
    g += '<line x1="' + rx + '" y1="' + (pt - 2) + '" x2="' + rx + '" y2="' + (pt + ch) + '" stroke="#a86812" stroke-width="1.5" stroke-dasharray="4 3"/>';
    g += '<text x="' + (rx + 5) + '" y="' + (pt - 6) + '" font-size="11.5" font-weight="600" fill="#a86812">RRFB (~2016–17)</text>';

    var b = "";
    YEARS.forEach(function (d, i) {
      var x = pl + i * bw + bw * 0.17, w = bw * 0.66, yc = pt + ch;
      cats.forEach(function (c) {
        var val = d[c.k];
        if (!val) return;
        var bh = (val / maxV) * ch;
        yc -= bh;
        b += '<rect x="' + x + '" y="' + yc + '" width="' + w + '" height="' + Math.max(1, bh - 0.6) + '" rx="1.5" fill="' + c.c + '" data-i="' + i + '" class="sb-bar" style="cursor:pointer"/>';
      });
      if (d.CAD) {
        var cbh = (d.CAD / maxV) * ch;
        yc -= cbh;
        b += '<rect x="' + x + '" y="' + yc + '" width="' + w + '" height="' + cbh + '" rx="1.5" fill="#c47d15" fill-opacity="0.18" stroke="#a86812" stroke-width="1.5" stroke-dasharray="4 2" data-i="' + i + '" class="sb-bar" style="cursor:pointer"/>';
      }
      var tot = cats.reduce(function (s, c) { return s + d[c.k]; }, 0) + d.CAD;
      if (tot) {
        b += '<text x="' + (x + w / 2) + '" y="' + (yc - 4) + '" text-anchor="middle" font-size="11.5" font-weight="600" fill="#1c1b18">' + tot + '</text>';
      }
      b += '<text x="' + (x + w / 2) + '" y="' + (pt + ch + 18) + '" text-anchor="middle" font-size="11" fill="#6b6558">' + (d.y === 2026 ? "'26*" : "'" + String(d.y).slice(2)) + '</text>';
    });

    var wrap = document.getElementById("sb-svg-wrap");
    wrap.innerHTML = '<svg viewBox="0 0 ' + W + ' ' + H + '" role="img" aria-label="Bar chart of Sacramento and Bancroft collisions by year">' + g + b + '</svg>';
    wrap.querySelectorAll(".sb-bar").forEach(function (el) {
      function showTip(ev) {
        var d = YEARS[Number(el.dataset.i)];
        var fTot = cats.reduce(function (s, c) { return s + d[c.k]; }, 0);
        var rows = cats.filter(function (c) { return d[c.k]; }).map(function (c) {
          return '<div style="display:flex;justify-content:space-between;gap:10px;"><span style="color:' + c.c + '">●</span><span style="flex:1">' + c.l + '</span><strong>' + d[c.k] + '</strong></div>';
        }).join("");
        var cRow = d.CAD ? '<div style="display:flex;justify-content:space-between;gap:10px;border-top:1px solid #444;margin-top:4px;padding-top:4px;"><span style="color:#e0a444">◌</span><span style="flex:1">Pending / CAD</span><strong>+' + d.CAD + '</strong></div>' : "";
        tip.innerHTML = '<div style="font-weight:700;margin-bottom:3px">' + d.y + ' · ' + fTot + ' formal' + (d.CAD ? ' + ' + d.CAD + ' CAD' : '') + '</div>' + rows + cRow;
        tip.style.opacity = "1";
        var cx = ev.clientX || (ev.touches && ev.touches[0].clientX) || 120;
        var cy = ev.clientY || (ev.touches && ev.touches[0].clientY) || 120;
        tip.style.left = Math.min(window.innerWidth - 210, Math.max(10, cx + 10)) + "px";
        tip.style.top = Math.max(10, cy - 72) + "px";
      }
      el.addEventListener("mousemove", showTip);
      el.addEventListener("click", showTip);
      el.addEventListener("mouseleave", function () { tip.style.opacity = "0"; });
    });

    document.getElementById("sb-legend").innerHTML = cats.map(function (c) {
      return '<span class="sb-legend-item"><span class="sb-swatch" style="background:' + c.c + '"></span>' + c.l + '</span>';
    }).join("") + '<span class="sb-legend-item"><span class="sb-swatch" style="border:1.5px dashed #a86812;background:rgba(196,125,21,0.18)"></span>2026 Pending/CAD (+6)</span>';
  }

  var bMode = document.getElementById("sb-btn-mode");
  var bSev = document.getElementById("sb-btn-sev");
  bMode.addEventListener("click", function () {
    view = "mode"; bMode.classList.add("active"); bSev.classList.remove("active"); draw();
  });
  bSev.addEventListener("click", function () {
    view = "sev"; bSev.classList.add("active"); bMode.classList.remove("active"); draw();
  });
  draw();
})();
</script>

## 1. Crash profile &amp; vulnerable road users

Across the 41 formal Berkeley Police Department reports from 2012 through October 1, 2026, every single pedestrian struck was injured—and **zero pedestrians (`0/41`)** have been found at fault in any report since 2012.

<div class="sb-table-wrap">
  <table class="sb-table" aria-label="Crash breakdown by road user mode">
    <thead>
      <tr>
        <th>Mode Involved</th>
        <th class="num">Total</th>
        <th class="num">Share</th>
        <th class="num">With Injury</th>
        <th class="num">Injury Rate</th>
        <th>Notable Verified Events</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><strong>Pedestrian</strong></td>
        <td class="num">5</td>
        <td class="num">12.2%</td>
        <td class="num">5</td>
        <td class="num"><strong>100.0%</strong></td>
        <td>Apr 4, 2014 <strong>Fatal</strong> (Joseph Luft, 98); Oct 4, 2022 <strong>nanny + 2yo stroller</strong> in crosswalk</td>
      </tr>
      <tr>
        <td><strong>Bicycle</strong></td>
        <td class="num">7</td>
        <td class="num">17.1%</td>
        <td class="num">5</td>
        <td class="num"><strong>71.4%</strong></td>
        <td>Jun 26, 2014 SWITRS <code>#6541968</code> (car at fault, unsafe speed); Jun 15 &amp; 17, 2022 cluster</td>
      </tr>
      <tr>
        <td><strong>Motor Vehicle</strong></td>
        <td class="num">18</td>
        <td class="num">43.9%</td>
        <td class="num">12</td>
        <td class="num"><strong>66.7%</strong></td>
        <td>Dec 11, 2025 <strong>Serious Injury</strong>; Mar 13, 2024 stop-sign spin onto median; Jul 11, 2026 <code>VC 21802(a)</code></td>
      </tr>
      <tr>
        <td><strong>Parked Vehicle</strong></td>
        <td class="num">11</td>
        <td class="num">26.8%</td>
        <td class="num">0</td>
        <td class="num">0.0%</td>
        <td>Aug 14, 2026 <strong>DUI hit-and-run arrest</strong> (<code>VC 23152a</code> / <code>VC 20002a</code>)</td>
      </tr>
    </tbody>
  </table>
</div>

Severity totals break down as **1 Fatal** (2.4%), **1 Serious Injury** (2.4%), **2 Minor Injury** (4.9%), **3 Possible Injury** (7.3%), **15 Unspecified Injury** (36.6%, pre-2023 coding), and **19 No Injury** (46.3%).{{< sidenote >}}Granular injury severity categories (Serious / Minor / Possible) only began appearing in BPD's public ArcGIS dashboard starting in 2023.{{< /sidenote >}}

## 2. Primary collision factors &amp; the pre/post-RRFB shift

<div class="sb-table-wrap">
  <table class="sb-table" aria-label="Primary collision factors by California Vehicle Code">
    <thead>
      <tr>
        <th>Primary Collision Factor (CA Vehicle Code)</th>
        <th class="num">2012–19 “Wy” (18)</th>
        <th class="num">2018–26 “Way” (23)</th>
        <th class="num">Combined (41)</th>
        <th class="num">Share</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Unsafe Turning / Moving (<code>VC 22107</code>)</td>
        <td class="num">6</td>
        <td class="num">5</td>
        <td class="num"><strong>11</strong></td>
        <td class="num"><strong>26.8%</strong></td>
      </tr>
      <tr>
        <td><strong>Fail to Yield — Entering Through Hwy (<code>VC 21802(a)</code>)</strong></td>
        <td class="num">1</td>
        <td class="num"><strong>7 (30.4%)</strong></td>
        <td class="num"><strong>8</strong></td>
        <td class="num"><strong>19.5%</strong></td>
      </tr>
      <tr>
        <td>Unsafe Speed (<code>VC 22350</code>)</td>
        <td class="num">5</td>
        <td class="num">2</td>
        <td class="num"><strong>7</strong></td>
        <td class="num"><strong>17.1%</strong></td>
      </tr>
      <tr>
        <td>DUI — Alcohol (<code>VC 23152(a)</code>)</td>
        <td class="num">2</td>
        <td class="num">2</td>
        <td class="num"><strong>4</strong></td>
        <td class="num"><strong>9.8%</strong></td>
      </tr>
      <tr>
        <td>Fail to Yield to Ped in Crosswalk (<code>VC 21950(a)</code>)</td>
        <td class="num">1</td>
        <td class="num">2</td>
        <td class="num"><strong>3</strong></td>
        <td class="num"><strong>7.3%</strong></td>
      </tr>
      <tr>
        <td>Failure to Stop at Stop Sign (<code>VC 22450(a)</code>)</td>
        <td class="num">1</td>
        <td class="num">2</td>
        <td class="num"><strong>3</strong></td>
        <td class="num"><strong>7.3%</strong></td>
      </tr>
      <tr>
        <td>Other (<code>VC 21658a</code>, <code>21750</code>, <code>22106</code>, <code>21800a</code>, Unknown)</td>
        <td class="num">2</td>
        <td class="num">3</td>
        <td class="num"><strong>5</strong></td>
        <td class="num"><strong>12.2%</strong></td>
      </tr>
    </tbody>
  </table>
</div>

### Why didn’t RRFBs solve the intersection?

After the April 4, 2014 fatal crash, Berkeley reduced the posted speed limit from **30 mph to 25 mph** (September 2014), added Senior Zone and median signs, and later installed push-button **RRFBs** (~2016–2017, confirmed in the May 2021 City Public Works memo).

- **2012–2016 (Pre-RRFB, 5 yrs):** 15 formal crashes (`3.00/yr`), **53.3% injury**, **7 VRU (46.7%)**, 1 Fatal.
- **2017–2026 (Post-RRFB, ~9.8 yrs):** 26 formal crashes (`~2.65/yr`), **53.8% injury**, **5 VRU (19.2%)**, 1 Serious Injury (Dec 2025).
- **2021–2025 (Last 5 full yrs):** 16 formal crashes (`3.20/yr`), **62.5% injury rate**—*higher* than pre-RRFB.

As Berkeley’s own **May 28, 2021 engineering memo** states, **RRFBs are warning devices, not regulatory traffic controls**: they do not compel drivers to stop, and they do nothing to prevent **cross-street `VC 21802(a)` entry/T-bone crashes** across a four-lane arterial carrying **17,000+ vehicles a day**.

## 3. When crashes happen (Pacific Time verified)

All BPD ArcGIS dashboard timestamps are stored in UTC and were converted to `America/Los_Angeles` (PST/PDT), then cross-checked against six independent news, SWITRS, and CAD records—matching to the minute on Apr 4, 2014; Jun 26, 2014; Oct 4, 2022; Mar 13, 2024; Jul 11, 2026; and Aug 14, 2026.

- **Midday peak (10 AM–2 PM): 14 of 41 (34.1%)**—starkly different from Berkeley citywide’s 5 PM rush peak. Individual peak hours: **9 AM (5)**, **11 AM (4)**, **12 PM (4)**, **1 PM (4)**, **5 PM (4)**, **6 PM (4)**.
- **Mid-week concentration:** Wednesday (**9**), Friday (**8**), and Thursday (**7**) account for **58.5%** of all formal crashes.
- **Seasonality:** March (**7**), October (**6**), and September (**5**) coincide with UC Berkeley semester peaks and daylight transitions.

## 4. Corridor context &amp; the capital project gap

Sacramento Street is a designated **Vision Zero High-Injury Street** (84% of Berkeley’s severe and fatal crashes occur on just 15% of streets) and one of the 2020 Pedestrian Plan’s **top 10 High-Priority Corridors**. Berkeley’s Vision Zero StoryMap also places a **Severe Injury Pedestrian Crash point directly at Sacramento St &amp; Bancroft Way** (2010–2019 SWITRS).

Merging BPD’s street-name spelling variants across 2012–Oct 2026 ranks the corridor as: Ashby (**130**), University (**84**), Alcatraz (**75**), Dwight (`37+29=`**66**), Cedar (**41**), **Bancroft (`23+18=`41)**, Allston (`14+18=`**32**), Russell (**25**), Blake (**24**), and Oregon (**22**).

Yet in the **Sept 29, 2026 Council Item** submitting a &#36;10M ACTC/OBAG 4 grant (+ &#36;4.29M Measure FF match) for the **Sacramento Crossings Improvement Project** (*17,000+ ADT; 246 injury/fatal crashes in 12 yrs; 47% ped/bike KSI*), the project boundary starts at **Channing Way—one block south of Bancroft Way**. That leaves Bancroft excluded from new signalization, median diverters, and bulb-outs.

## 5. Notable 2026 pending &amp; CAD-only dispatch records

Dispatch codes (`1181` / `1183`) reflect initial triage prior to final BPD report review.{{< sidenote >}}Source: <code>berkeleycrime.com</code> public CAD archive (Dec 13, 2025–Dec 19, 2026). Formal BPD publication lags live dispatch by up to ~3 months.{{< /sidenote >}}

<div class="sb-table-wrap">
  <table class="sb-table" aria-label="2026 pending and CAD-only dispatch records at Sacramento and Bancroft">
    <thead>
      <tr>
        <th>Date &amp; Time (PT)</th>
        <th>Call Type / Code</th>
        <th>Case / Incident #</th>
        <th>Status vs. Formal BPD Set</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><strong>Dec 19, 2026 · 10:24 AM</strong></td>
        <td><code>1183</code> — Unknown Injury Accident</td>
        <td><code>2026-00056232</code> (BPD)</td>
        <td><strong>Pending</strong> (Level 1, In Progress)</td>
      </tr>
      <tr>
        <td><strong>Dec 10, 2026 · 1:44 PM</strong></td>
        <td><code>1181</code> — Injury Accident (EMS &amp; Rescue)</td>
        <td><code>2026-00054841</code> (BPD) / <code>2026-00017507</code> (BFD)</td>
        <td><strong>Pending</strong> (Engine 6 &amp; Medic 5, 5m51s response)</td>
      </tr>
      <tr>
        <td>Oct 3, 2026 · 12:19 PM</td>
        <td><code>1182</code> — Non-Injury Accident</td>
        <td><code>2026-00044024</code> (BPD)</td>
        <td><strong>Pending</strong> (2 days after Oct 1 cutoff)</td>
      </tr>
      <tr>
        <td>Aug 19, 2026 · 4:58 PM</td>
        <td><code>20002</code> — Hit &amp; Run Non-Injury</td>
        <td><code>2026-00036381</code> (BPD)</td>
        <td>CAD-only (<code>MDT Narrative Only</code>)</td>
      </tr>
      <tr>
        <td>Aug 18, 2026 · 1:35 AM</td>
        <td><code>23109</code> — Speeding Vehicle</td>
        <td><code>2026-00036069</code> (BPD)</td>
        <td>Non-collision hazard call</td>
      </tr>
      <tr>
        <td>Aug 14, 2026 · 11:56 PM</td>
        <td><code>20002</code> — Hit &amp; Run (DUI Arrest)</td>
        <td><code>2026-00035639</code> (BPD)</td>
        <td><em>In BPD Set</em> (<code>BPD-2026-0814</code>)</td>
      </tr>
      <tr>
        <td>Aug 7, 2026 · 2:48 PM</td>
        <td><code>1181</code> — Injury Accident</td>
        <td><code>2026-00010829</code> (BFD) / <code>2026-00034474</code> (BPD)</td>
        <td>CAD-only (cancelled enroute)</td>
      </tr>
      <tr>
        <td>Jul 11, 2026 · 5:17 PM</td>
        <td><code>1181</code> — Injury Accident</td>
        <td><code>2026-00030192</code> (BPD) / <code>2026-00009595</code> (BFD)</td>
        <td><em>In BPD Set</em> (<code>BPD-2026-0711</code>, <code>VC 21802a</code>)</td>
      </tr>
      <tr>
        <td>May 23, 2026 · 1:09 PM</td>
        <td><code>23103</code> — Reckless Driver</td>
        <td><code>2026-00022895</code> (BPD)</td>
        <td>Non-collision hazard call</td>
      </tr>
      <tr>
        <td>Apr 21, 2026 · 6:20 PM</td>
        <td><code>20002</code> — Hit &amp; Run Non-Injury</td>
        <td><code>2026-00017898</code> (BPD)</td>
        <td>CAD-only (cold report)</td>
      </tr>
    </tbody>
  </table>
</div>

## 6. Daylighting (`AB 413`) &amp; Bancroft → SB Sacramento right-turn sightlines

California’s **Daylighting Law (`AB 413`, amending `VC 22500(n)`)** took effect in 2024 and became **fully enforceable on January 1, 2025**. No vehicle may stop, stand, or park within **20 feet** (~1 long car length) of the **vehicle approach side** of any marked or unmarked crosswalk (**15 feet** where a curb extension/bulb-out is installed)—**even if the curb is not painted red**.{{< sidenote >}}Berkeley citations carry a &#36;64 fine (&#36;96 on Cal football gamedays). On May 6, 2025, City Council amended Contract <code>117441-1</code> (Chrisp Company, +&#36;375,574 → up to &#36;1.63M); by March 2026, ~1,680 intersections had painted red curbs.{{< /sidenote >}}

On a **two-way street** (Bancroft Way), the 20-ft rule applies to the **right-side approach** (SW curb west of the intersection for EB traffic; NE curb east of the intersection for WB traffic). On each **one-way half** of divided Sacramento Street, it applies to **both** sides approaching the crosswalk.

For an **eastbound Bancroft driver stopped to turn right (south) onto SB Sacramento**, the sightline problem is asymmetric and compounded:

1. **Looking left (north) for 25–30 mph SB traffic:** Any car parked close on the NW corner masks smaller oncoming sedans, motorcycles, and cyclists until the driver creeps nose-first into the crosswalk. Berkeley had already painted **63 ft of red curb on the NW Sacramento frontage** (Apr 7, 2015 Council Report Item 41, Fig. 2)—well beyond AB 413’s minimum—yet large vehicles still compress sightlines when parked right at the edge or double-parked.
2. **SW corner vegetation + curb parking:** Even with ~24 ft of red curb on Bancroft’s SW approach, the **dense evergreen/redwood hedge and trees at `1464/1466 Bancroft`** sit directly beside the sidewalk, forcing EB drivers to creep past the outer `STOP` bar just to peek past the corner—directly into the **unmarked west crosswalk**.
3. **WB → SB left-turn interaction:** Right-turning EB drivers share the SB target lanes with **WB Bancroft left-turning cars exiting the median break** and speeding SB drivers changing lanes around stopped vehicles.
4. **Why bulb-outs outperform paint alone:** Red paint deters parking only when enforced. **Concrete curb extensions (bulb-outs)** physically shorten crossing distance, shrink turning radii (slowing right-turn speeds), and permanently defend sightlines even with a 15-ft daylight zone.

## 7. The median-trap problem (~22 ft gap), multi-car stacking &amp; Allston Way

### Is a ~22 ft (6.8 m) median break normal?

Older California boulevards built before modern SUVs and crew-cab pickups often have ~18–24 ft medians; Sacramento Street measures **~22.3 ft (6.8 m)** curb-to-curb at Bancroft Way. Modern traffic engineering (`CA MUTCD` / `AASHTO`) treats any median narrower than **30 feet (9.1 m)** as a ***single intersection*, not two independent vehicle storage zones**.{{< sidenote >}}A mid-size sedan (15–16 ft) with a stop-bar setback barely fits inside 22 ft. An SUV (16.5–17.5 ft) or pickup (18–19+ ft) overhangs live Sacramento lanes.{{< /sidenote >}}

That is why **`VC 21802(a)` (failure to yield entering through highway)** jumped from **5.6%** in the 2012–19 `"Wy"` subset to **30.4%** in the 2018–26 `"Way"` subset.

### Protocol when 2–3 NB cars want to turn left (Sacramento → WB Bancroft)

- **Queue in the NB inner lane *before* the intersection (`VC 21801` &amp; `VC 22526` Anti-Gridlock Act):** Cars **#2 and #3 must wait behind the crosswalk**—never staggered side-by-side or nose-to-tail overhanging live SB or NB traffic.
- **Never blind the opposing sightline:** Staggering two vehicles sideways inside the median blocks both left-turners’ view of oncoming SB traffic *and* blocks EB Bancroft cross-traffic looking north or south.
- **Pass driver’s-side to driver’s-side:** Opposing left-turners (NB→WB vs. SB→EB) inside a `<30 ft` median normally pass *in front* of each other unless pavement markings direct otherwise.

### Signalized median trap: Sacramento St &amp; Allston Way (1 block north)

At a signalized Sacramento crossing like **Allston Way**, drivers frequently ask: *if you turn left from Sacramento on green and pause inside the median facing an east–west **red light**, should you wait for green or clear the median when perpendicular traffic is empty?*

**Sacramento St &amp; Allston Way** paints **white triangular *yield lines* (“shark’s teeth”, CA MUTCD)**—**not** a solid white red-light stop bar or `STOP` sign—inside the median break. As confirmed by local discussions citing **Berkeley PD’s October 2013 Neighborhood Update (p. 7)** and officer guidance (`r/berkeleyca`, Aug 2025 &amp; Nov 2026), **that east–west red light governs traffic *entering* Sacramento from Allston Way—not a left-turning Sacramento driver completing a turn already initiated on green.**

Slow and yield at the shark’s teeth to oncoming arterial traffic, cyclists, and crossing pedestrians; **once clear, proceed forward to vacate the median trap** rather than sitting inside it. *(Caveat: this only applies when the median is `<30 ft` wide, there is no solid white stop bar or `R1-1` STOP sign facing your path, and no secondary signal/turn prohibition applies.)* Both scenarios—3-car NB left-turn stacking and the Allston red-signal shark’s-teeth rule—are interactively animated with **✗ Wrong / ✓ Right** markers in the [3D Simulator](/sacramento-bancroft/simulator.html).

### Better engineering alternatives (corridor-wide)

<div class="sb-table-wrap">
  <table class="sb-table" aria-label="Engineering alternatives to eliminate median traps along Sacramento Street">
    <thead>
      <tr>
        <th>Design Treatment</th>
        <th>Eliminates Stacking / Overhang?</th>
        <th>Eliminates <code>VC 21802(a)</code> T-Bones?</th>
        <th>Notes for Sacramento St</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><strong>1. Dedicated Left-Turn Pocket Bay</strong></td>
        <td><strong>Yes</strong> (moves #2/#3 out of fast lane)</td>
        <td>Partial (needs signal)</td>
        <td>Best at high-demand signalized corners like Allston / Dwight.</td>
      </tr>
      <tr>
        <td><strong>2. Median Diverter (RIRO + Bike/Ped Cut)</strong></td>
        <td><strong>Yes</strong> (removes cross-car queueing)</td>
        <td><strong>Yes</strong></td>
        <td>Ideal for minor residential crossings like <strong>Bancroft Way</strong>; preserves ped/bike refuge.</td>
      </tr>
      <tr>
        <td><strong>3. Protected Left-Turn Signal + LPI</strong></td>
        <td><strong>Yes</strong></td>
        <td><strong>Yes</strong></td>
        <td>Removes all red-light median ambiguity at Allston Way &amp; signalized corners.</td>
      </tr>
      <tr>
        <td><strong>4. Road Diet (4→3 Lanes w/ TWLTL)</strong></td>
        <td><strong>Yes</strong></td>
        <td>Partial (lowers speed)</td>
        <td>Continuous center left-turn lane removes trap pockets &amp; slows arterial speeds.</td>
      </tr>
      <tr>
        <td><strong>5. RCUT (Restricted Crossing U-Turn)</strong></td>
        <td><strong>Yes</strong></td>
        <td><strong>Yes</strong></td>
        <td>Minor streets turn right only, then U-turn safely at a dedicated signalized slot.</td>
      </tr>
    </tbody>
  </table>
</div>

## 8. Oct 4, 2022 stroller trajectory verification note

*The Berkeley Scanner* (Oct 4, 2022) reports verbatim:

<div class="sb-quote">
  “The 35-year-old woman was pushing a 2-year-old child in a stroller, heading west on Bancroft Way at Sacramento Street, when a driver struck them in the crosswalk, police said. The driver was also on Bancroft and was turning south onto Sacramento when the collision happened just before 3:30 p.m.”
</div>

An earlier draft of the 3D simulator mistakenly had the westbound SUV begin its left turn early into the *northbound* (east-side) lanes. **That has been corrected:** the verified right-hand-drive maneuver for a **WB Bancroft → SB Sacramento left turn** crosses the NB lanes and the ~22 ft median break first, then executes a realistic circular-arc turn south into the **SB lanes**—striking the nanny and stroller on the **west half of the south crosswalk (after they had crossed the median)**. *(An alternate EB Bancroft → right-turn-south path would likewise place impact on the west half of the south crosswalk; the police summary does not specify approach lane beyond “on Bancroft and was turning south.”)*

<div class="sb-launch-grid">
  <a class="sb-launch-card primary" href="/sacramento-bancroft/simulator.html">
    <span class="sb-launch-eyebrow">Try the Interactive Model</span>
    <span class="sb-launch-title">Explore All 8 Scenarios in 3D →</span>
    <span class="sb-launch-desc">Includes corrected 2022 stroller arc, 3-car median stacking, Allston shark’s teeth, and proposed safety upgrades.</span>
  </a>
  <a class="sb-launch-card" href="/sacramento-bancroft/dashboard.html">
    <span class="sb-launch-eyebrow">Inspect the Underlying Data</span>
    <span class="sb-launch-title">Open Full Crash Dashboard →</span>
    <span class="sb-launch-desc">Interactive filters across mode, severity, PCF, time-of-day, corridor rankings, and 2026 CAD logs.</span>
  </a>
</div>

## 9. Sources &amp; data limitations

* **BPD Transparency Hub ArcGIS Dashboard** (`bit.ly/bpd-transparency`): 41 formal reports (2012–Oct 1, 2026) + 1 unextracted 2011 record. Granular injury severity began in 2023. Review lag is up to ~3 months.
* **BerkeleyCrime.com Public CAD Archive**: Live &amp; historical BPD/BFD calls (Dec 13, 2025–Dec 19, 2026). Dispatch call codes (`1181` / `1183`) reflect initial triage, not final verified injury outcomes.
* **City of Berkeley Public Records &amp; Statutes**: Council Report Apr 7, 2015 (Item 41), Public Works Memo May 28, 2021, 2024 &amp; 2025 BPD Annual Reports, Vision Zero StoryMap (July 2021), Sept 29, 2026 ACTC/OBAG 4 Council Report, California **AB 413 (`VC 22500(n)`)** &amp; Berkeley Council Daylighting Contract `117441-1` (May 6, 2025), **CA MUTCD** (`<30 ft` single-intersection guidance &amp; yield-line triangles), and **CVC §§ 21801, 21802(a), 22526**.
* **Media &amp; Community Cross-References**: *CBS San Francisco* &amp; *SFGATE* (2014 Joseph Luft), *The Berkeley Scanner* (Oct 4, 2022 nanny/toddler crosswalk hit), *Daily Californian* / *Berkeleyside* (March 2026 daylighting update: ~1,680 red-curb intersections), `bikecrashmapper` SWITRS `#6541968` (Jun 26, 2014), *Safe Streets Map* / CCRS citywide baselines (2021–2025), and `r/berkeleyca` threads (Mar 13, 2024 eyewitness matched to BPD timestamp; Aug 2025 &amp; Nov 2026 Allston/Sacramento median yield-line discussions).
* **Simulation caveat:** Exact lane-by-lane trajectories in the 3D simulator are illustrative physics reconstructions grounded in public satellite/Street View geometry and news/report summaries where police collision diagrams are not publicly released.
