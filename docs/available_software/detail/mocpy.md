---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: 'MOCPy is a Python library allowing easy creation, parsing and manipulation
    of

    Multi-Order Coverage maps (MOCs), as defined by the IVOA MOC standard.'
  license: Not confirmed
  name: mocpy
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
  softwareVersion: '[''0.20.0'']'
  url: https://cds-astro.github.io/mocpy/
---
# mocpy


MOCPy is a Python library allowing easy creation, parsing and manipulation of
Multi-Order Coverage maps (MOCs), as defined by the IVOA MOC standard.

<small>homepage: </small><span class="software-link">[https://cds-astro.github.io/mocpy/](https://cds-astro.github.io/mocpy/)</span>

## Available installations


|mocpy version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|0.20.0|`generic`: `aarch64`, `x86_64`, `riscv64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`, `aws/graviton4`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`, `graniterapids`<br/>|*(none)*|<span class="software-eessi-version-202606">2026.06</span>|`mocpy/0.20.0-gfbf-2026.1`|