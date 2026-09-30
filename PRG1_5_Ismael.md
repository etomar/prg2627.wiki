```java
import java.util.Scanner;

public class ParMasProximo {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Introduce un número entero: ");
        int numero = sc.nextInt();

        int parMasProximo;

        if (numero % 2 == 0) {
            // Ya es par, es el más próximo (mayor o igual)
            parMasProximo = numero;
        } else {
            // Es impar → el par mayor más próximo es numero + 1
            parMasProximo = numero + 1;
        }

        System.out.println("El número par mayor más próximo es: " + parMasProximo);

        sc.close();
    }
}

```