---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: '

    Dimemas is a performance analysis tool for message-passing programs. It enables

    the user to develop and tune parallel applications on a workstation, while

    providing an accurate prediction of their performance on the parallel target

    machine. The Dimemas simulator reconstructs the time behavior of a parallel

    application on a machine modeled by a set of performance parameters.  Thus,

    performance experiments can be done easily. The supported target architecture

    classes include networks of workstations, single and clustered SMPs, distributed

    memory parallel computers, and even heterogeneous systems.'
  license: Not confirmed
  name: Dimemas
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
  softwareVersion: '[''5.6.0'']'
  url: https://tools.bsc.es/dimemas
---
# Dimemas



Dimemas is a performance analysis tool for message-passing programs. It enables
the user to develop and tune parallel applications on a workstation, while
providing an accurate prediction of their performance on the parallel target
machine. The Dimemas simulator reconstructs the time behavior of a parallel
application on a machine modeled by a set of performance parameters.  Thus,
performance experiments can be done easily. The supported target architecture
classes include networks of workstations, single and clustered SMPs, distributed
memory parallel computers, and even heterogeneous systems.

<small>homepage: </small><span class="software-link">[https://tools.bsc.es/dimemas](https://tools.bsc.es/dimemas)</span>

## Available installations


|Dimemas version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|5.6.0|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202506">2025.06</span>|`Dimemas/5.6.0-GCC-14.3.0`|