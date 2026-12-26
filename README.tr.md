# Lorenz Chaos Sonification

[🇬🇧 English](README.md) | 🇹🇷 **Türkçe**

**Lorenz Çekicisi (Lorenz Attractor)** diferansiyel denklemlerini 4. dereceden Runge-Kutta (RK4) yöntemiyle gerçek zamanlı simüle eden ve kaotik yörüngeyi çok sesli eklemeli sentez (additive synthesis) müziğine dönüştüren masaüstü uygulaması.

![Lorenz Chaos Sonification Demo](assets/demo.gif)

## Ne Yapıyor?
- **Gerçek Zamanlı Kaos Simülasyonu:** Lorenz diferansiyel denklemlerini ayrı bir Web Worker (`lorenz-worker.js`) içinde RK4 ile çözer; $\sigma$, $\rho$, $\beta$ ve $dt$ parametreleri canlı olarak değiştirilebilir.
- **Teknik Çizim / Pen-Plotter Görselleştirme:** 3B projeksiyonlu yörünge izlerini `OffscreenCanvas` worker (`canvas-worker.js`) ile akıcı biçimde çizer; mühendislik defteri estetiğine sahiptir.
- **Ses Sentezi ve WAV Dışa Aktarım:** Yörünge koordinatlarını ve hızını Tone.js ile müzik notalarına, harmoniklere, stereo konumlandırmaya ve ADSR zarflarına dönüştürür; canlı osiloskop, CPU koruma mekanizması ve **WAV kayıt** desteği sunar.

## Kullanılan Teknolojiler
- **Masaüstü Altyapısı:** Electron (IPC, yerel menüler, sandbox preload, `electron-builder`)
- **Simülasyon & Grafik:** JavaScript, Web Workers, `OffscreenCanvas` (HTML5 Canvas)
- **Ses Motoru:** Tone.js (Web Audio API, eklemeli sentez, WAV dışa aktarım)

## Nasıl Çalıştırılır?

```bash
git clone https://github.com/SuedaEsra/Lorenz.git
cd Lorenz
npm install
npm start
```

Masaüstü paketi oluşturmak için:
```bash
npm run build:win    # Windows kurulum paketi (NSIS)
npm run build:mac    # macOS DMG
npm run build:linux  # Linux AppImage / deb
```

## Proje Yapısı
- `main.js` / `preload.js` — Electron ana süreci, menüler, WAV kayıt IPC ve ayar kalıcılığı
- `renderer/lorenz-worker.js` — UI thread'ini bloklamayan RK4 diferansiyel denklem çözücüsü
- `renderer/canvas-worker.js` — `OffscreenCanvas` tabanlı yörünge çizici
- `renderer/audio-engine.js` — Tone.js sentez motoru ve CPU koruma mekanizması
- `renderer/app.js` — Arayüz koordinatörü, canlı telemetri ve parametre kontrolleri
