---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: "DFT-D3 implements a dispersion correction for density functionals,\
    \ Hartree-Fock and semi-empirical\n quantum chemical methods."
  license: Not confirmed
  name: DFT-D3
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
  softwareVersion: '[''3.2.0'']'
  url: https://www.chemie.uni-bonn.de/grimme/de/software/dft-d3
---
# DFT-D3


DFT-D3 implements a dispersion correction for density functionals, Hartree-Fock and semi-empirical
 quantum chemical methods.

<small>homepage: </small><span class="software-link">[https://www.chemie.uni-bonn.de/grimme/de/software/dft-d3](https://www.chemie.uni-bonn.de/grimme/de/software/dft-d3)</span>

## Available installations


|DFT-D3 version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|3.2.0|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202506">2025.06</span>|`DFT-D3/3.2.0-GCC-14.3.0`|