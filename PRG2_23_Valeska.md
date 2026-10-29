´´´ Java
import java.util.Scanner;

class Ejercicio23 {

    public static void main(String[] args) {
        
        Scanner sc = new Scanner(System.in);
        int num, mayor = 0, menor = 0, igual = 0, i;

        for (i = 0; i < 100; i++){
            System.out.print("Introduce un número: ");
            num = sc.nextInt();

            if (num == 0)
                igual++;
            if (num > 0)
                mayor++;
            if (num < 0)
                menor++;
        }
        System.out.println("Números mayores de 0: " + mayor);
        System.out.println("Números iguales a 0: " + igual);
        System.out.println("Números menores de 0: " + menor);
        
        sc.close();
    }
}
´´´