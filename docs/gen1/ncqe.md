# Generation 1: NCQE analysis

<span class="badge analysis">Analysis-specific</span>

Data and MC for the NCQE cross-section analysis
([S81D/NCQE_XS_analysis](https://github.com/S81D/NCQE_XS_analysis)). Unless stated otherwise, the MC is
world volume, [NC tuning](mc.md#tunings), tilted PMTs, PMT files only. **Contact:** Steven Doran.

| If you need | Use |
|---|---|
| The NCQE central value | [Empirical ¹⁶O model](#central-value) |
| Standard GENIE with the NC tuning | [GENIE-Base](#genie-base) |
| Detector uncertainties | [Detector variations](#variations) |
| A different NCQE interaction and de-excitation model | [NEUT](#neut) |
| Skyshine background | [Skyshine neutrons](#skyshine) |
| Beam and off-beam data | [Data](#data) (blinded) |
| AmBe, Michel and through-going-muon MC | [Tuning samples](#tuning-samples) |

File counts and sizes are from December 2026; sizes are approximate.

!!! tip "POT normalisation"
    Use the POT of the ntuple files you read, not of the full GENIE production: some files are lost at each
    stage. `genie/POT` has one file per GENIE file, about 1.13e17 POT each.

## Central value: empirical ¹⁶O model { #central-value }

GENIE with the empirical oxygen de-excitation model. This is the NCQE central value.

| Stage | Software | Path | Files | Size |
|---|---|---|---|---|
| GENIE (`ghep`, `gst`, `POT`) | [S81D/GENIE-v3-O16](https://github.com/S81D/GENIE-v3-O16) | `/pnfs/annie/persistent/users/doran/GENIE-016-empirical-model/genie` | 4000 each | 111 GB |
| anniedirt | anniedirt `genie_3_0_6` | `/pnfs/annie/persistent/users/doran/GENIE-016-empirical-model/anniedirt/annie` | 3997 | 1.3 GB |
| WCSim, PMT | [S81D/WCSim](https://github.com/S81D/WCSim) | `/pnfs/annie/persistent/users/doran/GENIE-016-empirical-model/wcsim/pmts` | 3990 | 56 GB |
| MC ntuples **v1.0** | S81D/ToolAnalysis, earlier untagged version of the v2.0 code | `/pnfs/annie/persistent/users/doran/GENIE-016-empirical-model/MC_toolchain/v1.0` | 3922 | 44 GB |
| MC ntuples **v2.0** | S81D/ToolAnalysis [`ncqe-mc-production-2026-10`](https://github.com/S81D/ToolAnalysis/tree/ncqe-mc-production-2026-10) | `/pnfs/annie/persistent/users/doran/GENIE-016-empirical-model/MC_toolchain/v2.0` | 3884 | 45 GB |

**POT:** v1.0 4.417e20, v2.0 4.374e20

**Which ntuples?** Both are made from the same WCSim events with the same toolchain. Only the GENIE weight
settings differ.

- **v1.0:** the central value of the NCQE analysis. Don't use its multisim weights.
- **v2.0:** has the full, corrected multisim weights (44 GENIE knobs). Use it for uncertainties and new work.

!!! note "v1.0 and v2.0 give different yields after a bunch cut"
    ToolAnalysis draws a random beam-bunch time for each event every time it runs, so a cut on the bunch keeps
    a different random subset of events. The difference is statistical.

The successor of the v2.0 code is
[ToolAnalysis PR #407](https://github.com/ANNIEsoft/ToolAnalysis/pull/407), which renames five of the NC
weight branches.

## Alternative model: GENIE-Base { #genie-base }

Standard GENIE, without the empirical ¹⁶O model. It is the alternative model of the NCQE analysis, and can
be the central value for other analyses that need the NC tuning. Same GENIE build and tune as the
[CC-tuned central value](mc.md#central-value), but statistically independent and with more POT per file
(smaller flux window and rock box).

| Stage | Software | Path | Files | Size |
|---|---|---|---|---|
| GENIE (`ghep`, `gst`, `POT`) | GENIE v3.0.6, G18_10a_02_11a | `/pnfs/annie/persistent/users/doran/GENIE-Base/genie` | 4000 each | 111 GB |
| anniedirt | anniedirt `genie_3_0_6` | `/pnfs/annie/persistent/users/doran/GENIE-Base/anniedirt/annie` | 3996 | 1.3 GB |
| WCSim, PMT | [S81D/WCSim](https://github.com/S81D/WCSim) | `/pnfs/annie/persistent/users/doran/GENIE-Base/wcim/pmts` | 3996 | 56 GB |
| MC ntuples v1.0 | S81D/ToolAnalysis, as the central value v1.0 | `/pnfs/annie/persistent/users/doran/GENIE-Base/MC_toolchain/v1.0` | 3930 | 44 GB |

**POT:** 4.426e20 (ntuples)

Don't use the multisim weights in the v1.0 ntuples; the central-value weights are fine. The same events with
the CC tuning are on the [MC page](mc.md#nc-tuning).

**Note:** the WCSim folder is spelled `wcim`.

## Detector variations { #variations }

### Physics list and energy scale { #physics-list }

The [central-value](#central-value) GENIE and anniedirt files, with one change in WCSim. The ntuples have the
same weights as v2.0.

| Variation | What changes |
|---|---|
| `QGSP_BIC_HP` | Geant4 physics list (central value: FTFP_BERT_HP) |
| `QGSP_INCLXX_HP` | Geant4 physics list (central value: FTFP_BERT_HP) |
| `rCE_0.95` | Light yield × 0.95: QE ratio 1.425 (central value: 1.50) |
| `rCE_1.05` | Light yield × 1.05: QE ratio 1.575 (central value: 1.50) |

Each variation is a folder with that name under:

| Stage | Software | Path |
|---|---|---|
| WCSim, PMT | [S81D/WCSim](https://github.com/S81D/WCSim) | `/pnfs/annie/persistent/users/doran/WCSim_genie_physics_list_variations/EMPIRICAL-MODEL` |
| MC ntuples | S81D/ToolAnalysis [`ncqe-mc-production-2026-10`](https://github.com/S81D/ToolAnalysis/tree/ncqe-mc-production-2026-10) | `/pnfs/annie/persistent/users/doran/GENIE_CV_physics_list_variation/EMPIRICAL-MODEL` |

| Variation | WCSim files | Ntuple files | Ntuple POT |
|---|---|---|---|
| `QGSP_BIC_HP` | 3761 | 3619 | 4.09e20 |
| `QGSP_INCLXX_HP` | 3750 | 3566 | 4.03e20 |
| `rCE_0.95` | 3718 | 3547 | 4.01e20 |
| `rCE_1.05` | 3725 | 3504 | 3.96e20 |

### Untilted PMTs { #untilted }

PMTs in their untilted positions. **Made with base GENIE**
([`standardv1.0/world`](mc.md#cv-world)), not the empirical model, so don't compare it directly with the
NCQE central value.

| Stage | Software | Path | Files | Size |
|---|---|---|---|---|
| WCSim, PMT | [S81D/WCSim](https://github.com/S81D/WCSim) | `/pnfs/annie/persistent/users/doran/WCSim_genie_untilted_samples` | 1998 | 15 GB |
| MC ntuples | S81D/ToolAnalysis, earlier untagged version of the v2.0 code | `/pnfs/annie/persistent/users/doran/GENIE_CV_default_geometry_no_tilt_MC_ToolChain` | 1998 | 3.3 GB |

**POT:** 1.102e20 (ntuples)

### Vertex resolution { #vertex }

Electron-gun samples at 5, 7.5 and 10 MeV, used for the vertex resolution. No neutrino generator is involved.

| Stage | Software | Path | Files |
|---|---|---|---|
| WCSim, PMT | [S81D/WCSim](https://github.com/S81D/WCSim) | `/pnfs/annie/persistent/users/doran/vertex_error/{5MeV,7.5MeV,10MeV}` | 20 each |
| MC ntuples | S81D/ToolAnalysis, earlier untagged version of the v2.0 code | `/pnfs/annie/persistent/users/doran/vertex_error/ntuples/{5MeV,7.5MeV,10MeV}` | 20 each |

## NEUT { #neut }

!!! danger "Not a full NEUT simulation"
    These files hold **only** NC quasi-elastic events on ¹⁶O in the tank water, re-simulated with NEUT
    (all neutrino flavours, inside and outside the fiducial volume). Everything else, including the event
    rate and the neutrino energies, is GENIE's. **They can't be used on their own.**

To use them, remove the matching events from the [central-value](#central-value) v1.0 ntuples and add these
instead. The `neutinfo` tree in each `ghep` file gives the GENIE entry that each event replaces.

| Sample | Contents |
|---|---|
| `R2` | Base NEUT 6.1.4 |
| `R3` | NEUT 6.1.4 with NucDeEx 2.2.3 de-excitation |
| `SI` | Control: GENIE's own events through the same chain |

Each replaced event is simulated several times, so weight every copy:

| Runs | Event weight | Path | Ntuple files |
|---|---|---|---|
| 0–9 | 1/10 (`SI`: 1) | `/pnfs/annie/persistent/users/doran/NEUT_stage3/{R2,R3,SI}` | 10 each |
| 10–139 | 1/40 | `/pnfs/annie/persistent/users/doran/NEUT_stats/{R2,R3,SI}` | R2 126, R3 128, SI 129 |

Each has `ghep`, `anniedirt`, `wcsim` and `toolchain` (ntuples) folders. Only runs 0–139 exist. The
ntuples have no GENIE multisim weights.

## Skyshine neutrons { #skyshine }

Neutron-gun samples of skyshine neutrons
([DocDB 6712](https://annie-docdb.fnal.gov/cgi-bin/sso/ShowDocument?docid=6712)). `1/`, `2/` and `3/` have
the same configuration: combine them for more statistics.

| Stage | Software | Path | Files |
|---|---|---|---|
| WCSim, PMT | [S81D/WCSim](https://github.com/S81D/WCSim) | `/pnfs/annie/persistent/users/doran/simulated_skyshine/WCSim/{1,2,3}` | 20 each |
| MC ntuples | S81D/ToolAnalysis, earlier untagged version of the v2.0 code | `/pnfs/annie/persistent/users/doran/simulated_skyshine/ntuples` | 3 |

## Data { #data }

!!! danger "Blinded data"
    These samples are extracted from the full Generation 1 beam data, which is **blinded**. Please contact
    the analysis coordinators, Jingbo Wang and Andy Mastbaum, before accessing them, and follow the
    [blinding scheme](../getting-started.md#blinding).

BeamCluster ntuples and the filtered ntuples made from them, with the good-beam and off-beam selections of
[DocDB 6699](https://annie-docdb.fnal.gov/cgi-bin/sso/ShowDocument?docid=6699).

| Stage | Software | Path | Files | Size |
|---|---|---|---|---|
| BeamCluster ntuples | S81D/ToolAnalysis [`v1.0`](https://github.com/S81D/ToolAnalysis/releases/tag/v1.0): the Gen 1 tag v1.1 plus the vertex fit | `/pnfs/annie/persistent/users/doran/datasets/NCQE_BEAMCLUSTER_DATA` | — | 62 GB |
| Filtered beam data | extraction script in NCQE_XS_analysis | `/pnfs/annie/persistent/users/doran/datasets/NCQE_BEAMCLUSTER_DATA/EXTRACTED_FULL_BEAM_DATA` | 389 | 3.4 GB |
| Filtered off-beam data | extraction script in NCQE_XS_analysis | `/pnfs/annie/persistent/users/doran/datasets/NCQE_BEAMCLUSTER_DATA/EXTRACTED_FULL_OFFBEAM_DATA` | 389 | 0.2 GB |

!!! warning "Off-beam data"
    The MRD and FMV are not recorded in off-beam triggers. The NCQE analysis instead takes the
    beam-uncorrelated background from the 150 ns before the spill in beam triggers.

**POT and triggers by run (FY22–FY23):**
[`POT_trigger_FY22_23_summary.csv`](https://github.com/S81D/NCQE_XS_analysis/blob/main/lib/POT_trigger_FY22_23_summary.csv),
389 runs, about 2.6e20 POT (TOR860, good beam) and 6.1e7 triggers.

## Tuning samples { #tuning-samples }

MC that matches the [MC tuning data](calibration.md#mc-tuning-data). Tuning code:
[S81D/MC_tuning](https://github.com/S81D/MC_tuning).

| Sample | Path | Files |
|---|---|---|
| AmBe source, ports 1, 3 and 5, at z = −100, −50, 0, 50 and 100 cm (one folder per position; the port 4 files are missing) | `/pnfs/annie/persistent/users/doran/WCSim_AmBe_samples/PMT_tilt/QE_1.50_HM_1.25` | 20 per position |
| Michel electrons | `/pnfs/annie/persistent/users/doran/WCSim_dirt_samples/PMT_tilt/QE_1.50_HM_1.25` | 399,971 |
| Michel electrons, more statistics | `/pnfs/annie/persistent/users/doran/WCSim_dirt_samples/PMT_tilt/QE_1.50_HM_1.25_2` | 481,063 |
| Through-going muons | `/pnfs/annie/persistent/users/doran/WCSim_thru_samples/PMT_tilt/QE_1.5_HM_1.25` | 24,491 |
| Ntuples: Michel electrons (`michels_full_volume_default.root`) and muons (`genie_muons/`) | `/pnfs/annie/persistent/users/doran/WCSim_tuning_BC_root_files` | 8000 |

The Michel and muon folders are very large: avoid `ls -l` on them.
