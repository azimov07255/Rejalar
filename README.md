# Kunora

Kunlik rejalashtirish uchun brauzerda ishlaydigan yengil ilova.

## Ishga tushirish

`index.html` faylini brauzerda oching. Build qilish talab qilinmaydi. Vazifalar va fokus vaqti odatiy holatda brauzer xotirasida saqlanadi.

**Hisob** tugmasi orqali email havolasi bilan kiring — vazifalar va fokus vaqti Supabase’da qurilmalar o‘rtasida sinxronlanadi. Supabase kutubxonasi yuklanmasa ham, ilovani shu qurilmada ishlatish mumkin.

## Supabase

Brauzer ilovasi loyihaning ochiq publishable kalitidan foydalanadi. Uni hech qachon secret yoki service-role kalitiga almashtirmang.

Deploydan oldin Supabase Auth sozlamalaridagi Site URL’ni o‘rnating va deployed ilova manzilini ruxsat etilgan redirect URL’lariga qo‘shing. Email orqali autentifikatsiya yoqilgan bo‘lishi kerak. Magic link foydalanuvchini sozlangan Site URL’ga qaytaradi.

Kirgandan so‘ng ilova foydalanuvchiga tegishli `public.app_state` qatorini o‘qiydi va `save_state` funksiyasi orqali saqlaydi. Kunora ma’lumoti `data.kunora` ichida turadi; umumiy qatorning boshqa kalitlari saqlanadi. Qatorga kirishni mavjud RLS siyosati nazorat qiladi.

Supabase JavaScript kutubxonasi jsDelivr’dan `2.120.0` versiyasida aniq biriktirilgan.
