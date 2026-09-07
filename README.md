# Quanto fotovoltaico mi serve

Un calcolatore per capire che impianto fotovoltaico ha senso a casa propria, in Italia.
Nove domande — undici se c'è un'auto elettrica — nessuna email da lasciare, nessun contatto
girato a nessuno.

**Provalo qui:** [pagina del calcolatore](https://giagualco.github.io/quanto-fotovoltaico-mi-serve/)

---

## Perché un altro calcolatore

Ce ne sono decine, e quasi tutti servono a raccogliere contatti per chi vende impianti.
Si vede dai numeri che usano: sono sempre ottimisti, e sempre nella stessa direzione.

Prima di scrivere una riga di codice ho verificato sette parametri su fonte primaria.
**Tutti e sette erano raccontati male.**

| Quello che si legge in giro | Quello che dice la fonte |
|---|---|
| «Plug and play fino a 800 W» | Il plug & play si ferma a **350 W** (TICA art. 1.1 lett. kkk, CEI 0-21:2025-10, def. 3.35) |
| Il kit da balcone ti paga anche l'energia immessa | Chi usa la procedura semplificata **rinuncia a qualsiasi remunerazione** (TICA art. 13ter.4) |
| «6.000 cicli» | Il limite vincolante di BYD è un tetto di energia pari a ~3.000 cicli equivalenti — e la batteria arriva a fine vita **per invecchiamento nel tempo**, non per cicli |
| «10 anni di garanzia» sulla batteria | Sì, ma al **60-70% di capacità residua in Italia**. Huawei garantisce l'80% in Germania e il 60% nel resto dell'Unione, sullo stesso prodotto |
| Un impianto costa 2.300 €/kWp (ENEA) | I prezzi di offerta rilevati dal GSE per IEA-PVPS danno **1.530 €/kWp** nel 2024. Il dato ENEA è un costo dichiarato al fisco, al 96% del massimale di legge |
| Il payback si calcola sulla produzione | Conta l'**autoconsumo**: l'energia venduta vale un terzo di quella consumata |
| Lo scambio sul posto | **Chiuso ai nuovi impianti** dal 2025 |

Il calcolatore non grida che gli altri sbagliano. Mostra i suoi conti e le sue ipotesi,
tutte modificabili, e la differenza si vede da sola.

## Che cosa fa

- **Dimensiona** l'impianto su un criterio dichiarato: produzione pari all'85% del consumo
  annuo, che è il punto in cui la curva ENEA dell'autoconsumo ha raggiunto il 90% del massimo
  possibile. Oltre, i pannelli in più servono quasi solo a vendere a 11,5 centesimi.
- **Chiede l'orientamento del tetto**, che quasi nessuno chiede e che vale fino a due anni
  di differenza sul rientro: un tetto a est o a ovest rende il 20% in meno.
- **Calcola la batteria a parte**, non annegata nel totale dell'impianto: quanto costa in più,
  quanto rende in più, e se si ripaga prima che scada la garanzia tenendo conto che perde
  2-3 punti di capacità l'anno.
- **Conta l'auto elettrica a parte**, non sommata dentro la media: chiede quanti chilometri
  fa e soprattutto **quando la attacchi**, perché un'auto in carica di giorno è la batteria
  più grande e più economica che si possa avere, e di notte il fotovoltaico non c'entra
  niente. Se la ricarichi già a casa, il suo consumo viene **scorporato dalla bolletta**:
  la curva ENEA è tarata su utenze domestiche, e una bolletta con dentro un'auto domestica
  non è. Dice anche quanto costano davvero 100 km col proprio sole, con la rete di casa e
  alla colonnina pubblica.
- **Mostra cosa cambia a fare l'impianto più grande**, che è la domanda che farà l'installatore.
- **Genera una richiesta di preventivo** da consegnare identica a ogni installatore, con
  l'elenco delle voci che il preventivo deve indicare, sei domande a cui farsi rispondere
  per iscritto e una griglia per confrontare tre offerte sulle stesse voci.

## Le fonti

Tutte le costanti, con fonte e data, stanno in [`parametri.json`](parametri.json).

- **Produzione** — [PVGIS](https://re.jrc.ec.europa.eu/pvg_tools/it/) del Joint Research Centre
  della Commissione europea, interrogato via API città per città: 1.282 kWh/kWp al Nord,
  1.370 al Centro, 1.456 al Sud, con tetto a 35° a sud e perdite di sistema del 14%.
- **Prezzo dell'energia** — ARERA, cliente tipo vulnerabile in maggior tutela, III trimestre 2026.
- **Costi di mercato** — [IEA-PVPS Task 1, *National Survey Report of PV Power Applications in
  Italy 2024*](https://iea-pvps.org/wp-content/uploads/2025/10/NSR-of-PV-Power-Applications-in-Italy-2024.pdf),
  su indagine GSE.
- **Autoconsumo** — simulatore ENEA, Report RdS/PAR2018/100 (Ricerca di Sistema Elettrico),
  con riscontro su Murano, Caffari, Calabrese (ENEA), *Sustainability* 2025, 17, 10600.
  Il GSE misura il 46,1% come media del residenziale 2024, ma è un parco in cui il 44% degli
  impianti ha già un accumulo: serve da test di plausibilità, non come valore.
- **Degrado delle batterie** — Figgener et al., *Nature Energy* 2024 (21 impianti reali seguiti
  fino a otto anni), ripreso da HTW Berlin, *Stromspeicher-Inspektion 2026*.
- **Garanzie** — i documenti ufficiali di garanzia di BYD, Huawei, Fronius, sonnen, SolarEdge,
  LG, Pylontech e FIMER, letti uno per uno.
- **Norme** — Testo Integrato Connessioni Attive (Allegato A alla delibera ARG/elt 99/08),
  CEI 0-21:2025-10, D.Lgs. 199/2021, delibere ARERA 78/2025 e 213/2025, legge 199/2025.
- **Percorrenze delle auto** — [ISTAT, *Le percorrenze dei veicoli stradali circolanti*, anno
  2021](https://www.istat.it/wp-content/uploads/2025/06/Le-percorrenze-dei-veicoli-stradali-circolanti.pdf),
  pubblicato in giugno 2025: 10.231 km l'anno per l'insieme delle autovetture, **13.581 per le
  elettriche**, che sono la flotta più giovane e la più usata.
- **Consumo delle auto elettriche** — [ADAC Ecotest](https://www.adac.de/rund-ums-fahrzeug/elektromobilitaet/elektroauto/stromverbrauch-elektroautos-adac-test/),
  oltre cento modelli misurati: da 13,4 a 29,7 kWh/100 km **perdite di ricarica comprese**.
  Le perdite: [6-10% alla wallbox, 13-24% alla presa di casa](https://www.adac.de/rund-ums-fahrzeug/elektromobilitaet/laden/ladeverluste-elektroauto-studie/),
  con un massimo misurato del 24,2%.
- **Ricarica pubblica** — [listino Enel X Way](https://www.enelxway.com/content/dam/enelxmobility/italia/documenti/tariffe-abbonamenti/piani-di-ricarica-enel-x-way.pdf),
  tariffe Pay Per Use senza abbonamento, IVA inclusa: 0,69 €/kWh in corrente alternata,
  0,89 in continua fino a 150 kW, 0,99 oltre.

## Un limite da conoscere

**In Italia nessuno pubblica la quota di autoconsumo distinta fra impianti con e senza
accumulo su un campione statistico di impianti reali.** Tutti i confronti disponibili sono
simulazioni o casi studio da una a tre utenze. Il modello usato qui è tarato sui tre punti
del simulatore ENEA e li riproduce a un decimo di punto percentuale, ma resta un modello.

Per questo l'autoconsumo è un parametro **modificabile dall'utente** e dichiarato come
ipotesi. Il «30-40% senza accumulo» che circola ovunque, tra l'altro, viene da uno studio
su smart meter tedeschi (Klingler & Schuhmacher, *Energy Efficiency* 2018), non da dati italiani.

Vale lo stesso per l'auto: **nessuno pubblica il profilo orario della ricarica domestica
italiana su campione statistico.** La quota di ricarica che cade nelle ore di sole — 80% per
chi dice di attaccarla di giorno, 40% un po' e un po', 5% di notte — è un'ipotesi che
discende dalla risposta, è dichiarata come tale nella scheda delle carte scoperte ed è
modificabile. Non è una misura.

Sulla wallbox il calcolatore **non conteggia nessuna detrazione**: quella dedicata alle
infrastrutture di ricarica (art. 16-ter del DL 63/2013) copriva le spese fino al 31 dicembre
2021 e non è stata rinnovata.

## Com'è fatto

`index.html` è **una pagina sola**, senza dipendenze esterne, senza tracciamento, senza
raccolta di dati. Funziona anche aperta da disco, senza connessione. Il carattere è
incorporato nel file. Non c'è un backend: tutto gira nel browser, e nulla esce dal
dispositivo di chi la usa.

`parametri.json` è la fonte di verità documentale delle costanti. I valori sono replicati
dentro `index.html` perché la pagina deve restare un file unico e funzionante offline:
**quando si aggiorna un numero nel JSON, va aggiornato anche nella pagina.**

### Manutenzione

Il prezzo dell'energia ARERA cambia ogni trimestre ed è la costante che invecchia prima.
Le altre reggono più a lungo. Da rivedere:

- **a ogni trimestre** — il prezzo dell'energia;
- **a inizio anno** — aliquote delle detrazioni (dal 2027 scendono al 36% e 30%) e prezzi
  minimi garantiti ARERA;
- **quando il GSE pubblica il consuntivo** — il prezzo zonale medio, oggi fermo al 2025;
- **quando cambia il listino** — il prezzo della colonnina pubblica, che è un prezzo
  commerciale e si muove senza preavviso;
- **quando ISTAT aggiorna l'anno di riferimento** — le percorrenze, oggi ferme al 2021.

### Streamlit

`streamlit_app.py` incorpora la stessa pagina, così che esista una versione sola da
mantenere e i due canali non possano divergere nei numeri.

```bash
pip install -r requirements.txt
streamlit run streamlit_app.py
```

## Avvertenza

È una **stima semplificata, non un preventivo e non un progetto**. Serve a capire l'ordine
di grandezza e a fare le domande giuste a chi il preventivo lo scrive. Il dimensionamento
vero lo determina un tecnico abilitato dopo un sopralluogo, guardando il tetto, i consumi
orari e il quadro elettrico.

Non sono conteggiati la manutenzione ordinaria, l'inflazione, l'aumento futuro del prezzo
dell'energia né la sostituzione dell'inverter, che è garantito 10 anni contro i 25-30 di
vita dell'impianto.

## Licenza

[MIT](LICENSE). Il codice si può leggere, copiare e correggere: è la forma tecnica
dell'affermazione «puoi controllare i miei conti».
