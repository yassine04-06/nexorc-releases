<img src="logo.png" width="160" alt="Logo di Deskteca">

# Deskteca

*Si chiamava NexoRC 3.0.* · [English below](#english)

Programma per Windows che riunisce in un posto solo le connessioni ai server e agli apparati dei
clienti: SSH, desktop remoto (RDP), VNC, SFTP/FTP, Telnet, seriale, pannelli web, Proxmox, Docker e
VPN, con schede cliente, mappe e schemi di rete.

**[Sito di Deskteca](https://nexorc-dusky.vercel.app)**: funzioni, guide e [modello Excel per gli indirizzi IP](https://nexorc-dusky.vercel.app/modello-excel-indirizzi-ip).

## Installare

1. Scarica **[Deskteca-setup.exe](https://github.com/yassine04-06/nexorc-releases/releases/latest/download/Deskteca-setup.exe)**.
2. Aprilo. Il programma non è firmato, quindi Windows può mostrare un avviso: scegli
   **Ulteriori informazioni**, poi **Esegui comunque**.
3. Al primo avvio scegli la password principale. **Conservala bene: senza, i dati non si possono recuperare.**

Serve Windows 10 o 11 a 64 bit. Non servono i diritti di amministratore.

## Da sapere

- Le password salvate restano cifrate sul tuo computer.
- Il programma trova da solo gli aggiornamenti e chiede prima di installarli.
- Hai NexoRC 3.0? Premi "Cerca aggiornamenti": Deskteca lo sostituisce e i dati restano dove sono.

## Controllare il file

SHA-256 dell'installatore:

```
9a237a727e3d8738cb030e20e02bf09263ddd6558aa8e79abc1f444f2c98336f
```

## Problemi di sicurezza

Segnalali in privato: [Segnala un problema](https://github.com/yassine04-06/nexorc-releases/security/advisories/new).

I componenti di terze parti e le loro licenze sono in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

---

# English

Deskteca is a Windows program that keeps all your clients' connections in one place: SSH, Remote
Desktop (RDP), VNC, SFTP/FTP, Telnet, serial, web panels, Proxmox, Docker and VPN, with client files,
network maps and diagrams. The interface is in English and Italian. It was called NexoRC 3.0.

**[Deskteca website](https://nexorc-dusky.vercel.app/en)**: features, guides and an [Excel template for IP addresses](https://nexorc-dusky.vercel.app/en/ip-address-excel-template).

## Install

1. Download **[Deskteca-setup.exe](https://github.com/yassine04-06/nexorc-releases/releases/latest/download/Deskteca-setup.exe)**.
2. Open it. The program is not signed, so Windows may show a warning: choose **More info**, then **Run anyway**.
3. At the first start choose the master password. **Keep it safe: without it the data cannot be recovered.**

You need 64-bit Windows 10 or 11. No administrator rights are needed.

## Good to know

- Saved passwords stay encrypted on your computer.
- The program looks for updates by itself and asks before installing them.
- To check the file, compare its SHA-256 with the one written above. In PowerShell: `Get-FileHash .\Deskteca-setup.exe`

## Security problems

Report them in private: [Report a vulnerability](https://github.com/yassine04-06/nexorc-releases/security/advisories/new).
Third-party components and their licences are in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
