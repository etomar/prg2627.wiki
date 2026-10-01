```java
import java.util.Scanner;

public class Ejercicio8 {
    public static void main (String Args []){
        Scanner dato = new Scanner (System.in);
        
        int unidad, decena, centena, milesima, inverso, num;
        
        System.out.println("Escribe un numero de 4 cifras: ");
        num = dato.nextInt();

        unidad = num % 10; // Ejemplo: 1589 mod 10 es igual a 9 (lo que nos daria la unidad del numero).
        decena = (num / 10) % 10; // Ejemplo: 1589 / 10 mod 10 son 8,9 (8 ya que el codigo lo truncara).
        centena = (num / 100) % 10; //Ejemplo: 1589 / 100 mod 10 son 5,89 (seria 5 ya que el codigo lo truncara).
        milesima = num / 1000; //Ejemplo: 1589 / 1000 (seria 1 ya que el codigo lo truncara).

        inverso = (unidad * 1000) + (decena * 100) + (centena * 10) + milesima; //Aqui se monta el numero invertido para que luego al multiplicarse se cambien a la unidad que toca y luego se suman para montar el nuevo numero.
        System.out.println("El numero invertido que has dado es: " + inverso);
    }
}
```