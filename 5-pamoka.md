# Temos iš oficialios dokumentacijos:
[Skaičiuojami laukai ir default reikšmės](https://www.odoo.com/documentation/13.0/howtos/backend.html#computed-fields-and-default-values)

[Papildomi rodiniai (views)](https://www.odoo.com/documentation/13.0/howtos/backend.html#advanced-views)

# Užduotis
* Tęsti kurti šio kurso programą:
### Skaičiuojami laukai ir default reikšmės:
1. Į projekto formą įdėti lauką, kuris nurodytų maksimalų prie projekto dirbančių darbuotojų kiekį. 
2. Taip pat įdėti priskirtų darbuotojų procentą (nuo bendro darbuotojo skaičiaus). Jis turi būti apskaičiuojamas automatiškai (panaudoti compute, depends) ir atvaizduojamas kaip juosta (progressbar, form ir tree viewuose).
3. Padaryti, kad nustačius per mažą maksimalų kiekį arba priskyrus per daug darbuotojų, išmestų langą su klaida.
4. Padaryti, kad neleistų priskirti per daug darbuotojų projektui (constraint).
5. Padaryti, kad projekto vadovo (team leader) neleistų priskirti prie darbuotojų (išmestų klaidą, panaudoti python constraint).

### Papildomi rodiniai (views):
1. Pridėti lauką trukmė (duration), kuris būtų automatiškai paskaičiuojamas ir atnaujinamas pagal projekto pradžios ir pabaigos datas. Padaryti, kad projektai, kurių trukmė mažiau nei 30 dienų, būtų atvaizduojami mėlynai (decoration-info), o tų, kurių daugiau nei 90 - raudonai (decoration-danger).
2. Atvaizduoti projektus kalendoriuje (jam reikės nurodyti pradžios ir pabaigos datą, spalvą parinkti pagal projekto vadovą (leader_id)).
3. Sukurti boolean lauką active (default=True). Sukurti search įrašą, kuriame leisti ieškoti projektus pagal pavadinimą arba aprašymą. Įdėti filtrą, kuris atfiltruotų neaktyvius projektus. Taip pat įdėti du grupavimus: pagal projekto vadovą (leader_id) ir klientą.
4. Sukurti lauką, kuris automatiškai paskaičiuotų projektui priskirtų darbuotojų skaičių. Sukurti grafiką (graph), kuris vizualizuotų, kiek darbuotojų dirba kiekviename projekte.
5. Įdėti generuojamą ataskaitą apie projektus (pivot view).
6. Sukurti norimo dizaino kanban view (pradėti nuo paprasčiausio, po to nuolat didinti stebint pakeitimus). Padaryti, kad jis būtų rodomas iš karto užėjus į projektus (o ne tree view).

***
[Atsakymas](https://github.com/DonatasNoreika/projektai_pamokomis)