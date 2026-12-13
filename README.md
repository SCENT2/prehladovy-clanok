# SCENT – Stealth Characters Enhanced by Neural Training

**Mykhailo Kharyna a Adam Jaroska**

Metódy inžinierskej práce, FIIT STU v Bratislave, zimný semester 2026/27

Ako môže herná postava hľadať hráča, keď ho stratí z dohľadu? V projekte SCENT odhadujeme jeho polohu z toho, čo postava videla a počula. V 400 rovnakých hrách proti botovi sa po zapojení odhadu zvýšil podiel chytení z 31 % na 65 %. Výsledky sú v tabuľke 2 vo [finálnom prehľadovom článku](finalna-verzia/clanok.pdf).

## Projekt

| Časť projektu | Dokumenty v PDF | Zdrojové súbory | Archív z AIS |
| --- | --- | --- | --- |
| Zameranie projektu | [Názov, akronym a anotácia](zameranie/zameranie.pdf) | [LaTeX](zameranie/zameranie.tex) | Prepis zo snímky od spoluautora |
| Predbežná verzia | [Článok](predbezna-verzia/clanok.pdf) · [VV-A až VV-E](predbezna-verzia/form-vv-a-e.pdf) · [VV-F](predbezna-verzia/vv-f.pdf) | [Podklady](predbezna-verzia/) | [SCENT-draft.zip](predbezna-verzia/SCENT-draft.zip) |
| Prezentácia projektu | [Prezentácia, 18 snímok](prezentacia/presentation.pdf) | [Beamer a podklady](prezentacia/) | [SCENT_prezentacia.zip](prezentacia/SCENT_prezentacia.zip) |
| **Projekt a jeho súčasti** | [**Článok**](finalna-verzia/clanok.pdf) · [VV-A až VV-E](finalna-verzia/form-vv-a-e.pdf) · [VV-F](finalna-verzia/vv-f.pdf) | [Podklady](finalna-verzia/) | [SCENT_final.zip](finalna-verzia/SCENT_final.zip) |

V priečinku finálnej verzie sú aj [zdrojový text článku](finalna-verzia/clanok.tex), [bibliografia](finalna-verzia/literatura.bib), [diagram v UMLete](finalna-verzia/figures/architecture.uxf), [rozpočet](finalna-verzia/tables/budget.xlsx) a [výsledky simulácií](finalna-verzia/tables/league.xlsx).

## Cvičenia

Pracovné súbory a doplnené príklady sú v priečinku [cvicenia](cvicenia/). Pôvodná októbrová verzia článku je dostupná v [histórii projektu](https://github.com/SCENT2/prehladovy-clanok/tree/fdf1234dcc17aa76b34208e2d70e9eb063dadec8).

| Cvičenie | Materiály |
| --- | --- |
| 2 – LaTeX a BibTeX | [Príklad v triede coursepaper](cvicenia/example.tex) s [vloženým textom](cvicenia/novy.tex) a štýlom `alpha` · [PDF](cvicenia/example.pdf) |
| 3 – Git a spolupráca | [Zlúčenie vetvy predbeznaVerzia](https://github.com/SCENT2/prehladovy-clanok/pull/1) · [Odporúčaná literatúra od spoluautora](https://github.com/SCENT2/prehladovy-clanok/blob/recomendedLiterature/literatura.txt) |
| 3 a 4 – Diagramy a sadzba | [Dvojstĺpcový článok](cvicenia/clanok.pdf) · [LaTeX](cvicenia/clanok.tex) · [Diagram tried](cvicenia/first_diagram.uxf) · [Stavový diagram](cvicenia/second_diagram.uxf) · [Schéma v TikZ](cvicenia/rozhodovanie.tex) · [Logo FIIT](https://www.stuba.sk/sk/verejnost-a-media/media/graficky-manual-stu/logo-univerzity/fakult/logo-fiit) |
| 4 – Matica a postupnosť | [Rovnice 1 až 3 v článku](cvicenia/clanok.pdf) · [Upraviteľné rovnice a porovnanie s LaTeXom vo Worde](cvicenia/matica-a-postupnost.docx) |
| 5 – História zmien | [Výpis Git pri doplnení súborov](git_log.txt) · [Aktuálna história vetvy master](https://github.com/SCENT2/prehladovy-clanok/commits/master/) |
| 6 – Beamer | [Krátka ukážka s vnorenými odrážkami a obrázkom](cvicenia/prez.pdf) · [LaTeX](cvicenia/prez.tex) · [Zdrojový text tímovej prezentácie](prezentacia/presentation.tex) |

### Preklad

Hlavný súbor preložte v priečinku príslušnej verzie. Napríklad príkaz `tectonic clanok.tex` v priečinku `finalna-verzia` vytvorí článok aj s bibliografiou. Pre formuláre použite `form-vv-a-e.tex` a `vv-f.tex`. Tímová prezentácia sa prekladá zo súboru `prezentacia/presentation.tex`.
