# Yukti IAS — Android App 📱

Ye repo **Yukti IAS ki Android app** ke liye hai. Website ka code (React + TypeScript + Vite + Supabase) Capacitor se Android app mein pack hota hai — wahi code, wahi backend, upar app wala shell.

- **App naam:** Yukti IAS
- **Package ID:** `com.yuktiias.app`
- **Website (source of truth):** https://yukti-ias.vercel.app/ — website ka asal repo `Pradhan-07/YUKTI` hai, woh alag hai.
- **Ye repo (`Pradhan-07/APP`):** sirf Android app ka kaam yahan hoga.

## Roz ka kaam (build + sync routine)

Code mein kuch bhi change karo, phir:

```bash
npm install        # sirf pehli baar
npm run cap:sync   # build + Android project mein sync
```

## Asli phone par live chalao (side-by-side preview)

1. Phone mein **Developer options → USB debugging** ON karo, USB cable se computer se jodo.
2. Computer par Android Studio + JDK installed hona chahiye.
3. Chalao:

```bash
npm run cap:run
```

Ye app phone par install karke live reload ke saath chalata hai — code save karte hi phone par app khud refresh ho jayegi, dobara install nahi karna padega. Phone aur computer ek hi Wi-Fi par rakho.

## Floating phone window (scrcpy)

Phone ki screen computer par chhoti floating window mein, hamesha sabke upar:

```bash
scrcpy --always-on-top
```

Window drag karke kahin bhi rakho, mouse se phone wahi se chalao. Ek taraf code, dusri taraf floating phone — change turant dikhega.

## Android Studio mein kholo

```bash
npm run cap:android
```

## Dhyaan do

- `.env` file kabhi commit mat karo (`.gitignore` mein hai). Sirf `.env.example` repo mein rehta hai.
- Play Store par pehli baar upload hone ke baad package ID (`com.yuktiias.app`) badal nahi sakta.
