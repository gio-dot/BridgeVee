---
title: 21 · Nastro trasportatore semplice
parent: Scene
nav_order: 21
---

# 21 · Nastro trasportatore semplice

File: `21-nastro-trasportatore.swf`

Un nastro trasportatore in vista isometrica, con la marcia nei due sensi, una fotocellula a inizio nastro (**FC0**) e una alla fine (**FC1**), il motore e il relè termico. Senza **Navetta** i pacchi si appoggiano con un clic sulla mano (almeno 1 secondo tra uno e l'altro) e scivolano giù alle due estremità. Con la spunta **Navetta** sul nastro c'è un carrellino metallico che va avanti e indietro fino ai finecorsa meccanici: se il motore continua a spingere per 1,5 secondi scatta il relè termico e compare un avviso.

![Nastro trasportatore semplice]({{ site.baseurl }}/assets/scene/nastro-trasportatore.png)

Il quadro ha i pulsanti **Impianto**, **Avanti**, **Indietro**, **Arresto**, **Emergenza** e il selettore **MAN - AUTO**, cinque spie, **Reset scena** e il cursore **Velocità**. Pulsanti, selettore e spie fanno quello che decide il programma del PLC. Il relè termico si fa scattare e si riarma anche con un clic.


## Ingressi (sensori verso il PLC)

| Indirizzo | Descrizione |
|---|---|
| I0.0 | FC0 a inizio nastro, contatto NO |
| I0.1 | FC0 a inizio nastro, contatto NC |
| I0.2 | FC1 a fine nastro, contatto NO |
| I0.3 | FC1 a fine nastro, contatto NC |
| I0.4 | Marcia avanti (NA) |
| I0.5 | Marcia indietro (NA) |
| I0.6 | Arresto (NC) |
| I0.7 | Impianto (NA, a impulso) |
| I1.0 | Emergenza, contatto NO |
| I1.1 | Emergenza, contatto NC |
| I1.2 | Selettore (1 = automatico) |
| I1.3 | Relè termico, contatto NO |
| I1.4 | Relè termico, contatto NC |

## Uscite (attuatori dal PLC)

| Indirizzo | Descrizione |
|---|---|
| Q0.0 | KM nastro avanti |
| Q0.1 | KM nastro indietro |
| Q0.2 | Spia impianto (bianca) |
| Q0.3 | Spia marcia avanti (verde) |
| Q0.4 | Spia marcia indietro (verde) |
| Q0.5 | Spia relè termico (gialla) |
| Q0.6 | Spia emergenza (rossa lampeggiante) |

## Cosa ci si può fare

Non è un esercizio unico: la scena serve per molte prove diverse, da combinare a piacere.

- Marcia e arresto, con autoritenuta.
- Inversione di marcia, con interblocco tra i due contattori.
- Arresto del pacco o della navetta su una fotocellula.
- Partenza comandata da una fotocellula (arrivo di un pacco).
- Partenze e arresti a tempo: ritardi, soste, marcia per un tempo fisso.
- Andata e ritorno della navetta tra i due finecorsa, anche con sosta agli estremi o per un numero di cicli.
- Conteggio dei pacchi.
- Funzionamento manuale e automatico con il selettore.
- Gestione di emergenza, relè termico e spie di segnalazione, anche lampeggianti.

## Come lavora

In **DEMO** (modalità AUTO, senza PLC) la scena ripete da sola tre prove: navetta avanti e indietro tra le fotocellule, un pacco portato fino allo scivolo, navetta che non si ferma e fa scattare il relè termico.

Comandata da **CadeSimu**, **DotCAD** o da un **PLC** (EasyPort) la scena fa solo quello che comandano le uscite: la logica è tutta nel programma.
