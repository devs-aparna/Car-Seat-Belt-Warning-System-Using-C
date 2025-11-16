# Car-Seat-Belt-Warning-System-Using-C
A car seat belt warning system using an ON/OFF switch mechanism that alerts the driver when the seat belt is not fastened, thereby enhancing passenger safety.

    #include<stdio.h>
    int main()
    {
    int value;
    //prompt user to enter the seat belt status
    printf("Enter the value to check the seat belt status\n");
    scanf("%d",&value);
    
    if(value==0)
    {
        printf("The seat belt is not fastened. Please fasten the seat belt for safe driving\n");
    }
    else if(value==1)
    {
        printf("The seat belt is fastened. You are ready to drive.");
    }
    else
    {
        printf("The seat belt status is unrecognizable. Please enter a valid value.\n");
    }
    return 0;
    }
