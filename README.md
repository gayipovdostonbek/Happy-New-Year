# Ismingiz salyutda 🎆 — Happy New Year 2027

Ismingizni yozing — u tungi shahar osmonida salyut bo‘lib portlaydi: uchqunlar harflarga yig‘iladi, ostida 2027 yonadi. Natijani Instagram story uchun yuklab oling:

- **Video** — MP4, 1080×1920, 7,5 soniya (H.264)
- **Rasm** — PNG, 1080×1920
- **GIF** — 540×960, Telegram va WhatsApp uchun

Hammasi bitta `index.html` ichida: server ham, build ham kerak emas — brauzerda ochsangiz ishlaydi.

Sahifada yana: salyut ovozi (Web Audio bilan sintez qilinadi, o‘chirish tugmasi bor), story’ni to‘liq ekranda oldindan ko‘rish, do‘stlarga havola yuborish va Yangi yilgacha qolgan vaqt. iPhone’da fayl ulashish oynasi orqali to‘g‘ridan-to‘g‘ri galereyaga saqlanadi.

## Qanday ishlaydi

1. **Matn → nuqtalar.** Ism yashirin canvas’ga chiziladi, `getImageData` bilan bo‘yalgan piksellar olinadi — ular harflarning nuqtalari.
2. **Uchqunlar o‘z joyiga.** Har nuqta portlash markazidan o‘z joyiga uchadi (`easeOutBack`), yaltiraydi, keyin tortishish bilan tushadi.
3. **Har kadr — vaqtning sof funksiyasi.** Bir xil vaqt — bir xil kadr, shuning uchun sahifadagi animatsiya, video, GIF va rasm bir xil chiqadi.
4. **Eksport.** Video: kadrlar WebCodecs orqali H.264 ga kodlanadi ([Mediabunny](https://github.com/Vanilagy/mediabunny)); WebCodecs bo‘lmasa — `MediaRecorder`. GIF: umumiy palitra va faqat o‘zgargan piksellar ([gifenc](https://github.com/mattdesl/gifenc)). iPhone’da fayl ulashish oynasi orqali saqlanadi («Videoni saqlash»).

## Vercel’ga joylash

1. vercel.com → **Add New → Project** → shu repozitoriyni tanlang (**Import**).
2. Framework Preset: **Other**. Build Command va Output Directory — bo‘sh qoldiring.
3. **Deploy**. Sahifa manzili: `https://<loyiha-nomi>.vercel.app`.

## Litsenziyalar

- Mediabunny 1.66.4 — MPL-2.0
- gifenc 1.0.3 — MIT
- Inter Tight shrifti — SIL Open Font License 1.1

---

🇬🇧 Type your name and watch it burst into New Year fireworks over a night city, then save it as a 1080×1920 Story video, image or GIF. A single static `index.html` — no server, no build step.
