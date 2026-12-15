# Deprecated samples

Superseded samples, kept so past results can be reproduced. Don't start new work with them.

## Data { #data }

None yet.

## MC { #mc }

### `standard` GENIE, anniedirt and WCSim { #mc-standard }

<span class="badge deprecated">Deprecated</span>

**Why:** each file of 20,000 GENIE events used a single flux file, so the same beam neutrinos were
sampled many times and the true-energy spectra have spikes. Replaced by the `standardv1.0` GENIE and
anniedirt files used by the current [central value](gen1/mc.md#central-value). The old request sheet
also marked these WCSim files "incorrect QE".

| Stage | Path | Contents |
|---|---|---|
| GENIE | `/pnfs/annie/persistent/simulations/genie3/G1810a0211a/standard` | `hall`, `michel`, `tank` (with `ntuples`), `upstream`, `world` |
| anniedirt | `/pnfs/annie/persistent/simulations/g4dirt/G1810a0211a/standard` | `hall`, `michel`, `tank`, `upstream`, `world` |
| WCSim | `/pnfs/annie/persistent/simulations/wcsim/G1810a0211a/standard` | `hall`, `michel`, `michel2`, `tank` (with `pmt2`, `lappd2`, `pmt_train`, `lappd_train`), `upstream`, `world` |

### WCSim `standardv2.0.0_tilt` { #wcsim-tilt }

<span class="badge deprecated">Deprecated</span>

**Why:** the PMTs are tilted 53° but not shifted, which is no longer the best approximation of the
detector. Replaced by the tilted-and-shifted [central value](gen1/mc.md#central-value). Also holds test
samples for the tilt and for Yue Feng's LAPPD modifications.

| Stage | Path | Contents |
|---|---|---|
| WCSim | `/pnfs/annie/persistent/simulations/wcsim/G1810a0211a/standardv2.0.0_tilt` | `tank`, `world` (each `pmt`, `lappd`) |

### WCSim `standardv2.0.0`: untilted PMTs, CC tuning { #cc-untilted }

<span class="badge deprecated">Deprecated</span>

**Why:** WCSim v2.0.0-ANNIE multiplies the QE by an extra factor for each PMT
([`PMTwiseQE 1`](https://github.com/ANNIEsoft/WCSim/blob/v2.0.0-ANNIE/macros/tuning_parameters.mac#L22)). The
[central value](gen1/mc.md#central-value) doesn't, so the two differ by more than the tilt. Both use the
same GENIE and anniedirt files.

**No replacement:** there is currently no untilted sample with the CC tuning.

| Stage | Path | Contents |
|---|---|---|
| WCSim | `/pnfs/annie/persistent/simulations/wcsim/G1810a0211a/standardv2.0.0` | `tank`, `world` (each `pmt`, `lappd`) |

### NC-tuned detector variations with base GENIE { #nc-variations-base }

<span class="badge deprecated">Deprecated</span>

**Removed from disk in December 2026:** the `QGSP_BIC_HP`, `QGSP_INCLXX_HP` and `rce_0.95` samples made from
base GENIE. Replaced by the [variations of the empirical ¹⁶O model](gen1/ncqe.md#physics-list).
