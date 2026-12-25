# Vérifier l’édition portable 79

Le ZIP de 8 970 673 668 octets est distribué sur **bayrondesign.com**. Ce dépôt public contient la documentation et les empreintes de contrôle. Aucun exécutable ni code du jeu n’y est publié.

1. Avant extraction, ouvrez PowerShell dans le dossier du téléchargement.
2. Exécutez la commande suivante et comparez les 64 caractères avec [SHA256SUMS.txt](SHA256SUMS.txt). La casse est sans importance.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Lille-Souviens-toi-Portable-79-x64.zip
```

```text
de7daccfcb43d9b570a42b8cb36159015f26e3a18af42bb661bf50fe42269f86
```

Si l’empreinte diffère, ne lancez pas le jeu. Téléchargez une nouvelle copie depuis le site officiel. Une empreinte identique confirme que le fichier correspond à cette édition.

Le 25 décembre 2026, Microsoft Defender n’a signalé aucune menace lors de l’analyse du ZIP. Ce contrôle ne garantit pas l’absence de risque. Le [rapport VirusTotal](https://www.virustotal.com/gui/file/cfda1a8f24df004abd6a8beee4fa381a0b25dd571f8472c2b49be4dc42b9dced) concerne uniquement l’exécutable non signé `GrandPlaceLille_UE/Binaries/Win64/Lille-Souviens-toi.exe`, identifié par son SHA-256, et non le ZIP. Gardez les protections de Windows actives. En cas d’alerte, interrompez le lancement et [contactez BayronDesign](mailto:BayronDesign@gmail.com).
