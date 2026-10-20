```java
 /*
  * Acepta un carácter inicial de una calificación (I, s, B, N, S) y muestra el
  * mensaje alfabético de la nota
  * correspondiente (Insuficiente, suficiente, Bien, ...).
   */
private static void Ejercicio7() {
        char letra;

        System.out.print("Introduce la calificación: ");
        letra = tec.nextLine().charAt(0);
        if (letra == 'I') {
            System.out.println("Insuficiente.");
        } else if (letra == 's') {
            System.out.println("Suficiente.");

        } else if (letra == 'B') {
            System.out.println("Bien.");

        } else if (letra == 'N') {
            System.out.println("Notable.");

        } else if (letra == 'S') {
            System.out.println("Sobresaliente.");

        } else {
            System.out.print("Introduzca un valor valido.");
        }

    }