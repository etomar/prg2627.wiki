```java
import java.util.Scanner;

public class Ejercicio17 {
    public static void main (String Args []){
        Scanner dato = new Scanner (System.in);

        int num1, num2, num3, num4, suma, media;
        
        System.out.println("Dame el 1º numero: ");
        num1 = dato.nextInt();
        System.out.println("Dame el 2º numero: ");
        num2 = dato.nextInt();
        System.out.println("Dame el 3º numero: ");
        num3 = dato.nextInt();
        System.out.println("Dame el 4º numero: ");
        num4 = dato.nextInt();

        suma = num1 + num2 + num3 + num4;
        media = suma / 4;

        System.out.println("El resultado de la suma es = " + suma + " .Y su media es = " + media);
    }

}
```