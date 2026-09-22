# Accounts

## Anmelden

**Accounts → Account hinzufügen** öffnet die offizielle Microsoft-Anmeldung in deinem Browser. Nach der Anmeldung geht es im Launcher automatisch weiter.

- Dein Passwort gibst du **nur bei Microsoft** ein – der Launcher sieht es nie.
- Alternativ: **Mit Code anmelden** – du gibst einen Code auf microsoft.com/link ein (praktisch, wenn der Browser-Weg nicht klappt).

## Mehrere Accounts

Du kannst beliebig viele Accounts hinzufügen und mit einem Klick wechseln. Der aktive Account wird beim Spielstart verwendet.

## Sicherheit

- Anmeldung nur über den offiziellen OAuth-Weg von Microsoft (PKCE).
- Tokens werden mit **Windows DPAPI** verschlüsselt gespeichert – eine kopierte `accounts.json` ist auf einem anderen PC wertlos.
- Es gibt **keinen Offline- oder Cracked-Modus**. Du brauchst ein Konto, das Minecraft besitzt.

## Probleme

| Meldung | Lösung |
|---|---|
| „Zu diesem Microsoft-Konto gibt es noch kein Xbox-Profil“ | Einmal auf xbox.com anmelden und ein Profil anlegen |
| „Dieses Konto besitzt Minecraft: Java Edition nicht“ | Mit dem Konto anmelden, mit dem das Spiel gekauft wurde |
| „…noch kein Minecraft-Profil“ (Game Pass) | Einmal im offiziellen Launcher anmelden und einen Namen festlegen |
| Kinderkonto | Muss von einem Erwachsenen zu einer Microsoft-Familie hinzugefügt werden |
