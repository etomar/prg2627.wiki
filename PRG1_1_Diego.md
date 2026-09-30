```java
//Autor: Diego Romero Almenara

import java.util.Scanner;

public class Ejercicio1 {
    public static void main (String Args []){
        Scanner solu = new Scanner (System.in);

        int num1, num2, num3, suma;
        
        System.out.println("Dame un numero: ");
        num1 = solu.nextInt();
        System.out.println("Dame otro numero: ");
        num2 = solu.nextInt();
        System.out.println("Dame otro numero: ");
        num3 = solu.nextInt();

        suma = num1 + num2 + num3;

        System.out.println(num1 + " + " + num2 + " + " + num3 + " = " + suma);
    }

}
```