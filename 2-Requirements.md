# Requirements
- [Nextflow](https://www.nextflow.io/docs/latest/getstarted.html) 
- Java V11
- Python3

# Dependencies
- [Singularity](https://apptainer.org/admin-docs/master/installation.html#installation-on-linux)/Apptainer (-profile withsingularity)
	- Tested on Linux Server and HPC environments
	- Set common singularity image directory in nextflow.config
- [Docker](https://docs.docker.com/get-docker/) (-profile withdocker) 
	- Tested on M2 MacBook Air (small dataset, no local structure prediction) and Linux Server 
	- Start Docker before launching the pipeline 
- Conda (-profile withconda)
	- Select profile server or set Linux .yml file in nextflow.config 
	- Note: Due to issues with conda and t-coffee the .yml file may not be working anymore, better to try a local installation of t-coffee
- Local execution (-profile standard)

	- MAFFT
	- Biopython
	- BLAST (V2.14)
    - CD-Hit
	- Pandas
	- Matplotlib
	- [secstructartist](https://github.com/aethertier/secstructartist)
	- DSSP (Mac: V2.2 Linux: V3.0)
	- [IQ-TREE2](https://iqtree.github.io)
	- [T-Coffee](https://s3.eu-central-1.amazonaws.com/tcoffee-packages/Archives/T-COFFEE_distribution_Version_13.45.61.3c310a9.tar.gz) / [EasyBuild](https://github.com/vscentrum/vsc-software-stack/blob/site-vub/t/T-Coffee/T-Coffee-13.45.61.3c310a9.eb ) (V13.45.61.3c310a9)  
	- [TM-align](https://zhanggroup.org/TM-align/news.html) / [EasyBuild](https://github.com/easybuilders/easybuild-easyconfigs/blob/develop/easybuild/easyconfigs/t/TM-align/TM-align-20190822-GCC-11.3.0.eb ) (V20190822) 
	- [SAP](https://github.com/mathbio-nimr-mrc-ac-uk/SAP) / [EasyBuild](https://github.com/easybuilders/easybuild-easyconfigs/blob/develop/easybuild/easyconfigs/s/SAP/SAP-1.1.3-GCC-11.3.0.eb) (V1.1.3)
