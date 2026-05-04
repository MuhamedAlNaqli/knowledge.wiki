DI sadrzi tri implementacije gdje svaka ima svoj lifetime

Singleton
Transient
Scoped

- Singleton implementacija nalaze da se instanca klase kreira jednom i traje koliko traje aplikacija, svaki put kada se zahtjeva dependwnci klase koja je registrovana kao Singleton prvo se provjeri da li je kreirana instanca klase, ako nije onda se kreira, a ako jeste onda se koristi prethodno kreirana instanca.

- Transient implementacija nalaze da se svaki put kreira nova instanca klase 

- Scoped implementacija nalaze da se nova instanca kreira unutar scope lifetima
Ako govorimo sa aspekta weba, onda scope traje koliko i jedan request tj instanca se napravi koja vazi za cijeli request i nece se praviti nova sve dok je u istom requestu
Ako govorimo izvan konteksta weba onda koristimo IServiceScopeFactory koji kreira zaseban scope unutar kojeg resolvamo dependencyje koji nam trebaju

- Captive dependency je termin koji se koristi kada dependency sa duzim lifetimom cuva instancu sa kracim lifetimom
Tipa Singleton ima u sebi dependency ciji je lifetime transient.
U ovakvim slucajevima se desava da onda transient i scoped dependenciji postaju singleton jer se singleton jednom instancira pa samim tim i sve klase unutar njega. 
Rjesenje sa kojim se zaobidje ovaj problem je da se koristi samo singleton unutar singletona, te u ovom slucaju mozemo koristiti IServiceScopeFactory da resolvamo klase koje nam trebaju. 
IServiceScopeFactory je singleton pa je zbog toga adekvatan za ovaj problem. 
