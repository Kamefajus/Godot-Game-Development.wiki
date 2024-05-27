# Sveiki atvykę į mūsų sukurto žaidimo "Galaxy getaway" wiki!

***


 ![Saules_dievas](https://github.com/Kamefajus/Godot-Game-Development/assets/161035752/ec1eeb96-545c-47d0-91ed-cf74571db54a)


## Komandos Saulės dievai nariai: 
***
* Eidvilas Markevičius — pagrindinis programuotojas
* Airidas Stoškus — Garso dizaineris, programuotojas
* Markas Samuolis — Lygių dizaineris, programuotojas
* Vilius Diglys — Grafikos dizaineris, programuotojas


## Projekto aprašymas


***

Galaxy getaway - tai 2D žaidimas, skirtas vienam žaidėjui. Žaidimo tikslas yra pereiti visus lygius, siekiant surinkti kuo daugiau pinigų ir pasiekti lygio galą. Pinigai naudojami patobulinti savo žaidėjo modelį, taip palengvinant kovą iki lygio pabaigos. Žaidimas yra skirtas Windows operacinėms sistemoms.



## Techninis aprašymas


***

Žaidimui realizuoti buvo naudotas atvirojo kodo žaidimų kūrimo variklis „Godot“. Projekto užduočių valdymui naudota „Jira“ aplinka,o bedravimui  tarp komandos narių „Discord“ platforma.


Pagrindinis projekto techninis reikalavimas - sukurti pilnai veikiantį 2D žaidimą, kuriame žaidėjas galėtų pasiektį visų lygių pabaigą, tobulindamas savo automobilį. Pagrindinės įgyvendintos užduotys:


* Suprogramuota žaidėjo šaudymo sistema
* Suprogramuotas priešų elgėsys
* Sukurtas pagrindinis veikėjas ir priešų dizainai
* Sukurti lygių dizainai
* Padaryta sistema, kad išsaugotų ir rodytų surinktus pinigus
* Sukurta automobilio kuro sistema
* t.t..


Pilnas ir išsamus techninių užduočių sąrašas(backlog) [čia](https://github.com/Kamefajus/Godot-Game-Development/wiki/Backlog).
## Architektūra


***

Paleidus žaidimą, yra sukuriami du objektai: žaidėjas ir pasaulis. Kadangi įvairūs objektai yra sukuriami ir ištrinami programos vykdymo eigoje, globalių kintamųjų klasė yra žaidimo informacijos saugykla, kurią galima pasiekti iš bet kurio objekto. Globalių kintamųjų klasėje saugoma informacija apie žaidėjo surinktus pinigus, kuro sanaudas ir žaidėjo amuniciją bei gyvybės taškus. Šioje klasėje taip pat yra metodai, skirti žaidėjo taškų saugojimui į diską ir užkrovimui iš disko. Pagrindinio meniu klasė atvaizduoja mygtukus, skirtus uždaryti programą arba pradėti žaidimą. Paspaudus mygtuką pradėti žaidimą, yra inicializuojama lygio pasirinkimo klasė, kuri atvaizduoja pasirinkimo meniu. Jame paspaudus ant atitinkamo lygio mygtuko, globalių kintamųjų klasėje yra išsaugoma, kuri lygį reikia užkrauti. Taip pat yra vykdoma žaidėjo savybių gerinimo klasė. Ši klasė atvaizduoja meniu, kuriame rodoma, kokias savybes galima gerinti, kas ir kiek procentų yra pagerinta. Pasirinkus atitinkamą pagerinimo mygtuką, globalių kintamųjų klasėje pasirinkimas išsaugomas. Paspaudus mygtuką pradėti lygį, yra vykdoma atitinkamo lygio klasė. Lygyje yra žaidėjo, priešų ir kiti objektai. Žaidėjo klasėje yra aprašyta logika, atsakinga už judėjimą, žaidėjo savybes, gyvybės taškų praradimo logiką. Šaudymo logika aprašyta ginklo klasėje. Priešo klasėje aprašyta žaidėjo sekimo logika. Žaidėjui pasiekus lygio galą yra kviečiamas globalių kintamųjų klasės metodas, skirtas išsaugoti žaidėjo taškus. Taip pat inicializuojama „lygio pabaigos“ klasė, po to atrakinimas naujas lygis.


## Testavimas

***
![Testavimas](https://github.com/Kamefajus/Godot-Game-Development/assets/161035752/d2d5f362-0f43-4f33-999e-a6d935222a9d)


## Vartotojo dokumentacija


Atsidarius žaidimą, matomas pagrindinis meniu.


![image](https://github.com/Kamefajus/Godot-Game-Development/assets/161035752/9d1ad8e3-ffd3-4f04-bfa1-c4b722c5cb2b)


Matome 6 mygtukus:

* Play - paspaudus atsidaro lygių pasirinkimo meniu.
* Upgrades - paspaudus atsidaro meniu kuriame galime patobulinti automobilį.
* Settings - paspaudus atsidaro nustatymų meniu kuriame galime koreguoti žaidimą pagal savo poreikį.
* Story - paspaudus atsidaro langas, kuriame galime sužinoti žaidimo istoriją.
* Exit - paspaudus žaidimas išjungiamas.
* Music - paspaudus muzika išjungiama/grojama.

### Paspaudus Play matomas toks vaizdas:

![image](https://github.com/Kamefajus/Godot-Game-Development/assets/161035752/61de373d-8189-42b0-8610-dea70010bc52)


Šiame lange galime pasirinkti lygį arba grįžti atgal į pagrindinį meniu.


### Pasirinkus eiti į lygį, atidaroma žaidimo scena:

 
![image](https://github.com/Kamefajus/Godot-Game-Development/assets/161035752/3f127806-6a47-470e-b7b3-e63489f96108)

### Visuose lygiuose galima:

Paspaudus Esc klavišą sustabdyti žaidimą

### Žaidėjo veikėjas:

juda naudojant A ir D klavišus,
gali naudoti Nitro su Shift klavišu.
gali šaudyti iš ginklo su Space klavišu



## Pagrindinės žaidimo taisyklės


***

* Automobilis lygyje gali judėti pirmyn ir atgal

* Automobilis turi nustytą gyvybių skaičių (HP), jei išnaudojamos visas gyvybės veikėjas numiršta ir lygis pradedamas iš naujo

* Priešai puola veikėją ir suteikia žalą

* Automobilio kuro lygiui pasiekus 0% žaidimas pasibaigia ir lygį reikia kartoti iš naujo

* Perėjus lygį rodomas Level Completed! langas, kuriame rodoma lentelė, kurioje galime pasirinkti keliauti į kitą lygį ar į pagrindinį meniu. Taip pat galime restartuoti tą patį lygį ar išjungti žaidimą

![image](https://github.com/Kamefajus/Godot-Game-Development/assets/161035752/6da005ff-9e6c-40bc-8663-7ad5200a2269)

