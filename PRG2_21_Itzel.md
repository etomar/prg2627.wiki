```java
//Itzel
//27/10/26
// Calcula el cociente de 2 números enteros aceptados por teclado mediante restas sucesivas.

    public static void Ejercicio21() {
        int divisor, dividendo, residuo;
        int cociente = 0; // Contador de restas
        System.out.print("Introduzca el dividendo: ");
        dividendo = tec.nextInt();
        System.out.print("Introduzca el divisor: ");
        divisor = tec.nextInt();
        if (divisor <= 0) {
            System.out.println("Operacion invalida.");

        } else {
            while (dividendo >= divisor) {
                dividendo -= divisor;
                cociente++;
            }
            residuo = dividendo;
            System.out.println("Cociente: " + cociente);
            System.out.println("Residuo: " + residuo);
        }
    }