# JeszczeRazGames

Prosta, statyczna strona dewelopera hostowana przez GitHub Pages.

## Publikacja

1. Zintegruj tę zmianę z gałęzią `main` i wypchnij commit.
2. W GitHubie otwórz **Settings → Pages** i jako źródło wdrożenia wybierz **GitHub Actions**.
3. Po zakończeniu workflow **Deploy static site to GitHub Pages** strona będzie dostępna pod adresem:
   <https://kubazahradnik.github.io/jrg-developer-site/>

Workflow publikuje `index.html`, `polityka-prywatnosci/` (dostępną pod `/polityka-prywatnosci/`) oraz polityki prywatności aplikacji (`golab-nad-slaskiem/privacy/`, `zarzecze/privacy/`, `szlabanoff/privacy/`); pliki dokumentacji i konfiguracji nie trafiają na stronę. Każdy kolejny push do `main` uruchomi ponowne wdrożenie.

## Polityka prywatności

Strona `polityka-prywatnosci/index.html` zawiera na razie szkielet z treścią zastępczą. Każdy fragment do podmiany jest oznaczony komentarzem `TREŚĆ DO UZUPEŁNIENIA` i klasą `placeholder`. Po wstawieniu docelowego tekstu usuń baner wersji roboczej (`.draft-notice`) oraz meta `robots` z `noindex`.
