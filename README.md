# OOP
dieseases 
class Bacteria:
    def __init__(self,name,shape,gram_stain):
        self.name=name
        self.shape=shape
        self.gram_stain=gram_stain

    def display_details(self):
        print(f"Bacteria:{self.name},Shape:{self.shape},Gram stain:{self.gram_stain}")

class PathogenicBacteria(Bacteria):
    def __init__(self,name,shape,gram_stain,disease):
        super().__init__(name,shape,gram_stain)
        self.disease=disease

    def display_details(self):
        print(f"Pathogenic Bacteria:{self.name},Shape:{self.shape},Gram stain:{self.gram_stain},Causes:{self.disease}")

    def is_dangerous(self):
        return self.disease is not None and self.disease !=""
#creating objects
bacteria1= Bacteria("Lactobacillus","Bacillus","Gram-positive")
bacteria2= Bacteria("Rhizobium","Bacillus","Gram-negative")

pathogen1= PathogenicBacteria("Mycobacterium tuberculosis","bacillus","Gram-positive","Tuberculosis")
pathogen2= PathogenicBacteria("Vibrio cholerae","bacillus","Gram-negative","Cholerae")

#displaying details
bacteria1.display_details()
bacteria2.display_details()
pathogen1.display_details()
pathogen2.display_details()

#checking dangerous property
print(f"{pathogen1.name} dangerous? {pathogen1.is_dangerous()}")
print(f"{pathogen2.name} dangerous? {pathogen2.is_dangerous()}")

