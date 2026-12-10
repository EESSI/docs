---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: 'Modin uses Ray, Dask or Unidist to provide an effortless way to speed
    up your pandas notebooks,

    scripts, and libraries. '
  license: Not confirmed
  name: modin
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
  softwareVersion: '[''0.37.1'']'
  url: https://github.com/modin-project/modin
---
# modin


Modin uses Ray, Dask or Unidist to provide an effortless way to speed up your pandas notebooks,
scripts, and libraries. 

<small>homepage: </small><span class="software-link">[https://github.com/modin-project/modin](https://github.com/modin-project/modin)</span>

## Available installations


|modin version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|0.37.1|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202506">2025.06</span>|`modin/0.37.1-foss-2025b`|

## Extensions

Overview of extensions included in modin installations


### modin


|`modin` version|modin modules that include it|
| --- | --- |
|0.37.1|`modin/0.37.1-foss-2025b`|

### unidist


|`unidist` version|modin modules that include it|
| --- | --- |
|0.7.2|`modin/0.37.1-foss-2025b`|