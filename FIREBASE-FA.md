# راه‌اندازی سرور همگام‌سازی (Firebase) — رایگان

با این کار اپ نصبی روی گوشی و نسخه‌ی دسکتاپ (روی کروم) هر دو با یک ایمیل و رمز وارد می‌شن و اطلاعاتشون خودکار یکسان می‌مونه. بدون اینترنت هم کار می‌کنه و وقتی اینترنت وصل شد، خودش هماهنگ می‌کنه.

نسخه‌ی داخل Claude به این سرور نیازی نداره. اون با خود اکانت Claude هماهنگ می‌شه و دکمه‌ی Cloud sync توش نمایش داده نمی‌شه.

## قدم ۱: ساخت پروژه
1. برو به console.firebase.google.com و با اکانت گوگل وارد شو.
2. Create a project (یا Add project) رو بزن و یه اسم بده (مثلاً `my-classes`). Google Analytics رو می‌تونی خاموش کنی.

## قدم ۲: روشن کردن ورود با ایمیل
1. از منوی چپ: Build ← Authentication ← Get started.
2. تب Sign-in method ← Email/Password ← Enable (فقط گزینه‌ی اول) ← Save.

## قدم ۳: ساخت دیتابیس
1. از منوی چپ: Build ← Firestore Database ← Create database.
2. Location رو نزدیک‌ترین منطقه انتخاب کن، حالت Production mode رو بزن و Create کن.
3. تب **Rules** رو باز کن، همه‌ی متن داخلش رو پاک کن و این رو بگذار، بعد Publish بزن:
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```
این قانون باعث می‌شه فقط خودت به اطلاعات خودت دسترسی داشته باشی.

## قدم ۴: گرفتن API key و Project ID
1. بالا کنار Project Overview روی چرخ‌دنده ← Project settings بزن.
2. پایین صفحه، توی Your apps روی آیکون `</>` (Web) بزن، یه اسم بده و Register app کن (Hosting لازم نیست).
3. توی کدی که نشون می‌ده، دو مقدار رو کپی کن: `apiKey` و `projectId`.

## قدم ۵: وصل کردن اپ
1. توی اپ، صفحه‌ی Home، پایین دکمه‌ی «Cloud sync settings» رو بزن.
2. apiKey و projectId رو بنویس. یه ایمیل و رمز (حداقل ۶ حرف) هم وارد کن و «Create account» رو بزن.
3. روی دستگاه‌های دیگه همون apiKey، projectId، ایمیل و رمز رو وارد کن و این بار «Sign in» رو بزن.

اگه نمی‌خوای هر بار این‌ها رو تایپ کنی، می‌تونی توی فایل `www/index.html` این خط رو پیدا کنی و مقدارها رو داخلش بنویسی (قبل از ساخت APK):
`let FB=Object.assign({apiKey:'',projectId:''},`

## استفاده روی دسکتاپ
1. توی همون repository گیت‌هاب: Settings ← Pages ← Source: Deploy from a branch ← Branch: `main` و پوشه‌ی `/docs` ← Save.
2. بعد از چند دقیقه، آدرس `https://اسم-کاربری-تو.github.io/اسم-repository/` ساخته می‌شه.
3. اون رو توی Chrome دسکتاپ باز کن، Cloud sync رو با همون ایمیل و رمز وصل کن. حالا گوشی و دسکتاپ یکی هستن.
4. می‌تونی توی Chrome از منوی سه‌نقطه گزینه‌ی Install app رو بزنی تا مثل یه برنامه باز بشه.

## نکته‌ها
- plan رایگان Firebase (Spark) برای استفاده‌ی شخصی با چند ده کلاس کاملاً کافیه.
- اگه دو دستگاه یه آیتم رو هم‌زمان ویرایش کنن، نسخه‌ای که دیرتر ذخیره شده می‌مونه.
- apiKey فایل سری نیست و گذاشتنش توی اپ مشکلی نداره. امنیت اطلاعات با قانون قدم ۳ تأمین می‌شه.
- رمزت رو فراموش کنی، راه ساده‌ای برای بازیابی توی اپ نیست. از Firebase Console می‌تونی کاربر رو حذف و دوباره بسازی، ولی اطلاعاتش روی سرور به همون حساب وصل بود. بهتره رمزت رو جایی ذخیره کنی.
- با «Download backup» مرتب فایل پشتیبان هم بگیر.
