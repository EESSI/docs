---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: This bundle contains all dependencies needed to test astropy using
    pytest.
  license: Not confirmed
  name: astropy-testing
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
  softwareVersion: '[''8.0.1'', ''7.1.0'', ''7.0.0'']'
  url: https://www.astropy.org/
---
# astropy-testing


This bundle contains all dependencies needed to test astropy using pytest.

<small>homepage: </small><span class="software-link">[https://www.astropy.org/](https://www.astropy.org/)</span>

## Available installations


|astropy-testing version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|8.0.1|`generic`: `aarch64`, `x86_64`, `riscv64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`, `aws/graviton4`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`, `graniterapids`<br/>|*(none)*|<span class="software-eessi-version-202606">2026.06</span>|`astropy-testing/8.0.1-gfbf-2026.1`|
|7.1.0|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202506">2025.06</span>|`astropy-testing/7.1.0-gfbf-2025b`|
|7.0.0|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202306">2023.06</span>|`astropy-testing/7.0.0-gfbf-2023b`|

## Extensions

Overview of extensions included in astropy-testing installations


### pytest-arraydiff


|`pytest-arraydiff` version|astropy-testing modules that include it|
| --- | --- |
|0.7.0|`astropy-testing/8.0.1-gfbf-2026.1`|
|0.6.1|`astropy-testing/7.1.0-gfbf-2025b`<br/>`astropy-testing/7.0.0-gfbf-2023b`|

### pytest-astropy


|`pytest-astropy` version|astropy-testing modules that include it|
| --- | --- |
|0.11.0|`astropy-testing/8.0.1-gfbf-2026.1`<br/>`astropy-testing/7.1.0-gfbf-2025b`<br/>`astropy-testing/7.0.0-gfbf-2023b`|

### pytest-astropy-header


|`pytest-astropy-header` version|astropy-testing modules that include it|
| --- | --- |
|0.2.2|`astropy-testing/8.0.1-gfbf-2026.1`<br/>`astropy-testing/7.1.0-gfbf-2025b`<br/>`astropy-testing/7.0.0-gfbf-2023b`|

### pytest-cov


|`pytest-cov` version|astropy-testing modules that include it|
| --- | --- |
|5.0.0|`astropy-testing/7.0.0-gfbf-2023b`|

### pytest-doctestplus


|`pytest-doctestplus` version|astropy-testing modules that include it|
| --- | --- |
|1.7.1|`astropy-testing/8.0.1-gfbf-2026.1`|
|1.4.0|`astropy-testing/7.1.0-gfbf-2025b`|
|1.3.0|`astropy-testing/7.0.0-gfbf-2023b`|

### pytest-filter-subpackage


|`pytest-filter-subpackage` version|astropy-testing modules that include it|
| --- | --- |
|0.2.0|`astropy-testing/8.0.1-gfbf-2026.1`<br/>`astropy-testing/7.1.0-gfbf-2025b`<br/>`astropy-testing/7.0.0-gfbf-2023b`|

### pytest-mock


|`pytest-mock` version|astropy-testing modules that include it|
| --- | --- |
|3.14.0|`astropy-testing/7.0.0-gfbf-2023b`|

### pytest-remotedata


|`pytest-remotedata` version|astropy-testing modules that include it|
| --- | --- |
|0.4.1|`astropy-testing/8.0.1-gfbf-2026.1`<br/>`astropy-testing/7.1.0-gfbf-2025b`<br/>`astropy-testing/7.0.0-gfbf-2023b`|

### pytest_cov


|`pytest_cov` version|astropy-testing modules that include it|
| --- | --- |
|7.0.0|`astropy-testing/7.1.0-gfbf-2025b`|

### pytest_mock


|`pytest_mock` version|astropy-testing modules that include it|
| --- | --- |
|3.15.1|`astropy-testing/7.1.0-gfbf-2025b`|