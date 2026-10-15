```Java
/*
Autor:Alejandro
Fecha:14/10/26
Algoritmo que lee tres números distintos y nos dice cuál de ellos es el mayor.
*/
import java.util.Scanner;

public class prg2_ej2 {
    public static void main(String[] args) {

        int n1, n2, n3;


        Scanner tec = new Scanner(System.in);


        System.out.println("Dame un número:");
        n1 = tec.nextInt();


        System.out.println("Dame un número:");
        n2 = tec.nextInt();


        System.out.println("Dame otro número");
        n3 = tec.nextInt();

        if (n1 > n2 && n1 >n3) {
            System.out.println("El numero mayor es: " + n1); }

        else if (n2 > n1 && n2 > n3) {
            System.out.println("El numero mayor es: " + n2); }
        
        else {
            System.out.println("El numero mayor es: " + n3);}


        tec.close();


    }
}

```