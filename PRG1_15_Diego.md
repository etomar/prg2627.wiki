```java
import java.util.Scanner;

public class Ejercicio15 {
    public static void main (String Args []){
        Scanner dato = new Scanner (System.in);

        char c;
        int n;

        System.out.println("Dame un caracter en codigo ASCII: ");
        c = dato.next().charAt(0);

        n = (int)c; //Se pone "(int)" aqui exactamente para que pase el valor a decimal.

        System.out.println("Valor Decimal: " + n);
        System.out.printf("Valor Hexadecimal: %x " ,n); //Se aplica "%x" y "printf" para pasar el dato a Hexadecimal.
    }

}
```