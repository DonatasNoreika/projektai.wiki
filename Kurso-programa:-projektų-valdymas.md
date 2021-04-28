Programa, skirta projektų valdymui. Leidžia įvesti projektus, jiems priskirtus darbus, klientą, vadovą, darbuotojus, sąskaitas. Galima atsispausdinti sąskaitas, projekto informaciją, išsiųsti ją el. paštu darbuotojams.

## Objektai:

### Projektas
* Pavadinimas
* Pradžios data (automatiškai priskiriama šiandienos data)
* Pabaigos data
* Klientas (ryšys su res.partner)
* Vadovas (ryšys su hr.employee) - leidžia priskirti tik vadovo statusą turintį darbuotoją
* Darbuotojai (ryšys su hr.employee)
* Darbai (ryšys su darbo objektu)
* Sąskaitos (ryšys su sąskaitų objektu)
* Statusas (selection laukas, pasirenkamos formos head)
* Darbuotojų procentas (skaičius, atvaizduojamas kaip juosta)
###
* Galimybė atsispausdinti projekto info (PDF reportas)
* Galimybė išsiųsti projekto info priskirtiems darbuotojams el. pašto (mygtukas formos head)
* Viewai: form, tree, calendar, graph, kanban, pivot

### Darbas
* Pavadinimas
* Projektas (ryšys su projekto objektu)

### Sąskaita
* Pavadinimas
* Klientas (ryšys su res.partner)
* Projektas (ryšys su projekto objektu)
* Statusas (selection laukas, pasirenkamos formos head)
### 
* Galimybė atsispausdinti sąskaitą (PDF reportas)

### Partneris (paveldėtas modelis res.partner)
* Į puslapį "Projektai" pridėti lauką projektai (ryšys su projekto objektu)

* Pridėti meniu Projects/Meniu/Partners

### Darbuotojas (paveldėtas modelis hr.employee)
* Į puslapį "Projektai" pridėti lauką projektai (ryšys su projekto objektu)
* Į puslapį "Projektai" pridėti lauką vadovas (statusas, ar jis yra vadovas, ar ne)

* Pridėti meniu Projects/Meniu/Employees

***

[Atsakymas](https://github.com/DonatasNoreika/projektai)

[Antras variantas (Odoo 14.0)](https://github.com/DonatasNoreika/dn_projects.git)
