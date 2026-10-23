``` java
import java.util.Scanner;

public class Ejercicio15 {
    public static void main(String[] args) {
        Scanner lector = new Scanner(System.in);
        int notaRecuperacion, notaFinal; 

        int primeraAvaluacion = 0; 
        int segundaAvaluacion = 0;
        int terceraAvaluacion = 0;
        
        for (int avaluacion = 1; avaluacion <= 3; avaluacion++) {
            int notaActual;
            System.out.println("Nota de la " + avaluacion + " avaluación");
            notaActual = lector.nextInt();
                if (notaActual < 5) {
                    System.out.println("Introduce la nota de la recuperación");
                    notaRecuperacion = lector.nextInt();
                    if (notaRecuperacion == 5 || notaRecuperacion == 6 || notaRecuperacion == 7) {
                        notaActual = 5;
                    } else if (notaRecuperacion == 8 || notaRecuperacion == 9 || notaRecuperacion == 10) {
                        notaActual = 6;
                    } else {
                        notaActual = 4;
                    }
                }
            if (avaluacion == 1) primeraAvaluacion = notaActual;
            if (avaluacion == 2) segundaAvaluacion = notaActual;
            if (avaluacion == 3) terceraAvaluacion = notaActual;
        }
        
        int suspendidas = 0;
        if (primeraAvaluacion < 5) suspendidas++;
        if (segundaAvaluacion < 5) suspendidas++;
        if (terceraAvaluacion < 5) suspendidas++;
        
        if (suspendidas >= 2) {
            System.out.println("Introduce tu nota de suficiencia");
            notaFinal = lector.nextInt();
            System.out.println("La nota final es " + notaFinal);
        } else {
            notaFinal = (primeraAvaluacion + segundaAvaluacion + terceraAvaluacion) / 3;
            System.out.println("La nota final es " + notaFinal);
        }
        lector.close();
    }
}

``