---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: "PyTables is a package for managing hierarchical datasets and designed\
    \ to efficiently and easily cope\n with extremely large amounts of data. PyTables\
    \ is built on top of the HDF5 library, using the Python language and the\n NumPy\
    \ package. It features an object-oriented interface that, combined with C extensions\
    \ for the performance-critical\n parts of the code (generated using Cython), makes\
    \ it a fast, yet extremely easy to use tool for interactively browsing,\n processing\
    \ and searching very large amounts of data. One important feature of PyTables\
    \ is that it optimizes memory and\n disk resources so that data takes much less\
    \ space (specially if on-flight compression is used) than other solutions\n such\
    \ as relational or object oriented databases."
  license: Not confirmed
  name: PyTables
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
  softwareVersion: '[''3.11.1'', ''3.10.2'', ''3.9.2'']'
  url: https://www.pytables.org
---
# PyTables


PyTables is a package for managing hierarchical datasets and designed to efficiently and easily cope
 with extremely large amounts of data. PyTables is built on top of the HDF5 library, using the Python language and the
 NumPy package. It features an object-oriented interface that, combined with C extensions for the performance-critical
 parts of the code (generated using Cython), makes it a fast, yet extremely easy to use tool for interactively browsing,
 processing and searching very large amounts of data. One important feature of PyTables is that it optimizes memory and
 disk resources so that data takes much less space (specially if on-flight compression is used) than other solutions
 such as relational or object oriented databases.

<small>homepage: </small><span class="software-link">[https://www.pytables.org](https://www.pytables.org)</span>

## Available installations


|PyTables version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|3.11.1|`generic`: `aarch64`, `x86_64`, `riscv64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`, `aws/graviton4`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`, `graniterapids`<br/>|*(none)*|<span class="software-eessi-version-202606">2026.06</span>|`PyTables/3.11.1-foss-2026.1`|
|3.10.2|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202506">2025.06</span>|`PyTables/3.10.2-foss-2025b`|
|3.10.2|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202506">2025.06</span>|`PyTables/3.10.2-foss-2025a`|
|3.9.2|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202306">2023.06</span>|`PyTables/3.9.2-foss-2023b`|

## Extensions

Overview of extensions included in PyTables installations


### blosc2


|`blosc2` version|PyTables modules that include it|
| --- | --- |
|4.0.0|`PyTables/3.11.1-foss-2026.1`|
|3.6.1|`PyTables/3.10.2-foss-2025b`|
|3.5.1|`PyTables/3.10.2-foss-2025a`|
|2.5.1|`PyTables/3.9.2-foss-2023b`|

### ndindex


|`ndindex` version|PyTables modules that include it|
| --- | --- |
|1.10.1|`PyTables/3.11.1-foss-2026.1`|
|1.10.0|`PyTables/3.10.2-foss-2025b`<br/>`PyTables/3.10.2-foss-2025a`|
|1.8|`PyTables/3.9.2-foss-2023b`|

### tables


|`tables` version|PyTables modules that include it|
| --- | --- |
|3.11.1|`PyTables/3.11.1-foss-2026.1`|
|3.10.2|`PyTables/3.10.2-foss-2025b`<br/>`PyTables/3.10.2-foss-2025a`|
|3.9.2|`PyTables/3.9.2-foss-2023b`|