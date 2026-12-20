---
title: 22 · Due nastri trasportatori
parent: Scene
nav_order: 22
---

# 22 · Due nastri trasportatori

File: `22-due-nastri.swf`

Due nastri trasportatori uno dopo l'altro, con tre fotocellule (**FC0** a inizio nastro 1, **FC1** a inizio nastro 2, **FC2** a fine nastro 2), un motore e un relè termico per ciascun nastro. Il nastro 1 riesce a spingere il pacco fin sopra l'inizio del nastro 2; in fondo al nastro 2 il pacco scivola giù. Non c'è inversione di marcia.

![Due nastri trasportatori]({{ site.baseurl }}/assets/scene/due-nastri.png)

I pacchi si appoggiano con un clic sulla mano (almeno 1 secondo tra uno e l'altro) oppure arrivano da soli con il cursore **Pacchi**: 0 nessuno, da 1 a 4 sempre più spesso (ogni 8, 5, 3 e 2 secondi). Il cursore vale in demo, in manuale e con il PLC. Il quadro ha i pulsanti **Impianto**, **Start 1**, **Start 2**, **Stop** ed **Emergenza**, sei spie, **Reset scena** e i cursori **Velocità** e **Pacchi**. I relè termici si fanno scattare e si riarmano con un clic.


## Ingressi (sensori verso il PLC)

| Indirizzo | Descrizione |
|---|---|
| I0.0 | FC0 a inizio nastro 1, contatto NO |
| I0.1 | FC0 a inizio nastro 1, contatto NC |
| I0.2 | FC1 a inizio nastro 2, contatto NO |
| I0.3 | FC1 a inizio nastro 2, contatto NC |
| I0.4 | FC2 a fine nastro 2, contatto NO |
| I0.5 | FC2 a fine nastro 2, contatto NC |
| I0.6 | Impianto (NA, a impulso) |
| I0.7 | Start 1 (NA) |
| I1.0 | Start 2 (NA) |
| I1.1 | Stop (NC) |
| I1.2 | Emergenza, contatto NO |
| I1.3 | Emergenza, contatto NC |
| I1.4 | Relè termico RT1, contatto NO |
| I1.5 | Relè termico RT1, contatto NC |
| I1.6 | Relè termico RT2, contatto NO |
| I1.7 | Relè termico RT2, contatto NC |

## Uscite (attuatori dal PLC)

| Indirizzo | Descrizione |
|---|---|
| Q0.0 | KM1 nastro 1 |
| Q0.1 | KM2 nastro 2 |
| Q0.2 | Spia impianto (bianca) |
| Q0.3 | Spia nastro 1 (verde) |
| Q0.4 | Spia nastro 2 (verde) |
| Q0.5 | Spia termico 1 (gialla) |
| Q0.6 | Spia termico 2 (gialla) |
| Q0.7 | Spia emergenza (rossa lampeggiante) |

## Cosa ci si può fare

Non è un esercizio unico: la scena serve per molte prove diverse, da combinare a piacere.

- Marcia e arresto dei due nastri, con autoritenuta.
- Nastri in sequenza: il secondo parte quando il pacco arriva a FC1 e il primo si ferma.
- Nastri temporizzati: partenze ritardate, arresto dopo un tempo, spegnimento quando non arrivano più pacchi.
- Partenze e arresti con le fotocellule oppure solo a tempo.
- Conteggio dei pacchi in ingresso e in uscita, pacchi presenti sui nastri, lotti di un numero stabilito.
- Accumulo: fermare un pacco sul nastro 1 finché il nastro 2 non è libero.
- Start separati, arresto unico, interblocchi tra i due nastri.
- Gestione di emergenza, relè termici e spie di segnalazione, anche lampeggianti.

## Come lavora

In **DEMO** (modalità AUTO, senza PLC) i pacchi compaiono da soli: il nastro 1 li porta a FC1 e si ferma finché il nastro 2 non ha portato via il pacco.

Comandata da **CadeSimu**, **DotCAD** o da un **PLC** (EasyPort) i nastri fanno solo quello che comandano le uscite: la logica è tutta nel programma.
