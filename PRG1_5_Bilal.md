```Java

import java.util.Scanner;

public class PRG1_5 {
    public static void main(String args[]) {
        Scanner tec = new Scanner(System.in);
        int num, resultado;

        System.out.println("Intoduce un número entero: ");
        num = tec.nextInt();

        resultado = num + 2 - (num % 2);
        
        System.out.println("El número par mayor más probable es: " + resultado);

        tec.close();
    }
}

```