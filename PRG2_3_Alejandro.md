```Java
/*
Autor:Alejandro
Fecha:14/10/26
Algoritmo que lee tres números cualesquiera y los escribe ordenados de forma ascendente.
*/
import java.util.Scanner;

    public class prg2_ej3 {

        public static void main(String []args) {


            int n1, n2, n3; 


            Scanner tec = new Scanner(System.in);


            System.out.println("Dame un número ");
            n1 = tec.nextInt();

            System.out.println("Dame un número ");
            n2 = tec.nextInt();

            System.out.println("Dame un número ");
            n3 = tec.nextInt();


            if (n1 <= n2 && n2 <= n3) {
                System.out.println(n1 + ", " + n2 + ", " + n3); }

            else if (n1 <= n3 && n3 <= n2) {
                System.out.println(n1 + ", " + n3 + ", " + n2); }

            else if (n2 <= n1 && n1 <= n3) {
                System.out.println(n2 + ", " + n1 + ", " + n3);}

            else if (n2 <= n3 && n3 <= n1) {
                System.out.println(n2 + ", " + n3 + ", " + n1); }

            else if (n3 <= n1 && n1 <= n2) {
                System.out.println(n3 + ", " + n1 + ", " + n2); }
            
            else {
                System.out.println(n3 + ", " + n2 + ", " + n1); }
        

        tec.close();



        }
    }

```