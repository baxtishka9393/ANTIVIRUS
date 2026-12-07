# UzShield Pro v4 — Antivirus, Muzlatish va Avtomatik Batareya Himoyasi (Android)

## Asosiy imkoniyatlari
1. **Avtomatik Batareya Himoyasi (`BatteryGuardEngine`):**
   - Jonli tok sarfi (mA), kuchlanish (V), harorat (°C) va ekran yorug'ligini nazorat qiladi.
   - Zaryadni tez yeyuvchi fon GPS, WakeLock va Bluetooth skanerlovchi ilovalarni avtomatik muzlatadi (oq ro'yxatdagi ilovalarga tegmaydi).
   - **Ekran o'chganda chuqur uyqu:** Telefon qulflangandan 15 soniya o'tib fonda zaryad yeyuvchi ilovalarni uyquga yuboradi.
   - **Ekran yorug'ligi va kutish vaqtini avto-boshqarish:** Zaryad kamayganda (<=25%) yoki qiziganda yorug'lik va ekran kutish vaqtini avtomatik tejamkor holatga o'tkazadi; 1 tugma bilan avvalgi holatga qaytarish mumkin.
   - **Quvvatlanish himoyasi:** Qizib ketish (>=41°C) va 95%+ to'lganda ogohlantirish beradi.
2. **24/7 Real-Vaqt Antivirus va Fon Nazorati (`ShieldMonitorService`, `BootReceiver`, `PackageMonitorReceiver`).**
3. **Qotishga Sababchilarni Muzlatish va Ruxsat Berib Ochish (`FreezeManager`).**
4. **Kundalik Avtomatik Xavfsiz Tozalash (`DailyCleanWorker`):** Shaxsiy rasm, video, musiqa, hujjatlar va APK fayllarga ruxsatsiz tegmaydi.
