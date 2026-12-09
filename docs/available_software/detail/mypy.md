---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: 'Mypy is an optional static type checker for Python that aims to combine
    the benefits of dynamic

    (or "duck") typing and static typing. Mypy combines the expressive power and convenience
    of Python with a powerful

    type system and compile-time type checking. Mypy type checks standard Python programs;
    run them using any Python VM

    with basically no runtime overhead.'
  license: Not confirmed
  name: mypy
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
  softwareVersion: '[''2.4.1'', ''1.19.1'']'
  url: https://mypy-lang.org
---
# mypy


Mypy is an optional static type checker for Python that aims to combine the benefits of dynamic
(or "duck") typing and static typing. Mypy combines the expressive power and convenience of Python with a powerful
type system and compile-time type checking. Mypy type checks standard Python programs; run them using any Python VM
with basically no runtime overhead.

<small>homepage: </small><span class="software-link">[https://mypy-lang.org](https://mypy-lang.org)</span>

## Available installations


|mypy version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|2.4.1|`generic`: `aarch64`, `x86_64`, `riscv64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`, `aws/graviton4`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`, `graniterapids`<br/>|*(none)*|<span class="software-eessi-version-202606">2026.06</span>|`mypy/2.4.1-GCCcore-15.2.0`|
|1.19.1|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202506">2025.06</span>|`mypy/1.19.1-GCCcore-14.3.0`|

## Extensions

Overview of extensions included in mypy installations


### ast-serialize


|`ast-serialize` version|mypy modules that include it|
| --- | --- |
|0.13.1|`mypy/2.4.1-GCCcore-15.2.0`|

### librt


|`librt` version|mypy modules that include it|
| --- | --- |
|0.16.0|`mypy/2.4.1-GCCcore-15.2.0`|
|0.7.8|`mypy/1.19.1-GCCcore-14.3.0`|

### mypy


|`mypy` version|mypy modules that include it|
| --- | --- |
|2.4.1|`mypy/2.4.1-GCCcore-15.2.0`|
|1.19.1|`mypy/1.19.1-GCCcore-14.3.0`|

### mypy-extensions


|`mypy-extensions` version|mypy modules that include it|
| --- | --- |
|1.2.0|`mypy/2.4.1-GCCcore-15.2.0`|
|1.1.0|`mypy/1.19.1-GCCcore-14.3.0`|

### pathspec


|`pathspec` version|mypy modules that include it|
| --- | --- |
|1.0.4|`mypy/1.19.1-GCCcore-14.3.0`|

### types-psutil


|`types-psutil` version|mypy modules that include it|
| --- | --- |
|7.2.1.20260116|`mypy/2.4.1-GCCcore-15.2.0`|

### types-setuptools


|`types-setuptools` version|mypy modules that include it|
| --- | --- |
|80.9.0.20251223|`mypy/2.4.1-GCCcore-15.2.0`|