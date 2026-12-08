---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: Fast, correct Python JSON library supporting dataclasses, datetimes,
    and numpy.
  license: Not confirmed
  name: orjson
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
  softwareVersion: '[''3.11.8'', ''3.11.4'', ''3.9.15'']'
  url: https://github.com/ijl/orjson
---
# orjson


Fast, correct Python JSON library supporting dataclasses, datetimes, and numpy.

<small>homepage: </small><span class="software-link">[https://github.com/ijl/orjson](https://github.com/ijl/orjson)</span>

## Available installations


|orjson version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|3.11.8|`generic`: `aarch64`, `x86_64`, `riscv64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`, `aws/graviton4`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`, `graniterapids`<br/>|*(none)*|<span class="software-eessi-version-202606">2026.06</span>|`orjson/3.11.8-GCCcore-15.2.0`|
|3.11.4|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202506">2025.06</span>|`orjson/3.11.4-GCCcore-14.3.0`|
|3.11.4|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202506">2025.06</span>|`orjson/3.11.4-GCCcore-14.2.0`|
|3.9.15|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202306">2023.06</span>|`orjson/3.9.15-GCCcore-12.3.0`|

## Extensions

Overview of extensions included in orjson installations


### librt


|`librt` version|orjson modules that include it|
| --- | --- |
|0.7.8|`orjson/3.11.8-GCCcore-15.2.0`|

### mypy


|`mypy` version|orjson modules that include it|
| --- | --- |
|1.19.1|`orjson/3.11.8-GCCcore-15.2.0`|
|1.18.2|`orjson/3.11.4-GCCcore-14.3.0`<br/>`orjson/3.11.4-GCCcore-14.2.0`|
|1.10.0|`orjson/3.9.15-GCCcore-12.3.0`|

### mypy_extensions


|`mypy_extensions` version|orjson modules that include it|
| --- | --- |
|1.1.0|`orjson/3.11.8-GCCcore-15.2.0`<br/>`orjson/3.11.4-GCCcore-14.3.0`|
|1.0.0|`orjson/3.11.4-GCCcore-14.2.0`<br/>`orjson/3.9.15-GCCcore-12.3.0`|

### orjson


|`orjson` version|orjson modules that include it|
| --- | --- |
|3.11.8|`orjson/3.11.8-GCCcore-15.2.0`|
|3.11.4|`orjson/3.11.4-GCCcore-14.3.0`<br/>`orjson/3.11.4-GCCcore-14.2.0`|
|3.9.15|`orjson/3.9.15-GCCcore-12.3.0`|

### pathspec


|`pathspec` version|orjson modules that include it|
| --- | --- |
|1.1.1|`orjson/3.11.8-GCCcore-15.2.0`|
|0.12.1|`orjson/3.11.4-GCCcore-14.3.0`<br/>`orjson/3.11.4-GCCcore-14.2.0`|

### ruff


|`ruff` version|orjson modules that include it|
| --- | --- |
|0.4.8|`orjson/3.9.15-GCCcore-12.3.0`|