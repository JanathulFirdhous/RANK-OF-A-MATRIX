# RANK-OF-A-MATRIX
## Aim:
To write a python program to find the rank of a matrix
## Equipment’s required:
1. 	Hardware – PCs
2. 	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
### Step 1: Import the NumPy library.
### Step 2: Create the matrix A using np.array().
### Step 3: Using np.linalg.matrix_rank(), find the rank of the given matrix.
### Step 4: Print the rank of the matrix. 
## Program:
```
#Program to find the rank of a matrix.
#Developed by: Janathul Firdhous A
#RegisterNumber:212224040129
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
a=np.array([[1,2,3],[3,6,9]])
solution=np.linalg.matrix_rank(a)
print(solution)
```
## Output:
<img width="383" height="458" alt="image" src="https://github.com/user-attachments/assets/4b73339a-ac27-4dfc-b691-d2b0c43f1bbc" />

## Result:
Thus the rank for the given matrix is successfully solved by  using a python program.

