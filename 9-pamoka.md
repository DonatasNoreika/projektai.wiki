# Temos iš oficialios dokumentacijos:
[Odoo diegimas Linux serveryje](https://www.odoo.com/documentation/15.0/administration/install/install.html)

# Pastabos:
Prisijungiame prie serverio, prieš Odoo diegimą Linux konsolėje rašome:

```linux
sudo apt update && apt upgrade
```

Tada vykdome žingsnius pagal dokumentaciją:
```linux
sudo apt install postgresql -y

wget -O - https://nightly.odoo.com/odoo.key | apt-key add -
echo "deb http://nightly.odoo.com/15.0/nightly/deb/ ./" >> /etc/apt/sources.list.d/odoo.list
apt-get update && apt-get install odoo
```

Visų pirma surandame odoo.conf failą:
/etc/odoo/odoo.conf

# Užduotis
Įdiegti šio kurso programą į lokalų arba viešą (dedikuotą) Linux serverį.