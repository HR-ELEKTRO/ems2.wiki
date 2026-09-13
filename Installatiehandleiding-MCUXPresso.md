# VS Code installeren

[Download](https://code.visualstudio.com/) en installeer Visual Studio Code (VS Code). Accepteer de "License Agreement" en druk herhaaldelijk op Next. Je kunt alle standaardinstellingen accepteren. 

# MCUXpresso extensie installeren

Open VS Code via het startmenu. 
- Druk op "Continue without Signing In", selecteer jouw gewenste thema en kies "Get Started"
- Druk op het extensies symbool, en zoek naar mcuxpresso, druk op install bij de "MCUXpresso for VS Code" extensie. Druk op "Trust Publishers & Install"

![MCUXpresso for VS Code-extensie zoeken en installeren](mcuxpresso-extensie-installeren.png)

Rechtsonderin verschijnt de vraag of je de Installer wilt downloaden. Druk op "Download"

![Vraag om de MCUXpresso Installer te downloaden](mcuxpresso-installer-downloaden.png)

Nu willen we de installer openen. 
- Misschien wordt gemeld dat een aantal programma's missen. Druk dan op "Open Installer"
- of druk op het nieuwe X symbooltje aan de linker kant van VS Code, en klik daar op "Open MCUXpresso Installer".

![Melding over ontbrekende programma's voor MCUXpresso](mcuxpresso-ontbrekende-programmas.png)

Selecteer de volgende items door erop te klikken:
- MCUXpresso SDK Developer
- ARM GNU Toolchain
- Standalone Toolchain
- LinkServer (deze heeft adminrechten nodig)
- MCUXpresso Config Tools (deze heeft adminrechten en een NXP account nodig, kun je eventueel later installeren)

Druk op install.

![MCUXpresso Installer met geselecteerde softwarecomponenten](mcuxpresso-software-selecteren.png)

Sluit VS Code, open het opnieuw. 

Om te controleren of VSCode alles kan vinden: open een terminal met CTRL + ~ en typ

``` 
cmake --version
```

Als cmake niet wordt gevonden kun je de computer even herstarten. VS Code wilt soms niet de systeem-paden opnieuw ophalen.

# MCUXpresso project-duplicator extensie

Omdat de mcuxpresso extensie niet de optie heeft om projecten makkelijk te dupliceren, is een kleine extensie gebouwd. Deze installeer je als volgt:

- Download [deze extensie](mcuxpresso-project-duplicator-0.4.0.vsix)
- Ga in VS Code naar het extensielijstje door helemaal links op het juiste icoon te klikken of CTRL+SHIFT+X te gebruiken
- Druk op de drie puntjes (rechtsboven de extensielijst) en dan "Install from VSIX...."
- Selecteer het eerder gedownloade vsix bestand, en klik op install

![Voorbeeld vsix installeren](mcuxpresso_project_duplicator.png)