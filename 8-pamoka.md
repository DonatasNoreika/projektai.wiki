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
                    <field name="status" widget="statusbar" options="{'clickable': '1'}"/>
                </header>
```

## Nuotraukos prisegimas ir atvaizdavimas
openacademy.py faile, kurso modelio aprašyme:
```python
image = fields.Image("Image", attachment=True)
```
openacademy.xml faile, kurso formos aprašyme:
```xml
                <sheet>
                    <field name="image" widget="image"/>
                    <group string="General">
```

Nuotraukos prisegimas reporte:
```xml
                      <t t-if="doc.image">
                        <span t-field="doc.image" t-options='{"widget": "image"}'/>
                      </t>
```

## Failų prisegimas

openacademy.py faile, kurso modelio aprašyme:
```python
document_ids = fields.One2many('openacademy.document', 'course_id', string='Documents')
```
openacademy.py faile, failo gale:
```python
class CourseDocument(models.Model):
    _name = 'openacademy.document'

    name = fields.Char(string='Filename')
    file = fields.Binary(string=_('File'), attachment=True)
    comment = fields.Text(string=_('Notes'))

    course_id = fields.Many2one('openacademy.course')
```
openacademy.xml faile, kurso formos aprašyme:
```xml
                        <page string="Documents">
                            <group>
                                <field name="document_ids" widget="one2many">
                                    <tree quick_create="true" editable="bottom">
                                        <field name="name" invisible="1"/>
                                        <field name="file" filename="name" widget="binary"/>
                                        <field name="comment"/>
                                    </tree>
                                    <form>
                                        <group>
                                            <field name="file" filename="name"/>
                                            <field name="comment"/>
                                        </group>
                                    </form>
                                </field>
                            </group>
                        </page>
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

## El laiško siuntimas:

Naujas failas mail_templates.xml (nepamiršti jo nurodyti manifest faile!):
```xml
<?xml version="1.0" encoding="utf-8"?>
<odoo>
    <data noupdate="0">
        <record id="openacademy_session_mail_template" model="mail.template">
            <field name="name">Session information template</field>
            <field name="email_from">${''}</field>
            <field name="subject">Session ${object.name} Info</field>
            <field name="email_to">${object.instructor_id.email}</field>
            <field name="lang">${object.lang}</field>
            <field name="model_id" ref="openacademy.model_openacademy_session"/>
            <field name="report_template" ref="report_session"/>
            <field name="auto_delete" eval="True"/>
            <field name="body_html">
            <![CDATA[
            <p>Hello, ${(object.instructor_id.name)},
            <br/><br/>
            It's Info of your session ${(object.name)}.<br/></p>

            Greetings,<br/>
            ${(object.name)}
            ]]>
            </field>
        </record>
    </data>
</odoo>
```
openacademy.py faile, sesijos aprašyme:
```python

    def send_session_report(self):
        # Find the e-mail template
        template = self.env.ref('openacademy.openacademy_session_mail_template')
        # You can also find the e-mail template like this:
        # template = self.env['ir.model.data'].get_object('send_mail_template_demo', 'example_email_template')

        # Send out the e-mail template to the user
        self.env['mail.template'].browse(template.id).send_mail(self.id)
```

openacademy.xml faile, sesijos formos aprašyme:
```xml
        <field name="arch" type="xml">
            <form string="Session Form">
                <header>
                    <button name="send_session_report" string="Send info to Instructor" type="object" class="oe_highlight" confirm="Send Session info to Instructor?"/>
```
Kad laiškai būtų siunčiami, reikia Odoo susieti su savo veikiančia el. pašto dėžute (jei tai gmail, reikia nustatyti, kad leistų ją naudoti mažiau saugioms programoms). Čia tai, ką reikia nustatyti Odoo:
[https://www.odoo.com/documentation/user/15.0/discuss/advanced/email_servers.html ](https://www.odoo.com/documentation/user/15.0/discuss/advanced/email_servers.html )

# Užduotis
* Tęsti kurti šio kurso programą:
1. Pridėti statusus su paspaudžiamais mygtukais projektams ir sąskaitoms.
2. Padaryti, kad prie projekto leistų prisegti pagrindinę nuotrauką.
3. Padaryti, kad prie projekto leistų prisegti daug failų.
4. Projekto formoje padaryti mygtuką, kurį nuspaudus, projekto vadovui būtų išsiunčiamas laiškas su projekto informacija.

***
[Atsakymas](https://github.com/DonatasNoreika/projektai_pamokomis)