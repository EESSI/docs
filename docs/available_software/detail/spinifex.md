---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: 'Spinifex provides tools to calculate ionospheric Faraday rotation
    and TEC from GNSS (IONEX)

    data and models, for use in radio astronomy. This is used by LINC to correct for
    ionospheric effects.

    Note that LINC requires spinifex 1.x (<2.0).'
  license: Not confirmed
  name: spinifex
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
  softwareVersion: '[''1.4.1'']'
  url: https://git.astron.nl/RD/spinifex
---
# spinifex


Spinifex provides tools to calculate ionospheric Faraday rotation and TEC from GNSS (IONEX)
data and models, for use in radio astronomy. This is used by LINC to correct for ionospheric effects.
Note that LINC requires spinifex 1.x (<2.0).

<small>homepage: </small><span class="software-link">[https://git.astron.nl/RD/spinifex](https://git.astron.nl/RD/spinifex)</span>

## Available installations


|spinifex version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|1.4.1|`generic`: `aarch64`, `x86_64`, `riscv64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`, `aws/graviton4`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`, `graniterapids`<br/>|*(none)*|<span class="software-eessi-version-202606">2026.06</span>|`spinifex/1.4.1-foss-2026.1`|

## Extensions

Overview of extensions included in spinifex installations


### eval-type-backport


|`eval-type-backport` version|spinifex modules that include it|
| --- | --- |
|0.4.0|`spinifex/1.4.1-foss-2026.1`|

### fortranformat


|`fortranformat` version|spinifex modules that include it|
| --- | --- |
|2.0.3|`spinifex/1.4.1-foss-2026.1`|

### nest-asyncio


|`nest-asyncio` version|spinifex modules that include it|
| --- | --- |
|1.6.0|`spinifex/1.4.1-foss-2026.1`|

### ppigrf


|`ppigrf` version|spinifex modules that include it|
| --- | --- |
|2.1.0|`spinifex/1.4.1-foss-2026.1`|

### pyiri


|`pyiri` version|spinifex modules that include it|
| --- | --- |
|0.1.7|`spinifex/1.4.1-foss-2026.1`|

### spinifex


|`spinifex` version|spinifex modules that include it|
| --- | --- |
|1.4.1|`spinifex/1.4.1-foss-2026.1`|

### unlzw3


|`unlzw3` version|spinifex modules that include it|
| --- | --- |
|0.2.3|`spinifex/1.4.1-foss-2026.1`|