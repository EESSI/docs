---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: Phonopy is an open source package of phonon calculations based on the
    supercell approach.
  license: Not confirmed
  name: phonopy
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
  softwareVersion: '[''2.43.2'']'
  url: https://phonopy.github.io/phonopy/
---
# phonopy


Phonopy is an open source package of phonon calculations based on the supercell approach.

<small>homepage: </small><span class="software-link">[https://phonopy.github.io/phonopy/](https://phonopy.github.io/phonopy/)</span>

## Available installations


|phonopy version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|2.43.2|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202506">2025.06</span>|`phonopy/2.43.2-foss-2025b`|

## Extensions

Overview of extensions included in phonopy installations


### phonopy


|`phonopy` version|phonopy modules that include it|
| --- | --- |
|2.43.2|`phonopy/2.43.2-foss-2025b`|

### symfc


|`symfc` version|phonopy modules that include it|
| --- | --- |
|1.5.4|`phonopy/2.43.2-foss-2025b`|