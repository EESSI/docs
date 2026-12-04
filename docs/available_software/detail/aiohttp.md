---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: Asynchronous HTTP client/server framework for asyncio and Python.
  license: Not confirmed
  name: aiohttp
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
  softwareVersion: '[''3.14.3'', ''3.12.15'', ''3.12.13'', ''3.9.5'', ''3.8.5'']'
  url: https://github.com/aio-libs/aiohttp
---
# aiohttp


Asynchronous HTTP client/server framework for asyncio and Python.

<small>homepage: </small><span class="software-link">[https://github.com/aio-libs/aiohttp](https://github.com/aio-libs/aiohttp)</span>

## Available installations


|aiohttp version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|3.14.3|`generic`: `aarch64`, `x86_64`, `riscv64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`, `aws/graviton4`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`, `graniterapids`<br/>|*(none)*|<span class="software-eessi-version-202606">2026.06</span>|`aiohttp/3.14.3-GCCcore-15.2.0`|
|3.12.15|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202506">2025.06</span>|`aiohttp/3.12.15-GCCcore-14.3.0`|
|3.12.13|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202506">2025.06</span>|`aiohttp/3.12.13-GCCcore-14.2.0`|
|3.9.5|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202306">2023.06</span>|`aiohttp/3.9.5-GCCcore-13.2.0`|
|3.8.5|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202306">2023.06</span>|`aiohttp/3.8.5-GCCcore-12.3.0`|

## Extensions

Overview of extensions included in aiohttp installations


### aiobotocore


|`aiobotocore` version|aiohttp modules that include it|
| --- | --- |
|3.9.1|`aiohttp/3.14.3-GCCcore-15.2.0`|
|2.23.2|`aiohttp/3.12.15-GCCcore-14.3.0`|
|2.23.0|`aiohttp/3.12.13-GCCcore-14.2.0`|

### aiohappyeyeballs


|`aiohappyeyeballs` version|aiohttp modules that include it|
| --- | --- |
|2.7.1|`aiohttp/3.14.3-GCCcore-15.2.0`|
|2.6.1|`aiohttp/3.12.15-GCCcore-14.3.0`<br/>`aiohttp/3.12.13-GCCcore-14.2.0`|
|2.3.2|`aiohttp/3.9.5-GCCcore-13.2.0`|

### aiohttp


|`aiohttp` version|aiohttp modules that include it|
| --- | --- |
|3.14.3|`aiohttp/3.14.3-GCCcore-15.2.0`|
|3.12.15|`aiohttp/3.12.15-GCCcore-14.3.0`|
|3.12.13|`aiohttp/3.12.13-GCCcore-14.2.0`|
|3.9.5|`aiohttp/3.9.5-GCCcore-13.2.0`|
|3.8.5|`aiohttp/3.8.5-GCCcore-12.3.0`|

### aioitertools


|`aioitertools` version|aiohttp modules that include it|
| --- | --- |
|0.13.0|`aiohttp/3.14.3-GCCcore-15.2.0`|
|0.12.0|`aiohttp/3.12.15-GCCcore-14.3.0`<br/>`aiohttp/3.12.13-GCCcore-14.2.0`|

### aiosignal


|`aiosignal` version|aiohttp modules that include it|
| --- | --- |
|1.4.0|`aiohttp/3.14.3-GCCcore-15.2.0`<br/>`aiohttp/3.12.15-GCCcore-14.3.0`|
|1.3.2|`aiohttp/3.12.13-GCCcore-14.2.0`|
|1.3.1|`aiohttp/3.9.5-GCCcore-13.2.0`<br/>`aiohttp/3.8.5-GCCcore-12.3.0`|

### async-timeout


|`async-timeout` version|aiohttp modules that include it|
| --- | --- |
|4.0.3|`aiohttp/3.9.5-GCCcore-13.2.0`<br/>`aiohttp/3.8.5-GCCcore-12.3.0`|

### async_timeout


|`async_timeout` version|aiohttp modules that include it|
| --- | --- |
|5.0.1|`aiohttp/3.14.3-GCCcore-15.2.0`<br/>`aiohttp/3.12.15-GCCcore-14.3.0`<br/>`aiohttp/3.12.13-GCCcore-14.2.0`|

### botocore


|`botocore` version|aiohttp modules that include it|
| --- | --- |
|1.43.75|`aiohttp/3.14.3-GCCcore-15.2.0`|
|1.39.8|`aiohttp/3.12.15-GCCcore-14.3.0`|
|1.38.27|`aiohttp/3.12.13-GCCcore-14.2.0`|

### expandvars


|`expandvars` version|aiohttp modules that include it|
| --- | --- |
|1.1.2|`aiohttp/3.14.3-GCCcore-15.2.0`|
|1.1.1|`aiohttp/3.12.15-GCCcore-14.3.0`|
|1.0.0|`aiohttp/3.12.13-GCCcore-14.2.0`|
|0.12.0|`aiohttp/3.9.5-GCCcore-13.2.0`|

### frozenlist


|`frozenlist` version|aiohttp modules that include it|
| --- | --- |
|1.8.0|`aiohttp/3.14.3-GCCcore-15.2.0`|
|1.7.0|`aiohttp/3.12.15-GCCcore-14.3.0`<br/>`aiohttp/3.12.13-GCCcore-14.2.0`|
|1.4.1|`aiohttp/3.9.5-GCCcore-13.2.0`|
|1.4.0|`aiohttp/3.8.5-GCCcore-12.3.0`|

### jmespath


|`jmespath` version|aiohttp modules that include it|
| --- | --- |
|1.0.1|`aiohttp/3.14.3-GCCcore-15.2.0`<br/>`aiohttp/3.12.15-GCCcore-14.3.0`<br/>`aiohttp/3.12.13-GCCcore-14.2.0`|

### multidict


|`multidict` version|aiohttp modules that include it|
| --- | --- |
|6.7.1|`aiohttp/3.14.3-GCCcore-15.2.0`|
|6.6.3|`aiohttp/3.12.15-GCCcore-14.3.0`|
|6.4.4|`aiohttp/3.12.13-GCCcore-14.2.0`|
|6.0.5|`aiohttp/3.9.5-GCCcore-13.2.0`|
|6.0.4|`aiohttp/3.8.5-GCCcore-12.3.0`|

### propcache


|`propcache` version|aiohttp modules that include it|
| --- | --- |
|0.5.2|`aiohttp/3.14.3-GCCcore-15.2.0`|
|0.3.2|`aiohttp/3.12.15-GCCcore-14.3.0`<br/>`aiohttp/3.12.13-GCCcore-14.2.0`|

### wrapt


|`wrapt` version|aiohttp modules that include it|
| --- | --- |
|2.4.0|`aiohttp/3.14.3-GCCcore-15.2.0`|
|1.17.2|`aiohttp/3.12.15-GCCcore-14.3.0`<br/>`aiohttp/3.12.13-GCCcore-14.2.0`|

### yarl


|`yarl` version|aiohttp modules that include it|
| --- | --- |
|1.24.5|`aiohttp/3.14.3-GCCcore-15.2.0`|
|1.20.1|`aiohttp/3.12.15-GCCcore-14.3.0`<br/>`aiohttp/3.12.13-GCCcore-14.2.0`|
|1.9.4|`aiohttp/3.9.5-GCCcore-13.2.0`|
|1.9.2|`aiohttp/3.8.5-GCCcore-12.3.0`|