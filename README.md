### SWBio_DataScience_Project ###
## Individual project for SWBio Data Science: Predicting Amyloid Status from CSF Concentrations of Synaptic Proteins ##

  # Dataset Source: 
      Dryad dataset: https://datadryad.org/dataset/doi:10.5061/dryad.vdncjsxv4#citations 
      Primary publication: https://www.neurology.org/doi/pdf/10.1212/WNL.0000000000012853
      License: https://creativecommons.org/publicdomain/zero/1.0/

   # Files in this Repository:
      README.md
      Dataset
      Individual Project - CSF biomarkers in AD.ipynb
      Project Report (word doc)
      
   # Research Question: 
      Can synaptic proteins distinguish between people with and without signs of amyloid-beta deposition?

  #  Code Language and Location:
      Python, Google colab
      
   # Packages Used:
      Python 3.13.18
      numpy==2.4.6
      pandas==2.2.3
      matplotlib==3.10.0
      seaborn==0.13.2
      scipy==1.16.3
      scikit-learn==1.6.1
    
    
  #  Description of Cleaned Dataset:
      317 rows (represents number of participants). 
      7 columns (represents X and Y variables).
      
      Variables:
        Synaptic proteins:
          Neurogranin (pg/ml)
          Synaptotagmin (SYT1) (pM)
          SNAP25 (pM)
          GAP43 (pg/ml)
        Amyloid Group:
          CSF+PET+ 
          CSF+PET-
          CSF-PET-
        Amyloid Positive:
          0 = no
          1 = yes
        Amyloid Status:
          negative
          positive

      
  #  Sample Overview of Cleaned Dataset:
n  Neurogranin 	SYT1 	SNAP25 	GAP43  amyloid_group  amyloid_positive 	amyloid_status
0 	714.4 	46.59 	20.56 	2469.5 	CSF-PET- 	0 	Aβ negative
1 	867.9 	41.92 	22.23 	3229.6 	CSF-PET- 	0 	Aβ negative
5 	602.9 	43.83 	18.27 	2165.7 	CSF-PET- 	0 	Aβ negative
6 	1547.0 	76.75 	25.66 	5477.6 	CSF-PET- 	0 	Aβ negative
7 	490.6 	41.82 	19.71 	1634.4 	CSF-PET- 	0 	Aβ negative
... 	... 	... 	... 	... 	... 	... 	...
391 	1851.0 	85.88 	28.25 	6308.7 	CSF+PET+ 	1 	Aβ positive
392 	1387.0 	75.22 	25.91 	4499.5 	CSF+PET+ 	1 	Aβ positive
394 	596.5 	41.81 	21.64 	2085.5 	CSF-PET- 	0 	Aβ negative
395 	892.1 	48.44 	20.49 	2992.8 	CSF-PET- 	0 	Aβ negative
396 	1163.0 	67.95 	22.27 	4422.3 	CSF-PET- 	0 	Aβ negative
