---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: '

    LINC is a pipeline to correct for various instrumental and ionospheric effects
    in both LOFAR HBA and LOFAR LBA

    observations.

    '
  license: Not confirmed
  name: LINC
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
  softwareVersion: '[''5.2.1'', ''5.0'']'
  url: https://linc.readthedocs.io/en/latest/
---
# LINC



LINC is a pipeline to correct for various instrumental and ionospheric effects in both LOFAR HBA and LOFAR LBA
observations.


<small>homepage: </small><span class="software-link">[https://linc.readthedocs.io/en/latest/](https://linc.readthedocs.io/en/latest/)</span>

## Available installations


|LINC version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|5.2.1|`generic`: `aarch64`, `x86_64`, `riscv64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`, `aws/graviton4`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`, `graniterapids`<br/>|*(none)*|<span class="software-eessi-version-202606">2026.06</span>|`LINC/5.2.1-foss-2026.1`|
|5.0|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202306">2023.06</span>|`LINC/5.0-foss-2023b`|

## Extensions

Overview of extensions included in LINC installations


### backports.shutil_get_terminal_size


|`backports.shutil_get_terminal_size` version|LINC modules that include it|
| --- | --- |
|1.0.0|`LINC/5.0-foss-2023b`|

### bdsf


|`bdsf` version|LINC modules that include it|
| --- | --- |
|1.13.0.post2|`LINC/5.0-foss-2023b`|

### LINC


|`LINC` version|LINC modules that include it|
| --- | --- |
|5.2.1|`LINC/5.2.1-foss-2026.1`|
|5.0|`LINC/5.0-foss-2023b`|

### pyregion


|`pyregion` version|LINC modules that include it|
| --- | --- |
|2.3.0|`LINC/5.2.1-foss-2026.1`<br/>`LINC/5.0-foss-2023b`|

### scikit-fuzzy


|`scikit-fuzzy` version|LINC modules that include it|
| --- | --- |
|0.5.0|`LINC/5.2.1-foss-2026.1`|