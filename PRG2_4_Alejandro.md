```Java
/*
Autor:Alejandro
Fecha:14/10/26
Algoritmo que lee una calificación numérica entre 0 y 10 y la transforma en calificación alfabética, escribiendo el resultado.
*/
import java.util.Scanner;

public class prg2_ej4 {

    public static void main(String[] args) {

        int nota;


        Scanner tec = new Scanner(System.in);


        System.out.println("Dame un numero del 0 al 10:");
        nota = tec.nextInt();

        switch (nota) {
        

            case 0: case 1: case 2: case 3: case 4:
                System.out.println("Insuficiente");
                break;

            case 5:
                System.out.println("Suficiente");
                break;

            case 6:
                System.out.println("Bien");
                break;
            
            case 7: case 8:
                System.out.println("Notable");
                break;

            case 9: case 10:
                System.out.println("Sobresaliente");
                break;

            default:
                System.out.println("Nota no valida");
                break;
        }



        tec.close();


    }
}

```