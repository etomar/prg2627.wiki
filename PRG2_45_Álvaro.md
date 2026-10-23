```java
import java.util.Scanner;
public class Ejercicio45{
    public static void main(String[]args){
        Scanner tec = new Scanner(System.in);

            System.out.println("¿Qué tabla de multiplicar quieres ver?");
            int num = tec.nextInt();

            System.out.println("");

            for(int cont = 1; cont <=10; cont++){
                int multiplicado = num * cont;
                System.out.println(num + " x " + cont + " = " + multiplicado);
            }
            
            System.out.println("");
            System.out.println("Gracias por ver");

    }
}
```