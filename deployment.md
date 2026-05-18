# Deployment al servidor Linux

Flujo de trabajo en dos máquinas:

```
[Local — Cowork / laptop]          [Servidor Linux]
────────────────────────           ─────────────────
1. Preparar inputs                 4. bootstrap_server.sh (1 vez)
2. validate_inputs.py              5. run_full_pipeline.sh
3. Transferir bundle  ─── scp ──>  6. Descargar resultados
                                       └── scp inverso
```

## Paso 1 — Preparar inputs (local)

Asumiendo que tu pipeline de metagenómica produjo:
- `coverm_relative_abundance.tsv` (CoverM, modo `--methods relative_abundance`)
- `checkm2_quality_report.tsv` (CheckM2, `quality_report.tsv`)
- `gtdbtk.bac120.summary.tsv` (GTDB-Tk classify_wf)
- `sample_map.tsv` (lo escribes a mano — sample_id ↔ specimen ↔ species)
- Carpeta `MAGs/` con los `.fa`

Convertir todo a manifest + metadata:

```bash
python scripts/prepare_inputs.py \
    --coverm coverm_relative_abundance.tsv \
    --checkm2 checkm2_quality_report.tsv \
    --gtdbtk gtdbtk.bac120.summary.tsv \
    --sample-map sample_map.tsv \
    --mags-dir /path/to/MAGs \
    --min-completeness 80 \
    --max-contamination 5 \
    --min-abundance 0.001 \
    --output-dir prepared_inputs/
```

Output en `prepared_inputs/`:
- `manifest.tsv` — formato MICOM (sample_id, file, abundance, taxon)
- `metadata.tsv` — sample → especimen → especie
- `filter_log.tsv` — qué MAGs/filas se descartaron y por qué
- `mags_to_transfer.txt` — lista de los FASTAs que sí necesitas mandar

## Paso 2 — Validar (local, antes del scp)

```bash
python scripts/validate_inputs.py \
    --manifest prepared_inputs/manifest.tsv \
    --metadata prepared_inputs/metadata.tsv \
    --mags-dir /path/to/MAGs
```

Si imprime `[OK] Todo perfecto — listo para transferir al servidor.` → adelante.
Si hay `[FAIL]` → arregla antes de transferir (te ahorra perder horas de cómputo
en el servidor por un input mal formado).

## Paso 3 — Empaquetar y transferir

Estructura recomendada en el servidor:

```
~/projects/sponge_mes/
├── mes_pipeline/        ← código (este repo)
├── inputs/
│   ├── MAGs/            ← solo los MAGs que sobrevivieron el filtro
│   ├── manifest.tsv
│   └── metadata.tsv
└── outputs/             ← se creará durante la corrida
```

Comandos típicos:

```bash
# 1) Transferir el código del pipeline
rsync -avzP --exclude '__pycache__' --exclude '.git' \
    /path/to/mes_pipeline/ \
    usuario@servidor:~/projects/sponge_mes/mes_pipeline/

# 2) Transferir SOLO los MAGs que pasaron filtros
mkdir -p MAGs_to_transfer
xargs -I {} cp /path/to/MAGs/{} MAGs_to_transfer/ < prepared_inputs/mags_to_transfer.txt
rsync -avzP MAGs_to_transfer/ \
    usuario@servidor:~/projects/sponge_mes/inputs/MAGs/

# 3) Transferir manifest + metadata
rsync -avzP prepared_inputs/manifest.tsv prepared_inputs/metadata.tsv \
    usuario@servidor:~/projects/sponge_mes/inputs/
```

> **Tip:** los FASTAs son lo más pesado. Si están comprimidos con gzip,
> mantén el `.gz` y descomprime en el servidor — ahorrás ancho de banda.

## Paso 4 — Bootstrap del servidor (1 vez)

SSH al servidor y correr:

```bash
cd ~/projects/sponge_mes/mes_pipeline
bash scripts/bootstrap_server.sh mes-sponges
```

Esto:
1. Instala Miniforge (si no hay conda/mamba)
2. Crea el env `mes-sponges` con MICOM + gapseq + dependencias
3. Descarga la base de datos de gapseq (~2 GB, una vez)
4. Corre el test del cálculo MES para verificar que todo funciona

Tarda ~15-30 min la primera vez. Las siguientes corridas saltan los pasos
ya hechos.

### Requerimientos del servidor

| Recurso | Mínimo | Recomendado |
|---|---|---|
| CPU | 4 cores | 16–32 cores |
| RAM | 16 GB | 64+ GB |
| Disco | 50 GB libres | 200+ GB |
| OS | Ubuntu 20.04+, Debian 11+, RHEL 8+, Rocky 8+ | — |
| Internet | Solo durante bootstrap | — |

### Solver LP

`osqp` viene incluido (open source). Si tienes licencia académica de **CPLEX**
o **Gurobi**, son significativamente más rápidos para LPs de comunidades
grandes. Para instalarlos:

```bash
conda activate mes-sponges
# CPLEX (después de instalar IBM CPLEX Studio):
pip install cplex
# Gurobi:
conda install -c gurobi gurobi
grbgetkey <tu-academic-key>
```

Luego en `run_micom.py`, pasá `--solver cplex` o `--solver gurobi`.

## Paso 5 — Correr el pipeline

Una vez todo en su sitio:

```bash
cd ~/projects/sponge_mes/mes_pipeline
conda activate mes-sponges
THREADS=16 TRADEOFF=0.5 TOP_N=3 \
    bash scripts/run_full_pipeline.sh \
        ~/projects/sponge_mes/inputs \
        ~/projects/sponge_mes/outputs
```

Tiempos típicos:
- **gapseq**: 20–60 min por MAG (en 1 core). Con 16 cores y ~50 MAGs únicos: 1–3 h
- **MICOM**: 5–30 min por sample. Con 10 samples: 1–5 h
- **MES**: <1 min

Total esperado: **medio día a un día** para <10 espécimenes.

### Correr en background

Si te desconectás del SSH, usá `tmux` o `nohup`:

```bash
# Opción A: tmux
tmux new -s mes
THREADS=16 bash scripts/run_full_pipeline.sh inputs outputs
# Ctrl+B, D para detach. Luego: tmux attach -t mes

# Opción B: nohup
nohup bash scripts/run_full_pipeline.sh inputs outputs \
    > pipeline.out 2>&1 &
tail -f pipeline.out
```

### Si tu servidor tiene SLURM/SGE

```bash
sbatch --cpus-per-task=16 --mem=64G --time=24:00:00 \
    --wrap "bash scripts/run_full_pipeline.sh inputs outputs"
```

## Paso 6 — Descargar resultados

Lo que importa son los rankings + summaries, no los SBMLs (puede ocupar GB):

```bash
rsync -avzP \
    usuario@servidor:~/projects/sponge_mes/outputs/mes/ \
    ./resultados_mes/
```

Si querés también los GrowthResults (para re-correr el MES con otros
parámetros sin volver a hacer gapseq+MICOM):

```bash
rsync -avzP \
    usuario@servidor:~/projects/sponge_mes/outputs/micom/growth_results.pkl \
    ./resultados_mes/
```

## Troubleshooting

| Síntoma | Causa probable | Solución |
|---|---|---|
| `gapseq: command not found` | bioconda no quedó en PATH | `conda activate mes-sponges` |
| `OptimizationError: infeasible` en MICOM | Medio incompleto o GEM mal gap-filled | Revisar `*-Pathways.tbl`; añadir compuestos al medio |
| `KeyError: 'direction'` en MES | Versión vieja de MICOM | `pip install -U micom` |
| gapseq tarda >2h por MAG | MAG enorme o muchos genes | Considerar paralelizar a nivel de MAG con GNU parallel |
| Resultados MES vacíos | Cutoff muy alto o todos los GEMs son autótrofos puros | Bajar `--cutoff` a `1e-8`, revisar `growth_rates.csv` |

## Re-corridas con distintos parámetros

Los pasos 2 y 3 son caros (horas). Los pasos 1 y 4 son baratos (segundos).
Si querés probar sensibilidad del MES sin re-hacer todo, conservá
`growth_results.pkl` y re-corré solo `compute_mes.py` con distintos:
- `--metric counts` vs `--metric flux_magnitude`
- `--cutoff` (1e-4, 1e-6, 1e-8)
- `--sample-agg` (sum vs mean vs top_k)

Para sensibilidad de cooperative tradeoff α o medio: tenés que re-correr MICOM.
Para sensibilidad de gap-fill: tenés que re-correr gapseq (caro).
