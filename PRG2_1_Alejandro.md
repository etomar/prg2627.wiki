```Java
/*
Autora:Alejandro
Fecha:14/10/26
Algoritmo que lee dos números y nos dice cuál es el mayor o si son iguales
*/
import java.util.Scanner;

public class prg2_ej1 {
    public static void main(String[] args) {

        int n1, n2;


        Scanner tec = new Scanner(System.in);


        System.out.println("Dame un número: ");
        n1 = tec.nextInt();


        System.out.println("Dame otro número: ");
        n2 = tec.nextInt();


        if (n1 > n2) {
            System.out.println("El número mayor es: " + n1); }

        else if (n2 > n1) {
            System.out.println("El número mayor es: " + n2); }

        else {
            System.out.println("Los números son iguales."); }


        tec.close();


    }
}

```