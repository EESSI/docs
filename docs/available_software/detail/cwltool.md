---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: '

    This is the reference implementation of the Common Workflow Language open

    standards. It is intended to be feature complete and provide comprehensive

    validation of CWL files as well as provide other tools related to working with

    CWL.

    '
  license: Not confirmed
  name: cwltool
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
  softwareVersion: '[''3.3.20261106131234'', ''3.1.20250110105449'']'
  url: https://cwltool.readthedocs.io/
---
# cwltool



This is the reference implementation of the Common Workflow Language open
standards. It is intended to be feature complete and provide comprehensive
validation of CWL files as well as provide other tools related to working with
CWL.


<small>homepage: </small><span class="software-link">[https://cwltool.readthedocs.io/](https://cwltool.readthedocs.io/)</span>

## Available installations


|cwltool version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|3.3.20261106131234|`generic`: `aarch64`, `x86_64`, `riscv64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`, `aws/graviton4`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`, `graniterapids`<br/>|*(none)*|<span class="software-eessi-version-202606">2026.06</span>|`cwltool/3.3.20261106131234-foss-2026.1`|
|3.3.20261106131234|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202506">2025.06</span>|`cwltool/3.3.20261106131234-foss-2025b`|
|3.1.20250110105449|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202306">2023.06</span>|`cwltool/3.1.20250110105449-foss-2023b`|

## Extensions

Overview of extensions included in cwltool installations


### arcp


|`arcp` version|cwltool modules that include it|
| --- | --- |
|0.2.1|`cwltool/3.3.20261106131234-foss-2026.1`<br/>`cwltool/3.3.20261106131234-foss-2025b`|

### argcomplete


|`argcomplete` version|cwltool modules that include it|
| --- | --- |
|3.7.2|`cwltool/3.3.20261106131234-foss-2026.1`<br/>`cwltool/3.3.20261106131234-foss-2025b`|
|3.6.2|`cwltool/3.1.20250110105449-foss-2023b`|

### backports-zstd


|`backports-zstd` version|cwltool modules that include it|
| --- | --- |
|1.8.0|`cwltool/3.3.20261106131234-foss-2025b`|

### bagit


|`bagit` version|cwltool modules that include it|
| --- | --- |
|1.9.0|`cwltool/3.3.20261106131234-foss-2026.1`<br/>`cwltool/3.3.20261106131234-foss-2025b`|

### bleach


|`bleach` version|cwltool modules that include it|
| --- | --- |
|6.4.0|`cwltool/3.3.20261106131234-foss-2026.1`<br/>`cwltool/3.3.20261106131234-foss-2025b`|

### boltons


|`boltons` version|cwltool modules that include it|
| --- | --- |
|26.2.0|`cwltool/3.3.20261106131234-foss-2026.1`<br/>`cwltool/3.3.20261106131234-foss-2025b`|

### coloredlogs


|`coloredlogs` version|cwltool modules that include it|
| --- | --- |
|15.0.1|`cwltool/3.3.20261106131234-foss-2026.1`<br/>`cwltool/3.3.20261106131234-foss-2025b`<br/>`cwltool/3.1.20250110105449-foss-2023b`|

### conda-package-streaming


|`conda-package-streaming` version|cwltool modules that include it|
| --- | --- |
|0.13.0|`cwltool/3.3.20261106131234-foss-2026.1`<br/>`cwltool/3.3.20261106131234-foss-2025b`|

### cwl-upgrader


|`cwl-upgrader` version|cwltool modules that include it|
| --- | --- |
|1.2.15|`cwltool/3.3.20261106131234-foss-2026.1`<br/>`cwltool/3.3.20261106131234-foss-2025b`|
|1.2.12|`cwltool/3.1.20250110105449-foss-2023b`|

### cwl-utils


|`cwl-utils` version|cwltool modules that include it|
| --- | --- |
|0.47|`cwltool/3.3.20261106131234-foss-2026.1`<br/>`cwltool/3.3.20261106131234-foss-2025b`|
|0.38|`cwltool/3.1.20250110105449-foss-2023b`|

### cwltool


|`cwltool` version|cwltool modules that include it|
| --- | --- |
|3.3.20261106131234|`cwltool/3.3.20261106131234-foss-2026.1`<br/>`cwltool/3.3.20261106131234-foss-2025b`|
|3.1.20250110105449|`cwltool/3.1.20250110105449-foss-2023b`|

### galaxy-tool-util


|`galaxy-tool-util` version|cwltool modules that include it|
| --- | --- |
|26.1.2|`cwltool/3.3.20261106131234-foss-2026.1`<br/>`cwltool/3.3.20261106131234-foss-2025b`|

### galaxy-tool-util-models


|`galaxy-tool-util-models` version|cwltool modules that include it|
| --- | --- |
|26.1.2|`cwltool/3.3.20261106131234-foss-2026.1`<br/>`cwltool/3.3.20261106131234-foss-2025b`|

### galaxy-util


|`galaxy-util` version|cwltool modules that include it|
| --- | --- |
|26.1.2|`cwltool/3.3.20261106131234-foss-2026.1`<br/>`cwltool/3.3.20261106131234-foss-2025b`|

### humanfriendly


|`humanfriendly` version|cwltool modules that include it|
| --- | --- |
|10.0|`cwltool/3.3.20261106131234-foss-2026.1`<br/>`cwltool/3.3.20261106131234-foss-2025b`<br/>`cwltool/3.1.20250110105449-foss-2023b`|

### mistune


|`mistune` version|cwltool modules that include it|
| --- | --- |
|3.4.0|`cwltool/3.3.20261106131234-foss-2025b`|
|3.0.2|`cwltool/3.1.20250110105449-foss-2023b`|

### mypy-extensions


|`mypy-extensions` version|cwltool modules that include it|
| --- | --- |
|1.1.0|`cwltool/3.1.20250110105449-foss-2023b`|

### mypy_extensions


|`mypy_extensions` version|cwltool modules that include it|
| --- | --- |
|1.2.0|`cwltool/3.3.20261106131234-foss-2025b`|

### prov


|`prov` version|cwltool modules that include it|
| --- | --- |
|1.5.1|`cwltool/3.3.20261106131234-foss-2026.1`<br/>`cwltool/3.3.20261106131234-foss-2025b`<br/>`cwltool/3.1.20250110105449-foss-2023b`|

### pydantic-extra-types


|`pydantic-extra-types` version|cwltool modules that include it|
| --- | --- |
|2.11.1|`cwltool/3.3.20261106131234-foss-2026.1`<br/>`cwltool/3.3.20261106131234-foss-2025b`|

### pygments


|`pygments` version|cwltool modules that include it|
| --- | --- |
|2.20.0|`cwltool/3.3.20261106131234-foss-2025b`|

### pytest-httpserver


|`pytest-httpserver` version|cwltool modules that include it|
| --- | --- |
|1.2.0|`cwltool/3.3.20261106131234-foss-2026.1`<br/>`cwltool/3.3.20261106131234-foss-2025b`|

### pytest-mock


|`pytest-mock` version|cwltool modules that include it|
| --- | --- |
|3.17.0|`cwltool/3.3.20261106131234-foss-2025b`|

### pytest-retry


|`pytest-retry` version|cwltool modules that include it|
| --- | --- |
|1.7.0|`cwltool/3.3.20261106131234-foss-2026.1`<br/>`cwltool/3.3.20261106131234-foss-2025b`|

### rich-argparse


|`rich-argparse` version|cwltool modules that include it|
| --- | --- |
|1.8.0|`cwltool/3.3.20261106131234-foss-2025b`|
|1.7.1|`cwltool/3.1.20250110105449-foss-2023b`|

### ruamel.yaml


|`ruamel.yaml` version|cwltool modules that include it|
| --- | --- |
|0.19.1|`cwltool/3.3.20261106131234-foss-2025b`|

### schema-salad


|`schema-salad` version|cwltool modules that include it|
| --- | --- |
|8.10.20261106141337|`cwltool/3.3.20261106131234-foss-2025b`|
|8.9.20250408123006|`cwltool/3.1.20250110105449-foss-2023b`|

### spython


|`spython` version|cwltool modules that include it|
| --- | --- |
|0.3.14|`cwltool/3.3.20261106131234-foss-2026.1`<br/>`cwltool/3.3.20261106131234-foss-2025b`<br/>`cwltool/3.1.20250110105449-foss-2023b`|

### webencodings


|`webencodings` version|cwltool modules that include it|
| --- | --- |
|0.6.1|`cwltool/3.3.20261106131234-foss-2026.1`|

### werkzeug


|`werkzeug` version|cwltool modules that include it|
| --- | --- |
|3.1.9|`cwltool/3.3.20261106131234-foss-2026.1`<br/>`cwltool/3.3.20261106131234-foss-2025b`|

### zipstream-new


|`zipstream-new` version|cwltool modules that include it|
| --- | --- |
|1.1.8|`cwltool/3.3.20261106131234-foss-2026.1`<br/>`cwltool/3.3.20261106131234-foss-2025b`|