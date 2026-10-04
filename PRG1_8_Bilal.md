```Java

import java.util.Scanner;

public class PRG1_8{

    public static void main (String Args []){
        Scanner numero = new Scanner (System.in);
        
        int un, dec, cent, mil, inventir, num;
        
        System.out.println("Número de 4 cifras= ");
        num = numero.nextInt();

        un = num % 10; 
        dec = (num / 10) % 10; 
        cent = (num / 100) % 10; 
        mil = num / 1000;

        inventir = (un * 1000) + (dec * 100) + (cent * 10) + mil;
        System.out.println("El numero invertido es= " + inventir);
    }
}

```