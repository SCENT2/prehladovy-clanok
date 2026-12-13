# Ako sme porovnali obe verzie príšery

V [krátkom článku](clanok.pdf) a na [slajdoch](prez.pdf) porovnávame dve pravidlá hľadania. V oboch prípadoch hrajú proti sebe tí istí dvaja boti. Zmenili sme iba to, kam príšera zamieri, keď zlodeja nevidí.

[Tabuľka](porovnanie.csv) vznikla pri opakovaní pokusu z tabuľky 2 vo [finálnom článku](../finalna-verzia/clanok.pdf). Použili sme model `hunter-g58` a 400 počiatočných hodnôt generátora (`seed` od 22000001 do 22000400). Jeden riadok obsahuje dve hry na rovnakej mape. Stĺpce začínajúce na `bez_odhadu_` patria príšere, ktorá ide na posledné známe miesto. Predpona `s_odhadom_` označuje hru so sieťou *nose*.

| Stĺpec | Čo počítame |
| --- | --- |
| `chytenie` | 1, ak príšera chytila zlodeja, inak 0 |
| `straty` | Koľkokrát počas naháňačky stratila zlodeja z dohľadu |
| `do_20s` | V koľkých z týchto prípadov ho opäť uvidela do 20 sekúnd |
| `max_s` | Ako dlho trvalo najdlhšie úspešné hľadanie v rámci 20 sekúnd. Ak príšera zlodeja v tomto čase ani raz nenašla, bunka je prázdna. |

V prvom riadku príšera bez odhadu zlodeja nechytila. S odhadom ho päťkrát stratila z dohľadu, päťkrát ho znovu našla a napokon ho chytila. Najdlhšie ho hľadala 4,4 sekundy.

**Chytenia** počítame za celé hry. Súčet stĺpca `chytenie` je 125 bez odhadu a 261 s odhadom. Obe verzie uspeli v 117 dvojiciach. Iba jedna uspela v ďalších 152 dvojiciach, z toho 144-krát verzia s odhadom a 8-krát verzia bez neho.

**Opätovné nájdenie** počítame za každú stratu z dohľadu. Preto delíme súčet `do_20s` súčtom `straty`. Bez odhadu je to 270 zo 411 (65,69 %), s odhadom 614 zo 657 (93,46 %). V tabuľke 2 je pri druhom výsledku 94 %. Simulátor uložil podiel zaokrúhlený na 0,935 a v článku sme ho ešte raz zaokrúhlili na celé percentá.
