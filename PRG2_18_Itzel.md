```java
//Itzel
//Fecha:26/10/26
private static void Ejercicio18() {
        int a, b;
        int resultado = 0;

        System.out.print("Introduce el primer número: ");
        a = tec.nextInt();
        System.out.print("Introduce el segundo número: ");
        b = tec.nextInt();

        // Suma sucesiva
        for (int i = 0; i < b; i++) {
            resultado += a;
        }

        System.out.println("El resultado de " + a + " × " + b + " es: " + resultado);
    }