```Java
import java.util.Scanner;

public class Ejercicio24 {
    public static void main(String[] args) {
        
        Scanner tec = new Scanner(System.in);

        int num, digito;
        digito = 0;

        System.out.println("Dame un número");
        num = tec.nextInt();

        while (num < 0){
            System.out.println("Error dame un número positivo");
           num = tec.nextInt();
        }
        // El 0 tiene un dígito
        if (num == 0) {
            digito = 1;
        } else {
            while (num > 0) {
                num = num / 10;
                digito++;
            }
        }
        System.out.println("El número de dígitos es: " + digito);
        
        tec.close();
    }
}
```