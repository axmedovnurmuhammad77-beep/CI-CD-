# Google, Meta va Amazonning CI/CD amaliyoti

### 1. Google

- Google kodlarni yagona katta repozitoriyda (**monorepo**) saqlaydi.
- Har bir o‘zgarish avtomatik ravishda build qilinadi va millionlab avtomatlashtirilgan testlardan (CI) o‘tkaziladi.
- Bu xatolarni production’ga chiqmasdan oldin tezda aniqlash va kod sifatini yuqori ushlab turish imkonini beradi.

### 2. Meta (Facebook)

- Meta’da dasturchilar har kuni minglab kod o‘zgarishlarini avtomatik test va review orqali asosiy branch’ga qo‘shishadi.
- Yangilanishlar dastlab kichik foydalanuvchilar guruhiga (**canary deploy**) chiqariladi.
- Agar muammo yoki xatolik kuzatilmasa, avtomatik ravishda barcha foydalanuvchilarga tarqatiladi (CD).

### 3. Amazon

- Amazon **mikroservislar** arxitekturasidan foydalanadi — har bir servis alohida jamoaga tegishli.
- Har bir jamoa o‘zining avtomatik CI/CD pipeline’i (`test -> build -> deploy`) orqali boshqalarni kutmasdan servisni mustaqil va tez-tez yangilab turadi.
- Bu yangi funksiyalarni foydalanuvchilarga juda tez yetkazib berishni ta'minlaydi.
