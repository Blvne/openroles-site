# openroles-site

Minimalistyczna, 1-ekranowa wizytówka B2B dla [openroles.software](https://openroles.software), hostowana na GitHub Pages (czysty HTML/CSS/vanilla JS, bez build stepu).

## Pliki w repozytorium

- `index.html` — samowystarczalna strona z przełącznikiem `EN / PL / DE` i kopiowaniem adresu e-mail
- `CNAME` — konfiguracja domeny własnej (`openroles.software`)

## Publikacja na nowym publicznym repozytorium `Blvne/openroles-site`

1. Utwórz nowe, **puste publiczne** repozytorium `openroles-site` na koncie GitHub `Blvne` (bez inicjalizacji README, `.gitignore` ani licencji).
2. W folderze `openroles-site` wykonaj:

```bash
git branch -M main
git remote add origin https://github.com/Blvne/openroles-site.git
git push -u origin main
```

3. W ustawieniach repozytorium na GitHubie przejdź do **Settings → Pages**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` / `/ (root)`
   - **Custom domain:** `openroles.software` (powinno wczytać się automatycznie z pliku `CNAME`)
   - Po propagacji DNS zaznacz **Enforce HTTPS**.
