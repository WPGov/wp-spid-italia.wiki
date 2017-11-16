## Requisiti
- **Protocollo HTTPS** / Certificato SSL
- PHP 5.4 o superiore
- php_memory_limit consigliato a **128** o superiore (256, 512)
- max_execution_time consigliato a **60** o superiore (120, 300)

## Installazione del plugin
- Installare il plugin **WP SPID Italia** direttamente dal repository di WordPress oppure caricare il contenuto dello zip nella cartella **wp-content/plugins/wp-italia-spid**
- Attivare il plugin dal menù "Plugins" di WordPress

## Configurazione iniziale e creazione certificati
Per procedere alla configurazione del pacchetto SPID accedere al menù **"Impostazioni -> SPID"** di WordPress e cliccare su **"Configurazione"**.

Per la configurazione della libreria e generazione dei certificati utili al servizio di autenticazione vengono richiesti i seguenti dati **da compilare con estrema cura e attenzione**:
* **countryName**: non modificare
* **stateOrProvinceName**: la propria provincia, per esteso (es. "Bergamo")
* **localityName**: la propria città (es. "San Pellegrino Terme")
* **organizationName**: nome del proprio istituto (es. "Istituto Superiore Minutoli" o "Comune di Milano")
* **organizationalUnitName**: "Istruzione PA"
* **commonName(dominio)**: l'indirizzo web del proprio sito (es. "www.icbrendola.gov.it")
* **emailAddress**: indirizzo dell'ente o del referente tecnico (es. "@istruzione.it")
* **password amministratore**: inserire una password personalizzata per la gestione della libreria
* **nome macchina della scuola(senza spazi)**: (es. "ic_nomescuola")

Una volta ricontrollati i dati, cliccare su **Continua**.

## Iscrizione come fornitore SPID

## Procedura Amministrativa

## Ringraziamenti
Tutorial riadattato da Marco Milesi su base del lavoro svolto per Porte Aperte sul Web da Nadia Caprotti e Paolo Bozzo