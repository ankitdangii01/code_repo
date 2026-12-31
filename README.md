#include <stdio.h>
#include <stdlib.h>

// Define a structure
struct Student
{
    int roll_no;
    char name[50];
    float marks;
};

int main()
{
    int n, i;

    struct Student *ptr;

    // Get the number of students
    printf("Enter the number of students: ");
    scanf("%d", &n);

    if (n <= 0)
    {
        printf("Invalid number of students!\n");
        return 1;
    }

    // Dynamically allocate memory
    ptr = malloc(n * sizeof(struct Student));

    // Check memory allocation
    if (ptr == NULL)
    {
        printf("Memory allocation failed!\n");
        return 1;
    }

    // Input student details
    for (i = 0; i < n; i++)
    {
        printf("\nEnter details of Student %d:\n", i + 1);

        printf("Roll Number: ");
        scanf("%d", &ptr[i].roll_no);

        printf("Name: ");
        scanf("%49s", ptr[i].name);

        printf("Marks: ");
        scanf("%f", &ptr[i].marks);
    }

    // Display student details
    printf("\n----- Student Details -----\n");

    for (i = 0; i < n; i++)
    {
        printf("\nStudent %d\n", i + 1);

        printf("Roll Number: %d\n", (ptr + i)->roll_no);
        printf("Name: %s\n", (ptr + i)->name);
        printf("Marks: %.2f\n", (ptr + i)->marks);
    }

    // Free dynamically allocated memory
    free(ptr);
    ptr = NULL;

    printf("\nMemory released successfully!\n");

    return 0;
}
