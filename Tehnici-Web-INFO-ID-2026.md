<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Structura website-ului INFO ID 2026</span></h1><p><span>Construim website-ul grupei după modelul </span><code><span>exemplu_cofetarie_19_oct</span></code><span>, pentru a exersa materia de la Tehnici Web. Începătorii implementează cerințe prin pull requests, iar avansații pregătesc issues și fac review.</span></p><p><span>Păstrăm separarea din exemplul profesoarei: </span><strong><span>pagini, fragmente comune, CSS, SCSS, JavaScript, imagini și date</span></strong><span>. Introducem fiecare parte când ajungem la etapa respectivă.</span></p><h2><span>1. Structura proiectului</span></h2><pre><code><span>Website/
├── index.html                       # Pagina principală în etapa HTML/CSS
├── CNAME                            # Configurarea domeniului existent
│
├── index.js                         # Serverul, introdus în etapa Node.js
├── package.json                     # Configurarea proiectului și pachetele
├── package-lock.json                # Versiunile instalate ale pachetelor
├── readme-bd.txt                     # Instrucțiuni pentru baza de date
├── resurse.sql                      # Propunere: datele resurselor de studiu
│
├── views/
│   ├── fragmente/
│   │   ├── head.ejs                 # Metadate și resurse comune
│   │   ├── header.ejs               # Meniu și antet
│   │   └── footer.ejs               # Subsol
│   │
│   └── pagini/
│       ├── index.ejs                # Pagina principală
│       ├── despre.ejs               # Despre grupă și proiect
│       ├── resurse.ejs              # Lista resurselor de studiu
│       ├── resursa.ejs              # Detaliile unei resurse
│       └── eroare.ejs               # Pagina de eroare
│
├── resurse/
│   ├── css/
│   │   ├── general.css              # Stiluri generale și aranjarea paginii
│   │   ├── general1000.css          # Adaptări până la 1000 px
│   │   ├── general700.css           # Adaptări până la 700 px
│   │   ├── nav.css                  # Meniul principal
│   │   ├── nav1000.css              # Meniu până la 1000 px
│   │   ├── nav700.css               # Meniu până la 700 px
│   │   ├── orar.css                 # Tabelul orarului
│   │   ├── faq.css                  # Întrebări frecvente
│   │   ├── video.css                # Conținut video
│   │   ├── galerie-statica.css
│   │   ├── galerie-statica-500.css
│   │   ├── resurse.css              # Lista resurselor de studiu
│   │   ├── resursa.css              # Detaliile unei resurse
│   │   ├── eroare.css
│   │   └── customizare_bootstrap.css
│   │
│   ├── scss/
│   │   ├── nav1.scss
│   │   └── customizare_bootstrap.scss
│   │
│   ├── js/
│   │   ├── tema.js
│   │   ├── schimba_tema.js
│   │   ├── cookies.js
│   │   └── resurse.js               # Filtrare și sortare
│   │
│   ├── json/
│   │   ├── galerie.json
│   │   └── erori.json
│   │
│   ├── imagini/
│   │   ├── favicon/
│   │   ├── galerie/
│   │   ├── erori/
│   │   └── resurse/
│   │
│   └── video/
│       └── tracks/                 # Subtitrări
│
└── backup/                         # Copii CSS generate de server</span></code></pre><p><span>Aceasta reproduce organizarea principală a exemplului, cu următoarele adaptări tematice propuse:</span></p>
Exemplul profesoarei | Website-ul grupei
-- | --
produse.ejs | resurse.ejs
produs.ejs | resursa.ejs
produse.css | resurse.css
produs.css | resursa.css
produse.js | resurse.js
prajituri.sql | resurse.sql

<p><strong><span>Nu implementăm toate etapele simultan.</span></strong><span> De exemplu, extragerea meniului în </span><code><span>header.ejs</span></code><span> se face după ce meniul HTML există și începe etapa EJS.</span></p><p><code><span>index.html</span></code><span> este pagina de lucru în etapa statică. După trecerea la server, pagina principală este </span><code><span>views/pagini/index.ejs</span></code><span>; cele două nu se sincronizează automat.</span></p><h2><span>4. Ce pregătesc avansații înainte de issues</span></h2><p><span>Avansații stabilesc împreună:</span></p><ul><li><p><span>etapa curentă și funcționalitățile deja terminate;</span></p></li><li><p><span>denumirile secțiunilor, ID-urilor și claselor comune;</span></p></li><li><p><span>structura minimă pe care lucrează colegii;</span></p></li><li><p><span>dependențele dintre issues;</span></p></li><li><p><span>criteriile prin care se verifică fiecare rezultat.</span></p></li></ul><p><span>Issues care modifică aceeași zonă din </span><code><span>index.html</span></code><span> se planifică pe rând. Modificările în meniul comun și în </span><code><span>general.css</span></code><span> trebuie coordonate.</span></p><h2><span>5. Model pentru un issue</span></h2><p><strong><span>Titlu:</span></strong><span> Adaugă secțiunea „Întrebări frecvente”</span></p><p><strong><span>Scop:</span></strong><span> Vizitatorul poate deschide întrebări și citi răspunsurile.</span></p><p><strong><span>Dependență:</span></strong><span> Structura principală a paginii este deja integrată.</span></p><p><strong><span>Fișier:</span></strong><span> </span><code><span>index.html</span></code><span> în etapa statică sau </span><code><span>views/pagini/index.ejs</span></code><span> după conversie. Issue-ul trebuie să precizeze exact varianta curentă.</span></p><p><strong><span>Cerințe:</span></strong></p><ul><li><p><span>Adaugă secțiunea în locul stabilit.</span></p></li><li><p><span>Folosește un titlu </span><code><span>h2</span></code><span>.</span></p></li><li><p><span>Adaugă trei întrebări folosind </span><code><span>details</span></code><span> și </span><code><span>summary</span></code><span>.</span></p></li><li><p><span>Folosește conținutul aprobat în issue.</span></p></li><li><p><span>Respectă ID-ul stabilit pentru legătura din meniu.</span></p></li></ul><p><strong><span>Criterii de acceptare:</span></strong></p><ul><li><p><span>Fiecare întrebare se deschide și se închide.</span></p></li><li><p><span>Legătura din meniu ajunge la secțiune.</span></p></li><li><p><span>Secțiunile existente funcționează în continuare.</span></p></li><li><p><span>PR-ul conține numai modificările necesare issue-ului.</span></p></li></ul><p><span>Stilizarea FAQ poate avea un issue separat, după integrarea structurii HTML.</span></p><h2><span>6. Reguli pentru implementare și review</span></h2><ol start="1"><li><p><span>Fiecare issue are un branch și un pull request.</span></p></li><li><p><span>Branch-ul pornește din versiunea actualizată a lui </span><code><span>main</span></code><span>.</span></p></li><li><p><span>Autorul verifică pagina și modificările din „Files changed” înainte de review.</span></p></li><li><p><span>Nu se redenumesc variabile, funcții, ID-uri sau clase existente fără acord.</span></p></li><li><p><span>Reviewerul verifică cerințele, funcționarea și integrarea cu restul paginii.</span></p></li><li><p><span>Observațiile de review explică problema și motivul corecturii, astfel încât autorul să învețe.</span></p></li><li><p><span>Conflictele se rezolvă verificând ambele variante, fără acceptarea automată a tuturor modificărilor.</span></p></li></ol><p><span>Scopul fiecărui issue este ca autorul să poată explica atât ce a implementat, cât și cum funcționează.</span></p></body></html><!--EndFragment-->
</body>
</html>