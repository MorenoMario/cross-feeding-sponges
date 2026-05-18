# MES Pipeline para microbiomas de esponja

Implementación del **Metabolite Exchange Score (MES)** de Marcelino et al.
2023 ([Nat Commun 14:6546](https://www.nature.com/articles/s41467-023-42112-w))
para priorizar especies de esponja con mayor cross-feeding metabólico.

## Flujo de trabajo

```
[Local — Cowork / laptop]               [Servidor Linux]
─────────────────────────               ─────────────────
1. prepare_inputs.py  ◄── CoverM, CheckM2, GTDB-Tk
2. validate_inputs.py                   4. bootstrap_server.sh  (1 vez)
3. rsync inputs + pipeline  ──────────► 5. run_full_pipeline.sh
                                        6. rsync outputs ◄──────
```

## Quick start — Local (preparar inputs)

```bash
# Convertir outputs de tu pipeline metagenómico al formato MICOM
python scripts/prepare_inputs.py \
    --coverm coverm_relative_abundance.tsv \
    --checkm2 checkm2_quality_report.tsv \
    --gtdbtk gtdbtk.bac120.summary.tsv \
    --sample-map sample_map.tsv \
    --mags-dir /path/to/MAGs \
    --output-dir prepared_inputs/

# Validar antes de transferir
python scripts/validate_inputs.py \
    --manifest prepared_inputs/manifest.tsv \
    --metadata prepared_inputs/metadata.tsv \
    --mags-dir /path/to/MAGs
```

## Quick start — Servidor (correr el pipeline)

```bash
# 1) Una vez por servidor:
bash scripts/bootstrap_server.sh mes-sponges

# 2) Cada corrida:
conda activate mes-sponges
THREADS=16 bash scripts/run_full_pipeline.sh \
    ~/projects/sponge_mes/inputs \
    ~/projects/sponge_mes/outputs
```

Lee **`docs/deployment.md`** para la guía completa de transferencia,
configuración del servidor, solvers, y troubleshooting.

## Estructura

```
mes_pipeline/
├── README.md
├── environment.yml               # conda env (todo: micom + gapseq + deps)
├── requirements.txt              # solo pip (si no usás conda)
├── scripts/
│   ├── prepare_inputs.py         # [LOCAL]   CoverM/CheckM2/GTDB-Tk → manifest+metadata
│   ├── validate_inputs.py        # [LOCAL]   pre-flight check antes de scp
│   ├── bootstrap_server.sh       # [SERVER]  instala todo el entorno (1 vez)
│   ├── run_full_pipeline.sh      # [SERVER]  orquestador end-to-end
│   ├── build_gems_from_mags.sh   #   ↳ MAGs → GEMs (gapseq)
│   ├── run_micom.py              #   ↳ GEMs → community models → fluxes
│   ├── compute_mes.py            #   ↳ fluxes → MES → ranking
│   └── test_mes.py               # tests sintéticos del cálculo MES
├── configs/
│   └── marine_medium.csv         # medio holobionte (Zhang 2024)
├── examples/
│   ├── sponge_manifest_example.tsv
│   └── sponge_metadata_example.tsv
└── docs/
    ├── pipeline.md               # justificación científica + caveats
    └── deployment.md             # guía de deployment al servidor remoto
```

## Verificación matemática

```bash
python scripts/test_mes.py
# [OK] test_mes_counts_basic
# [OK] test_mes_flux_magnitude
# [OK] test_cutoff_filters
# [OK] test_aggregation_to_species
```

La implementación está validada **byte-a-byte** contra `micom.interaction.MES`
(implementación oficial del Diener Lab).

## Inputs que necesitas preparar localmente

| Archivo | Origen | Obligatorio |
|---|---|---|
| MAGs (`.fa`) | tu pipeline de binning | ✅ |
| `coverm_relative_abundance.tsv` | `coverm contig --methods relative_abundance` | ✅ |
| `sample_map.tsv` (sample → specimen → species) | escrito a mano | ✅ |
| `checkm2_quality_report.tsv` | `checkm2 predict` | recomendado |
| `gtdbtk.bac120.summary.tsv` | `gtdbtk classify_wf` | recomendado (interpretabilidad) |
| Metabolómica del mesohilo | LC-MS / NMR | opcional pero valioso |
