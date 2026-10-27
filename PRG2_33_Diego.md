```java
import java.util.Scanner;
public class Ejercicio33 {
    public static void main (String Args []){
        Scanner dato = new Scanner (System.in);
        
        int num1, num2, num3;

        System.out.println("Introduce tres numeros: ");
        num1 = dato.nextInt();
        num2 = dato.nextInt();
        num3 = dato.nextInt();

        if (num1 > num2 && num2 > num3 ){
            System.out.println("Orden: " + num1 + " , " + num2 + " , " + num3 );
        }
        else if (num1 > num3 && num3 > num2 ){
            System.out.println("Orden: " + num1 + " , " + num3 + " , " + num2 );
        }
        else if (num2 > num3 && num3 > num1){
            System.out.println("Orden: " + num2 + " , " + num3 + " , " + num1);
        }
        else if (num2 > num1 && num1 > num3){
            System.out.println("Orden: " + num2 + " , " + num1 + " , " + num3);
        }
        else if (num3 > num1 && num1 > num2){
            System.out.println("Orden: " + num3 + " , " + num1 + " , " + num2);
        }
         else if (num3 > num2 && num2 > num1){
            System.out.println("Orden: " + num3 + " , " + num2 + " , " + num1);
        }
    }
}
```