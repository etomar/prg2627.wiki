```java
import java.util.Scanner;
public class Ejercicio16 {
    public static void main(String[] args) {
        Scanner dato = new Scanner (System.in);

        int num, suma;
        suma = 0;

        //Realiza las sumas de los 10 numeros introducidos
        for(int i = 1; i <= 10; i++){ //el contador que es "i" tiene que llegar a 10 para terminar la operacion y hacer la suma
            System.out.println("Dame un numero: ");
            num = dato.nextInt();

            suma = suma + num;
        }

        System.out.println("La suma total es: " + suma);
    }
}
```