# 🛺 Rickshaw Overload: Complete Game Guide

> "Bas ek sawari aur..." phir dhadaam!

## 1. Game ek nazar mein

| Cheez | Detail |
|---|---|
| Type | 2D side-view balance + risk game |
| Round | 30-90 second (target) |
| Platform | Web (mobile + desktop), landscape |
| Tech | React + TypeScript + Vite + Canvas |
| Goal | Zyada se zyada kiraya kamao, rickshaw girne na do |

## 2. Core loop
1. Rickshaw khud aage chalta hai.
2. Player left/right se balance karta hai.
3. Stop aata hai: **Bithao** ya **Chhoro**.
4. Har sawari se kamai bhi barhti hai aur wazan bhi.
5. Rickshaw ulta → score → 1 second mein restart.

## 3. Controls
- Mobile: screen ka left/right half dabao
- Desktop: A/D ya arrow keys
- Stop par: do bare buttons, ya keys 1 (Bithao) aur 2 (Chhoro)
- 4 second mein choice na ho toh rickshaw aage nikal jata hai

## 4. Balance ke rules (shuruaati numbers, test karke badlo)
- Tilt 0° = seedha, ±45° = ulta
- Gravity tilt ko girne wali taraf barhati hai
- Player ka input ulta zor lagata hai
- Har sawari: balance 8% mushkil
- ±30° par screen hilay aur warning sound baje
- Pehle 10 second bohat aasan

## 5. Sawariyan

| Sawari | Kiraya | Asar |
|---|---|---|
| Student | 20 | Halka |
| Aunty + shopping | 40 | Bhari, jhatke par daant |
| Pehelwan | 70 | Bohat bhari |
| Bakra wala | 60 | Bakra idhar udhar hilta hai |
| Dulha | 150 | 20 second mein pohnchao, warna bonus khatam |

## 6. Rukawatein

| Rukawat | Asar | Warning |
|---|---|---|
| Speed breaker | Uchhaal | Peela board |
| Khadda | Ek taraf jhatka | Sadak par nishan |
| Bhains | Rukna/dhakka | "Mooo" sound |
| Tez hawa | Lagatar zor | Udte patte |

Har rukawat se pehle warning zaroor ho. Warna maut na-insafi lagti hai.

## 7. Score aur unlocks
- Score = kamaya hua kiraya + distance (har 10 m par 1)
- High score browser mein save
- Unlocks: 500 = truck art rickshaw, 1500 = neon rickshaw, 3000 = oont gaari 🐪
- Raste: Mohalla → Bazaar (500 m) → Pahari (1200 m)

## 8. Look aur sound
- Rang barangi truck art style, mote outlines
- Apna original art. Kisi game ya brand ka art copy na ho
- Sound: engine, horn, crash, sikke. Apni recording ya free license wale sounds (license check karo)
- Music: Silent Smirk ka apna ek chhota funny loop. Mute button zaroor

## 9. Build steps (AI Studio)

Har box **alag, poora prompt** hai. Ek chalao, test karo, phir agla. Har step ke baad GitHub par save karo taake kharab hone par wapas ja sako. Free limit badalti rehti hai ⚠️ app mein check karo.

### Step 1: Balance
**Nateeja:** rickshaw chalta aur girta hai.

```text
Build a web game called "Rickshaw Overload" using React, TypeScript, Vite and HTML canvas. Landscape, responsive, no backend. Side view: a colorful original auto rickshaw drives automatically along a scrolling road (draw everything with code). It tilts; gravity pulls the tilt further toward the leaning side. Player counters it by holding the left/right half of the screen or A/D/arrow keys. Tilt beyond 45 degrees = crash. Screen shake and warning beyond 30 degrees. First 10 seconds very easy. Show distance, a crash screen and instant restart. Use delta time so speed is identical on all devices.
```

### Step 2: Sawariyan
**Nateeja:** laalach wali choice aa jati hai.

```text
In the existing React + TypeScript canvas game "Rickshaw Overload" (auto-driving rickshaw that the player keeps balanced), add passenger stops every 12-18 seconds. Show a card with two big buttons "Bithao" and "Chhoro" (keys 1 and 2), slow the game while choosing, skip after 4 seconds. Passengers and fares: Student 20 (light), Aunty 40 (heavy), Pehelwan 70 (very heavy), Bakra wala 60 (weight shifts side to side), Dulha 150 (bonus lost if 20 seconds pass). Each passenger is visibly stacked on the rickshaw and makes balancing 8% harder. Score = fares + 1 per 10 m. Keep existing features working.
```

### Step 3: Rukawatein
**Nateeja:** har round alag lagta hai.

```text
In the existing React + TypeScript canvas game "Rickshaw Overload" (balance a rickshaw, pick up passengers for fares), add random obstacles: speed breaker (bounce), pothole (sideways jolt), buffalo (push with moo sound), strong wind (steady force with flying leaves). Every obstacle shows a clear warning 1.5 seconds before. Never overlap two obstacles or an obstacle with a passenger stop. Difficulty rises slowly with distance. Passengers show short funny Roman Urdu speech bubbles on jolts. Keep existing features working.
```

### Step 4: Menu, save, sound
**Nateeja:** poori game jaisi lagti hai.

```text
In the existing React + TypeScript canvas game "Rickshaw Overload" (balance, passengers, obstacles), add: main menu with Play and Sound toggle; a 3-step visual tutorial on first play; pause; crash animation with passengers flying comically; high score in localStorage inside try/catch; unlockable vehicles at best score 500 (truck art), 1500 (neon), 3000 (camel cart); backgrounds Mohalla, Bazaar at 500 m, Mountains at 1200 m; generated engine, horn, coin and crash sounds with Web Audio. Keep existing features working.
```

### Step 5: Polish
**Nateeja:** phone par smooth aur submit ke qareeb.

```text
Polish the existing React + TypeScript web game "Rickshaw Overload" without changing its rules: fix multi-touch, block page scrolling and text selection, keep HUD inside safe areas on small screens, show a rotate-phone hint in portrait, pause when the tab is hidden, remove external links and third-party ads, keep the production build small with relative asset paths, and fix any console errors.
```

## 10. Testing checklist
- [ ] Phone aur laptop dono par chalti hai
- [ ] Chrome aur Edge mein theek
- [ ] Restart 1 second mein
- [ ] Har maut ki wajah samajh aati hai
- [ ] 5 dost khelein: kitne khud dobara khelte hain?
- [ ] Kitne 1 minute se zyada khelte hain?

## 11. CrazyGames par publish
1. developer.crazygames.com par account banao.
2. Payment onboarding poori karo (payout Tipalti se; Pakistan ke options check karo ⚠️).
3. Latest requirements parho.
4. `npm run build`, phir `dist` folder upload karo (`vite.config` mein `base: './'`).
5. Basic Launch: 7-21 din, is mein kamai nahi.
6. Invite mile toh CrazyGames SDK lagao (ads sirf SDK se).
7. Kamai monthly, kam az kam €100 par.

Size: initial download 50 MB se kam (mobile homepage ke liye 20 MB) ⚠️ submit se pehle dobara check karo. Acceptance ya kamai ki guarantee nahi.

## 12. Marketing (free)
- "Its Adiii" se alag TikTok/Shorts par crash clips pehle test karo
- "Pehelwan + bakra = tabahi" jaisi clips
- Pehle 2 hafte 3-4 clips per week

## 13. Wild Idea 🤪
**Viewer Sawari:** har hafte comments se ek naam chuno aur usay game mein sawari bana do. Log apna naam dekhne ke liye comment aur share karenge. Risk: gande ya kisi ko chidane wale naam, is liye khud check karo aur ijazat ke baghair asli photo na lagao.
