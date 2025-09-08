# POC Veridion — Rezoluția entităților & QC
## Ce am făcut:
1.Am încărcat și analizat tabelul cu candidați (mai multe potriviri posibile pentru fiecare companie).

2.Am construit un scor compozit de potrivire bazat pe:
similaritatea numelui (inclusiv aliasuri legale și comerciale, după normalizare),
bonus pentru potrivirea țării (cod ISO / nume),
bonus pentru potrivirea orașului,
bonus dacă domeniul website-ului conține numele companiei.

3.Am selectat candidatul cu scorul cel mai mare pentru fiecare companie și am aplicat un prag pentru a marca Matched sau Unmatched.

4.Am făcut verificări de calitate (QC) pe rezultate:
identificarea entităților duplicate (același veridion_id pentru mai multe companii input),
câmpuri critice lipsă (țară, website, nume),
verificări simple de validitate (ex. intervale pentru year_founded).

5.Am generat livrabilele finale:
resolved_companies.csv — mapping final cu scoruri și status,
er_qc_summary.txt — sumar și eventuale probleme de calitate,
grafice pentru status și nivelul de încredere (confidence).

## Cum se interpretează rezultatele:
- composite_score este între [0,1]. Prag folosit: 0.62 (peste 0.80 = încredere ridicată).
- resolution_status:
    Matched = potrivire validă
    Unmatched = nu există candidat potrivit
- Dacă același veridion_id apare la mai multe inputuri -> indică duplicate în baza de date a clientului.
