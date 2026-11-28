# Mantis per Windows

[Scarica direttamente l’installer EXE](https://github.com/GianmarcoRuffi/mantis-downloads/releases/latest/download/Mantis-2.0-Setup-x64.exe) · [Release e checksum SHA-256](https://github.com/GianmarcoRuffi/mantis-downloads/releases/latest)

Mantis gestisce iscrizioni, abbinamenti e risultati dei tornei. Dopo l’installazione puoi usarlo offline. La connessione serve per pubblicare i risultati nella classifica del circuito.

1. Scarica `Mantis-2.0-Setup-x64.exe` e, se vuoi, verifica il checksum usando `SHA256SUMS.txt` allegato alla release.
2. Esegui l’installer e conferma la richiesta di privilegi di amministratore. Mantis viene installato per tutti gli utenti, con Program Files come destinazione predefinita; puoi scegliere un’altra cartella durante l’installazione.
3. Avvia **Mantis 2.0** da una scorciatoia selezionata nel menu Start o sul Desktop. L’installer include il runtime WebView2 necessario.

La versione più recente richiede Windows 10 versione 2004 o successiva, oppure Windows 11, a 64 bit su Intel o AMD. Non richiede un browser esterno come predefinito.

Per aggiornare, chiudi Mantis dalla finestra e avvia il nuovo setup con lo stesso account Windows. Il database e gli altri dati dell’utente restano sotto `%LOCALAPPDATA%\Mantis 2.0` e vengono conservati.

L’installer è privo di firma digitale. Ogni release riporta il checksum SHA-256 e la dimensione dell’EXE.
