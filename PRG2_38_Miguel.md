```Java
import java.util.Scanner;

public class Ejercicio38 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int num, max = Integer.MIN_VALUE;
        boolean negativo = false;
        String resultado;

        System.out.println("Dime numeros y para con 0");
        num = sc.nextInt();
        while (num != 0) {
            num = sc.nextInt();
            if (num > max) {
                max = num;
            }
            if (num < 0) {
                negativo = true;
            }
        }
        resultado = negativo == true ? "ha habido números negativos" : "no ha habido números negativos";
        System.out.println("El mayor ha sido " + max + " y " + resultado);
        
        sc.close();
    }
}
```