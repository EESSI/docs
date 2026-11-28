---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: 'Python-casacore is a set of Python bindings for casacore,

    a c++ library used in radio astronomy. Python-casacore replaces the old pyrap.'
  license: Not confirmed
  name: python-casacore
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
  softwareVersion: '[''3.8.1'', ''3.5.2'']'
  url: https://casacore.github.io/python-casacore/#
---
# python-casacore


Python-casacore is a set of Python bindings for casacore,
a c++ library used in radio astronomy. Python-casacore replaces the old pyrap.

<small>homepage: </small><span class="software-link">[https://casacore.github.io/python-casacore/#](https://casacore.github.io/python-casacore/#)</span>

## Available installations


|python-casacore version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|3.8.1|`generic`: `aarch64`, `x86_64`, `riscv64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`, `aws/graviton4`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`, `graniterapids`<br/>|*(none)*|<span class="software-eessi-version-202606">2026.06</span>|`python-casacore/3.8.1-foss-2026.1`|
|3.5.2|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202306">2023.06</span>|`python-casacore/3.5.2-foss-2023b`|

## Extensions

Overview of extensions included in python-casacore installations


### python-casacore


|`python-casacore` version|python-casacore modules that include it|
| --- | --- |
|3.8.1|`python-casacore/3.8.1-foss-2026.1`|
|3.5.2|`python-casacore/3.5.2-foss-2023b`|

### setuptools


|`setuptools` version|python-casacore modules that include it|
| --- | --- |
|69.1.0|`python-casacore/3.5.2-foss-2023b`|