## Statuso įdėjimas

openacademy.py faile, sesijos modelio aprašyme:
```python
    status = fields.Selection([
        ('draft', "Draft"),
        ('started', "Started"),
        ('done', "Done"),
        ('cancelled', "Cancelled"),
    ], string="Progress", default='draft', translate=True)
```

openacademy.xml faile, sesijos formos aprašyme:
```xml
            <form string="Session Form">
                <header>
                    <field name="status" widget="statusbar" clickable="True"/>
                </header>
```
## Failų prisegimas

* Statusai
* Automatizacija, pašto siuntimas
* Mygtukai
* Failų prisegimas

# Užduotis
* Tęsti kurti šio kurso programą:
1. Padaryti projekto informacijos PDF failo generavimą.
2. Padaryti sąskaitos  PDF failo generavimą.
3. Padaryti modulio valdymo skydą (dashboard).
4. Susikurti atskirą programą, leidžiančią peržiūrėti ir kurti projektus.

***
[Atsakymas](https://github.com/DonatasNoreika/projektai_pamokomis)