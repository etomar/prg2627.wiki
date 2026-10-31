```java
import java.util.Scanner;
public class Ejercicio56 {
    public static void main(String[] args) {
       Scanner dato = new Scanner(System.in);
       
       int num, divisor;
       divisor = 2;

       System.out.println("Dame un numero: ");
       num = dato.nextInt();

        while (num > 1){
            if (num % divisor == 0){ //Si el resto de la division da 0 entonces se hara este bucle
                System.out.println("Divisor = " + divisor);
                num /= divisor;
            }
            else{// si no culpe el if, el divisor se suma para ver cual cuadra para que el resto de 0
                divisor ++;
            }
        }
    }
}
```