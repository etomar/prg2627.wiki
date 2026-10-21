```Java
import java.util.Scanner;
public class Ejercicio12 {
    public static void main(String[] args) {
     
        Scanner sc = new Scanner(System.in);

        int year, day, month;
        boolean result;

        System.out.print("Introduce el día(dd): ");
        day = sc.nextInt();
        
        System.out.print("Introduce el mes(mm): ");
        month = sc.nextInt();

        System.out.print("Introduce el año(yyyy): ");
        year = sc.nextInt();

        result = validaFecha(day, month, year);
        if (result == true) {
            System.out.println("Fecha Correcta.");
        } else {
            System.out.println("Fecha Incorrecta.");
        }

        /* 
        
        if (day < 1 || day > 31) {
            System.out.println("Día no válido.");
        } else if (month < 1 || month > 12) {
            System.out.println("Mes no váido.");
        } else {
            switch (month) {
                case 4:
                case 6:
                case 9:
                case 11:
                    if (day > 30) {
                        System.out.println("Error: día máximo 30.");
                    } else {
                        System.out.println("Fecha correcta.");
                    }
                    break;
                case 2:
                    if(year % 4 == 0 && year % 100 != 0 || year % 400 == 0) {
                        if (day > 29) {
                            System.out.println("Error: Año bisiesto, día máximo 29.");
                        } else {
                            System.out.println("Fecha correcta.");
                        }
                    } else if (day > 28) {
                        System.out.println("Error: Año no bisiesto, día máximo 28.");
                    } else {
                        System.out.println("Fecha correcta.");
                    }
                    break;
                default:
                    System.out.println("Fecha correcta.");
                    break;
            }
        } 
        
        */
    }

    /*
    
    public static String validaFecha(int day, int month, int year) {
        String message = "Fecha válida";

        if (day < 1 || day > 31) {
            message = "Día no válido.";
        } else if (month < 1 || month > 12) {
            message = "Mes no válido.";
        } else {
            switch (month) {
                case 4:
                case 6:
                case 9:
                case 11:
                    if (day > 30) {
                        message = "Error: día máximo 30.";
                    } else {
                        message = "Fecha correcta.";
                    }
                    break;
                case 2:
                    if(year % 4 == 0 && year % 100 != 0 || year % 400 == 0) {
                        if (day > 29) {
                            message = "Error: Año bisiesto, día máximo 29.";
                        } else {
                            message = "Fecha correcta.";
                        }
                    } else if (day > 28) {
                        message = "Error: Año no bisiesto, día máximo 28.";
                    } else {
                        message = "Fecha correcta.";
                    }
                    break;
                default:
                    message = "Fecha correcta.";
                    break;
            }
        }

        return message;
    }

    */

    /*

    public static void validaFecha(int day, int month, int year) {
        
        if (day < 1 || day > 31) {
            System.out.println("Día no válido.");
        } else if (month < 1 || month > 12) {
            System.out.println("Mes no váido.");
        } else {
            switch (month) {
                case 4:
                case 6:
                case 9:
                case 11:
                    if (day > 30) {
                        System.out.println("Error: día máximo 30.");
                    } else {
                        System.out.println("Fecha correcta.");
                    }
                    break;
                case 2:
                    if(year % 4 == 0 && year % 100 != 0 || year % 400 == 0) {
                        if (day > 29) {
                            System.out.println("Error: Año bisiesto, día máximo 29.");
                        } else {
                            System.out.println("Fecha correcta.");
                        }
                    } else if (day > 28) {
                        System.out.println("Error: Año no bisiesto, día máximo 28.");
                    } else {
                        System.out.println("Fecha correcta.");
                    }
                    break;
                default:
                    System.out.println("Fecha correcta.");
                    break;
            }
        } 
    }

    */
    
    public static Boolean validaFecha(int day, int month, int year) {
        boolean result;

        if (day < 1 || day > 31) {
            result = false;
        } else if (month < 1 || month > 12) {
            result = false;
        } else {
            switch (month) {
                case 4:
                case 6:
                case 9:
                case 11:
                    if (day > 30) {
                        result = false;
                    } else {
                        result = true;
                    }
                    break;
                case 2:
                    if(year % 4 == 0 && year % 100 != 0 || year % 400 == 0) {
                        if (day > 29) {
                            result = false;
                        } else {
                            result = true;
                        }
                    } else if (day > 28) {
                        result = false;
                    } else {
                        result = true;
                    }
                    break;
                default:
                    result = true;
                    break;
            }
        }

        return result;

    }

}
```