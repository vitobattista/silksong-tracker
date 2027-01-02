# Silksong Tracker · Hollow Knight Tracker

Due checklist sullo stesso sito, con un selettore **Silksong | Hollow Knight** in alto. Ogni gioco ha schede, slot, filtri e percentuale propri; i progressi di entrambi finiscono nello stesso salvataggio su GitHub.

## Silksong · Mar degli Afflitti (Sea of Sorrow)

L'espansione gratuita dell'11 dicembre 2026 è integrata nelle schede di Silksong: obiettivo SEEK: Strength of the Sea, Emblema del Navigante (e la sua evoluzione), 5 strumenti, 6 scontri con i boss, 9 desideri, 3 Memory Locket, nuove reliquie, chiavi ed esche, 6 mappe, viaggi in mare (Barcaiola, Agonauta), 28 voci del diario, 4 achievement e la nuova scheda **Adescati** con i 60 Reelbug da pescare.

- Completamento fino al **107%** (+7%: i 5 strumenti e le due forme dell'Emblema del Navigante).
- In **Opzioni** c'è il filtro per contenuto: *Tutto*, *Gioco base*, *Mar degli Afflitti*. Si combina con il filtro per atto; le voci dell'espansione hanno il tag azzurro "Mar degli Afflitti".
- Nei dati le voci dell'espansione hanno il flag `sos`.
- Nomi italiani ufficiali dalla wiki; i nomi dei singoli Adescati e degli achievement sono traduzioni redazionali.

## Hollow Knight

Storia e finali, equipaggiamento, magie e arti dell'aculeo, 45 amuleti e tacche, aculei e Pale Ore, Mask Shard, Vessel Fragment, boss (base, Grimm, Godmaster), Colosseo e Pantheon, 46 larve, Stag Station, Whispering Root e Lifeblood Cocoon, mappe, reliquie e chiavi, Hunter's Journal e achievement.

- Completamento fino al 112% con le regole del gioco: equipaggiamento 2%, 4 Mask Shard = 1%, 3 Vessel Fragment = 1%, amuleti fragile/indistruttibile, Grimmchild/Carefree Melody e Kingsoul/Void Heart contano una volta.
- Filtro per contenuto: Base, Grimm Troupe, Godmaster, Lifeblood.
- Mappine di posizione, mappe delle aree, mappa di Nidosacro e guide passo passo (Sognatori, finali, Kingsoul/Void Heart, Rituale di Grimm, Delicate Flower, Pantheon…).
- Indirizzi: `#hk/charms`, `#hk/bosses`… (Silksong resta `#abilities`, `#bosses`…).

## Nomi in italiano

Tutti i nomi (oggetti, aree, personaggi, nemici, amuleti, desideri…) usano le traduzioni ufficiali delle edizioni italiane, raccolte dalle sezioni "Names in Other Languages" della wiki (`it.js`). Dove la wiki non ha un nome italiano (alcune sotto-aree, obiettivi di storia, achievement) la traduzione è redazionale. Il nome inglese resta visibile nel riquadro dettagli e la ricerca funziona in entrambe le lingue.

## Silksong

Checklist interattiva di **Hollow Knight: Silksong**: spunta abilità, Silk Skills, Crest, strumenti, potenziamenti, Mask Shard, Spool Fragment, Memory Locket, Craftmetal, boss, wishes, pulci, Bellway/Ventrica, mappe, reliquie, Hunter's Journal e achievement.

- Percentuale di completamento calcolata con le regole del 100% del gioco (varianti come Curveclaw/Curvesickle contano una volta; 4 Mask Shard = 1%, 2 Spool Fragment = 1%).
- 4 slot di salvataggio, filtri per Atto, ricerca globale, "Nascondi fatti", modalità Steel Soul.
- Esporta/Importa i progressi (JSON) per passare da un dispositivo all'altro.
- Interfaccia in stile menu d'inventario del gioco: schede a icone, griglia oggetti (grigi finché non li ottieni), riquadro descrizione, vista Griglia/Lista per categoria. Scorciatoie: Q/E per cambiare scheda.
- Su telefono: intestazione compatta, ricerca fissa in alto, filtri e salvataggi nel pulsante Opzioni, barra in basso per cambiare categoria (tocca il nome per l'elenco completo), dettagli in un pannello dal basso che si chiude trascinando giù.
- Icone, sprite e ornamenti caricati direttamente da hollowknight.wiki (nessuna immagine copiata nel repository). Se un'immagine non si carica compare un rombo al suo posto.
- Nessun build, nessuna dipendenza: HTML + JS statico.

## Mappe e guide

- **Dove si trova**: nel riquadro dettagli ogni voce che ce l'ha mostra la mappina della wiki con il punto cerchiato (oltre 600 voci, `maps.js`).
- **Mappa completa dell'area**: pulsante sotto la mappina, ricavato dall'area citata nella descrizione; in ogni categoria c'è anche **Mappa di Pharloom**.
- Le mappe si aprono a schermo intero: tocca o clicca per ingrandire, poi trascina per spostarti.
- **Guide passo passo** (`guides.js`) per tutti gli obiettivi della storia, i finali, i wish più articolati e alcune abilità: le voci con guida hanno il tag *Guida*.

## Effetti e descrizioni

Nella scheda di strumenti, abilità, Abilità di Seta, emblemi, potenziamenti e reliquie (Silksong) e di equipaggiamento, magie, amuleti, potenziamenti e reliquie (Hollow Knight) compaiono l'**Effetto** in breve, il **testo del gioco** in corsivo e, per gli amuleti, il costo in tacche; sotto, **Come si ottiene**. L'effetto compare anche nella scheda della mappa. I testi stanno in `descs.js` (226 voci): effetto e descrizione vengono dai riquadri di hollowknight.wiki, che riporta il testo del gioco in inglese, e sono tradotti dalla redazione con i nomi ufficiali italiani.

## La tua partita (home)

Sotto la testata (titolo e anello della percentuale) c'è la barra delle sezioni: **La tua partita · Inventario · Mappa · Storia · Diario** più due scorciatoie per gioco (Silksong: Adescati, Emblemi; Hollow Knight: Amuleti, Prove). La home (`#partita`, `#hk/partita`) è un cruscotto:

- **Completamento** con slot e stato di GitHub (tocca per cambiare slot o accedere);
- **Hornet / Il Cavaliere**: maschere, seta o vasi dell'anima, ago o aculeo, cuori di seta o tacche, calcolati dalle spunte;
- **Prossimo passo**: il primo obiettivo della Storia ancora da fare, apre la sua scheda;
- **Inventario**: tutte le categorie con barra di avanzamento, tocca per riprendere da lì;
- **Ultime spunte**: le ultime voci segnate (salvate nello slot, quindi sincronizzate);
- **Apri la mappa** con il numero di voci ancora da trovare.

## Mappa interattiva

Il pulsante **Mappa** (accanto alla ricerca) apre la mappa completa del gioco, zoomabile e trascinabile anche con le dita, con un segnalino per ogni voce che ha un posto. Indirizzi diretti: `#mappa` (Silksong) e `#hk/mappa` (Hollow Knight).

- Tocca un segnalino: scheda con nota, etichette, *Segna come ottenuto* e *Scheda completa*; le voci con più posizioni (nemici del diario, Frammenti d'anima…) si sfogliano con ‹ ›.
- **Filtri** (pannello a sinistra, foglio dal basso su mobile): categorie, atto, espansione e *Nascondi ottenuti* (condivisi con il tracker), posizioni indicative. Su Silksong si sceglie la mappa con o senza simboli e la versione dell'Atto III (Abisso e Verdania compaiono solo lì).
- Ricerca per nome di voce o di area; dalla scheda di ogni voce il pulsante **Sulla mappa** la apre già centrata.
- Bordo pieno = posizione presa dalla mappina della wiki; bordo tratteggiato = posizione indicativa nel centro dell'area (voci senza mappina).

Le mappe sono caricate direttamente dalla wiki (`Silksong_Full_Map_*.png`, `Hallownest_marked_map.png`) e Leaflet da cdnjs solo quando si apre la mappa. Le coordinate stanno in `mapxy.js`: sono state ricavate confrontando automaticamente ogni mappina di posizione (Mapshot) con la mappa completa e prendendo il centro del cerchio rosso (Silksong 640 voci, Hollow Knight 376). Le poche mappine che non combaciano (schermate o zone separate come Palazzo Bianco) sono escluse e le voci ricadono sulla posizione indicativa dell'area.

## Salvataggio su GitHub (sincronizzazione)

Il Gist `silksong-tracker.json` contiene entrambi i giochi (formato v3: `{"games":{"silksong":{slot…},"hollowknight":{slot…}}}`). Un salvataggio nel vecchio formato v2 viene convertito automaticamente al primo accesso.


Il pulsante **Accedi** (su telefono dentro **Opzioni**) collega l'app a un **Gist privato** del tuo account GitHub, dove vengono salvati tutti e 4 gli slot.

1. Crea un token classico con il solo permesso `gist`: https://github.com/settings/tokens/new?scopes=gist&description=Silksong%20Tracker (Expiration: *No expiration* o una scadenza lunga).
2. Nella finestra di accesso scrivi il nome utente GitHub e incolla il token nel campo password: Safari propone di salvarlo nel **Portachiavi iCloud**, e da lì in poi lo compila da solo (Face ID / Touch ID) su tutti i dispositivi con lo stesso ID Apple. Al primo accesso l'app crea il Gist `silksong-tracker.json`; sugli altri dispositivi lo ritrova da sola.
3. Ogni modifica si salva un istante dopo; all'apertura e al ritorno sull'app i progressi si aggiornano. Per ogni slot vince la versione più recente; se al primo accesso ci sono progressi sia online sia sul dispositivo, puoi scegliere quali tenere o unirli.

Il token resta solo nel browser (localStorage) e può accedere soltanto ai tuoi Gist. Per revocarlo: GitHub → Settings → Developer settings → Personal access tokens. Senza rete l'app continua a salvare in locale e sincronizza appena torna la connessione.

## Pubblicare su GitHub Pages

1. Crea un repository (es. `silksong-tracker`) e carica `index.html`, `data.js`, `images.js`, `maps.js`, `guides.js`, `README.md`, `.nojekyll`.
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, cartella `/ (root)`.
3. Dopo un minuto il sito è su `https://<utente>.github.io/silksong-tracker/`.

## Modificare i contenuti

Tutti i dati sono in `data.js`, una riga per voce:

```
Nome | Dove / come ottenerlo | Atto | flag
```

Flag: `pct` (vale 1%), `pct:gruppo` (varianti che valgono 1% in tutto), `ss` (solo Steel Soul), `ex:gruppo` (alternative esclusive). Le righe `## Titolo` aprono un sottogruppo.
L'ID di salvataggio deriva dal nome: rinominare una voce ne azzera la spunta (e ne perde l'icona in `images.js`, che usa lo stesso ID).

Fonte dati: [hollowknight.wiki](https://hollowknight.wiki/w/Hollow_Knight:_Silksong). Progetto non ufficiale, non affiliato a Team Cherry.
