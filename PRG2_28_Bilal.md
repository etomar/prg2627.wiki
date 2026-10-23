```Java

import java.util.Scanner;

public class PRG2_28 {
    public static void main(String[] args) {
        Scanner tec = new Scanner(System.in);
        double nota, media, suma = 0;
        int cont = 0;

        System.out.println("Dame una nota (la última nota introducida debe ser negativa)");
        nota = tec.nextDouble();

        for ( ; nota >= 0; cont++){

            suma = suma + nota;

            System.out.println("Dame otra nota (negativa para acabar): ");
            nota = tec.nextDouble();
        }

        if (cont > 0) {
            media = suma / cont;
            System.out.println("La media es: " + media);
        } else {
            System.out.println("No se hay notas");
        }

        tec.close();

    }
}
```