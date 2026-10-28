```java
import java.util.Scanner;
public class Ejercicio36 {
    public static void main(String Args []){
        Scanner dato = new Scanner (System.in);

        int num1, num2, mult, div;
        
        System.out.println("Dame dos numeros: ");
        num1 = dato.nextInt();
        num2 = dato.nextInt();

        mult = num1 % num2;
        div = num2 % num1;
        
        
        /* //Primera Version (Quitando "Mult / Div")
        if(num2 < num1){
            if (num1 % num2 == 0){
                System.out.println("El numero " + num1 + " es multiplo de " + num2);
            }
            else{
                System.out.println("El numero " + num2 + " no es multiplo de " + num1);
            }
        }
        else if(num2 > num1){
            if (num2 % num1 == 0){
                System.out.println("El numero " + num2 + " es divisible de " + num1);
            }
            else{
                System.out.println("El numero " + num2 + " no es divisible de " + num1);
            }
        }
            */

        //Version final
        if (mult == 0){
            System.out.println("El numero " + num1 + " es multiplo de " + num2 + " y es divisor de " + num1);
        }
        else if (div == 0){
            System.out.println("El numero " + num2 + " es multiplo de " + num1 + " y es divisor de " + num2);
        }
        else{
            System.out.println("No son divisibles ni multiplos");
        }

    }
}
```