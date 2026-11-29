---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: PyBDSF (Blob Detector and Source Finder) decomposes radio interferometry
    images into sources.
  license: Not confirmed
  name: PyBDSF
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
  softwareVersion: '[''1.14.1'']'
  url: https://pybdsf.readthedocs.io/
---
# PyBDSF


PyBDSF (Blob Detector and Source Finder) decomposes radio interferometry images into sources.

<small>homepage: </small><span class="software-link">[https://pybdsf.readthedocs.io/](https://pybdsf.readthedocs.io/)</span>

## Available installations


|PyBDSF version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|1.14.1|`generic`: `aarch64`, `x86_64`, `riscv64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`, `aws/graviton4`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`, `graniterapids`<br/>|*(none)*|<span class="software-eessi-version-202606">2026.06</span>|`PyBDSF/1.14.1-gfbf-2026.1`|

## Extensions

Overview of extensions included in PyBDSF installations


### backports.shutil_get_terminal_size


|`backports.shutil_get_terminal_size` version|PyBDSF modules that include it|
| --- | --- |
|1.0.0|`PyBDSF/1.14.1-gfbf-2026.1`|

### bdsf


|`bdsf` version|PyBDSF modules that include it|
| --- | --- |
|1.14.1|`PyBDSF/1.14.1-gfbf-2026.1`|