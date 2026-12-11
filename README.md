# JeszczeRazGames

Prosta, statyczna strona dewelopera hostowana przez GitHub Pages.

## Publikacja

1. Zintegruj tę zmianę z gałęzią `main` i wypchnij commit.
2. W GitHubie otwórz **Settings → Pages** i jako źródło wdrożenia wybierz **GitHub Actions**.
3. Po zakończeniu workflow **Deploy static site to GitHub Pages** strona będzie dostępna pod adresem:
   <https://kubazahradnik.github.io/jrg-developer-site/>

Workflow publikuje `index.html` oraz polityki prywatności gier (`golab-nad-slaskiem/privacy/`, `zarzecze/privacy/`); pliki dokumentacji i konfiguracji nie trafiają na stronę. Każdy kolejny push do `main` uruchomi ponowne wdrożenie.
