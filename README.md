# Grinčo trukdis Nr. 12 – Sargas su mįsle

Kalėdinis naršyklės žaidimas. Grinčas ant kelio pastatė sniego senius sargus. Kiekvienas sargas užtveria kelią ir užduoda klausimą apie Kalėdas.

## Taisyklės

- Elfas eina keliu link kalėdinio namelio.
- Priėjus prie sniego senio, šis sušunka „Stok!“ ir užduoda klausimą su 4 atsakymų variantais.
- **Teisingas atsakymas**: sargas pasitraukia iš kelio į šoną.
- **Neteisingas atsakymas** (arba pasibaigęs laikas): elfas susukamas į sniego gniūžtę ir nuriedamas atgal į pačią žaidimo pradžią, o visi sargai grįžta į savo vietas.
- Po klaidos klausimas būna kitas, todėl atsakymo neatspėsi tiesiog bandydamas visus variantus.
- Pasiekus namelį rodomos žvaigždutės: 3 ★, jei nė karto negrįžai į pradžią, 2 ★, jei grįžai 1–2 kartus, 1 ★, jei grįžai dažniau.

## Valdymas

| Veiksmas | Klavišai |
|---|---|
| Eiti | ← → arba A / D (telefone mygtukai ekrane) |
| Atsakyti | pelė / lietimas arba klavišai 1–4 |
| Pradėti / žaisti iš naujo | Enter |

## Nustatymai (pradžios ekrane)

- **Sargų skaičius**: 3 arba 5.
- **Laikas atsakyti**: neribotas, 20 s arba 10 s.

## Klausimai

24 klausimai apie Kalėdas ir lietuviškas Kūčių tradicijas. Jie yra masyve `QUESTIONS` faile `index.html`. Pirmas atsakymas sąraše yra teisingas, o žaidime variantai sumaišomi. Naują klausimą galima pridėti taip:

```js
{ q: "Klausimas?", a: ["Teisingas", "Klaidingas 1", "Klaidingas 2", "Klaidingas 3"] },
```

## Paleidimas

Atsidaryk `index.html` naršyklėje. Nieko diegti nereikia, viskas yra viename faile (HTML + CSS + JavaScript, canvas).
