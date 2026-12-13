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
    
  # Description of Raw Dataset:
      397 rows × 5 columns

  #  Description of Cleaned Dataset:

      Rows before dropna: 397
      
      Number of NULL values in each column:
      Neurogranin       1
      SYT1             12
      SNAP25           11
      GAP43            22
      amyloid_group    58
      dtype: int64
      
      Rows after dropna: 317
      
       amyloid_group
      CSF-PET-    212
      CSF+PET-     82
      CSF+PET+     23
      Name: count, dtype: int64
      
       amyloid_status
      Aβ negative    212
      Aβ positive    105
      Name: count, dtype: int64
      
            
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
