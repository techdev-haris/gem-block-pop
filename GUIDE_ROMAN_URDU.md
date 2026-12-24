# Gem Block Pop | Roman Urdu guide

## Android par install karein

[Latest release](https://github.com/techdev-haris/gem-block-pop/releases/latest) kholein. **Assets** mein se `.apk` download karein. `.aab` Google Play par upload karne ke liye hai.

## Game kaise khelein

- **Play Classic:** Neeche se piece uthayein aur board par rakhein. Poori row ya column bharne par woh clear ho jata hai. Saved game ke liye **Continue** dabayein.
- **Adventure Saga:** Har level ka target pehle dekh lein. Kuch levels mein gems jama karne hain aur kuch mein baraf torni hai.
- **Power-ups:** Ek tile ke liye **Hit**, 3 × 3 area ke liye **Bomb**, pieces ghumane ke liye **Turn** aur naye pieces ke liye **Tray** use karein.
- **Progress:** Game ki progress device par save hoti hai. App ka data clear karne se progress bhi hat sakti hai.

## PC par test karein

Node.js aur Git install karke PowerShell mein ye commands chalayein:

```powershell
git clone https://github.com/techdev-haris/gem-block-pop.git
cd gem-block-pop
npm ci
npm run dev -- --host 127.0.0.1
```

Terminal mein jo local URL aaye usay browser mein kholein. Android Studio ke steps [README](README.md#android-development) mein hain. `main` par Unity Ads use hoti hain. Testing ke liye test placements use karein aur apni signing keys Git mein upload na karein.
