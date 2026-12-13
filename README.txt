LIST DLA CIEBIE – Version 2

Enthalten:
- index.html: neue Buchseite mit den vorläufigen Kapiteln Anfang, Erinnerungen, Bilder und Schluss.
- editor.html: lokale Schreibwerkstatt mit drei Textbereichen, einfacher Formatierung, Bild- und Musik-Upload.
- README.txt: diese Anleitung.

WICHTIG:
1. Behalte dein vorhandenes linocut-wolves.png.
2. Lade die neue index.html und editor.html in dein GitHub-Repository hoch und ersetze die alte index.html.
3. Die vorhandene letter.enc.json bleibt zunächst bestehen. Die neue Website kann den alten Testbrief weiterhin öffnen.
4. Öffne editor.html lokal auf deinem Mac, nicht über die veröffentlichte Website.
5. Schreibe erst einen neuen Testbrief. Nutze das Passwort, das du später auch verwenden möchtest.
6. Erzeuge eine neue letter.enc.json. Lade sie erst nach einem erfolgreichen Test hoch und ersetze damit die alte Testdatei.
7. Bilder und Musik werden in der verschlüsselten Datei eingebettet. Große Dateien können die Ladezeit erhöhen.

Sicherheit:
GitHub Pages ist öffentlich. index.html, editor.html, das Wolfsbild und letter.enc.json können von jedem abgerufen werden. Der Briefinhalt einschließlich eingebetteter Bilder und Musik wird im Browser mit AES-256-GCM verschlüsselt; der Schlüssel wird aus dem Passwort mit PBKDF2-SHA-256 abgeleitet. Teile das Passwort separat vom Link. Bewahre eine lokale Kopie der verschlüsselten Datei auf.
Der Editor ist ein einfacher erster visueller Editor, kein vollständiger Word-Ersatz. Verwende vor dem echten Brief unbedingt Testdaten und prüfe auf einem zweiten Gerät/Browser.
