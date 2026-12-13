# Schlitz-TC

*'cause every hand's a winner*

Sistema de **trading de posició** sobre accions dels EUA: tria valors en tendència, en calcula la mida pel risc i proposa les ordres. Cap ordre que augmenti el risc s'executa sense aprovació humana.

**Weinstein · CAN SLIM · Minervini · regla 3-5-7**

---

## Què és la v3

La versió 3 substitueix l'ecosistema anterior de set repositoris per **un sol repositori**, [schlitz-v3](https://github.com/schlitz-tc/schlitz-v3), escrit des de zero a partir d'una especificació única (`docs/RFD-V3-001.md`).

| | |
|---|---|
| **Mercat** | Accions ordinàries dels EUA (NYSE, NASDAQ, NYSE American) |
| **Direcció** | Només llarg |
| **Ritme** | Decisió setmanal (tancament de divendres), execució dilluns a l'obertura |
| **Dades** | Sharadar (point-in-time, amb deslistades), FRED, BCE |
| **Bròker** | Interactive Brokers (paper → real) |
| **Control** | Panell web per VPN amb 2FA; terminal de reserva |

---

## Com funciona

```
Dades ─► Mercat ─► Grups ─► Univers ─► Screener ─► Disparadors ─► Cartera 3-5-7 ─► Ordres
         (L1)      (L2)     (L3)       (L4)        (L5)            (L6)            (L7)
```

1. **Règim de Weinstein en tres nivells.** L'índex, el grup d'indústria i l'acció han d'estar en estadi 2.
2. **Puntuació en dos blocs, 50/50.** El tècnic (Minervini i la part tècnica d'O'Neil) i el fonamental (la part fonamental d'O'Neil) puntuen per separat.
3. **Disparadors d'entrada.** Ruptura de base amb volum, pivot VCP o tancament setmanal sobre la resistència.
4. **Risc 3-5-7.** Com a màxim un 3 % de risc per operació, un 5 % per grup o sector i un 7 % de risc obert total.
5. **Aprovació asimètrica.** Les entrades necessiten aprovació explícita. Les sortides i les pujades de stop s'executen al termini si no es vetan.

---

## Principis

- **Cap decisió silenciosa.** Cada filtre, puntuació o descart deixa constància del motiu i del valor.
- **Robustesa per sobre de rendiment.** El que no supera la validació no s'opera.
- **Es valida el pipeline sencer**, no els valors d'avui. Sempre point-in-time.
- **Construcció incremental amb regla d'aturada.** Si el sistema no bat l'índex i el momentum 12-1 després de costos, no es passa a paper.
- **Sense LLM al camí crític.** Selecció, mida, ordres i stops són codi determinista.

---

## Estat

| Fase | Contingut | Estat |
|---|---|---|
| F0 | Esquelet, configuració YAML validada, CLI | ✅ |
| F1–F5 | Dades, règim, screener, disparadors, cartera | en curs |
| F6 | Backtest i validació (porta 1) | — |
| F7–F9 | Servidor, processos, panell, paper (porta 2) | — |
| F10 | Real | — |

Per començar: vegeu el README de [schlitz-v3](https://github.com/schlitz-tc/schlitz-v3).

---

## Història del projecte

| Versió | Forma | Idea central |
|---|---|---|
| **v1** | Un quadern de Jupyter | Un agent senzill de machine learning |
| **v2** | Ecosistema de set repositoris i microserveis (fins a juliol 2026) | Cap operació sense un edge demostrat |
| **v3** | Un sol repositori, des de desembre 2026 | Un pipeline determinista, validat sencer i amb control humà |

### v1 — Agent de machine learning en Jupyter

El projecte va començar com un **agent senzill de machine learning** dins d'un quadern de Jupyter: una prova de concepte per veure si un model podia trobar senyals útils en sèries de preus. D'aquí va sortir la pregunta que ha guiat les versions següents: com se separa un senyal real d'un resultat de backtest?

### v2 — Ecosistema de recerca i execució

La v2 va convertir la prova de concepte en un **conjunt de repositoris** que cobrien tot el cicle, des de l'univers d'inversió fins a l'ordre al mercat, amb un dashboard com a fil conductor.

| Fase | Què feia | Repositori |
|------|--------|------------|
| **Descobriment** | Univers d'actius i filtres de mercat (regió, país, mercat, categoria…) | [market-atlas](https://github.com/schlitz-tc/market-atlas) |
| **Qualitat** | Screening i ràtios fonamentals | [analisi-fonamental](https://github.com/schlitz-tc/analisi-fonamental) |
| **Validació** | Walk-forward, ML/GA/RL/Monte Carlo, decisió GO/NO-GO | [3-5-7 ma2TS](https://github.com/schlitz-tc/3-5-7-ma2TS) · [3-5-7 control panel](https://github.com/schlitz-tc/3-5-7-control-panel) |
| **Execució** | Edges actius, risc i ordres a IBKR | [TRWL-motor](https://github.com/schlitz-tc/TRWL-motor) · [TRWL-control-panel](https://github.com/schlitz-tc/TRWL-control-panel) |
| **Operació** | Interfície unificada Research + Live | [dashboard](https://github.com/schlitz-tc/dashboard) |

```
                    ┌─────────────────────────┐
                    │   Dashboard  (:5174)    │
                    │  Research  │  Live      │
                    └─────┬───────────┬───────┘
                     :8002│           │:8003
                          ▼           ▼
              ┌───────────────┐   ┌──────────────┐
              │  ma2TS API    │   │  TRWL API    │
              │  pipeline ·   │   │  equity ·    │
              │  experiments  │   │  edges · IB  │
              └───┬───────┬───┘   └──────┬─────┘
                  ▼       ▼              ▼ llegeix
            market-   analisi-     edge_store.db ◄── escriu ── TRWL-motor ──► IB Gateway
            atlas     fonamental
            :8000     :8001
```

**Com funcionava**
1. **Descobriment.** Es configuraven filtres al dashboard i s'obtenia una llista d'experiments pendents de validar: univers → fonamental → registre d'hipòtesis.
2. **Validació.** Walk-forward, agents ML/GA/RL/Monte Carlo i decisions GO/NO-GO explícites. El que les superava entrava a l'**Edge Store**.
3. **Execució.** La unitat operativa era l'**edge** (estratègia + actiu + agent validats). Un sol compte tenia diversos edges actius, amb risc agregat i perfils conservadors com la regla 3-5-7. El motor TRWL només operava el que hi havia autoritzat.
4. **Operació.** El dashboard tenia dos modes: **Research Lab** per descobrir i validar, i **Live Trading** per veure l'equity, el risc, les posicions i l'informe de rendiment. L'operativa completa (ordres, diari, comandes al motor) era al TRWL Control Panel.

**Per què es va passar a la v3**
- **Massa peces.** Set repositoris, quatre APIs i un dashboard per a una sola persona feien car mantenir-ho i difícil saber què s'operava exactament.
- **Es validava l'actiu, no el sistema.** Validar edges per actiu un a un afavoreix el sobreajustament. La v3 valida el pipeline sencer i deixa el backtest per actiu només com a control de cada ordre.
- **Massa ML al camí crític.** La v3 fa servir regles conegudes (Weinstein, CAN SLIM, Minervini) i deixa el codi determinista com a únic responsable de les ordres.
- **Dades.** La v3 passa a dades point-in-time amb empreses deslistades (Sharadar) per evitar el biaix de supervivència.

Els repositoris de la v2 es conserven com a referència i ja no evolucionen. La documentació operativa de llavors és a `dashboard/docs/MANUAL_ECOSISTEMA.md` (v2.0) i als manuals de cada repositori.

---

## Avís

Schlitz-TC és una **eina de recerca i enginyeria quantitativa**. No constitueix assessorament financer ni recomanació d'inversió. L'operativa en real requereix IB Gateway, capital real i criteri propi.

---

*Schlitz TC · desembre 2026 (v3)*
