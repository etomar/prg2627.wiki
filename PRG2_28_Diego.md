```java
import java.util.Scanner;
public class Ejercicio28 {
    public static void main (String Args []){
        Scanner dato = new Scanner (System.in);

        double nota, media, total;
        int contador;
        contador = 0;
        total = 0;

        System.out.println("Dame una nota (negativa = terminar): ");
        nota = dato.nextDouble();

        while (nota >= 0){
            contador++;
            total = total + nota;
            System.out.println("Dame otra nota (negativa = terminar): ");
            nota = dato.nextDouble();
        }

        if(nota < 0){
            media = total / contador;
            System.out.println("La media calculada es de un " + media);

        }
        else{
            System.out.println("No hay ninguna nota introducida, porfavor intente de nuevo");
        }
    }
}
```