---
lang: tr
ceviri: /en/orteks/
permalink: /orteks/
title: "Orteks"
excerpt: "Kompozit laminat tasarım ve analiz uygulaması. Tarayıcıda çalışır, kurulum istemez."
author_profile: false
classes: genis
header:
  overlay_color: "#13202b"
  og: orteks-ana.webp
---

<div class="lang-switcher">
  <a href="/muhendislik-cv/orteks/" class="lang-btn active" aria-current="true">TR</a>
  <a href="/muhendislik-cv/en/orteks/" class="lang-btn">EN</a>
</div>

Malzemeyi seçip katmanları diziyorsunuz; Orteks gerilme, hasar, burkulma ve titreşim sonuçlarını hesaplıyor. Bütün hesaplar kendi bilgisayarınızda yapılır. Uygulama internetsiz de çalışır.

<div class="eylemler">
  <a class="dugme" href="https://emir3d.github.io/orteks/">Uygulamayı aç</a>
  <button class="dugme ikincil" type="button" id="dene" aria-expanded="false" data-ac="Bu sayfada dene" data-kapat="Denemeyi kapat">Bu sayfada dene</button>
  <a class="dugme ikincil" href="https://emir3d.github.io/orteks/index.html" download="Orteks.html">Çevrimdışı sürümü indir</a>
</div>

<div class="canli" id="canli" hidden></div>

## Neler yapabiliyorsunuz?

<div class="ekranlar">
  <figure class="ekran"><img src="/muhendislik-cv/images/orteks-hizli.webp" alt="Hızlı çözüm" width="1440" height="860" loading="lazy"><figcaption><strong>Hızlı çözüm.</strong> Parçayı, malzemeyi ve yükü girin, geçti veya kaldı kararını tek ekranda görün.</figcaption></figure>
  <figure class="ekran"><img src="/muhendislik-cv/images/orteks-gerilme.webp" alt="Gerilme ve hasar" width="1440" height="860" loading="lazy"><figcaption><strong>Gerilme ve hasar.</strong> Her kattaki gerilmeyi ve ilk kat hasarına kadar yük katsayısını beş kriterle inceleyin.</figcaption></figure>
  <figure class="ekran"><img src="/muhendislik-cv/images/orteks-plaka.webp" alt="Plaka" width="1440" height="860" loading="lazy"><figcaption><strong>Plaka.</strong> Her kenar koşulu için eğilme, burkulma ve titreşim. Modeli CalculiX veya Ansys’e aktarın.</figcaption></figure>
  <figure class="ekran"><img src="/muhendislik-cv/images/orteks-cai.webp" alt="Delaminasyon" width="1440" height="860" loading="lazy"><figcaption><strong>Delaminasyon.</strong> Hasar alanından darbe sonrası basma dayanımını kestirin.</figcaption></figure>
</div>

Bunların yanında lif ve matristen malzeme üretme, kiriş ve profil hesabı, silindirik kabuk analizi ve en iyi katman dizilimini arayan bir optimizasyon modülü var.

## Sonuçlar ne kadar güvenilir?

Orteks’in sonuçlarını iki ayrı sonlu eleman programıyla karşılaştırdım.

<div class="tablo-kutu">
<table>
  <thead><tr><th scope="col">Karşılaştırma</th><th scope="col">±%5 içinde</th><th scope="col">En büyük sapma</th><th scope="col">Rapor</th></tr></thead>
  <tbody>
    <tr><td>Ansys Mechanical 2023 R2</td><td>16 / 17</td><td>Silindirik kabuk frekansı, −%12,8</td><td><a href="https://github.com/Emir3d/orteks/blob/main/docs/ORTEKS_ANSYS_DOGRULAMA_RAPORU.md">Raporu aç</a></td></tr>
    <tr><td>CalculiX 2.22</td><td>22 / 23</td><td>Silindirik kabuk frekansı, −%12,7</td><td><a href="https://github.com/Emir3d/orteks/blob/main/docs/DOGRULAMA_RAPORU.md">Raporu aç</a></td></tr>
  </tbody>
</table>
</div>

CalculiX satırı, kalın plakada kullanılması önerilen kesme deformasyonlu (FSDT) sonuçları sayar.

Silindirik kabukta kullanılan Donnell teorisi bazı eğilme ve burulma etkilerini ihmal eder. Açılı katman içeren kabukların doğal frekansını ayrıca sonlu elemanlarla doğrulayın. Orteks bir ön tasarım aracıdır; kritik parçalarda son kararı tek başına ona bırakmayın.

[Uygulama dosyası ve raporlar GitHub’da](https://github.com/Emir3d/orteks)

<script>
(function () {
  var d = document.getElementById('dene'), k = document.getElementById('canli');
  d.addEventListener('click', function () {
    var ac = k.hidden;
    k.innerHTML = ac ? '<iframe src="https://emir3d.github.io/orteks/" title="Orteks uygulaması"></iframe>' : '';
    k.hidden = !ac;
    d.textContent = ac ? d.dataset.kapat : d.dataset.ac;
    d.setAttribute('aria-expanded', ac);
  });
})();
</script>
