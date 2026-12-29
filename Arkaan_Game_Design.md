# ARKAAN: Jadu ki Subah
### Complete Game Design Document

## Index
1. Game overview
2. Player aur controls
3. World map
4. World generation
5. Biomes
6. Paani: ocean, rivers, jheel
7. Paudhe, phool, phal
8. Janwar, parinde, machliyan, keeray
9. Waqt, sooraj, chand, taare
10. Seasons, weather, aafatein
11. Insaan aur civilization
12. Survival aur stats
13. Resources aur mining
14. Farming, fishing, hunting, cooking
15. Ghar aur building
16. Crafting, gear, hathiyar
17. Noor points
18. Jadu system
19. Magic World Shop
20. Species
21. Diplomacy aur jang
22. Combat
23. Jadui janwar aur taming
24. Bosses aur dungeons
25. Economy aur trade
26. Skills aur levels
27. Story aur script
28. Quests aur events
29. UI, tutorial, settings
30. Art aur sound
31. Technology aur code structure
32. Save system
33. Balance rules
34. Development phases
35. Testing checklist

---

## 1. Game Overview
- **Genre:** 2D top-down sandbox, civilization, survival, magic RPG
- **Platform:** PC aur Android (landscape)
- **Mode:** Single player, offline
- **Khiyal:** Aik zinda duniya jahan jadu nahi hai. Player pehla insaan hai jisay "Noor" milta hai. Woh duniya mein jadu dalta hai, aur duniya badalti jati hai.
- **Core loop:** Dhoondo → jama karo → banao → basti barhao → Noor kamao → jadu add karo → nayi makhlooq aur khatre → aur mazboot bano
- **Asal soch:** Har jadu ka faida bhi hai aur asar bhi. Duniya player ke faislon ko yaad rakhti hai.

### Game modes
| Mode | Detail |
|---|---|
| Kahani | Story, quests, 3 endings |
| Azad | Koi story nahi, sirf sandbox |
| Sukoon | Koi jang ya maut nahi |
| Sakht | Bhook tez, aik hi zindagi |

## 2. Player aur Controls
### Character
Gender, jism, skin, baal, aankhen, kapre, naam. Shuruaati hunar (aik chuno): Shikari, Kisan, Kaarigar, Aalim.

### Do nazar
- **Hero view:** khud chalo, lardo, banao
- **Aasmani view:** zoom out karo, poora map dekho, basti ko hukam do, Noor se jadu dalo

### Controls
| Kaam | PC | Mobile |
|---|---|---|
| Chalna | WASD | Joystick |
| Hamla | Left click | Attack button |
| Istemal/jama | E | Hand button |
| Bachao/dodge | Space | Dodge button |
| Jadu | 1-6 | Spell wheel |
| Bag | I | Bag icon |
| Build | B | Hammer icon |
| Map | M | Mini-map tap |
| Aasmani view | Tab | Aankh icon |
| Pause | Esc | Pause icon |

## 3. World Map
Size: 2048 × 2048 tiles. 1 tile = 32 px. Chunk = 32 × 32 tiles.

```text
                 SHUMAL (North)
   [Frozen Ocean]--[Barf Zameen]--[Dragon Peaks]
         |              |              |
   [Pine Jungle]---[Koh-e-Buland]---[Volcano]
         |              |              |
   [Daldal]-------[Sabz Maidan]----[Sehra]----[Canyon]
         |          (START)            |
   [Ghana Jungle]--[Phoolon ki Wadi]--[Savanna]
         |              |              |
   [Coral Coast]---[Gehra Samundar]--[Jazeeray]
                 JANOOB (South)

   Zameen ke neeche: Ghaarein → Crystal Gehrai → Qadeem Shehar
   Aasman mein: Tairte Jazeeray (jadu ke baad)
```

### Map layers
1. Aasman
2. Zameen
3. Zer-e-zameen (3 darje)
4. Paani ke neeche

Map shuru mein dhund se chhupa hota hai. Ghoomne, unche minar aur parinda saathi se khulta hai.

## 4. World Generation
- Har nayi duniya aik **seed** se banti hai.
- Height noise: samundar, maidan, pahar
- Temperature noise aur nami noise: biome tay karte hain
- Darya unchai se shuru ho kar neeche samundar ya jheel tak behte hain
- Ghaarein alag noise se
- Qaide: start ke paas hamesha meetha paani, lakri, pathar aur khana; khatarnak ilaqe start se door
- Settings: map size (chhota 512, darmiyana 1024, bara 2048), samundar ki miqdar, janwar ki tadaad, mushkil

## 5. Biomes
| Biome | Paudhe | Janwar | Khaas cheez | Khatra |
|---|---|---|---|---|
| Sabz Maidan | Ghaas, aam, gandum | Gaye, hiran, khargosh | Aasan zindagi | Bheriye raat ko |
| Phoolon ki Wadi | Gulab, lavender | Titli, shehad makkhi | Shehad, dawa | Zehreela kaanta |
| Ghana Jungle | Bargad, kela, bel | Sher, bandar, saanp | Nadir jari bootiyan | Zehar, raasta bhoolna |
| Pine Jungle | Deodar, khumbi | Reech, lomri | Mazboot lakri | Sardi |
| Sehra | Cactus, khajoor | Oont, bichhoo | Ret, sona | Pyaas, aandhi |
| Canyon | Jhaari | Uqaab, pahari bakri | Tamba | Girna |
| Savanna | Unchi ghaas, baobab | Haathi, zebra, cheeta | Haathi dant (gire hue) | Jhund |
| Daldal | Sarkanda, kanwal | Magarmach, mendak | Alchemy saman | Dhansna, beemari |
| Koh-e-Buland | Pahari phool | Barfani cheetah | Lohaa, koyla | Today (avalanche) |
| Barf Zameen | Kaai | Penguin, safed reech | Barf crystal | Jamna |
| Volcano | Raakh jhaari | Aag chhipkali | Obsidian | Lava |
| Coral Coast | Naryal, coral | Kekra, kachhua | Moti | Jellyfish |
| Jazeeray | Ananas | Tota, seal | Purane khazane | Toofan |
| Ghaarein | Chamakti khumbi | Chamgadar | Ores, gems | Andhera |

## 6. Paani
- **Darya:** behte hain, kashti ko dhakelte hain, baarish mein seelaab
- **Jheel:** shant, machli, kinaray basti
- **Jharna:** peeche chhupi ghaar
- **Ocean:** saahil, khula samundar, gehrai, trench
- **Kashtiyan:** takhta → naao → badbani jahaz → jadui jahaz
- **Tairna:** stamina khata hai; saans ka meter; baad mein paani ka jadu
- Sardi mein jheel jamti hai aur us par chala ja sakta hai

## 7. Paudhe, Phool, Phal
| Qism | Misaalein |
|---|---|
| Darakht | Aam, bargad, neem, deodar, khajoor, naryal, baobab |
| Phal | Aam, saib, kela, anaar, amrood, angoor, tarbooz, ananas |
| Phool | Gulab, chambeli, sooraj mukhi, kanwal, lavender, raat ki rani |
| Fasal | Gandum, chawal, makai, ganna, kapaas, aalu |
| Sabzi | Tamatar, pyaz, gajar, mirch, kaddu |
| Dawa | Tulsi, pudina, adrak, haldi, aloe vera |
| Khumbi | Khane wali, zehreeli, chamakti |
| Jadui | Noor phool, aag mirch, barf ber, chaand kanwal |

Har paudhe ke marhalay: beej → ankur → bara → phool → phal → sookha. Pani, mitti, roshni aur season asar karte hain. Jungle khud phailta hai; zyada katne se zameen banjar hoti hai.

## 8. Janwar, Parinde, Machliyan, Keeray
| Group | Misaalein |
|---|---|
| Paltoo | Gaye, bakri, bhed, murghi, ghora, gadha, kutta, billi, oont |
| Jangli shaant | Hiran, khargosh, gilehri, zebra, zarafa, haathi |
| Shikari | Sher, cheeta, bheriya, reech, magarmach, saanp |
| Parinde | Chirya, kawwa, tota, kabootar, mor, uqaab, ullu, baaz, batakh, hans |
| Meethay paani | Rohu, catfish, trout, mahseer |
| Samundar | Tuna, shark, whale, dolphin, octopus, jellyfish, kekra |
| Keeray | Titli, shehad makkhi, jugnu, cheenti, tiddi |

### Janwar AI
- Bhook, pyaas, neend, khauf, nasal
- Jhund aur leader
- Parinde sardi mein hijrat karte hain
- Shikari aur shikar ka tawazun; zyada shikar se nasal khatam ho sakti hai
- Raat wale janwar alag

## 9. Waqt, Sooraj, Chand, Taare
- 1 game din = 24 asli minute (din 16, raat 8; season ke sath badalta hai)
- Marhalay: fajar, subah, dopahar, shaam, raat, aadhi raat
- Sooraj ke sath saaye lambe chhote hote hain
- 1 season = 14 din; 1 saal = 56 din
- **Chand:** naya, hilal, aadha, poora. Poore chand par bheriye aur jadu taqatwar; naye chand par andhera aur saaye wali makhlooq
- Taaray raaste batate hain; shahab-e-saqib se nadir dhaat girti hai
- Grehan: saal mein aik baar, khaas boss

## 10. Seasons, Weather, Aafatein
| Season | Asar |
|---|---|
| Bahaar | Phool, janwaron ke bachay, tez ugna |
| Garmi | Zyada pyaas, phal, aag ka khatra |
| Khizaan | Fasal katai, patte girna, mela |
| Sardi | Barf, kam khana, garam kapray zaroori |

**Weather:** saaf, baadal, halki baarish, toofani baarish, bijli, dhund, barf, ole, lu, ret ki aandhi, qaus-e-quzah.

**Aafatein:** seelaab, jungle ki aag, zalzala, aatish fishan, qehat, wabaa. Har aafat se pehle nishaniyan (parinde bhaagna, paani ka rang badalna).

**Jadui mausam (jadu ke baad):** Noor ki baarish, baingani aandhi, tairti barf.

## 11. Insaan aur Civilization
### Shuruaat
Player aur 6 insaan aik darya ke kinaray jaagte hain. Kisi ko yaad nahi ke woh kahan se aaye.

### Daur
| Daur | Shart | Khulta hai |
|---|---|---|
| Pathar | Shuruaat | Aag, jhonpri, neeza |
| Kisani | 10 log, khet | Fasal, paltoo janwar |
| Tamba/Lohaa | Bhatti | Auzar, dewar |
| Qasba | 40 log, bazaar | Trade, school, sikke |
| Saltanat | 100 log, qila | Fauj, qanoon, safeer |
| Jadui Daur | World Magic 50% | Jadu academy, tairte shehar |

### Log (NPC)
- Har aik ka naam, umar, hunar, mizaj, ghar, khandan
- Zarooriyat: khana, paani, neend, hifazat, khushi
- Kaam: kisan, miner, shikari, machera, mimaar, lohar, hakeem, ustad, sipahi, tajir, jadugar
- Shaadi, bachay, budhapa, maut; agli nasal hunar virasat mein leti hai
- Khush hon toh naye log aate hain; naakhush hon toh chhor jate hain ya baghawat
- Player kaam ki tarjeeh tay karta hai, log khud kaam karte hain

## 12. Survival aur Stats
| Stat | Kaam |
|---|---|
| Health | 0 par behosh |
| Stamina | Daurna, hamla, tairna |
| Mana | Jadu |
| Bhook / Pyaas | Kam hon toh kamzori |
| Garmi/Sardi | Kapray aur aag se control |

Maut par (aam mode) ghar mein jaagte ho; saman ka aik hissa qabar par rehta hai.

## 13. Resources aur Mining
- **Basic:** lakri, pathar, mitti, ret, resha, chamra
- **Ores:** koyla, tamba, teen, lohaa, chandi, sona
- **Gems:** yaqoot, zamurrad, neelam, heera, moti
- **Jadui:** Noor crystal, mithril, dragon pathar, chand dhaat

| Gehrai | Milta hai | Khatra |
|---|---|---|
| Darja 1 | Koyla, tamba | Chamgadar |
| Darja 2 | Lohaa, chandi, sona | Ghaar makray, paani bharna |
| Darja 3 | Gems, Noor crystal | Pathar golem, lava |

Mining: kudaal ka darja, mashaal, sahara lagana (warna chhat girti hai), lift aur patri. Surface resources waqt ke sath dobara aate hain; gehri ores nayi ghaaron mein milti hain.

## 14. Farming, Fishing, Hunting, Cooking
- **Farming:** hal → beej → paani → khaad → katai. Fasal badalte raho warna mitti kamzor. Keeray aur parinday se bachao.
- **Ranching:** baara, chaara, doodh, anday, oon, nasal kashi
- **Fishing:** kaanta, jaal, neeza. Waqt, season aur chara se machli badalti hai
- **Hunting:** qadmon ke nishan, hawa ka rukh, chhup kar chalna, phanday
- **Cooking:** chulha → tandoor → bawarchi khana. Misaalein: roti, biryani, machli tikka, phal chaat, dawa wali yakhni. Har khana aik buff deta hai
- **Kharab hona:** namak, sukhana, barf-ghar se bachao

## 15. Ghar aur Building
- Grid par building: farsh, deewar, darwaza, khirki, chhat, seerhi
- Material: ghaas → lakri → eent → pathar → marmar → Noor crystal
- Kamre: sone ka, bawarchi, godaam, workshop, library
- Sajawat: qaleen, chiragh, tasveer, bagh
- Basti: kuan, nehar, pul, sarak, khet, bazaar, hakeem khana, school, barracks, dewar, minar, bandargah, jadu academy
- Aaraam score: achha ghar = behtar neend aur buff
- Aag, seelaab aur hamlay se nuqsan; marammat zaroori

## 16. Crafting, Gear, Hathiyar
**Stations:** workbench, bhatti, sandaan, karkhana, alchemy table, jadui mez.

| Tier | Material | Gear |
|---|---|---|
| 1 | Lakri/pathar | Neeza, gulel |
| 2 | Tamba | Talwar, kamaan |
| 3 | Lohaa | Zirah, dhaal |
| 4 | Mithril | Halki mazboot zirah |
| 5 | Dragon/chand dhaat | Legendary |

- Slots: sar, seena, haath, paon, 2 anguthiyan, taweez
- Upgrade +1 se +10, nakami par sirf material jata hai, gear nahi tootta
- Enchant: aag, barf, bijli, shifa
- Quality: aam, achha, nayab, afsanvi
- Auzar: kulhari, kudaal, hal, darati, kaanta, hathora

## 17. Noor Points
**Kamane ke tareeqe**
| Kaam | Noor |
|---|---|
| Nayi jagah dhoondna | 20 |
| Nayi nasal dekhna | 10 |
| Naya daur | 500 |
| Boss harana | 300 |
| Quest | 25-200 |
| Khush basti (har din) | 1 har khush insaan par |
| Zakhmi janwar ya jungle bachana | 15 |

- Noor sirf khel kar milta hai, asli paise se nahi
- Aik hi kaam baar baar karne par inaam kam hota hai

## 18. Jadu System
### Anasir
| Jadu | Misaal spells |
|---|---|
| Aag | Shola, aag ki deewar, shahab |
| Paani | Lehar, shifa, baarish bulana |
| Zameen | Pathar dhaal, pul banana, zalzala |
| Hawa | Chhalang, urna, toofan |
| Bijli | Kaund, zanjeer bijli |
| Barf | Jamana, barf qila |
| Zindagi | Fasal ugana, zakham bharna |
| Saaya | Ghayab hona, saaya sipahi |
| Waqt | Sust karna, paudha waqt se aage |

- Mana kharch, cooldown, spell level 1-5
- Combos: paani + bijli = current; aag + hawa = aag ka bagola; paani + barf = pul
- Ustad, kitabein aur qadeem pathron se seekhna

### Tawazun (Balance Meter)
World Magic % barhta hai. Saaya jadu aur jungle ki tabahi **Fasad** barhati hai; shifa aur hifazat usay ghatati hai. Fasad zyada ho toh zameen kaali, janwar pagal aur Fasad fauj aati hai.

## 19. Magic World Shop
| Cheez | Noor | Faida | Asar |
|---|---|---|---|
| Pehli chingari (mana) | Muft | Jadu shuru | Kahani shuru |
| Noor phool | 100 | Mana dawa | Jadui keeray |
| Jadui darya | 400 | Shifa paani | Paani roohein |
| Zinda jungle | 600 | Nayab lakri | Darakht muhafiz |
| Crystal ghaarein | 700 | Noor ore | Golem |
| Elf | 800 | Teer, shifa ilm | Jungle ke qanoon |
| Dwarf | 800 | Lohari | Gehri khudai |
| Jal-pari | 900 | Samundar trade | Saahil ke haq |
| Orc | 900 | Mazboot saathi ya dushman | Chhapay |
| Pari | 500 | Fasal barkat | Shararat |
| Griffin | 1200 | Urti sawari | Paltoo janwaron par hamla |
| Phoenix | 2000 | Aik baar dobara zindagi | Garmi barhti hai |
| Dragon | 3000 | Sab se taqatwar | Basti khatre mein |
| Tairte jazeeray | 2500 | Aasmani ilaqa | Aasmani dushman |
| Jadui season | 1500 | Nayi fasal aur janwar | Ajeeb mausam |
| Do chand | 4000 | Jadu double | Raat ke monster double |

Har khareed se pehle game asar dikhata hai. Species dalna wapas nahi hota.

## 20. Species
| Species | Ghar | Mizaj | Hunar |
|---|---|---|---|
| Insaan | Har jagah | Lachakdaar | Jaldi seekhna |
| Elf | Jungle | Muhtaat | Kamaan, zindagi jadu |
| Dwarf | Pahar | Seedhe | Mining, lohari |
| Orc | Canyon | Izzat pasand | Jang |
| Jal-pari | Samundar | Tajir | Paani jadu |
| Pari | Phool wadi | Sharirati | Barkat |
| Barfani log | Barf | Khamosh | Barf jadu |
| Ret log | Sehra | Musafir | Raaste, tijarat |
| Saaya log | Gehrai | Zakhmi maazi | Saaya jadu |

Har species ki apni basti, leader, zaban ke lafz, khana, qanoon aur yaadein. Koi species paidaishi buri nahi.

## 21. Diplomacy aur Jang
- Rishta meter: dushman, shak, aam, dost, ittehadi
- Tohfa, trade, madad, waada, shaadi, muahida
- Jang ki wajah: zameen, paani, waada tootna, shikar
- Species aapas mein bhi larti aur sulah karti hain, player ke baghair bhi
- Player saath de, sulah karaye ya door rahe
- Fauj: pedal, teerandaz, sawar, jadugar, pale hue janwar
- Jang mein hauslaa, rasad, maidan aur mausam ka asar
- Haar par qabza nahi mitta; dobara banane ka mauqa

## 22. Combat
- Real-time: halka hamla, bhaari hamla, dodge, block, parry
- Hathiyar: talwar, neeza, kulhari, kamaan, gulel, asa
- Status: jalna, jamna, zehar, behoshi
- Kamzori: aag > barf > zameen > bijli > paani > aag
- Dushman AI: jhund gherta hai, zakhmi bhaagta hai, leader bachata hai
- Khoon-kharaba cartoon jaisa, halka

## 23. Jadui Janwar aur Taming
| Janwar | Taqat | Taming |
|---|---|---|
| Noor hiran | Raasta roshan | Phool khilana |
| Aag bheriya | Jalta hamla | Lardo, phir khana do |
| Barf reech | Dhaal | Sardi mein madad |
| Bijli baaz | Scout | Anday se palo |
| Pathar golem | Mining | Noor core |
| Unicorn | Shifa | Saaf dil (kam Fasad) |
| Griffin | Sawari | Ghonsla bachao |
| Leviathan | Samundar | Story quest |
| Dragon | Sab kuch | Anda, 28 din parwarish |

Pet: bharosa, level, 3 skills, hukam (peeche, ruko, hamla, hifazat). Behosh hota hai, marta nahi.

## 24. Bosses aur Dungeons
| Boss | Jagah | Harane ka tareeqa |
|---|---|---|
| Jungle ka Bargad Dev | Jungle | Jarein kaatne ke bajaye dil shifa karo |
| Ret ka Ajgar | Sehra | Paani se sakht karo |
| Barf Malika | Barf | Aag ke minar jalao |
| Lava Raja | Volcano | Darya ka rukh mor do |
| Gehrai ka Leviathan | Ocean | Jahaz aur bijli neeze |
| Saaya Badshah | Qadeem Shehar | Aakhri jang |

Dungeons: qadeem mandir, dooba shehar, crystal bhool bhulaiya, dragon ka ghar, aasmani qila. Har aik mein paheli, jaal, khazana aur aik yaad-pathar.

## 25. Economy aur Trade
- Shuru mein adla badli, phir sikke (tamba, chandi, sona)
- Qeemat maang aur supply se badalti hai
- Karwan, bandargah, hafta bazaar
- Tax basti ke kharch mein; zyada tax = naakhushi

## 26. Skills aur Levels
Level 1-100. Skill trees: Jang, Shikar, Kisani, Mining, Kaarigari, Jadu, Qiyadat, Khoj. Kaam karne se us skill ka XP milta hai. Har 5 level par aik perk. Skill reset aik qadeem mazar par.

## 27. Story aur Script
### Pas-manzar
Hazaron saal pehle duniya jadu se bhari thi. Logon ne jadu be-had istemal kiya aur Fasad paida hua. Aakhri jadugarni **Noor Bibi** ne sara jadu aik beej mein band kar diya aur sab ki yaadein le gayi.

### Kirdar
- **Player:** beej ka rakhwala
- **Zoya:** pehli saathi, hoshiyar aur beybaak
- **Baba Rahim:** boorha jise adhoori yaadein hain
- **Kabir:** shikari, baad mein taqat ka shauqeen
- **Noor Bibi:** khwabon mein aawaz
- **Saaya Badshah:** Fasad ka chehra

### Opening
*Kaali screen. Paani ki aawaz.*

**Noor Bibi:** "Utho. Duniya bohat der se so rahi hai."

*Player darya kinaray aankh kholta hai.*

**Zoya:** "Zinda ho! Shukar hai. Tumhein apna naam yaad hai?"

**Baba Rahim:** "Naam baad mein. Sooraj doob raha hai, aag chahiye."

### Act 1: Pehli Aag
Aag, jhonpri, pehli raat ke bheriye.
**Kabir:** "Dar kar chhupna hai ya shikari banna hai?"

### Act 2: Beej
Ghaar mein chamakta beej milta hai.
**Noor Bibi:** "Isay jagaoge toh zakham bharenge. Zakham lagenge bhi."
**Choice:** abhi jagao (tez jadu, zyada Fasad) ya pehle seekho (sust, mehfooz).

### Act 3: Naye Padosi
Pehli species aati hai aur zameen par jhagra hota hai.
**Elf Sardar:** "Jis darakht ko tum lakri kehte ho, woh meri dadi ne lagaya tha."
**Choice:** maafi aur muahida, muawza, ya qabza.

### Act 4: Tooti Dosti
Kabir Saaya jadu chura leta hai.
**Kabir:** "Tum har kisi ko bachate rahe. Meri bari par kahan thay?"
**Zoya:** "Woh ab bhi hum mein se aik hai. Faisla soch kar karna."

### Act 5: Fasad
Saaya Badshah jaagta hai. Species ittehad ke mutabiq saath deti hain.
**Saaya Badshah:** "Main tumhare jadu ka bacha hua hissa hoon. Mujhe maaroge toh khud ko bhi."

### Endings
| Ending | Shart | Nateeja |
|---|---|---|
| Sulah | 4+ ittehadi, Fasad kam | Jadu aur duniya tawazun mein, Kabir wapas |
| Taaj | Saari quwwat khud lo | Aap badshah, duniya dari hui |
| Khamoshi | Beej dobara band karo | Jadu khatam, yaadein wapas, azad insaan |

**Aakhri line (Sulah):** **Noor Bibi:** "Maine duniya ko sulaya tha. Tum ne usay jeena sikhaya."

Ending ke baad duniya chalti rehti hai.

## 28. Quests aur Events
- Main story, species quests, NPC ki zaati quests, khoj, bachao
- Mele: bahaar mela, fasal mela, chiragh raat
- Random: karwan, gumshuda bacha, gira sitara, zakhmi dragon
- **Duniya ki Kitab:** har ahem waqia khud likha jata hai ("Saal 3: Elf se pehli sulah")

## 29. UI, Tutorial, Settings
- **HUD:** health, stamina, mana, bhook, waqt, season, mini-map, Noor, hotbar
- **Screens:** main menu, naya world, load, bag, crafting, build, skills, jadu, shop, species, map, kitab, settings
- **Tutorial:** kahani ke andar; chalna, jama, aag, khana, ghar, hamla. Skip ho sakta hai
- **Settings:** zaban (Roman Urdu, English), text size, button jagah, graphics, shake off, rang-andhapan mode, awaaz, mushkil, autosave

## 30. Art aur Sound
- Pixel art, 32 px tiles, 4-rukh animation
- Rang season ke sath badalte hain
- Dynamic roshni: sooraj, chand, mashaal, jadu
- Paani lehrata, ghaas hilti, parinday urte
- Har biome ka apna music; din/raat aur jang ke alag layers
- Awaazein: baarish, darya, janwar, qadam (zameen ke mutabiq)

## 31. Technology aur Code Structure
- **Engine:** Godot 4 (free)
- **Language:** GDScript; bhaari world calculation zarurat par C++ extension
- **Data:** items, creatures, spells JSON ya Godot Resources mein, code mein hard-code nahi

```text
arkaan/
  core/        (game state, time, save, events)
  world/       (generation, chunks, biomes, water, weather)
  entities/    (player, npc, animals, ai)
  systems/     (combat, magic, farming, mining, building, craft, economy, diplomacy)
  data/        (items, creatures, spells, species, quests)
  ui/
  assets/      (art, audio)
```

### Performance
- Sirf qareeb ke chunks load
- Door ke janwar aur basti sadah hisaab se chalein
- Object pooling
- Target: mid-range Android par 60 FPS, kam az kam 30

## 32. Save System
- Offline, 5 slots
- Seed + sirf badle hue tiles save
- Autosave: har subah aur sone par
- Backup copy aur version number
- Save export/import

## 33. Balance Rules
- Pehla ghar 15 minute mein ban jaye
- Pehla jadu 1 ghante ke andar
- Har daur taqreeban 3-5 ghante
- Har mazboot jadu ki qeemat ya asar
- Koi aik hathiyar ya jadu sab par bhaari na ho
- Aafat tabahi de lekin game khatam na kare
- Player door ho toh basti bhooki na mare (godaam se khaye)

## 34. Development Phases
| Phase | Kaam | Mukammal kab |
|---|---|---|
| 1 | Chalna, chhota map, 3 biome | Ghoomna mazedar lagay |
| 2 | Din raat, jama karna, bag, crafting | Aik raat guzar sako |
| 3 | Ghar, farming, 5 janwar | Basti shuru ho |
| 4 | Combat, mining, gear | Ghaar se wapas aa sako |
| 5 | NPC aur civilization | Log khud kaam karein |
| 6 | Noor, jadu, shop | Duniya badalti dikhe |
| 7 | 2 species, diplomacy, jang | Faisle ka asar dikhe |
| 8 | Seasons, weather, baqi biomes, ocean | Saal poora chale |
| 9 | Story, bosses, endings | Shuru se aakhir tak khel sako |
| 10 | Baqi species, polish, mobile | Release ke qabil |

Har phase ka game chalne wala hona chahiye. Agla phase tabhi jab pichla theek ho.

## 35. Testing Checklist
- [ ] 20 alag seeds par start mehfooz aur paani qareeb
- [ ] Darya kabhi upar ki taraf na behe
- [ ] NPC raaste mein na phansein
- [ ] Save/load ke baad duniya wahi ho
- [ ] 1 ghante baad memory aur FPS theek
- [ ] Noor baar baar farm na ho sake
- [ ] Har quest poori ho sake
- [ ] Har ending tak pohncha ja sake
- [ ] Chhoti phone screen par sab buttons nazar aayein
