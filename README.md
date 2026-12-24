# Hostinger Hello World Test

## Sicher testen
1. Entpacke die ZIP.
2. Lade die Datei `index.html` in ein eigenes, neues GitHub-Repository hoch.
3. Verbinde dieses Repository in Hostinger über hPanel → Websites → deine Website → Dashboard → Advanced → Git.
4. Wähle den Branch `main` und als Quellordner `./`.
5. Als Zielordner kannst du für einen getrennten Test `public_html/hello-test` verwenden. Dann ist die Seite normalerweise unter `https://deine-domain/hello-test/` erreichbar.
6. Starte Deploy. Bei späteren Pushes wird die Seite aktualisiert, sofern automatische Deployments aktiviert sind.

Achtung: Wenn du als Zielordner `public_html` verwendest, ersetzt der Test möglicherweise die dortige Website. Verwende für den Test daher einen separaten Zielordner oder eine Test-Subdomain.
