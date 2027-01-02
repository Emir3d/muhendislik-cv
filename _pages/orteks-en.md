---
lang: en
ceviri: /orteks/
permalink: /en/orteks/
title: "Orteks"
excerpt: "A composite laminate design and analysis tool that runs in the browser, with nothing to install."
author_profile: false
classes: genis
header:
  overlay_color: "#13202b"
  og: orteks-ana.webp
---

<div class="lang-switcher">
  <a href="/muhendislik-cv/orteks/" class="lang-btn">TR</a>
  <a href="/muhendislik-cv/en/orteks/" class="lang-btn active" aria-current="true">EN</a>
</div>

Choose a material and stack the plies; Orteks calculates stress, failure, buckling and vibration. Every calculation runs on your own computer, and the app also works offline. The interface is in Turkish.

<div class="eylemler">
  <a class="dugme" href="https://emir3d.github.io/orteks/">Open the app</a>
  <button class="dugme ikincil" type="button" id="dene" aria-expanded="false" data-ac="Try it on this page" data-kapat="Close the demo">Try it on this page</button>
  <a class="dugme ikincil" href="https://emir3d.github.io/orteks/index.html" download="Orteks.html">Download the offline version</a>
</div>

<div class="canli" id="canli" hidden></div>

## What can you do with it?

<div class="ekranlar">
  <figure class="ekran"><img src="/muhendislik-cv/images/orteks-hizli.webp" alt="Quick solution" width="1440" height="860" loading="lazy"><figcaption><strong>Quick solution.</strong> Enter the part, material and load, and see a pass or fail verdict on one screen.</figcaption></figure>
  <figure class="ekran"><img src="/muhendislik-cv/images/orteks-gerilme.webp" alt="Stress and failure" width="1440" height="860" loading="lazy"><figcaption><strong>Stress and failure.</strong> Inspect the stress in every ply and the load factor to first-ply failure with five criteria.</figcaption></figure>
  <figure class="ekran"><img src="/muhendislik-cv/images/orteks-plaka.webp" alt="Plate" width="1440" height="860" loading="lazy"><figcaption><strong>Plate.</strong> Bending, buckling and vibration for any edge condition. Export the model to CalculiX or Ansys.</figcaption></figure>
  <figure class="ekran"><img src="/muhendislik-cv/images/orteks-cai.webp" alt="Delamination" width="1440" height="860" loading="lazy"><figcaption><strong>Delamination.</strong> Estimate compression strength after impact from the damaged area.</figcaption></figure>
</div>

It also derives ply properties from fiber and matrix, analyzes beams, profiles and cylindrical shells, and searches for the best stacking sequence.

## How reliable are the results?

I compared Orteks with two separate finite element programs.

<div class="tablo-kutu">
<table>
  <thead><tr><th scope="col">Comparison</th><th scope="col">Within ±5%</th><th scope="col">Largest deviation</th><th scope="col">Report (Turkish)</th></tr></thead>
  <tbody>
    <tr><td>Ansys Mechanical 2023 R2</td><td>16 / 17</td><td>Cylindrical shell frequency, −12.8%</td><td><a href="https://github.com/Emir3d/orteks/blob/main/docs/ORTEKS_ANSYS_DOGRULAMA_RAPORU.md">Open report</a></td></tr>
    <tr><td>CalculiX 2.22</td><td>22 / 23</td><td>Cylindrical shell frequency, −12.7%</td><td><a href="https://github.com/Emir3d/orteks/blob/main/docs/DOGRULAMA_RAPORU.md">Open report</a></td></tr>
  </tbody>
</table>
</div>

The CalculiX row counts the shear-deformable (FSDT) results, which are the recommended option for thick plates.

The Donnell theory used for cylindrical shells neglects some bending and twisting effects. Check the natural frequency of shells with angled plies separately with finite elements. Orteks is a preliminary design tool; do not rely on it alone for critical parts.

[App file and reports on GitHub](https://github.com/Emir3d/orteks)

<script>
(function () {
  var d = document.getElementById('dene'), k = document.getElementById('canli');
  d.addEventListener('click', function () {
    var ac = k.hidden;
    k.innerHTML = ac ? '<iframe src="https://emir3d.github.io/orteks/" title="Orteks app"></iframe>' : '';
    k.hidden = !ac;
    d.textContent = ac ? d.dataset.kapat : d.dataset.ac;
    d.setAttribute('aria-expanded', ac);
  });
})();
</script>
