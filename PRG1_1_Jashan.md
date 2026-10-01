```Java
import java.util.Scanner;

public class PRG1_1 {

    public static void main(String[] args) {

       
        int dato1, dato2, dato3, suma;
        Scanner tec = new Scanner(System.in);

        
        System.out.println("Dame un número: ");
        dato1 = tec.nextInt();
        
        System.out.println("Dame un número: ");
        dato2 = tec.nextInt();
        
        System.out.println("Dame un número: ");
        dato3 = tec.nextInt();

      
        suma = dato1 + dato2 + dato3;

       
        System.out.println(dato1 + " + " + dato2 + " + " + dato3 + " = " + suma);
    }
}

```