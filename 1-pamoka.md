### Įžanga

### Diegimas
[https://www.odoo.com/documentation/13.0/setup/install.html#id4](https://www.odoo.com/documentation/13.0/setup/install.html#id4)

2 diegimo būdai:
* Instaliacinis failas (Packaged installer)
* Šaltinio (GIT) diegimas ir paleidimas PyCharm programoje (Source install)

### PyCharm nustatymas

odoo.conf failo pavyzdys:
```
[options]
; This is the password that allows database operations:
; admin_passwd = admin
db_host = False
db_port = 5433
db_user = odoo
db_password = odoo
addons_path = C:\Users\Donoras\PycharmProjects\odoo13\addons,C:\Users\Donoras\PycharmProjects\odoo13_addons
```
### Pirmojo modulio sukūrimas
[https://www.odoo.com/documentation/13.0/howtos/backend.html#build-an-odoo-module](https://www.odoo.com/documentation/13.0/howtos/backend.html#build-an-odoo-module)

### Programa, kurią kursime šio kurso metu:
[https://github.com/DonatasNoreika/projektai/wiki/Kurso-programa:-projekt%C5%B3-valdymas](https://github.com/DonatasNoreika/projektai/wiki/Kurso-programa:-projekt%C5%B3-valdymas)

# Užduotis
* Įsidiegti Odoo (geriau - antras būdas, source install)
* Susikonfiguruoti Odoo paleidimą PyCharm programoje
* Nusipiešti šio kurso programos duomenų bazės struktūrą (su SQL Power Architect).
* Pradėti kurti šio kurso programą:
1. Sukurti modelio katalogą, aprašyti manifest failą.
2. Jame sukurti paketą models ir jame sukurti failą su projekto klase.
3. Jame sukurti paketą views ir jame sukurti failą su projekto meniu ir action.
3. Jei reikia, sukurti teisių failą, kad vartotojui būtų matomi meniu.