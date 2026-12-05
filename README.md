<p align="center">
  <a href="https://github.com/oddioybek7-beep/MT5-robotlari-ex5"><img src="rasmlar/banner.svg" width="100%" alt="MT5 savdo robotlari" /></a>
</p>

<p align="center">
  <a href="https://github.com/oddioybek7-beep/MT5-robotlari-ex5"><img src="rasmlar/preview.svg" width="100%" alt="Ko'rinish" /></a>
</p>

<div align="center">

# 🤖 MT5 savdo robotlari

**MetaTrader 5 uchun 4 ta savdo roboti (Expert Advisor): `.ex5` fayllar, animatsiyali tushuntirish, Word hujjat va PDF taqdimot**

![MQL5](https://img.shields.io/badge/MQL5-Expert%20Advisor-409cff?style=for-the-badge)
![MetaTrader 5](https://img.shields.io/badge/MetaTrader-5-1f6fd1?style=for-the-badge)
![XAUUSD](https://img.shields.io/badge/XAUUSD-oltin-ffb020?style=for-the-badge)
![Prop](https://img.shields.io/badge/Prop%20hisob-mos-22c57d?style=for-the-badge)

</div>

> Manba kodi (`.mq5`) bu loyihada yo'q, faqat kompilyatsiya qilingan `.ex5` fayllar. Robotlar parol bilan himoyalangan.

## 📦 Robotlar

| Robot | Signal | Chiqish | Prop SL/TP |
|---|---|---|---|
| **[BB %B Robot](BB_PercentB_Robot)** | Bollinger %b 0 / 1 zonadan chiqishi (yopilgan sham) | Teskari signal + himoya SL | ✅ |
| **[RPB Robot](BRB_Robot2)** | Narx ichki SD bandga qaytishi + qaytish ehtimoli statistikasi | Teskari signal + himoya SL | ✅ |
| **[Über Para Makinesi](UberParaMakinesi_EA)** | Narx katta taymfreym (H1/D1) shamining yangi min / max'ini yangilashi | Teskari signal | ✅ |
| **[Matematik 2.6](Matematik26_EA)** | Swing ± diapazon / 2.6 da BUY/SELL LIMIT | Haqiqiy SL yoki TP | — |

---

### 📈 BB %B Robot
%b = (narx − pastki band) / (yuqori band − pastki band). %b 0 dan yuqoriga kesib o'tsa **BUY**, 1 dan pastga kesib o'tsa **SELL**. Teskari signalda eng foydali bitim qoladi va unga spred + $0.02 foydaga himoya SL qo'yiladi.

![BB %B Robot](rasmlar/BB_PercentB_Robot_chart.png)

### 📊 RPB Robot (Reversion Probability Bands)
O'rtacha (SMA 50) atrofida ±1, ±2, ±3 standart og'ish bandlari. Sham ichki banddan tashqariga chiqib, yana ichkarida yopilsa, o'rtachaga qaytishga savdo ochiladi.

![RPB Robot](rasmlar/BRB_Robot2_chart.png)

### 👑 Über Para Makinesi
Katta taymfreym avtomatik tanlanadi (M1–M15 → H1, M30–H4 → D1). Narx joriy katta taymfreym shamining minimumidan pastga tushsa **King Long**, maksimumidan oshsa **King Short**.

![Über Para Makinesi](rasmlar/UberParaMakinesi_EA_chart.png)

### 🧮 Matematik 2.6
Oxirgi swing max va min topiladi, diapazon 2.6 ga bo'linadi va undan tashqariga limit orderlar haqiqiy SL / TP bilan qo'yiladi.

![Matematik 2.6](rasmlar/Matematik26_EA_chart.png)

> Rasmlar animatsiyali sahifalardan olingan. Narxlar tasodifiy namuna, bozor ma'lumoti emas.

---

## 🛡 Prop hisob uchun soxta SL/TP

Prop hisoblar har bitimda SL va TP talab qiladi. BB, RPB va Über robotlari har bitimga **10000 punkt** uzoqda soxta SL/TP qo'yadi. Narx **3000 punktgacha** yaqinlashsa, chiziq yana uzoqqa "qochadi". Robotning o'z chiqish mantig'i o'zgarmaydi.

## 📁 Har bir robot papkasida

| Fayl | Nima |
|---|---|
| `*.ex5` | Robotning o'zi: `MQL5\Experts` papkasiga qo'yiladi |
| `*_qanday_ishlaydi.html` | Brauzerda ochiladigan animatsiya: robot qanday savdo qilishini ko'rsatadi |
| `*_qanday_ishlaydi.docx` | Batafsil Word qo'llanma |
| `*_taqdimot.pdf` | 9 slaydli taqdimot |

## 🚀 O'rnatish

1. `.ex5` faylni `Fayl → Ma'lumotlar papkasini ochish → MQL5\Experts` ga nusxalang.
2. MT5 ni qayta ishga tushiring yoki Navigator'da **Refresh** bosing.
3. Robotni **XAUUSD** grafigiga sudrang, **parolni** kiriting, **Algo Trading** ni yoqing.

## ⚠️ Diqqat

Savdo robotlari foyda kafolatlamaydi. Har doim avval **demo hisobda** yoki **Strategy Tester** da sinab ko'ring.
