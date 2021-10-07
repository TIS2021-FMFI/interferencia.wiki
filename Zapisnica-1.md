# Stretnutie so zadavatelom
Prve stretnutie so zadavatelom sa uskutocni v utorok 5.10.2021 o 13:05 v pavilone fyziky.
Slová zadávateľa:
To, o čo sa jedná môžeme zhrnúť tak, že sa jedná o spracovanie interferečných obrázkov. Momentálne existuje niekoľko softvérov, ktoré ale nemajú  detektor, ktorý by určil intenzitu, pretože by to bolo drahšie, čiže sú údaje vcelku zašumené. 
Obrazec vznikne tak, že po odfotení nejakou lacnou kamerou sa obrazec zobrazí na "papieri"/"tienitku", a zosníma sa. Vidíme, že krúžky sú len na nejakej časti tej snímky, ale inde niesú, teda obrazec vznikne tak, že máme vzorku(kúsky monokryštálov kremíka), na to nanesieme vrstvu, a tá vrstva urobí to, že v nej sú nejaké napätia, a ona je schopná ten kremík ohnúť. Ohne to tak, že polomer krivosti býva pár metrov. Teda to nie je niečo, čo človek uvidí voľným okom. Meria sa to opticky. Teda vzorka sa použije ako jedno zrkadlo a druhé zrkadlo úplne rovinné sa dá niekam do nejakej vzdialenosti, a keď požijeme laser, tak vieme na tienitku zložiť tieto dve vlnenia. Na obrázku je to znázornené tým, že do toho prvého krúžku(minima) sa vošla 1/2 vlnovej dĺžky svetla, na druhom sú 2/2... Spolu nám to vytvára vrstevnice (nie nutne kruhy, no vždy je to ohnutné konvexne/konkávne). Teda potrebujeme dešifráciu, že by sme to vedeli preniesť do tvaru vzorky, na základe toho, čo vieme o tom obrázku. My vzdialenosti od stredu vieme určiť na nanometre presne, teda vzdialenosť laseru je od stredu po jeden bod jeden-krát vlnovej dĺžky, po ďalší bod dva-krát vlnovej dĺžky, tri-krát atď. Z čoho nám vznikne akokeby vrstevnica - interferenčné maximá, ktoré zodpovedajú tomu, ako je to ohnuté. Ak to ohnem viac, tak tie vrstevnice/krúžky sa nakopia.

Teda vo softvéri by sa mohlo dať povedať, že budú tam dve tlačidlá, kde jedno bude slúžiť na to, aby si používateľ vedel označiť  1cm na obrázku, a druhé bude slúžiť na vymedzenie úsečky ľubovoľnej dĺžky, aby používateľ mohol označiť interval, ktorý bude spracovaný programom, tak aby bol graf čo najhladší. Z grafu uvidíme maximá a minimá, a teda na základe toho neskôr program vie určiť polomer, ktorý je nutným výsledkom pre používateľa.  

Softvér vo výsledku by mal obsahovať okno s obrázkom, dvomi klikami si zamierim krivku, vyhodilo by to nové okno, a rovno by sa tomu priradilo r, ktoré by sa menilo. V najlepšom prípade by sa dalo ukázať, kde je maximálne a minimálne r (ktorým smerom). Alebo teda r sa mení v intervale (r_min, r_max). Snímok sa spracuje do nejakého adresára, a teda uloží aj s tým zisteným r.

Program by mal vedieť:
1. spracovanie obrázku JPEG., GIF. do dát. formátu
2. vyhladiť obrázok, vedieť určiť vzdialenosť maxím v definovaných smeroch. Ak vieme vzdialenosť, a  vieme že je to guľový vrchlík, tak sa dá nájsť také r, kde by tie odchýlky boli minimálne (porovnať všetky minimá, spriemerovať/ ku ktorému sa približuje najviac)



