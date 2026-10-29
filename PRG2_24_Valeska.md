```Java
import java.util.Scanner;

public class Ejercicio24 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int num, digitos = 0;

        System.out.print("Introduce un número: ");
        num = sc.nextInt();

        while (num < 0){
            System.out.println("Error, introduce un número positivo: ");
            num = sc.nextInt();
        }

        if (num == 0){
            digitos = 1;
        } else {
            while (num > 0){
                num /= 10;
                digitos++;
            }
        }
        
        System.out.println("El número tiene " + digitos + " dígito/s.");

        
        sc.close();
    }
}
```