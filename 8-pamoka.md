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

## Nuotraukos prisegimas ir atvaizdavimas
openacademy.py faile, kurso modelio aprašyme:
```python
image = fields.Binary("Image", attachment=True)
```
openacademy.xml faile, kurso formos aprašyme:
```xml
                <sheet>
                    <field name="image" widget="image"/>
                    <group string="General">
```

## Failų prisegimas

openacademy.py faile, sesijos modelio aprašyme:
```python
document_ids = fields.One2many('openacademy.document', 'project_id', string='Documents')
```
openacademy.py faile, failo gale:
```python
class SessionDocument(models.Model):
    _name = 'openacademy.document'

    name = fields.Char(string='Filename')
    file = fields.Binary(string=_('File'))
    comment = fields.Text(string=_('Notes'))

    project_id = fields.Many2one('openacademy.session')
```
openacademy.xml faile, sesijos formos aprašyme:
```xml
                    <field name="attendee_ids"/>
                    <notebook>
                        <page string="Documents">
                            <group>
                                <field name="document_ids" widget="one2many">
                                    <tree quick_create="true" editable="bottom">
                                        <field name="name" invisible="1"/>
                                        <field name="file" filename="name"/>
                                        <field name="comment"/>
                                    </tree>
                                </field>
                            </group>
                        </page>
                    </notebook>
```

views/ir.model.access.csv faile:
```csv
id,name,model_id/id,group_id/id,perm_read,perm_write,perm_create,perm_unlink
course_manager,course manager,model_openacademy_course,group_manager,1,1,1,1
session_manager,session manager,model_openacademy_session,group_manager,1,1,1,1
course_read_all,course all,model_openacademy_course,,1,0,0,0
session_read_all,session all,model_openacademy_session,,1,0,0,0
document_manager,session manager,model_openacademy_document,,1,1,1,1
```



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