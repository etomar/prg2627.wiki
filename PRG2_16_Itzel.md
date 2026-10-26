```java

//Itzel
//Fecha:26/10/26
// Acepta 10 números enteros y muestra su suma.
private static void Ejercicio16() {
        
        int suma= 0;
        int n;
       for (int i = 1; i <= 10; i++) {
        System.out.print("Introduce el numero " + i+": ");
         n = tec.nextInt();
        suma += n;
       }
       System.out.print("La suma es igual a: "+suma);
        
    }