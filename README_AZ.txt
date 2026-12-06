MEDIEVAL SURVIVAL — 4 NƏFƏRLİK ONLINE SERVER

Bu server otaq yaratmağı, otaq kodu ilə qoşulmağı və oyunçuların mövqelərini ötürməyi təmin edir.

TƏLƏBLƏR
- Node.js 18 və ya daha yeni versiya
- Serverdə 2567 portu açıq olmalıdır (və ya hosting-in verdiyi PORT dəyişəni)

İŞƏ SALMA
1. Bu qovluğu serverə yüklə.
2. Terminalda həmin qovluğa keç.
3. npm install
4. npm start
5. Serverin işlədiyini yoxla: https://SERVER-ÜNVANI/health

OYUNDA
- HTML faylını aç.
- ONLINE — 4 NƏFƏR seç.
- Server ünvanına serverin WebSocket ünvanını yaz:
  ws://localhost:2567  (yalnız eyni kompüterdə lokal test üçün)
  wss://SƏNİN-SERVER-ÜNVANIN (internetdə HTTPS/WSS hosting üçün)
- Birinci oyunçu otaq yaradır və kodu paylaşır.
- Digər oyunçular həmin kodu yazıb qoşulur.
- Hər oyunçu öz xarakterini yaradıb oyuna başlayır.

QEYD
Bu ilk multiplayer mərhələsidir: oyunçuların görünməsi və hərəkət mövqelərinin sinxronlaşması işləyir. Döyüş, inventar, atlar, NPC-lər, düşmənlər və baza vəziyyəti hələ serverdə sinxronlaşdırılmır. İctimai internetdə istifadə üçün serveri WSS/HTTPS arxasında yerləşdirin; ws://localhost uzaq dostlar üçün işləməyəcək.


UPDATE 22 QEYDİ
Bu versiyada oyunçular otağa daxil olanda bir-birinin üstünə düşmür: server hər oyunçuya ayrıca başlanğıc mövqeyi verir. Bu düzəlişin işləməsi üçün yenilənmiş ZIP server hostinqinə yenidən yerləşdirilməli və server restart edilməlidir.
