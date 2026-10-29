```java
import java.util.Scanner;
public class Ejercicio47 {
    public static void main(String[] args) {
        Scanner dato = new Scanner (System.in);

        int num, div, suma;
        suma = 0;

        System.out.println("Dame un numero:");
        num = dato.nextInt();

        if (num <= 0){
            System.out.println("Dame un numero que sea positivo o diferente de 0");
        }
        else{
            for (int i = 1; i < num; i++){ //Mientras "i" sea menor que que "num", seguira sacando divisores
                div = num % i;
                
                if (div != 0){ 
                    suma += i;
                }
            }
            System.out.println("La suma de los divisores de " + num + " es: " + suma);
        }
    }
}
```