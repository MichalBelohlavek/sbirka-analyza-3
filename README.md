# Sbírka řešených příkladů z matematické analýzy 3

Řešené příklady ke kurzu matematické analýzy 3, od studentů pro studenty. Každý příklad má zadání
a celý postup, ne jen výsledek.

**[Stáhnout PDF](sbirka-analyza-3.pdf)** (101 stran)

## Co v ní najdete

| kapitola | témata |
|---|---|
| 1. Funkční posloupnosti a řady | limitní funkce, supremální kritérium, záměny, Weierstrassovo, Abelovo a Dirichletovo kritérium, mocninné řady, součty řad |
| 2. Obyčejné diferenciální rovnice | integrační faktor, Bernoulliho, separovatelné, exaktní a homogenní rovnice, snížení řádu, variace konstant, konstantní koeficienty, Eulerova rovnice |
| 3. Metrické, normované a Hilbertovy prostory | funkce gama, skalární součin, okolí bodu a základní topologické pojmy, ověřování metriky a skalárního součinu z definice |
| 4. Funkce více proměnných | limita, parciální a směrové derivace, totální diferenciál |

## Než začnete počítat

Sbírka není oficiální studijní materiál a neprošla odbornou kontrolou. V září 2026 jsem ji znovu prošel
a opravil řadu chyb. O těchto čtyřech vím a v textu zatím zůstávají:

| příklad | co je špatně |
|---|---|
| 2.7.2 | Uvedený fundamentální systém rovnici neřeší. Funkce ln x ji splňuje, (ln x)² ne. |
| 2.7.3 | Rovnici nesplňuje ani tg x, ani cotg x. |
| 2.9.5 | Charakteristický polynom neodpovídá zadané rovnici. Pro ni vychází λ³ − 6λ² − λ + 1. |
| 4.1.4 | Pro k = 1 vychází limita 11/7, ne 9/14. Hledané k je přibližně 8,6. |

Našli jste další? Napište prosím do záložky Issues, ideálně s číslem příkladu.

## Autoři

Michal Bělohlávek, Jozef Hrdý, Petr Mikovec a Tomáš Zahorák, červenec 2023. Při revizi v roce 2026 pomáhal
s hledáním chyb nástroj AI (Claude).

Text nemá otevřenou licenci, práva zůstávají autorům. Pokud byste ho chtěli použít jinak než ke studiu,
ozvěte se.

## Překlad ze zdroje

```bash
latexmk -pdf main.tex
```

Potřebujete běžnou instalaci TeX Live s češtinou a balíčkem `annotate-equations`.

## In English

A collection of solved problems for a third-semester course in mathematical analysis, written in Czech by
four students in 2023. It covers sequences and series of functions, ordinary differential equations, metric
and Hilbert spaces, and functions of several variables. It is unofficial and has not been reviewed by an
expert. The table above lists four problems with known errors.
