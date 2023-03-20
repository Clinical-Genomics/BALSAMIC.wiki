## BALSAMIC - Release 12

### Timeline and priorities
The aim for BALSAMIC 12 is to start the validation work at the end of May.

The features planned for implementation are prioritised in [here](https://github.com/orgs/Clinical-Genomics/projects/46/views/1), with the highest priority features being developed first.
Our intention is for the planned features to be part of the coming release. However, we can not guarantee that all features will make it into the final release.

### New Features

**Tumor mutation burden**

_Description goes here_

**CADD scores**

_Description goes here_

**Somatic Impact scores**

_Description goes here_

**Copy number - Loss of heterozygosity**

_Description goes here_

**GENS support**

_Description goes here_

### Technical improvements

**Restructuring core alignment workflow**

- Pre-processing and alignment of reads is done in parallel per sequencing lane to speed up analysis (primarily affecting WGS cases) and add lane information for improved variant-calling.
- Alignment workflow unified across TGA, WES and WGS to only use Sentieon tools.

**Improved handling of validation cases**

_Description goes here_

**Deployment tools**

_Description goes here_