# 🚀 SAMO Store — GitHub + Firebase Deploy Qo'llanmasi

## Papka tuzilmasi

```
samo-store/                   ← GitHub repo
├── .github/
│   └── workflows/
│       └── deploy.yml        ← Avtomatik deploy (shu fayl)
├── public/
│   └── index.html            ← Saytingiz (SAMO HTML fayl)
├── firebase.json             ← Firebase sozlamalari
├── database.rules.json       ← Database qoidalari
└── .gitignore
```

---

## 1-QADAM: GitHub Repo Yaratish

1. **https://github.com** → **"New repository"**
2. Repo nomi: `samo-store`
3. **Public** yoki **Private** — farqi yo'q
4. **"Create repository"** bosing

---

## 2-QADAM: Fayllarni Yuklash

GitHub repo ichida **"uploading an existing file"** bosing va quyidagi fayllarni yuklang:

```
firebase.json
database.rules.json
.gitignore
public/index.html
.github/workflows/deploy.yml   ← Bu papkani ham yarating
```

> **Muhim:** `.github/workflows/` papkasini GitHub'da yaratish uchun:
> fayl nomini `deploy.yml` emas, `.github/workflows/deploy.yml` deb yozing — GitHub avtomatik papka yaratadi.

---

## 3-QADAM: Firebase Service Account Olish

Bu eng muhim qadam — GitHub'ga Firebase'ga kirish huquqi berish.

1. **console.firebase.google.com** → `samo-337ae` loyihasi
2. Chap pastda **⚙️ Project Settings** → **"Service accounts"** tab
3. **"Generate new private key"** tugmasi → **"Generate key"**
4. `.json` fayl yuklanadi — **bu faylni yaxshi saqlang, hech kimga bermang!**

---

## 4-QADAM: GitHub Secret Qo'shish

1. GitHub repo → **Settings** → **Secrets and variables** → **Actions**
2. **"New repository secret"** bosing
3. Name: `FIREBASE_SERVICE_ACCOUNT`
4. Value: yuklab olgan `.json` faylning **butun mazmunini** paste qiling
5. **"Add secret"** bosing

---

## 5-QADAM: Test Deploy

1. `public/index.html` faylida biror o'zgarish qiling (masalan bir bo'sh joy)
2. **Commit** qiling `main` branchga
3. GitHub → **Actions** tabiga o'ting
4. Deploy jarayonini kuzating (~1-2 daqiqa)
5. Tayyor bo'lgach sayt manzili: `https://samo-337ae.web.app`

---

## Keyinchalik qanday ishlaydi?

```
Siz index.html'ni o'zgartirdingiz
        ↓
GitHub'ga push qildingiz (yoki to'g'ridan GitHub'da edit qildingiz)
        ↓
GitHub Actions avtomatik ishga tushadi
        ↓
Firebase Hosting'ga deploy qiladi (~1 daqiqa)
        ↓
https://samo-337ae.web.app yangilandi ✅
```

---

## Sayt manzillari

- 🌐 **Asosiy:** `https://samo-337ae.web.app`
- 🌐 **Zaxira:** `https://samo-337ae.firebaseapp.com`

---

## Muammo bo'lsa

- **Actions tab'da qizil X** → workflow log'ini oching, xato xabarini ko'ring
- **FIREBASE_SERVICE_ACCOUNT** secret noto'g'ri — `.json` faylni qayta paste qiling
- **Database ishlamayapti** → Firebase Console → Realtime Database → Rules → `".write": true` ekanligini tekshiring
