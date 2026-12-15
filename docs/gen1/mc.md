# Generation 1: MC

The simulation chain is **BNB flux (gsimple) → GENIE → anniedirt → WCSim → MC ntuples (ToolAnalysis)**.
New productions use [ANNIE_MC_Production](https://github.com/S81D/ANNIE_MC_Production).

Central productions live under
`/pnfs/annie/persistent/simulations/<software>/G1810a0211a/<production>/<volume>/`, where `<software>` is
`genie3`, `g4dirt` (anniedirt) or `wcsim`, and WCSim adds a `pmt/` or `lappd/` level.

## Software { #software }

| Stage | Repository | Version |
|---|---|---|
| GENIE | [ANNIEsoft/GENIE-v3](https://github.com/ANNIEsoft/GENIE-v3) | GENIE v3.0.6, tune G18_10a_02_11a |
| anniedirt | [ANNIEsoft/anniedirt](https://github.com/ANNIEsoft/anniedirt/tree/genie_3_0_6) | branch `genie_3_0_6` (container image `anniesoft/g4dirt:latest`) |
| WCSim | [ANNIEsoft/WCSim](https://github.com/ANNIEsoft/WCSim) | [v2.0.0-ANNIE](https://github.com/ANNIEsoft/WCSim/releases/tag/v2.0.0-ANNIE), [v2.1.0-ANNIE](https://github.com/ANNIEsoft/WCSim/releases/tag/v2.1.0-ANNIE) |
| WCSim, NC tuning | [S81D/WCSim](https://github.com/S81D/WCSim) | not yet merged into ANNIEsoft/WCSim |

anniedirt carries the GENIE final-state particles through the rock and hall until they reach the tank
water or another detector volume (MRD, FMV). Only those events go on to WCSim: for world samples that is
about 650 of the 20,000 events in each GENIE file, for tank samples nearly all of them.

## PMT configuration and tunings { #tunings }

From FY22 until the PMT repairs in December 2025, the WB and Watchman PMTs were tilted. In WCSim this is
modelled as a 53° tilt from the panel normal plus a 13.9 cm upward shift along the tank height.

**The MC has only been tuned for the tilted configuration, so the tilted geometry is the central value.**
Before the tilt was found, the MC assumed untilted PMTs. Because the tilt in the simulation is only
approximate, that untilted geometry is kept as a detector variation.

!!! warning "Data after the PMT repairs"
    Data from January 2026 onward (midway through FY26) has the repaired PMTs. The MC has **not** been
    tuned for it.

| Tuning | WCSim settings | Code |
|---|---|---|
| **CC tuning** | QE ratio 1.025 set in WCSim; parametric PMT model | [ANNIEsoft/WCSim](https://github.com/ANNIEsoft/WCSim) [v2.0.0-ANNIE](https://github.com/ANNIEsoft/WCSim/releases/tag/v2.0.0-ANNIE), [v2.1.0-ANNIE](https://github.com/ANNIEsoft/WCSim/releases/tag/v2.1.0-ANNIE) |
| **NC tuning** | PMT waveform simulation; PMT collection efficiency; QE ratio 1.50 ([settings](https://github.com/S81D/WCSim/blob/178af99dadd35fa137bd3f194e987e1d2022acf6/macros/tuning_parameters.mac#L14-L22)), multiplied by a further 1.25 for the Hamamatsu and Watchman PMTs ([factor per PMT](https://github.com/S81D/WCSim/blob/178af99dadd35fa137bd3f194e987e1d2022acf6/pmt_qe.txt)) | [S81D/WCSim](https://github.com/S81D/WCSim) (not yet merged into ANNIEsoft/WCSim) |

Unless a sample says otherwise, WCSim uses the Geant4 physics list **FTFP_BERT_HP** with the **ANNRI**
neutron-capture model.

The tuning to through-going muons and Michel electrons is described in *MC Tuning and Validation*
(S. Doran, [DocDB 5962](https://annie-docdb.fnal.gov/cgi-bin/sso/ShowDocument?docid=5962)).
ANNIE's WCSim has diverged from upstream WCSim: its tags start at v2.0.0-ANNIE, and earlier tags in the
repository are upstream's.

## Central value (CC tuning) { #central-value }

GENIE v3.0.6 with tune G18_10a_02_11a ([ANNIEsoft/GENIE-v3](https://github.com/ANNIEsoft/GENIE-v3)) and
anniedirt, both from the `standardv1.0` production, then WCSim v2.1.0-ANNIE with the tilted and shifted
PMTs and the CC tuning. Each GENIE file has 20,000 events drawn from 50 randomly chosen flux files, which
gives smooth true-energy spectra. The older `standard` production drew each file from a single flux file
and is [deprecated](../deprecated.md#mc-standard).

!!! tip "POT normalisation"
    GENIE stores the POT of each file as the weight of its `gtree` tree (`gtree->GetWeight()` in the ghep
    file; see [pot_from_ghep.py](https://github.com/S81D/ANNIE_MC_Production/blob/main/helpers/pot_from_ghep.py)).
    Normalise by summing it over the GENIE files behind the WCSim files you use. The per-event numbers below
    are for estimates only.

!!! note "WCSim version"
    The WCSim directory is called `standardv2.0.0_tilt_shift`, but it was made with WCSim
    **v2.1.0-ANNIE**. It also holds test samples for Yue Feng's LAPPD modifications.

### Central value: tank { #cv-tank }

<span class="badge recommended">Recommended</span>

Neutrino interactions in the tank.

| Stage | Software | Path |
|---|---|---|
| Flux | BNB gsimple, version TBD | `/pnfs/annie/persistent/users/jminock/flux` |
| GENIE | GENIE v3.0.6, G18_10a_02_11a | `/pnfs/annie/persistent/simulations/genie3/G1810a0211a/standardv1.0/tank` |
| anniedirt | anniedirt `genie_3_0_6` | `/pnfs/annie/persistent/simulations/g4dirt/G1810a0211a/standardv1.0/tank` |
| WCSim, PMT | WCSim v2.1.0-ANNIE, tilted PMTs, CC tuning | `/pnfs/annie/persistent/simulations/wcsim/G1810a0211a/standardv2.0.0_tilt_shift/tank/pmt` |
| WCSim, LAPPD | WCSim v2.1.0-ANNIE, tilted PMTs, CC tuning | `/pnfs/annie/persistent/simulations/wcsim/G1810a0211a/standardv2.0.0_tilt_shift/tank/lappd` |
| MC ntuples | — | not yet available |

**POT:** about 7.7e18 per GENIE file of 20,000 events, so about 3.9e14 per event · **Produced by:** James Minock ·
**Contact:** Andy Mastbaum or Steven Doran

### Central value: world { #cv-world }

<span class="badge recommended">Recommended</span>

Neutrino interactions anywhere in the world volume.

| Stage | Software | Path |
|---|---|---|
| Flux | BNB gsimple, version TBD | `/pnfs/annie/persistent/users/jminock/flux` |
| GENIE | GENIE v3.0.6, G18_10a_02_11a | `/pnfs/annie/persistent/simulations/genie3/G1810a0211a/standardv1.0/world` |
| anniedirt | anniedirt `genie_3_0_6` | `/pnfs/annie/persistent/simulations/g4dirt/G1810a0211a/standardv1.0/world` |
| WCSim, PMT | WCSim v2.1.0-ANNIE, tilted PMTs, CC tuning | `/pnfs/annie/persistent/simulations/wcsim/G1810a0211a/standardv2.0.0_tilt_shift/world/pmt` |
| WCSim, LAPPD | WCSim v2.1.0-ANNIE, tilted PMTs, CC tuning | `/pnfs/annie/persistent/simulations/wcsim/G1810a0211a/standardv2.0.0_tilt_shift/world/lappd` |
| MC ntuples | — | not yet available |

**POT:** about 5.5e16 per file (5000 files ≈ 2.8e20). Each WCSim file holds the events of one GENIE file
that reach the detector, about 650, so about 8.4e13 POT per WCSim event · **Produced by:** James Minock ·
**Contact:** Andy Mastbaum or Steven Doran

## Detector variations (CC tuning) { #detector-variations }

### Untilted PMTs { #untilted }

<span class="badge available">Available</span>

The central-value GENIE and anniedirt files with the PMTs in their untilted positions (WCSim
v2.0.0-ANNIE, CC tuning).

| Stage | Software | Path |
|---|---|---|
| GENIE, anniedirt | as the [central value](#central-value) | `/pnfs/annie/persistent/simulations/genie3/G1810a0211a/standardv1.0`, `/pnfs/annie/persistent/simulations/g4dirt/G1810a0211a/standardv1.0` |
| WCSim, tank, PMT | WCSim v2.0.0-ANNIE, untilted PMTs, CC tuning | `/pnfs/annie/persistent/simulations/wcsim/G1810a0211a/standardv2.0.0/tank/pmt` |
| WCSim, tank, LAPPD | WCSim v2.0.0-ANNIE, untilted PMTs, CC tuning | `/pnfs/annie/persistent/simulations/wcsim/G1810a0211a/standardv2.0.0/tank/lappd` |
| WCSim, world, PMT | WCSim v2.0.0-ANNIE, untilted PMTs, CC tuning | `/pnfs/annie/persistent/simulations/wcsim/G1810a0211a/standardv2.0.0/world/pmt` |
| WCSim, world, LAPPD | WCSim v2.0.0-ANNIE, untilted PMTs, CC tuning | `/pnfs/annie/persistent/simulations/wcsim/G1810a0211a/standardv2.0.0/world/lappd` |

**POT:** as the central value · **Produced by:** James Minock · **Contact:** Andy Mastbaum or Steven Doran

## NC-tuned samples { #nc-samples }

World-volume samples with the NC tuning, made for the NCQE analysis. They are all on the
[NCQE analysis](ncqe.md){ #special } page:

| Sample | Use |
|---|---|
| [GENIE-Base](ncqe.md#genie-base) | Standard GENIE. A central value for any analysis that needs the NC tuning |
| [Empirical ¹⁶O model](ncqe.md#central-value){ #genie-o16 } | The NCQE central value |
| [Detector variations](ncqe.md#variations){ #nc-variations } | Physics list, energy scale, untilted PMTs, vertex resolution |
| [NEUT](ncqe.md#neut){ #alternative-models } | NC quasi-elastic events on ¹⁶O only, not a full simulation |
| [Skyshine neutrons](ncqe.md#skyshine){ #skyshine } | Neutron gun |
| [Tuning samples](ncqe.md#tuning-samples){ #mc-tuning-samples } | AmBe, Michel electrons, through-going muons |

## GENIE-Base with the CC tuning { #nc-tuning }

<span class="badge available">Available</span>

A second, statistically independent world sample with the same GENIE build and tune as the
[central value](#central-value). It was generated with a smaller flux window and rock box, so each file holds
more POT (about 1.13e17 instead of 5.5e16). The same events with the NC tuning are on the
[NCQE analysis](ncqe.md#genie-base) page.

| Stage | Software | Path | Files | Size |
|---|---|---|---|---|
| GENIE, anniedirt | as [GENIE-Base](ncqe.md#genie-base) | `/pnfs/annie/persistent/users/doran/GENIE-Base/genie`, `/pnfs/annie/persistent/users/doran/GENIE-Base/anniedirt/annie` | 4000, 3996 | 112 GB |
| WCSim, PMT | WCSim v2.1.0-ANNIE (as the central value), tilted PMTs | `/pnfs/annie/persistent/users/doran/GENIE-Base/wcim/CC_tuning` | 3994 | 57 GB |
| MC ntuples | ANNIEsoft/ToolAnalysis [`Application`, 3 November 2026](https://github.com/ANNIEsoft/ToolAnalysis/tree/adf78f9ecc3624cb1e0750e8a3de88cdf77d657e) | `/pnfs/annie/persistent/users/doran/GENIE-Base/MC_toolchain/CC_tuning` | 3932 | 86 GB |

**POT:** 4.430e20 (ntuples) · **Contact:** Steven Doran

**Note:** the WCSim folder is spelled `wcim`.

## MC ntuples { #mc-ntuples }

- **CC analysis:** [GENIE-Base with the CC tuning](#nc-tuning), made with the main ToolAnalysis branch
  ([`Application`, 3 November 2026](https://github.com/ANNIEsoft/ToolAnalysis/tree/adf78f9ecc3624cb1e0750e8a3de88cdf77d657e))
- **NC analysis:** [NCQE analysis](ncqe.md), made with S81D/ToolAnalysis
  [`ncqe-mc-production-2026-10`](https://github.com/S81D/ToolAnalysis/tree/ncqe-mc-production-2026-10)

The [central value](#central-value) itself has no ntuples yet; they will come from
[ANNIE_MC_Production](https://github.com/S81D/ANNIE_MC_Production).
