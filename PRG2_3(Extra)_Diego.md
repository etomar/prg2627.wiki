```java
import java.util.Scanner;
public class Ejercicio3 {
    public static void main(String[] args) {
        Scanner dato = new Scanner(System.in);

        char nota;
        double media, notas_total;
        int cantidad_notas = 0;
        notas_total = 0;

            do{
                System.out.println("Ingrese calificaciones (I ,s, B, N, S) [X = terminar]:");
                nota = dato.next().charAt(0);

                switch (nota){
                    case 'I': //Insuficiente
                    notas_total += 4.0;
                    cantidad_notas++;
                    break;
                    
                    case 's': //Suficiente
                    notas_total += 5.0;
                    cantidad_notas++;
                    break;

                    case 'B': //Bien
                    notas_total += 6.0;
                    cantidad_notas++;
                    break;

                    case 'N': //Notable
                    notas_total += 8.0;
                    cantidad_notas++;
                    break;

                    case 'S': //Sobresaliente
                    notas_total += 10.0;
                    cantidad_notas++;
                    break;

                    default:
                    System.out.println("Nota no valida, intruduzca el dato de nuevo");
                }
        }while(nota != 'X');

        media = notas_total / cantidad_notas;
        
        System.out.println("Tu media es de: " + media);
    }
}
``` 