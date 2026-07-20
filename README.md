# Ek Sawaal 💌

Ek chhota sa romantic 3D prank webpage — 3 rounds ke sawaal, jisme koi bhi button click karo, jawab hamesha "Haan" hi maana jayega aur agla screen khul jayega. Aakhri round ke baad ek celebration screen aayegi.

Ye sirf ek static HTML file hai — koi build step nahi chahiye.

## GitHub par daalna

1. GitHub par ek naya repository banao (public ya private, jo chaho).
2. Is folder ka content us repo mein push karo:

```bash
git init
git add .
git commit -m "Romantic 3D prank page"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

## Vercel par deploy karna

1. [vercel.com](https://vercel.com) par jaake apne GitHub account se login karo.
2. **"Add New" → "Project"** click karo.
3. Us repo ko import karo jo abhi banaya.
4. Framework preset **"Other"** rehne do (kyunki ye plain HTML hai, koi build command nahi chahiye).
5. **Deploy** dabao.
6. Kuch second mein tumhe ek live link mil jayega, jaise `https://your-project.vercel.app` — wahi link apni girlfriend ko bhejo.

## File structure

```
index.html   → poora page (HTML + CSS + JS ek hi file mein)
README.md    → ye instructions
```

## Background music

Top-right corner ke 🎵 button pe click karte hi ek soft, romantic tune bajti hai — koi MP3 file ki zaroorat nahi hai. Ye tune poori tarah **code se live generate hoti hai** (Web Audio API se), isliye:
- Koi file upload/download nahi karni
- Koi copyright issue nahi (original hai)
- GitHub pe push karte waqt automatically kaam karegi, kuch extra add nahi karna

Agar apna khud ka koi gaana use karna ho (jaise koi royalty-free track ya khud recorded audio), to bata dena — main code ko wapas `<audio>` tag wale version mein badal dunga jisme tum apni `song.mp3` file daal sakte ho.

## Naya: Landing page

Ab page kholte hi ek **landing/intro screen** aata hai (rotating orbit ring, bada 3D heart, shimmer title) jisme "Shuru Karo" button dabane ke baad hi pehla sawaal shuru hota hai.

## Customize karna ho to

- `index.html` mein har `<section class="scene" ...>` ke andar text (`h1`, `p.sub`) change karke apne khud ke sawaal/lines daal sakte ho.
- Buttons ka text `.btn-yes` aur `.btn-no` ke andar hai.
- Colors `:root { ... }` ke CSS variables mein defined hain (`--rose`, `--gold`, `--lavender` waghera) — inhe badal ke poora theme change kar sakte ho.
