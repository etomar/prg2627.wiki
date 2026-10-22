```Java
import java.util.Scanner;

public class Ejercicio25 {
    public static void main(String[] args) {
        
        Scanner tec = new Scanner(System.in);

        int numero, cont, max, min;
        numero = 0;
        cont = 0;
        max = Integer.MIN_VALUE;
        min = Integer.MAX_VALUE;

        while (cont < 10) {
            System.out.println("Dame un número");
            numero = tec.nextInt();
            
            if (numero % 2 == 0){
                if (cont == 0 || numero > max) {
                    max = numero;
                }
            }else {
                if (cont == 0 || numero < min) {
                    min = numero;
                }
            }
               cont++;
        }

        System.out.println("El par mayor es: " + max);
        System.out.println("El impar menor es: " + min);
        
        tec.close();
        
    }
}
```