---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: 'VeloxChem [RLV+20] is a Python-based open source quantum chemistry
    software for

    contemporary and future hardware architectures. It features interactive program
    access through

    Jupyter notebooks as well as massively parallel calculations in high-performance

    computing (HPC) environments.'
  license: Not confirmed
  name: VeloxChem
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
  softwareVersion: '[''1.0-rc4'']'
  url: https://veloxchem.org/docs/intro.html
---
# VeloxChem


VeloxChem [RLV+20] is a Python-based open source quantum chemistry software for
contemporary and future hardware architectures. It features interactive program access through
Jupyter notebooks as well as massively parallel calculations in high-performance
computing (HPC) environments.

<small>homepage: </small><span class="software-link">[https://veloxchem.org/docs/intro.html](https://veloxchem.org/docs/intro.html)</span>

## Available installations


|VeloxChem version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|1.0-rc4|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202506">2025.06</span>|`VeloxChem/1.0-rc4-foss-2025a`|
|1.0-rc4|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202306">2023.06</span>|`VeloxChem/1.0-rc4-foss-2023a`|

## Extensions

Overview of extensions included in VeloxChem installations


### geometric


|`geometric` version|VeloxChem modules that include it|
| --- | --- |
|1.1|`VeloxChem/1.0-rc4-foss-2025a`<br/>`VeloxChem/1.0-rc4-foss-2023a`|

### VeloxChem


|`VeloxChem` version|VeloxChem modules that include it|
| --- | --- |
|1.0-rc4|`VeloxChem/1.0-rc4-foss-2025a`<br/>`VeloxChem/1.0-rc4-foss-2023a`|