```Java

//Autor MarcosH

import java.util.Scanner;

public class Caracter {
    public static void main(String[] args) {
      
        Scanner teclado = new Scanner(System.in);

        System.out.print("Introduce un carácter: ");
        char caracter = teclado.next().charAt(0);

        int codigo = (int) caracter;

        System.out.println("Código ASCII en decimal: " + codigo);
        System.out.printf("Código ASCII en hexadecimal: %x%n", codigo);

        teclado.close();
    }
}

```