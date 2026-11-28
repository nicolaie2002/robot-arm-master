# Dimensionarea servo-urilor si a alimentarii

Nu se va declara o sarcina maxima inainte de masurarea geometriei si verificarea
specificatiilor reale ale servo-urilor cumparate.

## Estimare provizorie pentru MG90S

Pana la alegerea furnizorului, folosim ca ipoteza de calcul un MG90S de
aproximativ 13 g, cu alimentare la 4,8-6 V, cuplu de blocare de aproximativ
2,2 kgf*cm la 6 V si curent de blocare estimat la maximum 0,7 A. Aceste valori
nu sunt garantia unei anumite clone MG90S si trebuie inlocuite cu datele
modelului cumparat.

Cu o rezerva de siguranta de 2, cuplul de lucru recomandat este:

```text
2,2 kgf*cm / 2 = 1,1 kgf*cm
1,1 kgf*cm = aproximativ 0,108 N*m
```

Sarcina teoretica la capatul unei parghii, fara a scadea masa bratului, este:

| Distanta fata de ax | Sarcina statica cu rezerva |
| ---: | ---: |
| 5 cm | aproximativ 220 g |
| 10 cm | aproximativ 110 g |
| 15 cm | aproximativ 73 g |
| 20 cm | aproximativ 55 g |

Aceste valori sunt pentru o articulatie si o pozitie favorabila. Masa
segmentelor aflate dupa articulatie se scade din sarcina disponibila. La cot,
servo-ul trebuie sa ridice si antebratul, incheietura, mana, degetele si orice
obiect tinut; de aceea sarcina utila reala va fi mai mica.

## Buget preliminar de curent

Pentru 4 servo-uri standard si 10 microservo-uri, folosind 0,7 A ca limita
provizorie pentru fiecare:

```text
4 x 0,7 A + 10 x 0,7 A = 9,8 A
6 V x 9,8 A = 58,8 W
```

Acesta este un scenariu de varf, nu consumul continuu normal. Pentru prima
alegere de laborator, o sursa externa de 6 V si aproximativ 12 A ar oferi o
rezerva de circa 20%, dar nu trebuie comandata inainte de confirmarea
curentului de blocare al modelelor reale. Daca servo-urile alese accepta doar
5 V, sursa trebuie schimbata la 5 V; nu se aplica 6 V fara confirmarea
fisei tehnice.

PCA9685 nu livreaza acest curent. El genereaza semnalul PWM, iar alimentarea
servo-urilor se face prin bornele externe ale placii sau printr-o distributie
separata dimensionata pentru cel putin 10 A. Raspberry Pi ramane alimentat
separat.

## Ipoteza de dispunere

Pentru un brat compact, servo-urile trebuie montate cat mai aproape de
articulatia pe care o actioneaza. Pentru degete, o dispunere cu servo-ul in
palma si transmisie prin tija sau cablu reduce masa varfului degetului.
Montarea tuturor servo-urilor direct in segmentele mobile creste cuplul cerut
articulatiilor din amonte si reduce sarcina utila.

Ipoteza initiala de lucru este:

| Zona | Servo-uri | Rol | Observatie |
| --- | ---: | --- | --- |
| Cot | 2 | ridicare si orientare | cele mai solicitate; MG90S poate fi insuficient |
| Incheietura / baza palmei | 2 | orientare mana | se valideaza fara sarcina |
| Fiecare deget | 2 | doua articulatii | MG90S este potrivit doar pentru mecanisme usoare |

Cele doua servo-uri ale unei articulatii nu se considera automat ca dubleaza
cuplul. Pentru calculul initial se foloseste cuplul unui singur servo, iar
beneficiul celui de-al doilea se confirma numai dupa aliniere si test.

## Date necesare

Pentru fiecare articulatie trebuie notate:

- modelul exact al servo-ului;
- tensiunea de alimentare;
- cuplul nominal si cuplul de blocare;
- curentul in gol, curentul tipic si curentul de blocare;
- masa componentelor aflate dupa articulatie;
- distanta de la axul servo-ului la centrul de greutate;
- unghiul maxim si pozitia cea mai defavorabila;
- raportul mecanic dintre servo si articulatie.

## Calculul cuplului

Pentru o sarcina simpla:

```text
cuplu_necesar = masa [kg] x 9,81 x distanta [m]
```

Pentru mai multe componente, se aduna momentele:

```text
cuplu_total = suma(masa_i x 9,81 x distanta_i)
```

Servo-ul nu trebuie folosit la limita. Se aplica o rezerva de siguranta:

```text
cuplu_recomandat >= cuplu_total x 2
```

Rezerva trebuie marita daca exista socuri, frecare, transmisii slabe sau
miscari rapide. Cuplul publicat de producator nu este o sarcina continua
garantata.

## Calculul curentului

Pentru sursa servo-urilor se foloseste cel mai defavorabil scenariu:

```text
curent_sursa >= suma(curent_blocare_i) x factor_de_diversitate
```

Ca estimare initiala se poate folosi un factor de diversitate intre 0,5 si
0,7, dar valoarea finala trebuie verificata prin masurare. Sursa trebuie sa
suporte si varfurile de curent fara ca tensiunea sa scada.

Nu se alimenteaza servo-urile din Raspberry Pi. PCA9685 furnizeaza semnalele
PWM, iar curentul servo-urilor vine din sursa externa. Masa sursei externe si
masa Raspberry Pi trebuie conectate.

## Plan de testare

1. Se testeaza un servo cu alimentare limitata si fara sarcina.
2. Se masoara curentul in gol si in miscare.
3. Se testeaza un servo cu o sarcina mica, fara blocarea intentionata a axului.
4. Se repeta pentru un microservo.
5. Se conecteaza progresiv 2, 4, 8 si apoi 14 servo-uri.
6. Se monitorizeaza tensiunea sursei, curentul total, temperatura si resetarile.
7. Se testeaza numai dupa montarea opririi de urgenta si a protectiei la
   supracurent.

Nu se blocheaza intentionat axul servo-ului pentru masurare. Curentul de
blocare se ia din fisa tehnica sau se masoara numai cu o procedura controlata,
cu protectie de curent si timp foarte scurt.

## Date care trebuie completate

| Parametru | Valoare |
| --- | --- |
| Model servo standard | de completat |
| Model microservo | de completat |
| Tensiune servo | de completat |
| Cuplu servo standard | de completat |
| Cuplu microservo | de completat |
| Curent de blocare servo standard | de completat |
| Curent de blocare microservo | de completat |
| Lungimea segmentelor | de masurat |
| Masa segmentelor | de masurat |
| Sarcina utila dorita | de stabilit |
| Curentul si puterea sursei | de calculat |

## Concluzie provizorie

Cu MG90S, proiectul este realist ca prototip compact pentru degete si miscari
fara sarcina. Nu este inca demonstrat ca cele 4 servo-uri pot ridica un brat
complet sau o sarcina utila. Pentru cot si incheietura trebuie masurate masa,
lungimile si centrul de greutate; daca rezultatul depaseste aproximativ
1,1 kgf*cm per servo, va fi necesar un servo mai puternic sau un raport
mecanic diferit.
