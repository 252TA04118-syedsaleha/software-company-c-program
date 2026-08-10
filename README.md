#include <stdio.h>

int main()
{
    int choice, department;
    char name[50];
    int experience;

    printf("============================================\n");
    printf("          SOFTWARE COMPANY SYSTEM\n");
    printf("============================================\n");

    printf("\nEnter Employee Name: ");
    scanf("%49s", name);

    printf("Enter Years of Experience: ");
    scanf("%d", &experience);

    printf("\nWelcome %s!\n", name);

    printf("\n----------- COMPANY MENU -----------\n");
    printf("1. Employee Department\n");
    printf("2. Job Role\n");
    printf("3. Project Details\n");
    printf("4. Working Status\n");
    printf("5. Employee Level\n");
    printf("6. Company Information\n");
    printf("7. Exit\n");

    printf("\nEnter your choice: ");
    scanf("%d", &choice);

    switch(choice)
    {
        case 1:
            printf("\n----------- DEPARTMENTS -----------\n");
            printf("1. Software Development\n");
            printf("2. Testing\n");
            printf("3. Human Resources\n");
            printf("4. Database Management\n");
            printf("5. Cyber Security\n");

            printf("\nEnter department number: ");
            scanf("%d", &department);

            switch(department)
            {
                case 1:
                    printf("\nDepartment: Software Development\n");
                    printf("Team works on designing and developing software.\n");
                    break;

                case 2:
                    printf("\nDepartment: Software Testing\n");
                    printf("Team checks software quality and finds errors.\n");
                    break;

                case 3:
                    printf("\nDepartment: Human Resources\n");
                    printf("Team manages employees and recruitment.\n");
                    break;

                case 4:
                    printf("\nDepartment: Database Management\n");
                    printf("Team manages and maintains company databases.\n");
                    break;

                case 5:
                    printf("\nDepartment: Cyber Security\n");
                    printf("Team protects company systems and data.\n");
                    break;

                default:
                    printf("\nInvalid department number.\n");
            }
            break;

        case 2:
            printf("\n----------- JOB ROLES -----------\n");
            printf("1. Software Developer\n");
            printf("2. Web Developer\n");
            printf("3. Tester\n");
            printf("4. Database Administrator\n");
            printf("5. Project Manager\n");

            printf("\nSelect a job role: ");
            scanf("%d", &department);

            switch(department)
            {
                case 1:
                    printf("\nJob Role: Software Developer\n");
                    printf("Main work: Developing and maintaining software.\n");
                    break;

                case 2:
                    printf("\nJob Role: Web Developer\n");
                    printf("Main work: Creating and maintaining websites.\n");
                    break;

                case 3:
                    printf("\nJob Role: Software Tester\n");
                    printf("Main work: Testing applications and reporting bugs.\n");
                    break;

                case 4:
                    printf("\nJob Role: Database Administrator\n");
                    printf("Main work: Managing company databases.\n");
                    break;

                case 5:
                    printf("\nJob Role: Project Manager\n");
                    printf("Main work: Managing projects and teams.\n");
                    break;

                default:
                    printf("\nInvalid job role.\n");
            }
            break;

        case 3:
            printf("\n----------- PROJECT DETAILS -----------\n");
            printf("Project Name : Online Shopping System\n");
            printf("Technology   : C / Java / Python\n");
            printf("Team Size    : 8 Members\n");
            printf("Project Type : Software Application\n");
            printf("Status       : In Progress\n");
            break;

        case 4:
            printf("\n----------- WORKING STATUS -----------\n");
            printf("1. Working\n");
            printf("2. On Leave\n");
            printf("3. Work From Home\n");

            printf("\nEnter status: ");
            scanf("%d", &department);

            switch(department)
            {
                case 1:
                    printf("\nEmployee Status: Working\n");
                    break;

                case 2:
                    printf("\nEmployee Status: On Leave\n");
                    break;

                case 3:
                    printf("\nEmployee Status: Work From Home\n");
                    break;

                default:
                    printf("\nInvalid status.\n");
            }
            break;

        case 5:
            printf("\n----------- EMPLOYEE LEVEL -----------\n");

            if(experience < 0)
            {
                printf("Invalid experience.\n");
            }
            else if(experience == 0)
            {
                printf("Employee Level: Fresher\n");
            }
            else if(experience <= 2)
            {
                printf("Employee Level: Junior Employee\n");
            }
            else if(experience <= 5)
            {
                printf("Employee Level: Mid-Level Employee\n");
            }
            else
            {
                printf("Employee Level: Senior Employee\n");
            }
            break;

        case 6:
            printf("\n----------- COMPANY INFORMATION -----------\n");
            printf("Company Type : Software Company\n");
            printf("Industry     : Information Technology\n");
            printf("Employees    : Software Professionals\n");
            printf("Services     : Software Development\n");
            printf("             Web Development\n");
            printf("             Software Testing\n");
            printf("             Technical Support\n");
            printf("             Database Management\n");
            break;

        case 7:
            printf("\nExiting company system...\n");
            break;

        default:
            printf("\nInvalid choice!\n");
            printf("Please select a valid option.\n");
    }

    printf("\n============================================\n");
    printf("       SOFTWARE COMPANY SYSTEM END\n");
    printf("============================================\n");

    return 0;
}
