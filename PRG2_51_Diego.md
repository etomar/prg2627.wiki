```java
import java.util.Scanner;
public class Ejercicio51 {
    public static void main(String[] args) {
        Scanner dato = new Scanner(System.in);
        
        int factor1, factor2, acumulador;
        acumulador = 0;

        System.out.println("Dame el 1º factor:");
        factor1 = dato.nextInt();
        System.out.println("Dame el 2º factor:");
        factor2 = dato.nextInt();

        while(factor2 > 0){

            if(factor2 % 2 != 0){ //Si el 2º factor no es par, guarda el 1º factor anterior
                acumulador = factor1;
            }

            factor1 *= 2;
            factor2 /= 2;
            acumulador = factor1;

            System.out.println("Factor 1: " + factor1);
            System.out.println("Factor 2: " + factor2);
            System.out.println("Acumulador : " + acumulador);
            System.out.println("----------------------------");
            
        }
    }
}
```