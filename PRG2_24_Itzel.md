```java
//Itzel
//Fecha:27/10/26
// Acepta un número entero (validando que no sea negativo) y muestra cuantos
// dígitos tiene.
    public static void Ejercicio24() {
        int entero;
        do {
            System.out.println("Introduce un numero: ");
            entero = tec.nextInt();
        } while (entero < 0);
        int digitos = 0;

        do {
            entero = entero / 10;
            digitos++; 
        } while (entero > 0);

        System.out.println("Digitos: " + digitos);

    }