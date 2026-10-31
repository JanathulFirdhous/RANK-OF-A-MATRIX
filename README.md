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
a = [[3.0, 2.0, 5.0],
     [1.0, 1.0, 2.0],
     [3.0, 3.0, 6.0]]

rows = len(a)
cols = len(a[0])
rank = 0

for col in range(cols):
    pivot = -1

    for i in range(rank, rows):
        if abs(a[i][col]) > 1e-9:
            pivot = i
            break

    if pivot == -1:
        continue

    a[rank], a[pivot] = a[pivot], a[rank]

    for i in range(rank + 1, rows):
        factor = a[i][col] / a[rank][col]

        for j in range(col, cols):
            a[i][j] -= factor * a[rank][j]

    rank += 1

    if rank == rows:
        break

print(rank
```
## Output:
<img width="411" height="370" alt="image" src="https://github.com/user-attachments/assets/bf53c4fa-a12a-41f5-a214-325c9a104b93" />

## Result:
Thus the rank for the given matrix is successfully solved by  using a python program.

