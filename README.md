# 93.-Transpose-of-a-Matrix
A = [
    [5, 4, 3],
    [2, 4, 6],
    [4, 7, 9],
    [8, 1, 3]
]

# Empty transpose matrix
transResult = [[0 for _ in range(len(A))] for _ in range(len(A[0]))]

# Transpose
for i in range(len(A)):
    for j in range(len(A[0])):
        transResult[j][i] = A[i][j]

print("The transpose of matrix A is: ")
for res in transResult:
    print(res)
