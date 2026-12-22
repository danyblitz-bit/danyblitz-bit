![Odd Studios — Software su misura. Anche per l’hardware che hai già.](assets/odd-studios-it.png)

[English](README.en.md) · [Parliamo del tuo progetto](mailto:8odd.studios8@gmail.com)

## Cosa vorresti far fare a un programma o a un dispositivo?

Crediamo che molte delle cose che oggi sembrano impossibili, troppo costose o riservate alle grandi aziende possano essere realizzate combinando **software su misura, intelligenza artificiale e hardware dedicato**.

A volte la soluzione esiste già, ma costa troppo. A volte esiste solo in parte. Altre volte dobbiamo inventarla.

**Partiamo da quello che hai già.** Ci mostri come lavori e cosa vorresti ottenere. Individuiamo il dubbio tecnico più importante e costruiamo un prototipo per metterlo alla prova prima di investire nel progetto completo.

### Tre idee da mettere alla prova

**«Vorrei sapere quando si ferma una macchina, anche se sono fuori sede.»**<br>
Su un macchinario di vent’anni fa potremmo leggere un segnale già disponibile o aggiungere un sensore. La prima prova è distinguere un fermo imprevisto da una normale pausa di lavorazione.

**«Le telecamere registrano tutto. A me interessa sapere se il cancello resta aperto.»**<br>
Possiamo provare un sistema di visione artificiale sulle immagini delle telecamere esistenti. Tu decidi dopo quanti minuti ricevere l’avviso. Insieme verifichiamo come si comporta al buio e quando un veicolo copre il cancello.

**«Vorrei che le luci seguissero la musica, anche quando il gruppo improvvisa.»**<br>
Potremmo analizzare il suono dal vivo e inviare comandi alla centralina delle luci. Durante le prove misuriamo il ritardo e osserviamo come rispondono le luci quando la band cambia tempo.

### Un caso reale · Cambiare piattaforma, tenere gli strumenti

Tre sensori Bluetooth funzionavano perfettamente. Non potevo usare il telefono e il produttore non offriva un’app per Windows. Mi servivano le stesse funzioni sul PC.

Ho ricostruito il protocollo di comunicazione e sviluppato [un’app indipendente per Windows](https://github.com/danyblitz-bit/termometri-ble). Oltre a leggere i valori in tempo reale, impostare avvisi e consultare i grafici, ho recuperato **61.081 rilevazioni** dalla memoria dei tre dispositivi. Ho confrontato i valori esportati con quelli ricevuti e ripetuto l’importazione per verificare che lo storico rimanesse senza duplicati.

### Raccontami cosa vorresti realizzare

Puoi partire da «Mi piacerebbe poter…». Se hai già fatto qualche tentativo, dimmi dove ti sei fermato.

**[8odd.studios8@gmail.com](mailto:8odd.studios8@gmail.com)** · Danilo, fondatore di Odd Studios · Collaborazioni da remoto

---

<details>
<summary><strong>Progetti pubblici</strong> · Cinque strumenti open source</summary>

| Progetto | A cosa serve |
| --- | --- |
| [Photo MetaClean](https://github.com/danyblitz-bit/photo-metaclean) | Rimuovere metadati da JPEG e PNG senza ricodificare l’immagine. |
| [PDF MetaClean](https://github.com/danyblitz-bit/pdf-metaclean) | Controllare i metadati del documento e salvarne una copia ripulita. |
| [SiteAuditor](https://github.com/danyblitz-bit/site-auditor) | Verificare la risposta di una pagina e i collegamenti interni ed esportare un rapporto. |
| [Issue Gate](https://github.com/danyblitz-bit/issue-gate) | Creare moduli GitHub che chiedono come riprodurre un difetto. |
| [DataScraper](https://github.com/danyblitz-bit/data-scraper) | Estrarre ed esportare dati da pagine web autorizzate con un’app per Windows. |

</details>

<details>
<summary><strong>Infrastruttura tecnica</strong> · Installazione e aggiornamenti</summary>

| Canale | Sistema | Pacchetti |
| --- | --- | --- |
| [Homebrew](https://github.com/danyblitz-bit/homebrew-tap) | macOS e Linux | Photo MetaClean, PDF MetaClean, SiteAuditor e Issue Gate |
| [Scoop](https://github.com/danyblitz-bit/scoop-bucket) | Windows x64 | Photo MetaClean, PDF MetaClean e SiteAuditor |
| [WinGet](https://github.com/microsoft/winget-pkgs/tree/master/manifests/d/danyblitz-bit) | Windows x64 | Photo MetaClean, PDF MetaClean e SiteAuditor |

Su Windows puoi vedere le versioni disponibili nel catalogo Microsoft con `winget search --id danyblitz-bit --source winget`. La [copia di lavoro del catalogo](https://github.com/danyblitz-bit/winget-pkgs) serve a proporre gli aggiornamenti. I nuovi pacchetti compaiono su WinGet dopo la verifica di Microsoft.

</details>
