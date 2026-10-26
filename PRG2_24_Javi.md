```Java

import java.util.Scanner;

public class PRG2_24_Javi {

public static void main(String[] args) {

    int numero, digitos=0;

    Scanner tec = new Scanner(System.in);

    System.out.println("Dame un número entero:");
    numero = tec.nextInt();

    while (numero<0) {
        System.out.println("El número debe ser positivo:");
        numero = tec.nextInt();
    }

    while (numero/10>=1) {
        numero=numero/10;
        digitos++;
    }

    System.out.println("El número tiene "+(digitos+1)+" digitos.");

    tec.close();
}
}
