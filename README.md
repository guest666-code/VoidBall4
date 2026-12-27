<div align="center">

# 🟣✨ VOID BALL 4 — SGM Complete Edition ✨🟣

**Dark Neon Mor • Gerçek Fizik • 75 Bölüm • 5 Dünya • 8 Skin**

![HTML5](https://img.shields.io/badge/HTML5-Canvas-b026ff?style=for-the-badge&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-9D4EDD?style=for-the-badge&logo=javascript&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-Ready-0d0116?style=for-the-badge&logo=pwa&logoColor=e9d5ff)
![Levels](https://img.shields.io/badge/Bölüm-75-ff2a6d?style=for-the-badge)
![Skins](https://img.shields.io/badge/Skin-8-facc15?style=for-the-badge)

</div>

---

## 🎮 Oyun Hakkında

**Void Ball 4**, dark neon mor (`#0d0116`, `#9D4EDD`, `#b026ff`) atmosferiyle hazırlanmış, gerçek **momentum ve eylemsizlik fiziğine** sahip HTML5 Canvas tabanlı bir aksiyon-macera platform oyunudur. Yuvarlan, kay, rampalardan fırlayıp düşmanların üstüne zıpla ve tüm dünyaları kurtar!

---

## 🌟 Öne Çıkan Özellikler

- 🌍 **5 Farklı Dünya & 75 Bölüm:**
  - 🌲 **Orman** *(1 – 15)*
  - 🌑 **Ormanın Derinlikleri** *(16 – 30)*
  - 🏭 **Karanlık Fabrika** *(31 – 45)*
  - 🌙 **Ay** *(46 – 60 — düşük yerçekimi!)*
  - 🕳️ **Mağara** *(61 – 75)*
- 🗺️ **Her bölüm ayrı parkur:** 75 bölümün her birinin kendi engel dizilişi var.
- ❤️ **5 Can:** 12 dakikada 1 can yenilenir (5 can 1 saatte dolar). Canlar bitince kaldığın yer saklanır.
- 🧱 **Engeller:** kasa itme, zıplatan mantar, çöken köprü, konveyör, pres, lazer, testere, sarkaç, sarkıt, asansör.
- 🎭 **8 Açılabilir Skin:** Topladığın yıldızlarla yeni görünümler aç, `localStorage` ile otomatik kaydedilsin!
- 🧊 **Gerçekçi Yuvarlanma & Kayma Fiziği:** Yön tuşlarını bıraktığında anında durmayan pürüzsüz kayma, zıplarken yatay hızı koruma, $g \cdot \sin(\theta)$ eğim ivmelenmesi, *coyote time* ve *jump buffer*.
- 😊 **Canlı Yüz İfadeleri:** Hareket yönüne bakan gözler, göz kırpma, yıldız toplarken sevinme ve hasar alınca tepki veren animasyonlu yüz.
- ⚔️ **Aksiyon & Bulmaca:** Düşman ezme (*stomp*), hareketli platformlar, şalter & kapı mekanikleri, kontrol noktaları ve dünya sonu **👑 Boss** savaşları.
- 🔊 **Ses & Çoklu Dil:** Web Audio API ile sentezlenmiş ses efektleri ve dünya müzikleri ve **TR / EN** dil desteği.
- 📱 **Tam Mobil & PWA Desteği:** Klavye + dokunmatik kontrol ve `manifest.json` / `sw.js` ile telefona/tablete kurulabilir.

---

## 🕹️ Kontroller

| 🎯 Eylem | ⌨️ Klavye | 📱 Dokunmatik |
| :--- | :---: | :---: |
| **Sola / Sağa Yuvarlan** | `A` / `D` veya `◀` / `▶` | Sol alt ok tuşları |
| **Zıpla** | `W` / `Space` / `▲` | Sağ alt `JUMP` butonu |
| **Kontrol Noktasına Dön** | `R` | Sağ üst `↻` butonu |
| **Duraklat / Bölüm Seç** | `ESC` / `P` | Sağ üst `☰` butonu |

---

## 🖥️ Akıllı Tahta Modu

**⚙️ Ayarlar → Akıllı Tahta Modu** ile açılır ve seçim kaydedilir. Kontrol butonları büyüyüp ekranın altında ortaya gelir, oyun görüntüsü yakınlaştırılır. Aynı menüden **Tam Ekran** açılabilir.

**Anti-Lag** (varsayılan açık) yalnızca ekranda görünen yeri çizer, çözünürlüğü ve efektleri azaltır. Güçlü cihazlarda daha net görüntü için kapatılabilir.

---

## 📂 Dosya Yapısı

```text
📦 void-ball-4/
 ┣ 📜 index.html      # 🎮 Oyun motoru, arayüz ve stiller
 ┣ 📜 manifest.json   # 📱 PWA uygulama bildirim dosyası
 ┣ 📜 sw.js           # ⚡ Çevrimdışı önbellek (Service Worker)
 ┣ 🖼️ icon-192.png    # 🟣 Uygulama ikonu (192x192)
 ┗ 🖼️ icon-512.png    # 🟣 Uygulama ikonu (512x512)
```

---

## 🚀 Kurulum & Çalıştırma

1. Tüm dosyaları aynı klasöre koy.
2. `index.html` dosyasını bir yerel sunucu ile aç:
   - **VS Code:** *Live Server* eklentisi ile **Go Live**
   - **Node.js:** `npx serve .`
   - **Python:** `python -m http.server`

---

## 🛠️ Geliştirici Modu

DEV modu **sınırsız can** verir, tüm **75 bölümü** ve **8 skini** açar.

- **Normal mod:** ana menüdeki **🔓 DEV** butonu (kod ister, kapatırken de).
- **Akıllı Tahta Modu:** DEV butonu gizlenir; pencerenin başlığına (**VOID BALL 4** / **DURAKLATILDI**) art arda **4 kez** dokunmak açar, aynı şekilde kapatır.

---

<div align="center">

💜 **Purpleguy / SGM** tarafından sevgi ve neon ışıklarla tasarlandı. 💜

</div>
