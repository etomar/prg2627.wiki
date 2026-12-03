```java
/*
 * Autora: Itzel
 * Fecha: 03/12/2026
 * Unidad 4 - Programa 5
 *
 * Enunciado: Cree una clase prueba que tenga dos métodos (primero y segundo).
 * El método segundo llamará al método primero dos veces, de forma normal y
 * utilizando this. Verifica que ambas llamadas son equivalentes.
 */
package UNIDAD_4.ej5;

public class Prueba {

    public void primero() {
        System.out.println("Soy el primero.");
    }

    // Las dos llamadas hacen lo mismo: sin nada delante,
    // Java entiende que el método es de este mismo objeto (this)
    public void segundo() {
        primero();
        this.primero();
    }
}

class TestPrueba {
    public static void main(String[] args) {
        Prueba p = new Prueba();
        p.segundo();   // muestra dos veces "Soy el primero."
    }
}