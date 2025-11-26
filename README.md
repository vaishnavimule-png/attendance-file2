# attendance-file2
c
#include <stdio.h>

int main() {
    FILE *fp;
    char name[50];
    char status;
    int i,n;

    
    fp = fopen("attendance.txt", "w+");
    
      fprintf(fp, " ATTENDANCE LIST\n");
      
    printf("Enter no. of students:\n");
scanf("%d",&n);
    for (i = 1; i <= n; i++) 
    {
        printf("\nEnter name of student %d: ", i);
        scanf("%s", name);

        printf("Enter attendance (P/A): ");
        scanf(" %c", &status);
        
        printf("Attendance taken successfully!");

        fprintf(fp, "%s - %c\n", name, status);
    }
      
    fclose(fp);
    return 0;
}
