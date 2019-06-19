Projekat: Movie Actor API Student: Stefan Aksentijevic 122/16 Opis: Aplikacija je namenjena da pruza informacije u vezi glumaca i filmova. Projekat se sastoji iz dve korisničke aplikacije, API i Web aplikacije. Preko API-a glumac može da se registruje, edituje, obrise, izmeni, takodje mogu da se pretrazuju glumci po odredjenom kriterijumu i da se vraca sa paginacijom u zavisnosti od potrebe korisnika aplikacije. Takodje sve ovo poseduje i Film, takodje moguce je u filmu ubaciti odredjenog glumca. Svi entiteti u APIju(Glumac, Film, Zanr, Jezik, Pol) pokriveni su sa CRUD operacije nad svim entitetima. API sadrži Swagger specifikaciju. Web aplikacija predstavlja admin panel aplikacije, takođe sa svim CRUD operacijama. Moguće vršiti filtriranje i pretragau.

Actor / Glumac : Moze biti ucesnik u vise filmova. I u medjutabelu izmedju njih se upisuje njegovo ime u tom filmu

Movie/ Film : Moze imati vise glumaca, takodje moze imati vise zanrova.


Autorizacija : Nije uradjena
Mailer : Nije uradjen

Slika Baze : https://ibb.co/8sJqdcq (Radjen je code first pristup prilikom kreidranja baze)