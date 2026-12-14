<p align="center"><b>Italiano</b> · <a href="README.en.md">English</a></p>

# Dividi Audio

**Dividi Audio** è un'app web in **un unico file HTML** che divide un file audio in parti numerate, pronte da scaricare. Funziona **senza installazione, senza server e senza Internet**: basta aprire `dividi-audio.html` con il browser.

![Dividi Audio](https://img.shields.io/badge/versione-1.0.0-22d3ee) ![Licenza](https://img.shields.io/badge/licenza-MIT-4ade80)

## Caratteristiche

| Funzione | Dettagli |
|---|---|
| Un solo file | HTML, CSS e JavaScript dentro `dividi-audio.html`: nessuna dipendenza esterna |
| Offline | Nessun upload: il file resta sul computer |
| Ingresso | mp3, wav, m4a, aac, ogg, opus, flac, webm |
| Parti | da 2 a 50, con anteprima della durata di ogni parte |
| M4A | divisione del contenitore **senza ricodifica**: qualità identica, adatta anche a file di ore |
| Altri formati | decodifica nel browser e uscita **WAV 16 bit** |
| Download | pulsante per ogni parte e "Scarica tutte" |
| Interfaccia | italiano, trascinamento del file, forma d'onda con le linee di taglio |

## Come si usa

1. Apri `dividi-audio.html` con doppio clic (Chrome, Edge o un browser recente).
2. Trascina il file audio nella zona di caricamento, oppure clicca per sceglierlo.
3. Scegli il numero di parti con il campo o con i pulsanti `+` e `−`.
4. Premi **Dividi e prepara il download**.
5. Scarica le parti: i nomi sono `nome-parte-01-di-04.m4a` (o `.wav`).

## File M4A: qualità originale

Per i file **M4A** l'app non decodifica l'audio. Legge l'indice interno del file (`moov`), copia i dati compressi e ricostruisce l'intestazione di ogni parte. Il risultato è un M4A valido, con la **stessa qualità dell'originale**, e la divisione è veloce anche per file molto lunghi.

Testato con un file di **2:25:20** (136 MB): 4 parti da circa 36:20 in meno di un secondo.

## Altri formati: WAV 16 bit

Per mp3, wav, ogg, flac e gli altri formati l'app decodifica l'audio nel browser e scrive parti **WAV 16 bit** alla frequenza del browser (di solito 48 kHz). Le parti possono essere più grandi del file di partenza. Per evitare di esaurire la memoria, i file più lunghi di **30 minuti** vengono rifiutati: in quel caso usa un M4A oppure taglia prima il file con Audacity o VLC.

## Requisiti

- Un browser recente con Web Audio API: Chrome, Edge, Firefox o Chromium.
- Testato su Chromium. Non testato su Safari e Firefox.
- Nessuna connessione Internet necessaria.

## Privacy

Tutto avviene nel browser. Il file non viene inviato a nessun server e non viene salvato da nessuna parte: le parti esistono solo nella memoria della scheda finché non le scarichi.

## Licenza

MIT. Vedi [LICENSE](LICENSE).
