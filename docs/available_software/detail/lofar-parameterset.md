---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: Python library to read and write LOFAR parameter sets (parsets), as
    used by e.g. DP3 and LoSoTo.
  license: Not confirmed
  name: lofar-parameterset
  offers:
    '@type': Offer
    price: 0
  operatingSystem: LINUX
  review:
    '@type': Review
    author:
      '@type': Organization
      name: EESSI
    reviewBody: Application has been successfully made available on all architectures
      supported by EESSI
    reviewRating:
      '@type': Rating
      ratingValue: 5
  softwareRequirements: See https://www.eessi.io/docs/ for how to make EESSI available
    on your system
  softwareVersion: '[''1.1'']'
  url: https://git.astron.nl/lofar2.0/lofar_pyparameterset
---
# lofar-parameterset


Python library to read and write LOFAR parameter sets (parsets), as used by e.g. DP3 and LoSoTo.

<small>homepage: </small><span class="software-link">[https://git.astron.nl/lofar2.0/lofar_pyparameterset](https://git.astron.nl/lofar2.0/lofar_pyparameterset)</span>

## Available installations


|lofar-parameterset version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|1.1|`generic`: `aarch64`, `x86_64`, `riscv64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`, `aws/graviton4`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`, `graniterapids`<br/>|*(none)*|<span class="software-eessi-version-202606">2026.06</span>|`lofar-parameterset/1.1-GCCcore-15.2.0`|

## Extensions

Overview of extensions included in lofar-parameterset installations


### lofar-parameterset


|`lofar-parameterset` version|lofar-parameterset modules that include it|
| --- | --- |
|1.1|`lofar-parameterset/1.1-GCCcore-15.2.0`|