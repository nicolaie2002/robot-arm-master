# Urmatorii pasi

## Faza 0: verificare sistem

Lista initiala de piese este in `docs/parts-list.md`. Modelele exacte ale
servo-urilor si sursa finala se aleg dupa calcularea cuplului si a curentului
de blocare.
Pentru prima etapa se cumpara doar 4 servo-uri, 10 microservo-uri, driverul
PWM, sursa externa, cablurile si componentele de siguranta. Restul pieselor se
comanda dupa ce testele electronice si miscarea de baza functioneaza.
Raspberry Pi 5 de 8 GB, camera de aproximativ 8 MP si multimetrul sunt deja
disponibile. In checkout-ul actual nu exista inca un script Python pentru
camera sau servo; exista doar documentatia si planul de implementare.

```bash
uname -m
cat /etc/os-release
rpicam-hello --list-cameras
```

Rezultatul asteptat pentru arhitectura este `aarch64`.

## Faza 1: test camera (se poate incepe acum)

Se va crea un script minimal Picamera2 care porneste camera, salveaza o imagine si elibereaza resursele. Nu se combina inca cu Flask sau recunoastere faciala.

## Faza 2: test servo

Se testeaza un singur servo pe GPIO18, cu unghiuri limitate si miscari lente. Alimentarea separata este obligatorie pentru mai multe servomotoare.
Configuratia tinta este de 14 servo-uri, impartite intre cot, incheietura/baza
palmei si cele cinci degete. Inainte de conectarea bratului complet trebuie
ales driverul PWM si dimensionata sursa pentru consumul maxim al tuturor
actuatoarelor.

## Faza 3: refactorizare

Se extrage logica din `pitonu.py` in module mici. Fiecare modul trebuie sa poata fi testat separat si sa aiba o interfata clara.

## Faza 4: experiment

Se vor masura cel putin:

- rata de autorizare corecta;
- rata de respingere a persoanelor necunoscute;
- timpul de la detectie la autorizare;
- acuratetea gesturilor;
- latenta comenzii servo;
- comportamentul la pierderea camerei sau la gest invalid.
