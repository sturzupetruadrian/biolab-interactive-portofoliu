# BioLab Interactive

**Laborator digital de biologie pentru profesorii de gimnaziu și liceu (clasele V–XII), conform programei școlare din România.**

🌐 [biolabapp.ro](https://biolabapp.ro) · 💻 Aplicație desktop pentru Windows 10 și 11 · 🇷🇴 În limba română

> Acest depozit este o vitrină de prezentare. Codul sursă al aplicației și al site-ului este privat.

![Ecranul principal](capturi/01-acasa.png)

---

## Ce este

BioLab Interactive este o aplicație desktop folosită de profesorii de biologie la pregătirea orei și în clasă, pe proiector sau pe tabla interactivă. Reunește lecțiile, simulările, atlasul, testele și planificarea anuală într-un singur loc. Funcționează și fără internet, după activarea licenței.

Platforma are două părți:

- **Aplicația desktop.** Lecții interactive, laborator virtual, atlas biologic, teste și urmărirea progresului claselor.
- **Site-ul [biolabapp.ro](https://biolabapp.ro).** Licențe, descărcări și actualizări, contul profesorului, plus o bibliotecă publică de peste 1.500 de articole și 1.000 de teste de biologie.

## Pe scurt

| | |
|---|---|
| Lecții interactive | **249**, pe clasele V–XII, după programa școlară |
| Întrebări de evaluare | **3.075** |
| Activități și simulări de laborator | **59** |
| Intrări în atlasul biologic | **81**, cu imagini etichetate și modele 3D |
| Teste automate ale aplicației | **1.541** |

## Funcții principale

### Pentru predare

- **Unde am rămas.** Următoarea lecție a fiecărei clase, după planificarea anuală, pe o linie a anului școlar cu module și vacanțe.
- **Mod prezentare.** Lecția pe tot ecranul, cu etichete, explicații pas cu pas, desen pe ecran, notițele profesorului ascunse de clasă și modul pentru două ecrane.
- **Diagrame pas cu pas.** Etichetele se dezvăluie una câte una, în ritmul explicației.
- **Tabla verde.** O temă întunecată, gândită pentru proiectoarele din sălile de clasă luminoase.

![Tabla verde](capturi/02-tabla-verde.png)

![Lecțiile, cu coperți desenate pentru fiecare temă](capturi/03-lectii.png)

![Diagramă pas cu pas](capturi/04-diagrama-pas-cu-pas.png)

![Modul prezentare, cu notițele profesorului](capturi/05-mod-prezentare.png)

### Laborator virtual și atlas

- **Simulări interactive:** circulația sângelui, fotosinteza, fermentația, mitoza și altele, fiecare cu obiectiv și context științific.
- **Atlas biologic:** celule, organe, plante, animale și ecosisteme, cu modele 3D.

![Laboratorul virtual](capturi/06-laborator.png)

![Atlasul biologic](capturi/07-atlas.png)

### Evaluare și progres

- **Teste pe clase,** cu feedback imediat pentru exersare sau cu verificare la final, plus evaluarea inițială și cea finală.
- **Progresul fiecărei clase,** cu „ierbarul capitolelor”, care se completează pe măsură ce clasa termină capitolele.
- **Catedra mea:** notițe, materiale proprii, întrebări proprii, teste construite de profesor, clase și elevi, plus lansarea rapidă la clasă.

![Teste și evaluări](capturi/08-teste.png)

![Progres și ierbarul capitolelor](capturi/09-progres.png)

![Catedra mea](capturi/10-catedra.png)

### În plus

- **AI Biology Tutor:** un asistent pentru biologie, care poate rula și local, pe calculatorul profesorului.
- **Confidențialitate:** rezultatele și notițele rămân pe calculatorul profesorului.
- **Actualizări automate,** semnate digital și verificate înainte de instalare.

## Tehnologii

**Aplicația desktop**
- Electron, React 19, TypeScript, Vite
- SQLite pentru datele locale
- Three.js pentru modelele 3D
- Vitest și Playwright pentru teste
- Ferestre izolate (sandbox), conținut doar local și actualizări cu semnătură proprie

**Site-ul**
- PHP 8.4 și MySQL, fără framework, cu un nucleu propriu
- Licențiere individuală și pentru școli, plăți și facturare
- Verificare în doi pași, Content Security Policy strict și protecție CSRF
- Biblioteca publică de articole și teste, optimizată pentru căutarea Google

## Licențe

- **Profesor:** 25 lei pe lună
- **Școală:** 199 lei pe an școlar, pentru toți profesorii școlii
- **Perioadă de probă:** 7 zile, gratuit

Detalii pe [biolabapp.ro](https://biolabapp.ro).

---

© 2026 BioLab Interactive. Toate drepturile rezervate. Capturile de ecran și textele din acest depozit nu pot fi refolosite fără acord.
