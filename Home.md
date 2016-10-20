Welcome to the CarRegister wiki!

CarRegister is sofware project for course PA165 - Enterprise Java at Faculty of Informatics, Masaryk University in Brno.

Authors are:<br/>
Blahut, Václav<br/>
Černák, František<br/>
Havlíček, Robert<br/>
Horváth, Henrich<br/>

Official requirements:

Aplikácia eviduje vozidlá vo vozovom parku imaginárnej organizácie. Pre každé auto je možné definovať servisné intervaly, ktoré sú priradené k jednotlivým vozidlám. Vozidlo je definované základnými parametrami (značka, typ, rok výroby, typ motora, VIN, pocet km ...). Každému autu je priradených viac servisných intervalov, pričom sa definuje či daná kontrola prebehla, ak áno tak kedy. Auto musí íst na kontrolu v pravidelných intervaloch. Ak dosiahne určitý stav najazdených km nesmie byť dostupné pri výbere. Aplikácia bude schopná pridávať zamestnancov, ktorí si môžu auto požičať, avšak iba také, ktoré prináleží do jeho triedy zaradenia. Každému zamestnancovi je možné evidovat jazdy, ktoré absolvoval a bude možný výpis jázd, počtu km za určité obdobie.

Class diagram (already having junction table instead of simple many-to-many connections):

![ER diagram](https://github.com/Venousek/PA165_CarRegister/blob/master/er_diagram.png)