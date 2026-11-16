# Build e rilascio

Questa pagina spiega come generare la cartella della mod, installarla in locale per provarla e pubblicare una nuova versione su GitHub.

## Struttura della mod

Il gioco ha bisogno solo di questi file:

```
StoneCutterOutput/
├── ModInfo.json
├── Preview.png
└── Data/
    └── Models/
        ├── DigMarkers.json
        └── Production.json
```

Gli altri file del repository (`build.ps1`, `README.md`, `.github/`, ecc.) non fanno parte della mod e non vanno copiati nella cartella del gioco.

## Cartella Mods del gioco

Going Medieval carica le mod locali da:

```
%USERPROFILE%\Documents\Foxy Voxel\Going Medieval\Mods
```

> La cartella `AppData\LocalLow\Foxy Voxel\Going Medieval\Mods` **non** viene letta dal gioco per le mod locali. Le mod del Workshop si trovano invece in `steamapps\workshop\content\1029780\`.

Il repository resta nella propria cartella di progetto. Per provare la mod, lo script ne copia una versione pulita nella cartella Mods del gioco.

## Script `build.ps1`

Lo script:

1. controlla che `ModInfo.json`, `Preview.png` e `Data/` esistano;
2. verifica che tutti i file JSON siano validi;
3. crea la cartella della mod in `dist\StoneCutterOutput`;
4. a richiesta, crea lo zip e/o installa la mod nel gioco.

La cartella `dist/` è esclusa da git.

### Comandi

| Comando | Risultato |
|---|---|
| `powershell -ExecutionPolicy Bypass -File .\build.ps1` | Crea `dist\StoneCutterOutput` |
| `powershell -ExecutionPolicy Bypass -File .\build.ps1 -Install` | Crea la build e la copia nella cartella Mods del gioco |
| `powershell -ExecutionPolicy Bypass -File .\build.ps1 -Zip` | Crea la build e `dist\StoneCutterOutput.zip` |
| `powershell -ExecutionPolicy Bypass -File .\build.ps1 -Install -Zip` | Fa tutto: build, zip e installazione |

### Parametri

| Parametro | Default | Descrizione |
|---|---|---|
| `-Install` | — | Copia la mod nella cartella Mods del gioco, sostituendo la versione precedente |
| `-Zip` | — | Crea anche l'archivio zip in `dist\` |
| `-FolderName` | `StoneCutterOutput` | Nome della cartella della mod |
| `-ModsPath` | `Documenti\Foxy Voxel\Going Medieval\Mods` | Percorso alternativo della cartella Mods |

`-ExecutionPolicy Bypass` serve solo se Windows blocca l'esecuzione degli script PowerShell.

### Provare una modifica

1. Modifica i JSON in `Data/Models/`.
2. Esegui `.\build.ps1 -Install`.
3. Riavvia il gioco. Le modifiche ai JSON vengono lette solo all'avvio.
4. Usa nuovi ordini di estrazione e produzione: quelli creati prima della modifica possono mantenere i vecchi valori.

## Pubblicare una nuova versione

Le release vengono create in automatico da GitHub Actions (`.github/workflows/release.yml`) quando si pusha un tag che inizia con `v`.

### Procedura

1. Aggiorna `modVersion` in `ModInfo.json` (es. da `1.0.0` a `1.0.1`). Se serve, aggiorna anche `gameVersion`.
2. Prova la mod in locale con `.\build.ps1 -Install`.
3. Fai il commit delle modifiche:

   ```powershell
   git add .
   git commit -m "versione 1.0.1: descrizione delle modifiche"
   ```

4. Crea il tag con **la stessa versione** di `modVersion`, preceduta da `v`:

   ```powershell
   git tag v1.0.1
   ```

5. Pusha il branch e il tag:

   ```powershell
   git push origin main v1.0.1
   ```

6. Segui l'esecuzione nella tab **Actions** del repository. Al termine la release compare in **Releases**.

### Cosa fa il workflow

1. Avvia una macchina Windows su GitHub.
2. Controlla che il tag (es. `v1.0.1`) corrisponda a `modVersion` in `ModInfo.json`. Se non corrisponde, si ferma.
3. Esegue `build.ps1 -Zip`, che verifica anche i JSON.
4. Rinomina l'archivio in `StoneCutterOutput-<tag>.zip`.
5. Pubblica la release `More Mining & Masonry Output <tag>` con lo zip allegato.

Lo zip contiene la cartella `StoneCutterOutput/`: basta estrarlo nella cartella Mods del gioco.

### Numerazione delle versioni

| Tipo di modifica | Esempio |
|---|---|
| Correzione o ritocco dei valori | `1.0.0` → `1.0.1` |
| Nuove risorse o ricette modificate | `1.0.1` → `1.1.0` |
| Modifiche importanti o incompatibili | `1.1.0` → `2.0.0` |

## Risoluzione problemi

### Il workflow fallisce con "Il tag non corrisponde a modVersion"

Il tag è stato creato senza aggiornare `ModInfo.json`, oppure con un numero diverso. Elimina il tag, correggi e ricrealo:

```powershell
git tag -d v1.0.1
git push origin --delete v1.0.1
# correggi modVersion in ModInfo.json, poi:
git commit -am "corretta modVersion"
git tag v1.0.1
git push origin main v1.0.1
```

### Il workflow fallisce con "JSON non valido"

Un file JSON ha un errore di sintassi (virgola mancante o in più, parentesi o virgolette non chiuse). Il messaggio indica il file. Correggilo, verificalo con `.\build.ps1` in locale ed elimina e ricrea il tag come sopra.

### La release esiste già o è sbagliata

Il workflow non sovrascrive una release esistente. Per ripubblicare la stessa versione:

1. elimina la release da GitHub (**Releases** → release → **Delete**);
2. elimina il tag locale e remoto (comandi sopra);
3. ricrea e pusha il tag.

In alternativa, pubblica una nuova versione (es. `v1.0.2`).

### La mod non compare nel gioco

- Controlla che la cartella sia in `Documenti\Foxy Voxel\Going Medieval\Mods\StoneCutterOutput` e che contenga direttamente `ModInfo.json`. Non deve esserci una cartella in più, per esempio `StoneCutterOutput\StoneCutterOutput\`.
- Abilita la mod dal menu **Mods** del gioco.
- Controlla il log del gioco in `%USERPROFILE%\AppData\LocalLow\Foxy Voxel\Going Medieval\Player.log` e cerca `More Mining & Masonry Output`.
