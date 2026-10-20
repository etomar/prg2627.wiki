```java
import java.util.Scanner;
public class Ejercicio10 {
    public static void main(String Args []) {
        Scanner dato = new Scanner(System.in);

        int num1, num2, num3, num4;

        System.out.println("Dame 4 numeros: ");
        num1 = dato.nextInt();
        num2 = dato.nextInt();
        num3 = dato.nextInt();
        num4 = dato.nextInt();

        if (num1 > num2 && num1 > num3 && num1 > num4){
            System.out.println("El numero mayor es " + num1);
        }
        else if (num2 > num3 && num2 > num4 && num2 > num1) {
            System.out.println("El numero mayor es " + num2);
        }
        else if (num2 > num3 && num2 > num4 && num2 > num1) {
            System.out.println("El numero mayor es " + num2);
        }
        else if (num3 > num4 && num3 > num2 && num3 > num1) {
            System.out.println("El numero mayor es " + num3);
        }
        else if (num4 > num3 && num4 > num2 && num4 > num1) {
            System.out.println("El numero mayor es " + num4);
        }
        else{
            System.out.println("Los numeros son iguales");
        }

    }
}
```