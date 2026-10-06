Cum preluam si rezolvam primul task pe GitHub 🙂
Pentru o modificare mica, cum ar fi corectarea unui link, putem face totul din browser.
1. Alegem taskul
Intram la https://github.com/infoid26/Website/issues si alegem un issue liber. La Assignees, apasam Assign yourself. Pe panoul Kanban il mutam in In progress.
2. Cream o ramura pentru modificarile noastre
Intram la https://github.com/infoid26/Website → Code.
Apasam pe selectorul main, scriem un nume, de exemplu fix/discord-link, apoi apasam Create branch.
Ramura este o versiune separata a proiectului, unde putem lucra fara sa modificam imediat site-ul public.
3. Editam codul
Verificam ca avem selectata ramura noastra. Deschidem fisierul necesar, de exemplu index.html, si apasam creionul ✏️.
Modificam doar ce tine de task. Pentru linkul Discord, corectam adresa in https://dc.infoid26.ro.
4. Salvam modificarea — Commit
Apasam Commit changes, scriem pe scurt ce am facut, de exemplu:
Corecteaza adresa Discord
Salvam pe ramura noastra, nu pe main.
5. Trimitem la verificare — Pull Request
Revenim la pagina proiectului si apasam Compare & pull request.
Daca butonul nu apare: Pull requests → New pull request.
Verificam:
- base: main
- compare: ramura noastra, de exemplu fix/discord-link
Punem un titlu si explicam ce am schimbat. In descriere putem scrie Closes #3 daca rezolvam issue-ul #3. Folosim numarul taskului nostru.
Apasam Create pull request si mutam taskul in In review.
6. Primim review
Un coleg verifica modificarile si poate cere ajustari. Daca sunt necesare, editam din nou pe aceeasi ramura si facem alt commit; modificarile apar in acelasi Pull Request.
Dupa aprobare si integrare (merge) in main, GitHub publica automat noua versiune a site-ului.
Pentru primul task, luati ceva mic. Daca va blocati, intrebati pe grup — asta e scopul proiectului, sa invatam impreuna.