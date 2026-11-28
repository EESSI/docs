---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: 'Delly is an integrated structural variant (SV)

    and copy-number variant (CNV) prediction method that can discover,

    genotype and visualize deletions, insertions, tandem duplications,

    inversions and translocations at single-nucleotide resolution in

    short-read and long-read whole-genome sequencing data. It uses

    paired-ends, split-reads and read-depth to discover and

    genotype SVs in the genome.'
  license: Not confirmed
  name: Delly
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
  softwareVersion: '[''2.8.2'']'
  url: https://github.com/dellytools/delly/
---
# Delly


Delly is an integrated structural variant (SV)
and copy-number variant (CNV) prediction method that can discover,
genotype and visualize deletions, insertions, tandem duplications,
inversions and translocations at single-nucleotide resolution in
short-read and long-read whole-genome sequencing data. It uses
paired-ends, split-reads and read-depth to discover and
genotype SVs in the genome.

<small>homepage: </small><span class="software-link">[https://github.com/dellytools/delly/](https://github.com/dellytools/delly/)</span>

## Available installations


|Delly version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|2.8.2|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202506">2025.06</span>|`Delly/2.8.2-GCC-14.3.0`|