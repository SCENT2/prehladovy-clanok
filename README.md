# SCENT · Stealth Characters Enhanced by Neural Training

**Mykhailo Kharyna a Adam Jaroška**

Metódy inžinierskej práce, FIIT STU v Bratislave, zimný semester 2026/27

Zlodej má v našej hre 90 sekúnd na to, aby v bludisku pozbieral tri predmety a ušiel cez bránu. Nás zaujímalo, čo spraví príšera, keď ho stratí z dohľadu. Oplatí sa jej vrátiť tam, kde ho naposledy videla alebo počula?

Takto chytila zlodeja v 125 zo 400 hier proti botovi. Keď sa na rovnakých mapách riadila odhadom polohy zo siete *nose*, chytila ho 261-krát.

[Ako sme to merali](cvicenia/README.md) · [Výsledky po jednotlivých hrách](cvicenia/porovnanie.csv)

## Projekt

| Verzia | Dokumenty | Archív z AIS |
| --- | --- | --- |
| [**Projekt a jeho súčasti**](finalna-verzia/) | [Prehľadový článok](finalna-verzia/clanok.pdf) · [VV-A až VV-E](finalna-verzia/form-vv-a-e.pdf) · [VV-F](finalna-verzia/vv-f.pdf) | [SCENT_final.zip](finalna-verzia/SCENT_final.zip) |
| [Prezentácia](prezentacia/) | [Slajdy](prezentacia/presentation.pdf) · [Beamer](prezentacia/presentation.tex) | [SCENT_prezentacia.zip](prezentacia/SCENT_prezentacia.zip) |
| [Predbežná verzia](predbezna-verzia/) | [Článok](predbezna-verzia/clanok.pdf) · [VV-A až VV-E](predbezna-verzia/form-vv-a-e.pdf) · [VV-F](predbezna-verzia/vv-f.pdf) | [SCENT-draft.zip](predbezna-verzia/SCENT-draft.zip) |
| Zameranie projektu | [Názov, akronym a anotácia](zameranie/zameranie.pdf) · [LaTeX](zameranie/zameranie.tex) | Prepis z Adamovej snímky |

V prezentácii na GitHube sme zmenšili schému a upravili popis na 10. snímke, aby ho nezakrývala päta. [Pôvodné PDF](https://github.com/SCENT2/prehladovy-clanok/blob/d6952600a13d0ab62aac82f7dd17afa099c6643e/prezentacia/presentation.pdf) je aj v archíve z AIS.

K finálnej verzii patria [zdrojový text článku](finalna-verzia/clanok.tex), [literatúra](finalna-verzia/literatura.bib), [schéma v UMLete](finalna-verzia/figures/architecture.uxf), [rozpočet](finalna-verzia/tables/budget.xlsx) a [výsledky ligy](finalna-verzia/tables/league.xlsx).

## Cvičenia

- **2 · LaTeX a BibTeX** — [Prečo sa zlodejovi oplatilo čakať](cvicenia/example.pdf) ([coursepaper](cvicenia/example.tex), [vložený text](cvicenia/novy.tex), [bibliografia](cvicenia/literatura.bib)).
- **3 · Git** — [Zlúčenie vetvy predbeznaVerzia](https://github.com/SCENT2/prehladovy-clanok/pull/1) a [článok, ktorý odporučil Adam](https://github.com/SCENT2/prehladovy-clanok/blob/recomendedLiterature/literatura.txt).
- **3 a 4 · Diagramy a sadzba** — [Dvojstĺpcový článok](cvicenia/clanok.pdf) ([LaTeX](cvicenia/clanok.tex)), [diagram tried](cvicenia/first_diagram.uxf), [stavový diagram](cvicenia/second_diagram.uxf) a [schéma v TikZ](cvicenia/rozhodovanie.tex).
- **4 · Matica a postupnosť** — [Rovnice vo Worde a porovnanie s LaTeXom](cvicenia/matica-a-postupnost.docx). V článku sú na prvej strane.
- **5 · História zmien** — [Výpis z 13. decembra](git_log.txt) a [aktuálna história vetvy master](https://github.com/SCENT2/prehladovy-clanok/commits/master/).
- **6 · Beamer** — [Zlodej zmizol za rohom. Kam ďalej?](cvicenia/prez.pdf) ([LaTeX](cvicenia/prez.tex)).

Článok sa dá preložiť príkazom `tectonic clanok.tex` v priečinku danej verzie. Pre formuláre sú hlavné súbory `form-vv-a-e.tex` a `vv-f.tex`, pre tímovú prezentáciu `presentation.tex`. [Logo FIIT v článku z cvičení](https://www.stuba.sk/sk/verejnost-a-media/media/graficky-manual-stu/logo-univerzity/fakult/logo-fiit) pochádza z grafického manuálu STU.
