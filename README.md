# Windows Shutdown Script

Script batch per **Microsoft Windows** che esegue lo spegnimento forzato del sistema dopo 5 secondi mostrando un messaggio di avviso.

## Funzionalità

* Spegnimento automatico del sistema operativo Windows
* Chiusura forzata delle applicazioni aperte (`-f`)
* Timeout di 5 secondi prima dello spegnimento (`-t 5`)
* Visualizzazione del messaggio *Spegnimento* all'utente (`-c`)

## Comando utilizzato

```bat
shutdown -s -f -t 5 -c "Spegnimento"
```

## Parametri

| Parametro          | Descrizione                                 |
| ------------------ | ------------------------------------------- |
| `-s`               | Arresta il computer                         |
| `-f`               | Forza la chiusura delle applicazioni aperte |
| `-t 5`             | Attende 5 secondi prima dello spegnimento   |
| `-c "Spegnimento"` | Mostra il messaggio all'utente              |

## Requisiti

* Windows 10 / 11
* Prompt dei comandi o file `.bat`

## Annullare lo spegnimento

Entro i 5 secondi è possibile annullare l'operazione eseguendo:

```bat
shutdown -a
```

Per provare lo script in sicurezza, aumenta temporaneamente il timeout (per esempio `-t 60`), così hai il tempo di annullare con `shutdown -a`.

## Avvertenze

* Le applicazioni aperte verranno chiuse forzatamente.
* I dati che non sono stati salvati potrebbero andare persi.
* Utilizzare lo script solo quando si è certi di voler spegnere il sistema.

## Licenza

Distribuito con licenza **Apache License 2.0**.

Copyright 2026 m4nifest0-tech

See the [LICENSE](LICENSE) file for details.

## Contact

For questions, issues or collaboration: m4nifest0-tech@m4nifest0.it
