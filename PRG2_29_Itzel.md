```java
//Itzel
//Fecha: 03/11/26
  private static void Ejercicio29() {
        // Acepta la temperatura de 10 días, 5 por día, indicando cuantos días la
        // temperatura media fue < 0
        double temp = 0;
        int diasFrios = 0;
        final int DIA = 10;
        double media = 0;
        for (int i = 0; i < DIA; i++) {
            double sumaDia = 0;
            System.out.println("Dia: " + (i + 1));
            for (int j = 0; j < 5; j++) {
                System.out.println("Introduce la temperatura: ");
                temp = tec.nextDouble();
                sumaDia += temp;
            }
            media = sumaDia/5;
            if (media < 0)
                diasFrios++;

        }

        System.out.println("Dias Frios: " + diasFrios);
    }