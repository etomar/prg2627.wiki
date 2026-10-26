```java
import java.util.Scanner;

public class prg2_ej24 {
    public static void main(String[] args) {


        int numero;
        int d = 0;


        Scanner tec = new Scanner(System.in);

            System.out.println("Dame un numero: ");

        numero = tec.nextInt();

        while (numero <= 0){


            System.out.println("El numero tiene que ser positivo");

            numero = tec.nextInt();
        } 
        
        while (numero > 9) {

            numero = numero / 10;
            d++;
        }
            
            System.out.println("El numero de dígitos es: " + d);


            tec.close();





    }
}
```