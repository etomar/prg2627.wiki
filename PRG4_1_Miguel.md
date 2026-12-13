```Java
// Autor: Miguel García
// Potenciar.java
public class Potenciar {
    public static int potencia(int a, int b){
        int res = 1;
        if (b != 0) {
            for (int i = 0; i < b; i++){
                res = res * a;
            }
        }
        else
            res = 1;
        return res;
    }
}

// Sumar.java
public class Sumar {
    public static int sumar(int a, int b){
        return a + b;
    }
}

// TestMates.java
import java.util.Scanner;

public class TestMates {
    public static void main(String[] args) {
        int a = 0;
        int b = 0;
        int sel = 3;
        boolean exit = false;
        Scanner sc = new Scanner(System.in);
        do{
            System.out.println("1. Sumar dos numeros enteros\n2. Potencia de dos numeros enteros\n0. Salir");
            sel = sc.nextInt();
            switch (sel) {
                case 1:
                    // no he hecho la comprobación de que sean enteros porque queria practicar mejor los metodos estaticos
                    System.out.println("Dime dos numeros enteros (por favor)");
                    a = sc.nextInt();
                    b = sc.nextInt();
                    System.out.println(Sumar.sumar(a, b)); 
                    break;
                case 2:
                    System.out.println("Dime dos numeros enteros (porfavor)");
                    a = sc.nextInt();
                    b = sc.nextInt();
                    System.out.println(Potenciar.potencia(a, b)); 
                    break;
                case 0:
                    exit = true;
                    break;
                default:
                    System.out.println("Opción incorrecta");
                    break;
            }
        } while(exit == false);
        sc.close();
    }
}

```