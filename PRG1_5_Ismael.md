```java
import java.util.Scanner;

public class ParMasProximo {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Introduce un número entero: ");
        int numero = sc.nextInt();

        int parMasProximo;

        if (numero % 2 == 0) {
            
            parMasProximo = numero;
        } else {
            
            parMasProximo = numero + 1;
        }

        System.out.println("El número par mayor más próximo es: " + parMasProximo);

        sc.close();
    }
}

```