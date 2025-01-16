## Fieldextra documentation (more is available in software package)

* [Fieldextra overview (PDF download)][overview]
* [Fieldextra first contact (PDF download)][first_contact]
* [Icon tools documentation (PDF download)][icon_tools]
* [Fieldextra history (summary)][history]
* [Fieldextra planning][planning]
* [Fieldextra usage and contact persons][usage]

[overview]: https://github.com/COSMO-ORG/fieldextra-wiki/wiki/0_Overview.pdf
[first_contact]: https://github.com/COSMO-ORG/fieldextra-wiki/wiki/1_FirstContact.pdf
[icon_tools]: https://github.com/COSMO-ORG/fieldextra-wiki/wiki/2_icontools.pdf
[history]: https://github.com/COSMO-ORG/fieldextra-wiki/wiki/History
[planning]: https://github.com/COSMO-ORG/fieldextra-wiki/wiki/Planning
[usage]: https://github.com/COSMO-ORG/fieldextra-wiki/wiki/Usage


## Use of fieldextra on new ECMWF platform (aa)

Before starting fieldextra it is necessary to relax system limits imposed on size of
stack, and to correctly set the OpenMP environment. In addition, fieldextra has been 
compiled with dynamic libraries, and the correct programming environment has to be loaded:

        ulimit -s unlimited              # unlimit stack size
        export OMP_STACKSIZE=500M        # increase OpenMP stack size
        module purge                     # load programming environment
        module load prgenv/gnu
