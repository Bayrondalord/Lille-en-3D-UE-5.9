# Vérifier l’édition portable 69

Le ZIP de 8 940 711 578 octets est distribué sur **bayrondesign.com**. Ce dépôt public contient la documentation et les empreintes de contrôle. Aucun exécutable ni code du jeu n’y est publié.

1. Avant extraction, ouvrez PowerShell dans le dossier du téléchargement.
2. Exécutez la commande suivante et comparez les 64 caractères avec [SHA256SUMS.txt](SHA256SUMS.txt). La casse est sans importance.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Lille-Souviens-toi-Portable-x64.zip
```

```text
723b1e9356a70d536f807095aa7b21cd3e326eb0c72734b61b5b048a7d0ca3a4
```

Si l’empreinte diffère, ne lancez pas le jeu. Téléchargez une nouvelle copie depuis le site officiel. Une empreinte identique confirme que le fichier correspond à cette édition.

Le 20 décembre 2026, Microsoft Defender n’a signalé aucune menace lors de l’analyse du ZIP. Ce contrôle ne garantit pas l’absence de risque. Les deux exécutables de cette édition ne sont pas signés numériquement. Gardez les protections de Windows actives. En cas d’alerte, interrompez le lancement et [contactez BayronDesign](mailto:BayronDesign@gmail.com).
