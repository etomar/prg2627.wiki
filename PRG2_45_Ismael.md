```java
import java.util.Scanner;

public class tablasdemultiplicar {
    public static void main(String[] args) {
        Scanner teclado = new Scanner(System.in);

        System.out.print("Introduce un número de la tabla de multiplicar: ");
        int numero = teclado.nextInt();

        for (int i = 0; i <= 10; i++) {
            System.out.println(numero + " x " + i + " = " + (numero * i));
        }

        teclado.close();
        }
    }
```