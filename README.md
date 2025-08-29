# Naivedhya-Dwivedi-program-for-grade-identifier
int main()
{
 int percentage;
 printf("enter percentage : ");
 scanf("%d", &percentage);
 if (percentage>=33 && percentage<50){
     printf("grade : E ");
 }
else if (percentage>=50 && percentage<70){
    printf("grade : D");
}
else if (percentage>=70 && percentage<80){
    printf("grade : C");
}
else if (percentage>=80 && percentage<90){
    printf("grade : B");
}
else if (percentage>=90 && percentage<95){
    printf("grade : A");
}
else if (percentage>=95 && percentage<=100){
    printf("grade : A+");
}
else if (percentage>=0 && percentage<33){
    printf("grade : FAIL");
}
return 0;
}
