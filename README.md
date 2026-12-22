![Odd Studios — Software su misura. Anche per l’hardware che hai già.](assets/odd-studios-it.png)

[English](README.en.md) · [Parliamo del tuo progetto](mailto:8odd.studios8@gmail.com)

## Cosa vorresti far fare a un programma o a un dispositivo?

Crediamo che molte delle cose che oggi sembrano impossibili, troppo costose o riservate alle grandi aziende possano essere realizzate combinando **software su misura, intelligenza artificiale e hardware dedicato**.

A volte la soluzione esiste già, ma costa troppo. A volte esiste solo in parte. Altre volte dobbiamo inventarla.

Partiamo da ciò che vuoi ottenere e dagli strumenti che usi già. Individuiamo il passaggio più difficile e lo mettiamo alla prova con un prototipo, prima di proporti il progetto completo.

## [Termometri BLE](https://github.com/danyblitz-bit/termometri-ble) · Dal telefono al PC

Tre termometri Bluetooth funzionavano perfettamente. Il telefono su cui girava l’app del produttore era inutilizzabile e per Windows mancava un’app equivalente. **Come continuare a usare gli stessi strumenti dal PC, senza perdere lo storico?**

Abbiamo ricostruito il protocollo di comunicazione dei sensori tramite reverse engineering e sviluppato da zero un’applicazione indipendente per Windows. Dal PC si possono leggere temperatura e umidità, impostare gli avvisi e consultare i grafici anche senza telefono.

[![Termometri BLE su Windows. Tre sensori collegati e grafici di temperatura e umidità nelle ultime 24 ore.](assets/termometri-ble.png)](https://github.com/danyblitz-bit/termometri-ble)

*Schermata dell’applicazione con dati dimostrativi.*

### Il problema nascosto nello storico

I modelli provati restituiscono le misure in ordine, ma senza l’ora di ciascuna lettura. Se l’orologio del sensore cambia, anche un grafico apparentemente regolare può collocare un evento nel minuto sbagliato.

L’app osserva quando il sensore registra una nuova misura e confronta due letture complete della memoria. Conserva i riferimenti precedenti quando l’orologio cambia e indica quali orari restano **stimati**. Così chi legge il grafico sa fino a che punto può fidarsi della ricostruzione.

### Come abbiamo verificato il risultato

Abbiamo provato l’app su tre dispositivi reali, dei modelli TP350S e TP351S. Nella prova di aggiornamento alla versione 2.3.0, tutte le **104.394 osservazioni** dell’archivio di riferimento erano ancora presenti. Abbiamo poi recuperato **1.000 nuovi campioni** senza conflitti.

**[Esplora il progetto](https://github.com/danyblitz-bit/termometri-ble)** · [Prove e limiti](https://github.com/danyblitz-bit/termometri-ble/blob/main/VERIFICA_FUNZIONI.md) · [Download per Windows](https://github.com/danyblitz-bit/termometri-ble/releases/latest)

## Cosa vorresti risolvere nella tua azienda?

Forse una macchina ancora utile dipende da un vecchio programma. Oppure vorresti che le telecamere esistenti ti avvisassero se un cancello rimane aperto. Anche se la tua idea è diversa, raccontaci cosa succede oggi e cosa vorresti poter fare.

**[8odd.studios8@gmail.com](mailto:8odd.studios8@gmail.com)** · Danilo, fondatore di Odd Studios · Collaborazioni da remoto

---

[Altri strumenti e canali di distribuzione](catalogue/README.md)
