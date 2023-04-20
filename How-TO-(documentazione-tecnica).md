# Server install
## Cosa si intende per server
La parte server viene installata come servizio, che si tratti del gateway, dell'autenticazione o del server di gioco; questo perché solitamente rimane sempre attivo, viene riavviato automaticamente in caso di problemi ed è ottimizzato rispetto al normale avvio da desktop environment tramite doppio click.<br>
Solitamente, a seconda del sistema operativo dell'host, si riesce a controllare le risorse e le preferenze in maniera più granulare, ad esempio il comportamento in caso di arresto improvviso, in che ordine temporale avviare il servizio, a quale altro servizio legarlo etc. etc.<br>
Ovviamente puoi sempre avviarlo con un doppio click ;-)<br>
## LINUX (with systemd)
Consiglio una distribuzione Linux senza Desktop Environmenment, personalmente utilizzo Ubuntu server lts<br>
Potreste utilizzare il seguente script systemd per avviare un server Chimèra:<br>
`sudo nano /etc/systemd/system/chimera_gw_server`<br>
Riempire il file con questo testo (avendo cura di MODIFICARE user e userGroup con i vostri).

`Description=Chimera gateway server under Godot Engine`<br>
`After=network.target`<br>
`Wants=network.target`<br>
`StartLimitIntervalSec=0`<br>
`[Service]`<br>
`Type=simple`<br>
`Restart=always`<br>
`RestartSec=1`<br>
`User=user`<br>
`Group=userGroup`<br>
`WorkingDirectory=path`<br>
`ExecStart=path/gw.sh -v`<br>
`SyslogIdentifier=ChimeraGW`<br>
`StandardOutput=journal`<br>
`StandardError=journal`<br>
`[Install]`<br>
`WantedBy=multi-user.target`<br>
Salvare e chiudere.

Aggiornare il demone systemd sui cambiamenti effettuati:<br>
`sudo systemctl daemon-reload`

Provare ad avviare il server con:<br>
`sudo systemctl start chimera_gw_server`

Se tutto funziona rendere permanenti le modifiche con:<br>
`sudo systemctl chimera_gw_server enable`

Fatto questo modo potete vedere il log utilizzando journal:
`journalctl -u chimera_gw_server`

In tutte le operazioni qui sopra il tasto TAB vi è amico per l'auto completamento ;-)