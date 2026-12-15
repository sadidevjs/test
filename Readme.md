Git va GitHub — Dars uchun to'liq qo'llanma (2026)



Ushbu qo'llanma kompyuterni GitHub akkauntga ulash, bir nechta guruhlar bilan muammosiz ishlash, asosiy Git buyruqlari va uchrashi mumkin bo'lgan xatoliklarni bartaraf etish usullarini o'z ichiga oladi.



1\. Bir nechta guruhlar bilan bitta kompyuterda ishlash tartibi



Agar bitta kompyuterga ketma-ket bir nechta guruh o'tirsa, har bir guruh uchun alohida Windows profili (Guruh-1, Guruh-2) ochish eng toza va muammosiz usuldir:



Har bir profilning o'z brauzeri, o'z Desktop papkasi va o'z GitHub avtorizatsiya xotirasi (Credential Manager) alohida saqlanadi.



Dars tugagach profildan chiqish (RAM xotirani bo'shatish): Switch user (Сменить пользователя) emas, balki Start → Profil belgisi → Sign out (Выйти) tugmasini bosing. Shunda oldingi guruhning brauzeri va dasturlari yopilib, operativ xotira (RAM) to'liq bo'shaydi.



2\. GitHub akkauntga ulanish (Authentication)



GitHub oddiy akkaunt paroli orqali terminaldan ulanishni bekor qilgan. 2026-yilda ulanishning ikkita eng qulay rasmiy usuli mavjud:



A) Git Credential Manager (Brauzer orqali ulash)



Terminalda yordamchi menejerni yoqing:



git config --global credential.helper manager





Birinchi marta git push -u origin main berganingizda ekranda "Sign in with your browser" oynasi ochiladi. Uni bosib brauzerda GitHub akkauntingizga ruxsat bering.



B) GitHub CLI (gh) orqali ulash (Eng tezkor usul)



Terminalda quyidagi buyruqni tering:



gh auth login





Ketma-ket tanlang: GitHub.com → HTTPS → Yes → Login with a web browser.



Ekranda chiqqan 8 xonali kodni nusxalab Enter bosing va ochilgan brauzer sahifasiga kiritib Authorize tugmasini bosing.



3\. Asosiy Git buyruqlari va ularning vazifasi



Boshlang'ich sozlash va loyihani yaratish



git init — Joriy papkada yangi lokal Git repozitoriyasini ishga tushiradi (yashirin .git papkasini yaratadi).



git config --global user.name "Ism" — Butun kompyuter profili uchun commit muallifining ismini belgilaydi.



git config --global user.email "email@gmail.com" — Commit muallifining elektron pochtasini belgilaydi (GitHub akkaunt emaili bilan bir xil bo'lishi kerak).



git config --local user.name "Ism" — Muallif ismini faqat shu bitta papkaning o'zi uchun belgilaydi.



git config --list — Kiritilgan barcha Git sozlamalari ro'yxatini ekranga chiqaradi.



Kundalik ish jarayoni (Status, Add, Commit)



git status — Papkadagi fayllarning joriy holatini ko'rsatadi (qaysi fayl yangi yaratilgan, o'zgartirilgan yoki commitga tayyor ekanini bildiradi).



git add fayl\_nomi — Ko'rsatilgan bitta faylni saqlashga tayyorlash hududiga (Staging Area) qo'shadi.



git add . — Papkadagi barcha yangi va o'zgargan fayllarni birdaniga Staging Area ga qo'shadi.



git commit -m "izoh" — Tayyorlangan o'zgarishlarni tushunarli izoh bilan lokal Git tarixiga muhrlaydi (saqlaydi).



git log — Bajarilgan barcha commitlar tarixini (kim, qachon va nima o'zgartirganini) ko'rsatadi.



git log --oneline — Commitlar tarixini qisqa, har birini bir qatordan qilib ko'rsatadi.



GitHub (Remote) bilan ishlash



git branch -M main — Asosiy shox (branch) nomini standart main nomiga o'zgartiradi.



git remote add origin <URL> — Kompyuterdagi lokal loyihani GitHub'dagi masofaviy repozitoriya manziliga bog'laydi.



git remote -v — Loyiha qaysi GitHub manziliga ulanganini tekshirib ko'rsatadi.



git push -u origin main — Lokal kompyuterdagi commitlarni GitHub serveriga yuklaydi (-u birinchi marta ulashda branchlarni o'zaro bog'laydi).



git push — Keyingi safar o'zgarishlarni qisqa buyruq bilan GitHub'ga yuklaydi.



git pull — GitHub'dagi yangi o'zgarishlarni kompyuterga tortib oladi va joriy kod bilan birlashtiradi.



git clone <URL> — GitHub'dagi tayyor repozitoriyani kompyuterga to'liq nusxalab yuklab oladi.



Shoxlar (Branch) va Birlashtirish (Merge)



git branch — Mavjud barcha shoxlar ro'yxatini ko'rsatadi va hozir qaysi shoxda turganingizni belgilaydi.



git branch yangi\_shox — Joriy holatdan nusxa olib yangi shox yaratadi (lekin unga o'tmaydi).



git checkout -b yangi\_shox — Yangi shox yaratadi va darhol o'sha shoxga o'tadi.



git checkout main — Ko'rsatilgan shoxga (masalan, main ga) qaytib o'tadi.



git merge yangi\_shox — Boshqa shoxda qilingan o'zgarishlarni hozirgi turgan shoxingizga qo'shib birlashtiradi.



git branch -d yangi\_shox — Ish bitgandan so'ng keraksiz shoxni o'chirib tashlaydi.



4\. Ko'p uchraydigan xatoliklar va ularni tuzatish (Troubleshooting)



1-xatolik: Permission to userA/repo.git denied to userB (error: 403)



Sababi: Kompyuter xotirasida oldingi o'quvchi yoki guruhning (userB) GitHub tokeni saqlanib qolgan.



Yechimi: Eski loginni terminal orqali o'chiring va qayta push bering:



gh auth logout

git credential-manager github logout userB

rm -f \~/.git-credentials





(Shuningdek, Windows'da Диспетчер учетных данных → Учетные данные Windows / Общие учетные данные bo'limidan git:https://github.com va gh:github.com: yozuvlarini o'chirib tashlang).



2-xatolik: Invalid username or token. Password authentication is not supported



Sababi: Terminalda oddiy parol so'ralgan va unga GitHub akkaunt paroli kiritilgan (GitHub parol qabul qilmaydi).



Yechimi: Brauzer orqali ulanish menejerini yoqing yoki gh orqali kiring:



git config --global credential.helper manager





Yoki:



gh auth login





3-xatolik: CONFLICT (content): Merge conflict in index.html



Sababi: Ikkita shoxda (main va dizayn) bitta faylning aynan bir xil qatori har xil o'zgartirilgan.



Yechimi:



VS Code'da konflikt chiqqan faylni oching.



Kerakli variantni tanlang: Accept Current Change (hozirgi shoxdagini qoldirish), Accept Incoming Change (kelayotgan shoxdagini olish) yoki Accept Both Changes (ikkalasini ham qoldirish).



Faylni saqlang (Ctrl + S) va terminalda yakuniy commitni bajaring:



git add .

git commit -m "merge conflict hal qilindi"





4-xatolik: fatal: remote origin already exists



Sababi: Papkaga oldin boshqa GitHub manzili ulab qo'yilgan.



Yechimi: Eski manzilni o'chirib, yangisini ulang:



git remote remove origin

git remote add origin <YANGI\_URL>



