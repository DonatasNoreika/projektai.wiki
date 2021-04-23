### Įžanga

### Diegimas
[https://www.odoo.com/documentation/14.0/setup/install.html#id4](https://www.odoo.com/documentation/14.0/setup/install.html#id4)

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

# Užduotis
* Įsidiegti Odoo (geriau - antras būdas, source install)
* Susikonfiguruoti Odoo paleidimą PyCharm programoje