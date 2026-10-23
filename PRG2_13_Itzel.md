```java
//Itzel
//Fecha:23/10/26
 /*
  * Calculo de una factura del teléfono. Acepta la lectura anterior, la lectura actual y el número de llamadas. 
Los gastos fijos se calculan multiplicando por 4 el nº de llamadas. 
Los gastos de consumo se calculan por tramos, hasta 100 pasos a 7 céntimos el paso,
 los que pasen de 100 hasta 250 a 6 céntimos el paso y los que pasen de 250 a 4 céntimos el paso.
 Finalmente se calcula el IVA y se visualizan los gastos fijos, de consumo, el IVA y el total de la factura.*/
private static void Ejercicio13() {
       
        final int FIJO_POR_LLAMADA = 4;
        final int LIMITE_TRAMO1 = 100;
        final int LIMITE_TRAMO2 = 250;
        final int PRECIO_TRAMO1 = 7;
        final int PRECIO_TRAMO2 = 6;
        final int PRECIO_TRAMO3 = 4;

        System.out.print("Introduzca la lectura anterior: ");
        int lecturaAnterior = tec.nextInt();
        System.out.print("Introduzca la lectura actual: ");
        int lecturaActual = tec.nextInt();
        System.out.print("Introduzca el número de llamadas: ");
        int nLlamadas = tec.nextInt();

        int gastoFijos = nLlamadas * FIJO_POR_LLAMADA;
        int pasos = lecturaActual - lecturaAnterior;

        // Cuántos pasos caen en cada tramo
        int pasosTramo1 = 0;
        int pasosTramo2 = 0;
        int pasosTramo3 = 0;

        if (pasos > LIMITE_TRAMO2) {
            pasosTramo1 = LIMITE_TRAMO1;
            pasosTramo2 = LIMITE_TRAMO2 - LIMITE_TRAMO1;
            pasosTramo3 = pasos - LIMITE_TRAMO2;
        } else if (pasos > LIMITE_TRAMO1) {
            pasosTramo1 = LIMITE_TRAMO1;
            pasosTramo2 = pasos - LIMITE_TRAMO1;
        } else {
            pasosTramo1 = pasos;
        }

        int gastoConsumo = pasosTramo1 * PRECIO_TRAMO1
                + pasosTramo2 * PRECIO_TRAMO2
                + pasosTramo3 * PRECIO_TRAMO3;

        System.out.println("Gastos fijos: " + gastoFijos + " céntimos");
        System.out.println("Gastos de consumo: " + gastoConsumo + " céntimos");
    }