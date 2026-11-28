# Lista de piese

Lista este impartita in doua etape. Etapa 1 valideaza electronica si miscarea
celor 14 actuatoare; piesele mecanice si accesoriile suplimentare se cumpara
dupa ce testele initiale functioneaza.

## Disponibil deja

| Componenta | Cantitate | Stare |
| --- | ---: | --- |
| Raspberry Pi 5, 8 GB RAM | 1 | disponibil si conectat |
| Camera Raspberry Pi, aproximativ 8 MP | 1 | disponibila si conectata |
| Multimetru | 1 | disponibil |

Cu aceste componente putem incepe verificarea sistemului, testul camerei si
dezvoltarea simulatorului. Nu putem testa miscarea reala sau consumul
servo-urilor pana la cumpararea actuatorilor, driverului PWM si sursei externe.

## Etapa 1 - kit minim

| Componenta | Cantitate | Prioritate | Observatii |
| --- | ---: | --- | --- |
| Raspberry Pi 5 | 1 | disponibil | Controller si procesare |
| Card microSD, minimum 32 GB | 1 | de verificat | Raspberry Pi OS si aplicatie |
| Camera Raspberry Pi CSI | 1 | disponibil | Autorizare faciala si gesturi |
| Servo pentru cot, cu cuplu potrivit | 2 | necesar | Se alege dupa masa bratului |
| Servo pentru incheietura / baza palmei | 2 | necesar | Se alege dupa sarcina mecanica |
| Microservo pentru degetul mare | 2 | necesar | Verifica tensiunea si cuplul |
| Microservo pentru aratator | 2 | necesar | Verifica cursa mecanica |
| Microservo pentru degetul mijlociu | 2 | necesar | Verifica cursa mecanica |
| Microservo pentru degetul inelar | 2 | necesar | Verifica cursa mecanica |
| Microservo pentru degetul mic | 2 | necesar | Verifica cursa mecanica |
| Driver PWM cu minimum 16 canale, de exemplu PCA9685 | 1 | necesar | Evita folosirea directa a 14 GPIO-uri |
| Sursa externa pentru servo-uri | 1 | necesar | Tensiunea trebuie sa corespunda servo-urilor |
| Bara de distributie / terminale de alimentare | 1 | necesar | Pentru alimentarea separata a servo-urilor |
| Cabluri jumper si conectori servo | set | necesar | Lungimi adaptate bratului |
| Fire pentru masa comuna | set | necesar | GND sursa servo - GND Raspberry Pi |

### Cantitati de cumparat acum

- 4 servo-uri standard, pentru cot si incheietura / baza palmei;
- 10 microservo-uri, cate 2 pentru fiecare deget;
- 1 driver PWM cu minimum 16 canale;
- 1 sursa externa pentru servo-uri;
- cabluri jumper, conectori si fire pentru masa comuna;
- 1 buton de oprire de urgenta;
- 1 siguranta sau protectie la supracurent;

Multimetrul nu trebuie cumparat; este deja disponibil.

## Buget orientativ pentru etapa 1

Estimarea este pentru preturi online din Romania si nu include transportul.
Preturile si stocurile trebuie verificate inainte de comanda.

| Componenta | Cantitate | Pret unitar estimat | Subtotal estimat |
| --- | ---: | ---: | ---: |
| MG90S compact, metal gear, pentru prototip | 14 | 17-25 lei | 238-350 lei |
| PCA9685, 16 canale | 1 | 27-35 lei | 27-35 lei |
| Sursa externa 6 V, aproximativ 10-12 A | 1 | 60-120 lei | 60-120 lei |
| Distributie alimentare, terminale si siguranta | 1 set | 20-50 lei | 20-50 lei |
| Buton oprire de urgenta | 1 | 25-65 lei | 25-65 lei |
| Cabluri jumper si conectori servo | 1 set | 25-60 lei | 25-60 lei |
| **Total estimat, fara transport** |  |  | **395-680 lei** |

Aceasta estimare foloseste MG90S pentru toate cele 14 pozitii, pentru
simplitate si compatibilitate mecanica. Daca cele 4 servo-uri de la cot si
incheietura vor fi inlocuite cu modele mai puternice, adauga aproximativ
100-300 lei, in functie de model.

Nu cumpara inca o sursa de 6 V doar dupa acest tabel. Tensiunea si curentul
final trebuie confirmate din fisele tehnice ale servo-urilor alese. Pentru
prima proba cu un singur servo poate fi folosita o sursa limitata la curent,
dar nu se conecteaza toate cele 14 servo-uri la o sursa subdimensionata.

## Etapa 2 - dupa validarea kitului minim

| Componenta | Cantitate | Prioritate | Observatii |
| --- | ---: | --- | --- |
| Elemente brat si articulatii | 1 set | ulterior | Se aleg dupa testele de cuplu |
| Suporturi / bracket-uri pentru servo | de verificat | ulterior | Dupa modelul mecanic final |
| Elemente deget si articulatii | 1 set | ulterior | Compatibile cu microservo-urile |
| Tije, cabluri sau mecanisme de transmisie | de verificat | ulterior | Depinde de modelul degetelor |
| Suruburi, piulite, saibe si distantiere | set | ulterior | Se comanda dupa modelul mecanic |
| Baza stabila si placa de montaj | 1 | ulterior | Dupa stabilirea dimensiunilor |

## Siguranta si alimentare

| Componenta | Cantitate | Prioritate | Observatii |
| --- | ---: | --- | --- |
| Buton de oprire de urgenta | 1 | necesar acum | Trebuie sa intrerupa alimentarea servo-urilor |
| Siguranta fuzibila sau protectie la supracurent | 1 | necesar acum | Dimensionata dupa sursa |
| Intrerupator principal | 1 | recomandat | Separat de oprirea software |
| Convertor / regulator pentru 5 V Raspberry Pi | 1 | de verificat | Necesar daca sursa principala nu este USB-C |
| Condensatori pentru magistrala servo | de verificat | recomandat | Valoarea se stabileste dupa testarea sursei |
| Cutie sau protectii pentru electronica | 1 | recomandat | Previne contactele accidentale |

## Dezvoltare si testare

| Componenta | Cantitate | Prioritate | Observatii |
| --- | ---: | --- | --- |
| Breadboard pentru testare | 1 | recomandat | Doar pentru semnale si teste fara sarcina |
| Multimetru | 1 | disponibil | Verificare tensiune, masa si continuitate |
| Sursa de laborator cu limitare de curent | 1 | recomandat | Testare progresiva si sigura |
| Cablu micro-HDMI / monitor si tastatura | de verificat | optional | Configurare locala Raspberry Pi |
| Buton de test pentru oprire de urgenta | 1 | recomandat | Validare software si hardware |

## Reguli de achizitie

1. Cumpara initial doar kitul minim si testeaza un servo, un microservo si
   driverul PWM inainte de montarea tuturor celor 14 actuatoare.
2. Sursa servo-urilor trebuie sa fie separata de alimentarea Raspberry Pi.
3. Toate servo-urile trebuie sa accepte aceeasi tensiune pe magistrala sau
   trebuie prevazute alimentari separate.
4. Driverul PWM, sursa si conectorii trebuie sa suporte curentul maxim posibil,
   nu doar consumul nominal.
5. Nu cumpara inca mecanica finala, bracket-urile sau accesoriile de montaj;
   acestea se aleg dupa validarea electronicii si a cuplului.

## Decizii ramase

- modelele exacte si cuplul celor 4 servo-uri mari;
- modelele exacte ale celor 10 microservo-uri;
- tensiunea comuna a servo-urilor;
- masa estimata a bratului si sarcina utila;
- curentul de blocare total si puterea sursei;
- modelul mecanic al degetelor si al transmisiilor;
- necesarul de suruburi, bracket-uri si piese printate 3D.

Metoda de calcul pentru cuplu, sarcina maxima si curent este in
`docs/servo-sizing.md`.
