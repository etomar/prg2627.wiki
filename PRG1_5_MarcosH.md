```Java
//Autor MarcosH

import java.util.Scanner;

public class ParMayor {
    public static void main(String[] args) {
        Scanner teclado = new Scanner(System.in);
        int num, resultado;

        System.out.print("Introduce un número entero: ");
        num = teclado.nextInt();

        resultado = num + 2 - (num % 2);

        System.out.println("El número par mayor más próximo es: " + resultado);

        teclado.close();
    }
}
```