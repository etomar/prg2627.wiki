```java
import java.util.Scanner;
public class Ejercicio5 {
    public static void main(String[] args) {
        Scanner dato = new Scanner(System.in);

        int num1, num2, seleccion, suma, resta, mult, div;

        System.out.println("Dame 2 numenos: ");
        num1 = dato.nextInt();
        num2 = dato.nextInt();
        
        System.out.println("De los 2 numeros que has escogido ¿Que te gustaria realizar de estas opciones?");
        System.out.println("1. Suma");
        System.out.println("2. Resta");
        System.out.println("3. Multiplicacion");
        System.out.println("4. Division");
        seleccion = dato.nextInt();

        switch (seleccion){
            case 1:
            suma = num1 + num2;
            System.out.println(num1 + " + " + num2 + " = " + suma);
            break;

            case 2:
            resta = num1 - num2;
            System.out.println(num1 + " - " + num2 + " = " + resta);
            break;

            case 3:
            mult = num1 * num2;
            System.out.println(num1 + " x " + num2 + " = " + mult);
            break;

            case 4:
            div = num1 / num2;
            System.out.println(num1 + " / " + num2 + " = " + div);
            break;

            default:
            System.out.println("La seleccion que has hecho no es validad");
        }
    }
}
```