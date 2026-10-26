```java 
//26/10/26
//Ejercicio 13
//Itzel
private static void Ejercicio15() {
    int e1, e2, e3;
    int notaFinal;
    
    System.out.print("Introduce la nota de la 1ª evaluación: ");
    e1 = tec.nextInt();
    System.out.print("Introduce la nota de la 2ª evaluación: ");
    e2 = tec.nextInt();
    System.out.print("Introduce la nota de la 3ª evaluación: ");
    e3 = tec.nextInt();
    
    int suspendidas = 0;
    if (e1 < 5) suspendidas++;
    if (e2 < 5) suspendidas++;
    if (e3 < 5) suspendidas++;
    
    if (suspendidas == 0) {
        notaFinal = (e1 + e2 + e3) / 3;
        System.out.println("Todas las notas están aprobadas. Nota final: " + notaFinal);
        
    } else if (suspendidas == 1) {
        int e4;
        System.out.print("Introduce la nota de recuperación: ");
        e4 = tec.nextInt();
        
        if (e4 >= 5 && e4 <= 7) {
            notaFinal = 5;
            System.out.println("Nota final: " + notaFinal);
        } else if (e4 >= 8 && e4 <= 10) {
            notaFinal = 6;
            System.out.println("Nota final: " + notaFinal);
        } else {
            notaFinal = 4;
            System.out.println("Nota final: " + notaFinal);
        }
        
    } else {
      
        int e4;
        System.out.print("Introduce la nota de suficiencia: ");
        e4 = tec.nextInt();
        
        notaFinal = e4;
        System.out.println("Nota final: " + notaFinal);
    }
}

