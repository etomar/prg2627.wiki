```java
import java.util.Scanner;

public class prg2_ej25 {

    public static void main(String[] args) {
        Scanner tec = new Scanner(System.in);

        int contador = 0;
        int parMayor = 0;
        int imparMenor = 0;
        boolean Par = false;
        boolean Impar = false;

        while (contador < 10) {
            System.out.print("Introduce un valor: ");
            int n = tec.nextInt();

        if (n % 2 == 0) {

        if (!Par || n > parMayor) {
            parMayor = n;

            }
            Par = true;
            
        } else {
           
        if (!Impar || n < imparMenor) {
            imparMenor = n;
            
            }
           
            Impar = true;
            }

        contador++;
        }

        if (Par) {
            System.out.println("El par mayor es: " + parMayor);
        } else {
            System.out.println("No se ha introducido ningún par.");
        }

        if (Impar) {
            System.out.println("El impar menor es: " + imparMenor);
        } else {
            System.out.println("No se ha introducido ningún impar.");
        }

        tec.close();
    }
}
```