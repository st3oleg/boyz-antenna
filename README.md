# Terminator — Raspberry Base RTK

**Stato al 27 novembre 2026.** Sul Raspberry Base sono stati verificati TCP RTCM sulla porta `5000` e `GET /api/state` sulla porta `8080`. Il Rover ha riportato correzioni dalla stazione `3335` e, nella prova successiva, RTK FIX da fermo. L'identità esatta della versione del file installato resta da confrontare con il clone.

Il Rover usa `GET /api/state` per la posizione di riferimento del marker Base. Le correzioni viaggiano sul flusso TCP diretto. L'antenna può continuare a usare l'API già installata con le versioni Rover e HP che supportano l'avvio su richiesta. Il codice HTTP `401` dell'uplink Rover riguarda `POST /api/rover` e il token configurato tra Rover e Base.

## Hardware e rete

- Raspberry Pi 4 con HAT Waveshare LC29H-BS configurata come stazione Base.
- Antenna GNSS installata fissa e con cielo aperto.
- Wi-Fi domestico Vodafone; Tailscale previsto per il collegamento privato con il Rover e il PC.
- HAT collegata al Raspberry tramite UART GPIO: `/dev/serial0` punta a `/dev/ttyS0`; la prova ha usato 115200 baud. `/dev/ttyUSB0` assente è atteso con il jumper in modalità UART Raspberry.

## Priorità Wi-Fi di Base e Rover

| Raspberry | Rete preferita | Rete di riserva |
| --- | --- | --- |
| Base (antenna) | `Vodafone-A50703875` · `100` | `Wi fi Marconi` · `10` |
| Rover | `Wi fi Marconi` · `100` | `Vodafone-A50703875` · `10` |

NetworkManager usa queste priorità quando sceglie un profilo per l'autoconnessione. Una connessione già attiva può restare sulla rete di riserva quando torna disponibile quella preferita.

### Controlli

```bash
nmcli -f NAME,TYPE,AUTOCONNECT,AUTOCONNECT-PRIORITY,DEVICE connection show
nmcli -f NAME,TYPE,DEVICE connection show --active
nmcli -f IN-USE,SSID,SIGNAL,SECURITY device wifi list --rescan yes
findmnt -no SOURCE,FSTYPE,OPTIONS /
```

La prima lista mostra i profili salvati. Usa il valore esatto di `NAME` nei comandi di modifica. La seconda indica la rete attiva su `wlan0`. La scansione mostra gli SSID visibili in quel momento.

### Configurazione persistente sulla Base

Se la root mostra `overlayroot`, le scritture ordinarie possono essere temporanee anche quando compare `rw`. In `sudo raspi-config` individua **Overlay File System**, disabilita l'overlay della root e riavvia con Vodafone accesa. Rientra via SSH e verifica che la root sia montata direttamente in modalità `rw` prima di modificare i profili.

Nel profilo Vodafone osservato sulla Base, il nome include il prefisso `netplan-wlan0-`.

```bash
sudo nmcli connection modify "netplan-wlan0-Vodafone-A50703875" \
  connection.autoconnect yes connection.autoconnect-priority 100
```

Se Marconi è già presente, imposta la sua priorità a `10` e abilita l'autoconnessione con lo stesso comando, usando il suo nome di profilo. Se manca, esegui il blocco seguente e digita la password dell'hotspot quando richiesta.

```bash
read -r -s -p 'Password Wi fi Marconi: ' marconi_psk
printf '\n'
sudo nmcli connection add type wifi ifname wlan0 \
  con-name "Wi fi Marconi" ssid "Wi fi Marconi" \
  wifi-sec.key-mgmt wpa-psk wifi-sec.psk "$marconi_psk" \
  connection.autoconnect yes connection.autoconnect-priority 10
unset marconi_psk
```

Controlla priorità e rete attiva. Riattiva l'overlay tramite `raspi-config`, riavvia con Vodafone accesa e ripeti i controlli. La configurazione è confermata se la root mostra di nuovo `overlayroot` e le priorità sono ancora `100` e `10`. Per provare Marconi, accendi l'hotspot prima di rendere indisponibile Vodafone e prevedi che la sessione SSH possa interrompersi.

### Recupero dell'accesso

Se SSH via Tailscale va in timeout, controlla il router Vodafone e l'elenco dei client dell'hotspot Marconi, se configurato. Il timeout da solo indica che la porta SSH non era raggiungibile. Se nessuna rete mostra la Base, usa monitor e tastiera per controllare l'avvio e lo stato di `wlan0` con `nmcli device status`. Se il sistema si ferma prima del login o mostra errori della microSD, conserva la scheda originale e fai una copia prima di tentare riparazioni.

Nelle prove già eseguite, il Rover si è collegato a Vodafone dopo un riavvio con Marconi spenta. La Base è tornata raggiungibile dopo aver ricollegato l'alimentazione. Sulla Base sono state osservate le priorità corrette nella sessione attiva. La persistenza dopo il riavvio con protezione riattivata e il collegamento effettivo a Marconi restano da verificare.

## Stato osservato il 16 novembre 2026

La lettura manuale di `/dev/ttyS0` ha restituito byte che iniziano con `D3` e include un header RTCM di tipo 1005, oltre a messaggi di osservazione. La seriale della BS quindi emette frame RTCM3; il test con `grep GGA` non li mostrava perché cerca solo testo NMEA.

Il servizio Raspberry esistente è stato osservato in `auto-restart` con `SyntaxError: bytes can only contain ASCII literal characters` alla stringa HTML `PAGINA_DI_TEST = b"..."`, dovuto al carattere `…`; è stato poi fermato. Questa cartella contiene una versione locale rinnovata di `base_manager.py` e `base.service`. Non sono stati copiati sul Raspberry e non sostituiscono il servizio remoto finché non vengono installati manualmente.

Il sorgente remoto incollato prevedeva di estrarre la posizione Base da RTCM 1005/1006, inoltrare i frame validi ai client Rover e servire HTTP/WebSocket. La versione preparata il 16 novembre sostituiva il WebSocket Base con un'API HTTP interrogata dal frontend. A quella data il collaudo end-to-end era ancora da eseguire.

La nuova versione locale inoltra frame RTCM con CRC valido sul TCP 5000, espone `GET /api/state` e `POST /api/rover` su HTTP 8080, e conserva stato Base/ultima posizione Rover in `base_state.sqlite3`. Il POST Rover richiede `ROVER_API_TOKEN`; la pagina statica è ospitata dal repository Rover/Netlify, non da questo server Base.

## Installazione prevista sul Raspberry Base

Dal clone locale di `antenna-main`, dopo aver verificato il branch e i file:

```bash
sudo install -m 0644 base_manager.py /home/antenna/Documents/base_manager.py
sudo install -m 0644 base.service /etc/systemd/system/base.service
sudo install -d -m 0750 /etc/terminator
sudo nano /etc/terminator/base.env
```

Configurare in `/etc/terminator/base.env` almeno:

```text
BASE_SERIAL_PORT=/dev/serial0
BASE_BAUD_RATE=115200
BASE_RTCM_PORT=5000
BASE_HTTP_PORT=8080
BASE_DB_PATH=/home/antenna/Documents/base_state.sqlite3
ROVER_API_TOKEN=<token-lungo-generato-fuori-dal-repository>
ALLOWED_ORIGINS=https://<sito-netlify>,https://<nome-https-tailscale-della-base>
```

Creare lo stesso token nell'ambiente del Rover come `BASE_API_TOKEN`; non salvarlo nel frontend o nel Git. Il demone serve HTTP, mentre la pagina Netlify deve raggiungere l'API tramite HTTPS nella tailnet. Le porte Base non devono essere inoltrate direttamente da Internet; limitare l'accesso TCP RTCM con le ACL/firewall Tailscale.

Poi caricare e avviare l'unità:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now base.service
sudo systemctl status base.service --no-pager -l
```

La procedura si applica quando si installa o si aggiorna il clone sul Raspberry. `pyserial` deve essere installato e l'utente `antenna` deve poter usare `/dev/serial0` tramite il gruppo `dialout`.

## Diagnostica

Controllare lo stato del servizio:

```bash
sudo systemctl status base.service --no-pager -l
sudo journalctl -u base.service -n 50 --no-pager
```

Verificare chi usa la seriale prima di una lettura manuale:

```bash
sudo fuser -v /dev/ttyS0
```

Con il servizio fermo e la seriale libera, la presenza di frame `D3` è compatibile con RTCM3. Una ricerca testuale di `GGA` non verifica un flusso RTCM binario. Non modificare la configurazione del ricevitore finché la variante hardware, la seriale e lo stato del servizio non sono stati verificati.

## Prossimi passaggi

1. Verificare nel sorgente locale le escape RTCM e avviare l'unità senza restart loop.
2. Verificare CRC e coordinate dal messaggio 1005/1006, oltre alla modalità/completamento survey-in.
3. Configurare `ROVER_API_TOKEN` e `ALLOWED_ORIGINS` sul Base e i parametri `BASE_*` sul Rover.
4. Confermare collegamento RTCM TCP via Tailscale e stato FIX del DA.
5. Configurare HTTPS reverse proxy Tailscale per l'API browser e distribuire il frontend statico su Netlify.

Per architettura condivisa, requisiti Netlify/Tailscale e criteri d'integrazione, vedere `boyz-terminator-main/docs/architettura-rtk-base-rover.md` nel repository Rover.

## Punto di ripresa del 3 dicembre 2026

L'Hub interroga lo stato della Base tramite HTTP. Le correzioni usate per la guida viaggiano direttamente dalla Base al Rover sul TCP 5000 e vengono verificate a bordo. Durante un blocco **Correzioni RTCM**, confronta i due lati.

```bash
# Sul Raspberry Base
systemctl is-active base.service
curl -fsS --max-time 5 http://127.0.0.1:8080/healthz

# Sul Raspberry Rover
curl -fsS --max-time 5 http://127.0.0.1:8080/api/map/telemetry |
  python3 -c 'import json,sys; print(json.dumps(json.load(sys.stdin)["rtcm"], indent=2))'
```

Sul Rover, per la riproduzione, `connected` deve essere vero e `age_seconds` al massimo 4 s. Se l'Hub mostra la Base online e il Rover riceve correzioni vecchie o assenti, controlla il collegamento Base → Rover e il journal prima di cambiare la configurazione GNSS. Per interpretare Scatter della Base servono campioni distinti con timestamp. La coordinata fissa di riferimento serve al marker della Base.

Le verifiche rimaste sulla Base riguardano il riavvio con overlayroot, la persistenza delle priorità Wi-Fi e la riconnessione su Marconi. [Guida Hub](https://github.com/st3oleg/HP-linux/blob/main/docs/hub-dispositivi.md) · [Guida Rover](https://github.com/st3oleg/boyz-terminator/blob/main/docs/riproduzione-traccia.md)

## GitHub

Aggiornare il clone con `git pull --ff-only`. Per pubblicare le modifiche:

```bash
git status --short --branch
git add README.md base_manager.py base.service
git commit -m "Aggiorna server Base RTCM e API"
git push
```

L'unità sorgente è `base.service` e va installata come `/etc/systemd/system/base.service`.
