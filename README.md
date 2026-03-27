# menu-em-c

#include <stdio.h>
#include <stdlib.h>

int main()
{
    float n1, n2;
    char opcao;
    
    while(opcao != 'e'){
	   	printf("=====MENU=====\n");
  		printf("a) Somar os valores\n");
	    printf("b) Subtrair x por y\n");
   	    printf("c) Dividir x por y\n");
	    printf("d) multiplicar os valores\n");
  	    printf("e) sair do programa\n");
  	    scanf(" %c", &opcao);
  	   
		
		if(opcao == 'a'){
			printf("Digite os valores de n1 e n2: \n");
			scanf("%f %f", &n1, &n2);
			printf("Resultado: %.2f\n", n1 + n2);
		}
		
		if(opcao == 'b'){
			printf("Digite os valores de n1 e n2: \n");
			scanf("%f %f", &n1, &n2);
			printf("Resultado: %.2f\n", n1 - n2);
		}
		
		if(opcao == 'c'){
			printf("Digite os valores de n1 e n2: \n");
			scanf("%f %f", &n1, &n2);
			printf("Resultado: %.2f\n", n1 / n2);
		}
	
		if(opcao == 'd'){
		   	printf("Digite os valores de n1 e n2: \n");
		   	scanf("%f %f", &n1, &n2);
		   	printf("Resultado: %.2f\n", n1 * n2);
		}
		
		
		
		
	}
	

    
    return 0;
}
