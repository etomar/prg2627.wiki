```java
//Fecha:23/10/26
// Autor: Itzel
/*
 * Acepta la fecha en formato numérico (dd, mm y aaaa) y muestra por pantalla un
 * mensaje si la fecha es o no correcta. Un año es bisiesto si es divisible
 * entre 4 pero no entre 100, excepto aquellos años que son divisibles entre
 * 400, que sí son bisiestos.
 */

import java.util.Scanner;

public class PRG2_12 {

    public static void main(String[] args) {

        Scanner tec = new Scanner(System.in);

        int dia, mes, anyo;

        System.out.println("Introduzca el dia: ");
        dia = tec.nextInt();
        System.out.println("Introduzca el mes: ");
        mes = tec.nextInt();
        System.out.println("Introduzca el año: ");
        anyo = tec.nextInt();

        boolean fechaCorrecta = true;

        
        if (dia < 1 || dia > 31) {
            fechaCorrecta = false;
        }

        if (mes < 1 || mes > 12) {
            fechaCorrecta = false;
        }

        if (fechaCorrecta) {
            int diasMes;

            if (mes == 2) {
                // Febrero: bisiesto = 29 días, no bisiesto = 28 días
                if ((anyo % 4 == 0 && anyo % 100 != 0) || (anyo % 400 == 0)) {
                    diasMes = 29;
                } else {
                    diasMes = 28;
                }
            } else if (mes == 4 || mes == 6 || mes == 9 || mes == 11) {
                diasMes = 30;
            } else {
                diasMes = 31;
            }

            if (dia > diasMes) {
                fechaCorrecta = false;
            }
        }

        // Mostrar resultado
        if (fechaCorrecta) {
            System.out.println("La fecha es correcta: " + dia + "/" + mes + "/" + anyo);
        } else {
            System.out.println("La fecha NO es correcta.");
        }

        tec.close();
    }
}