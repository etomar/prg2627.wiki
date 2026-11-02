```java


import java.util.Scanner;

public class NotasEvaluaciones {

    public static void main(String[] args) {

        Scanner teclado = new Scanner(System.in);

        double nota1, nota2, nota3;
        double notaRecuperacion, notaSuficiencia;
        double notaFinal;

        
        System.out.print("Introduce la nota de la primera evaluacion: ");
        nota1 = teclado.nextDouble();

        System.out.print("Introduce la nota de la segunda evaluacion: ");
        nota2 = teclado.nextDouble();

        System.out.print("Introduce la nota de la tercera evaluacion: ");
        nota3 = teclado.nextDouble();

        
        if (nota1 >= 5 && nota2 >= 5 && nota3 >= 5) {

            notaFinal = (nota1 + nota2 + nota3) / 3;

            System.out.println("Todas las evaluaciones estan aprobadas.");

        } else {

           
            int suspendidas = 0;

            if (nota1 < 5) {
                suspendidas++;
            }

            if (nota2 < 5) {
                suspendidas++;
            }

            if (nota3 < 5) {
                suspendidas++;
            }

         
            if (suspendidas == 1) {

                System.out.print("Introduce la nota de recuperacion: ");
                notaRecuperacion = teclado.nextDouble();

                if (notaRecuperacion >= 5 && notaRecuperacion <= 7) {
                    notaFinal = 5;
                } 
                else if (notaRecuperacion >= 8 && notaRecuperacion <= 10) {
                    notaFinal = 6;
                } 
                else {
                    notaFinal = 4;
                }

            } else {

              
                System.out.print("Introduce la nota de suficiencia: ");
                notaSuficiencia = teclado.nextDouble();

                notaFinal = notaSuficiencia;
            }
        }

     
        System.out.println("La nota final es: " + notaFinal);

        teclado.close();
    }
}

```