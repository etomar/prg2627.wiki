```java
import java.util.Scanner;
public class Ejercicio3 {
    public static void main (String Args []){
        Scanner dato = new Scanner (System.in);

        int num1, num2, num3;

        System.out.println("Dame un numero: ");
        num1 = dato.nextInt();

        System.out.println("Dame otro numero: ");
        num2 = dato.nextInt();

        System.out.println("Dame otro numero: ");
        num3 = dato.nextInt();

        if (num1 > num2 && num1 > num3){
            if (num2 > num3){
                System.out.println("Orden: " + num1 + " , " + num2 + " , " + num3);
            }
            else {
                System.out.println("Orden: " + num1 + " , " + num3 + " , " + num2);
            }
        }
        
        else if (num2 > num1 && num2 > num3){
            if (num3 > num1){
                System.out.println("Orden: " + num2 + " , " + num3 + " , " + num1);
            }
            else {
                System.out.println("Orden: " + num2 + " , " + num1 + " , " + num3);
            }
        }
        
        else if (num1 == num2 || num1 == num3){
            System.out.println ("Uno de los numero es igual, vuelva a intentarlo");
        }
        else {
            if (num2 > num1) {
            System.out.println("Orden: " + num3 + " , " + num2 + " , " + num1);
            }
            else{
                System.out.println("Orden: " + num3 + " , " + num1 + " , " + num2);
            }
        }
        

    }
}
```