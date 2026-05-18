# Pipeline MES para microbiomas de esponja

Implementación del **Metabolite Exchange Score (MES)** descrito por
**Marcelino, Welsh, Diener et al. 2023** ([Nat Commun 14:6546](https://www.nature.com/articles/s41467-023-42112-w))
adaptado a microbiomas de esponja marina, siguiendo las prácticas de
modelado holobionte de **Zhang et al. 2024** ([Nat Commun 15:10691](https://www.nature.com/articles/s41467-024-55222-w)).

Objetivo: priorizar las **3 especies de esponja con mayor MES agregado**
para la campaña de campo, bajo la hipótesis de que un MES alto refleja
una red metabólica internamente acoplada (cross-feeding) y, por tanto,
mayor estabilidad funcional del holobionte.

## Aclaración matemática importante

La fórmula que escribiste —`MES = 2·P·C / (P+C)`— es la **media armónica**
de P y C, análoga a un F1-score. Es la métrica oficial de Marcelino 2023 e
implementada en `micom.interaction.MES`. Donde difiere de lo que indicaste
en la pregunta de aclaración es en **qué son P y C**:

| Variante                        | P                                     | C                                     | Uso |
|---------------------------------|---------------------------------------|---------------------------------------|-----|
| `counts` (Marcelino 2023, oficial) | # taxa que **exportan** el metabolito | # taxa que **importan** el metabolito | recomendado — fiel al paper, comparable |
| `flux_magnitude` (alternativa) | Σ flujos de export (mmol/gDW/h)       | \|Σ flujos de import\|                | sensible a magnitud, no comparable entre comunidades de tamaño distinto |

El script `compute_mes.py` implementa ambas (`--metric counts` por defecto).
Te recomiendo correr **las dos** y comparar el ranking: si coinciden, tu
priorización es robusta; si no, la divergencia te dice si el efecto está
dirigido por número de socios o por magnitud de intercambio.

## Arquitectura

```
MAGs (.fa)
   │
   │  gapseq find → draft → fill         (build_gems_from_mags.sh)
   ▼
GEMs (SBML, uno por MAG)
   │
   │  micom.workflows.build()            (run_micom.py)
   ▼
Community models por muestra (.pickle)
   │
   │  micom.workflows.grow()
   │     · cooperative tradeoff α=0.5
   │     · medio = marine_medium.csv
   ▼
GrowthResults (exchanges + growth_rates)
   │
   │  compute_mes.py
   │     · MES por (sample × metabolito)
   │     · agregación sample → specimen → species
   ▼
Ranking de especies → top-3 para campaña
```

## Etapas

### 1. Reconstrucción de GEMs desde MAGs

**Herramienta**: [`gapseq`](https://github.com/jotech/gapseq).

**Por qué gapseq y no CarveMe/ModelSEED**:
- CarveMe asume genoma "ready-to-go" y deja huecos sin rellenar en MAGs
  fragmentados — típico de bins de esponja.
- ModelSEED hace gap-fill pero su universo de reacciones está sesgado a
  organismos cultivables (poca representación de Poribacteria, PAUC34f,
  candidatos no cultivados típicos del mesohilo).
- gapseq combina BLAST contra una base de reacciones curada manualmente
  con gap-fill medio-específico, lo cual es lo más cercano al estado del
  arte para clados ambientales (validado en Zhang 2024 para *Stylissa*).

**Uso**:
```bash
scripts/build_gems_from_mags.sh \
    /path/to/your/MAGs \
    /path/to/output/GEMs \
    configs/marine_medium.csv
```
Esto produce un `.xml` (SBML) por MAG en `output/GEMs/sbml/`.

⚠️ gapseq es **lento** (~20–60 min por MAG en 4 threads). Con <10
espécimenes y ~30 MAGs por comunidad, esperá 1–2 días en una workstation
de 16 cores. Si tu cluster tiene cola SGE/SLURM, pasá `THREADS=N` y
paralelizá a nivel de MAG.

### 2. Medio marino

`configs/marine_medium.csv` define el ambiente del mesohilo. Decisiones clave:

- **Iones mayoritarios de agua de mar ilimitados** (Na+, Cl-, SO4²-, Mg²+, etc.)
- **O₂ limitado a 10 mmol/gDW/h** — el mesohilo es relativamente hipóxico
  (gradiente de O₂ documentado en Hoffmann et al. 2008 ISME J).
- **NO3-/NO2- omitidos** — fuerza al modelo a hacer ciclo del N internamente
  vía NH4+, lo cual replica la dinámica observada en esponjas y es la
  decisión metodológica de Zhang 2024.
- **C orgánico derivado del huésped** (acetato, lactato, glicerol, laurato,
  trehalosa, aminoácidos a trazas) representa el "sponge-derived DOC" del
  mesohilo. Si tenés metabolómica del mesohilo (LC-MS o NMR), podés
  reemplazar estos valores con las concentraciones medidas. Si no, esta
  baseline está alineada con literatura.

Los IDs son de **ModelSEED** (`cpd00xxx`) porque gapseq usa este namespace.
Si reconstruís con CarveMe, vas a tener que mapear a BiGG (`glc__D_e`, etc.).

### 3. Ensamblado de comunidades y simulación

**Tradeoff cooperativo (Diener et al. 2020, mSystems)**: en lugar de
maximizar biomasa de cada taxon de forma egoísta (FBA tradicional, que
sobre-estima crecimiento e inventa flujos), permite que cada taxon crezca
a una fracción α de su máximo individual. α=0.5 es el default validado
para microbiomas reales — produce flujos de intercambio realistas.

**Manifest** (`examples/sponge_manifest_example.tsv`): una fila por
(muestra × MAG) con abundancia relativa (de tu mapeo de reads o de
estimación de abundancia tipo CoverM). MICOM la usa para ponderar
restricciones de flujo.

**Uso**:
```bash
python scripts/run_micom.py \
    --manifest examples/sponge_manifest_example.tsv \
    --models-dir /path/to/GEMs/sbml \
    --medium configs/marine_medium.csv \
    --output results/growth_results.pkl \
    --tradeoff 0.5 \
    --threads 8
```

### 4. Cálculo de MES y priorización

```bash
python scripts/compute_mes.py \
    --growth-results results/growth_results.pkl \
    --metadata examples/sponge_metadata_example.tsv \
    --species-col species \
    --specimen-col specimen_id \
    --output-dir results/mes/ \
    --top-n-species 3
```

Output relevante:
- `results/mes/top_species_for_field.csv` — las 3 especies priorizadas.
- `results/mes/mes_per_species.csv` — ranking completo con std/min/max
  entre especímenes (te dice si el MES es consistente o si una especie
  tiene un solo espécimen tirando el ranking).
- `results/mes/mes_per_metabolite_sample.csv` — por si querés inspeccionar
  qué metabolitos específicos dominan el MES (ej. sulfuro, taurina, DMSP
  son sospechosos clásicos en esponjas).

## Caveats biológicos

1. **El MES alto no implica causalidad de salud del holobionte.** Marcelino
   2023 lo asocia con cross-feeding **perdido** en enfermedades del gut;
   asumir lo simétrico (más MES = mejor) en esponjas requiere validar con
   datos de fitness/diversidad/resiliencia. Tu hipótesis es razonable
   pero merece registrarse explícitamente.

2. **MAGs fragmentados sub-estiman MES.** Si un MAG está al 70% de
   completitud le faltan reacciones → gapseq las rellena heurísticamente
   pero introduce ruido. Filtrá tus MAGs por completitud (>80%) y
   contaminación (<5%) con CheckM2 antes de meter al pipeline.

3. **El medio sesga el resultado.** Cambios en C orgánico disponible
   reorganizan completamente la red de intercambios. Tu campaña debería
   incluir metabolómica del mesohilo de las top-3 especies para cerrar
   el loop y refinar el medio en una segunda iteración.

4. **Tamaño de comunidad afecta el MES con metric=counts.** Una comunidad
   con 50 MAGs casi siempre tendrá más P y C que una con 10. Si tus
   especies de esponja difieren mucho en riqueza de MAGs, normalizá
   (ej. `--metric flux_magnitude` o reportá MES/N_taxa).

5. **Cooperative tradeoff α es un parámetro libre.** Hacé sensibilidad
   con α ∈ {0.3, 0.5, 0.7} y reportá si el ranking de top-3 es estable.

## Reproducibilidad

```bash
# Entorno reproducible
conda create -n mes-sponges python=3.10
conda activate mes-sponges
pip install "micom>=0.37" pandas numpy
# gapseq via su instalador (R + dependencias) — ver
# https://github.com/jotech/gapseq#installation
```

Tests del cálculo MES contra valores conocidos:
```bash
python scripts/test_mes.py
```
Tests pasan y la implementación está validada contra
`micom.interaction.MES` (delta = 0).

## Referencias

- Marcelino V.R., Welsh C., Diener C. et al. (2023). Disease-specific loss
  of microbial cross-feeding interactions in the human gut.
  *Nat Commun* 14, 6546. https://doi.org/10.1038/s41467-023-42112-w
- Zhang S. et al. (2024). Genome-scale metabolic modelling reveals
  interactions and key roles of symbiont clades in a sponge holobiont.
  *Nat Commun* 15, 10691. https://doi.org/10.1038/s41467-024-55222-w
- Diener C., Gibbons S.M., Resendis-Antonio O. (2020). MICOM: Metagenome-
  Scale Modeling To Infer Metabolic Interactions in the Gut Microbiota.
  *mSystems* 5:e00606-19. https://doi.org/10.1128/mSystems.00606-19
- Zimmermann J. et al. (2021). gapseq: informed prediction of bacterial
  metabolic pathways and reconstruction of accurate metabolic models.
  *Genome Biol* 22, 81.
