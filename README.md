#include <stdio.h>

int main() {
    int a[10][10], b[10][10], result[10][10];
    int r, c, choice;

    printf("Enter rows and cols: ");
    scanf("%d %d", &r, &c);

    printf("Enter matrix A:\n");
    for (int i = 0; i < r; i++)
        for (int j = 0; j < c; j++)
            scanf("%d", &a[i][j]);

    printf("Enter matrix B:\n");
    for (int i = 0; i < r; i++)
        for (int j = 0; j < c; j++)
            scanf("%d", &b[i][j]);

    printf("1. Add\n2. Subtract\n3. Multiply\nChoose: ");
    scanf("%d", &choice);

    if (choice == 1)
        for (int i = 0; i < r; i++)
            for (int j = 0; j < c; j++)
                result[i][j] = a[i][j] + b[i][j];
    else if (choice == 2)
        for (int i = 0; i < r; i++)
            for (int j = 0; j < c; j++)
                result[i][j] = a[i][j] - b[i][j];
    else if (choice == 3)
        for (int i = 0; i < r; i++)
            for (int j = 0; j < c; j++) {
                result[i][j] = 0;
                for (int k = 0; k < c; k++)
                    result[i][j] += a[i][k] * b[k][j];
            }

    printf("Result:\n");
    for (int i = 0; i < r; i++) {
        for (int j = 0; j < c; j++)
            printf("%d ", result[i][j]);
        printf("\n");
    }

    return 0;
}
