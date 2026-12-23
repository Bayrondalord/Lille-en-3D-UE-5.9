# Vérifier l’édition portable 75

Le ZIP de 8 959 954 971 octets est distribué sur **bayrondesign.com**. Ce dépôt public contient la documentation et les empreintes de contrôle. Aucun exécutable ni code du jeu n’y est publié.

1. Avant extraction, ouvrez PowerShell dans le dossier du téléchargement.
2. Exécutez la commande suivante et comparez les 64 caractères avec [SHA256SUMS.txt](SHA256SUMS.txt). La casse est sans importance.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Lille-Souviens-toi-Portable-75-x64.zip
```

```text
2cad5e404a2185c318664892fd4311e434894954d735af73ebdc4d78ea44decf
```

Si l’empreinte diffère, ne lancez pas le jeu. Téléchargez une nouvelle copie depuis le site officiel. Une empreinte identique confirme que le fichier correspond à cette édition.

Le 23 décembre 2026, Microsoft Defender n’a signalé aucune menace lors de l’analyse du ZIP. Ce contrôle ne garantit pas l’absence de risque. Les deux exécutables de cette édition ne sont pas signés numériquement. Gardez les protections de Windows actives. En cas d’alerte, interrompez le lancement et [contactez BayronDesign](mailto:BayronDesign@gmail.com).
