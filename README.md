### SWBio_DataScience_Project ###
## Individual project for SWBio Data Science: Predicting Amyloid Status from CSF Concentrations of Synaptic Proteins ##

  # Dataset Source: 
      Dryad dataset: https://datadryad.org/dataset/doi:10.5061/dryad.vdncjsxv4#citations 
      Primary publication: https://www.neurology.org/doi/pdf/10.1212/WNL.0000000000012853
      License: https://creativecommons.org/publicdomain/zero/1.0/

   # Files in this Repository:
      README.md
      Dataset (doi_10_5061_dryad_vdncjsxv4__v20211028.zip)
      Code (Individual Project - CSF biomarkers in AD.ipynb)
      Project Report (Data Science Report - Sophie Glover.docx)
      Figures and Tables produced
      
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
