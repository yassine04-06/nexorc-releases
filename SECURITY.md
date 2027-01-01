# Security

## Report a problem

Please report security problems in private: **[Report a vulnerability](https://github.com/yassine04-06/nexorc-releases/security/advisories/new)**.
Say what happens, how to reproduce it and which version you use. Never include real passwords, addresses or client names.
Only the latest version gets fixes.

## How data are protected

- Passwords, SSH keys, 2FA secrets, client files and recorded sessions are encrypted on your PC with AES-256-GCM. The key comes from the master password through Argon2id (64 MiB) and is never saved.
- There is no Deskteca server that receives your data, no account and no usage statistics.

## Known limits

- Names, addresses, user names, connection notes, saved commands and the activity log are **not** encrypted. Use BitLocker on a laptop.
- Whoever can change the files of your Windows account could alter the address of a server or replace the program itself. No application can protect against its own user account.
- Remote Desktop accepts the certificate of a server by itself at the first connection, and warns if it changes later.
- The installer is not signed, and the program has not been audited by an independent company.

Full list of what leaves the PC: [Security page](https://nexorc-dusky.vercel.app/en/security).

---

# Sicurezza

Segnala i problemi di sicurezza in privato: **[Segnala un problema](https://github.com/yassine04-06/nexorc-releases/security/advisories/new)**.
Scrivi cosa succede, come rifarlo e che versione usi. Non mettere password, indirizzi o nomi di clienti veri.
Cosa è protetto, cosa no e cosa esce dal PC: [pagina Sicurezza](https://nexorc-dusky.vercel.app/sicurezza).
