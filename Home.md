El escalamiento de señales analógicas es una operación común en sistemas embebidos cuando necesitamos adaptar un valor leído de un ADC (Convertidor Analógico-Digital) a un rango más útil para nuestra aplicación.
También el escalamiento de datos es utilizada para la conversión de rangos, permite escalar un valor de un rango de entrada a un rango de salida diferente
Ejemplo: Convertir un valor ADC (0-1023) a un valor PWM (0-255)
## 1. Funciones en lenguaje C
Antes de desarrolla la función map tenemos que saber que son y que hacen las funciones en lenguaje C. En C, una función es un bloque de código reutilizable que realiza una tarea específica. Las funciones permiten dividir un programa en módulos más pequeños, facilitando la organización, legibilidad y mantenimiento del código.
## 1.1.2 Partes de una función en C
1. Declaración (prototipo) → Indica al compilador cómo se llama la función, qué parámetros recibe y qué tipo de dato retorna.
```c
tipo_de_retorno nombre_funcion(tipo_parametro1, tipo_parametro2, ...);
```
2. Definición → Implementación de la función (código que ejecuta).
```c
tipo_de_retorno nombre_funcion(tipo_parametro1 parametro1, tipo_parametro2 parametro2, ...) {
    // Cuerpo de la función
    return valor_retorno;  // (Opcional si el tipo es void)
}
```
3. Llamada → Ejecuta la función desde otra parte del programa.
```c
nombre_funcion(argumento1, argumento2, ...);
```
Código ejemplo en lenguaje C:
```c
#include <stdio.h>  
#include <conio.h>
#include <math.h>   //Libreria para utilizar funciones matematicas o constantes matematicas
float area_circulo(float radio);    //Prototipo de funcion
//Funcion principal
int main(void){
    float data_input;  //Variable LOCAL  
    printf("Ingrese el radio en centimetros\n");   //Imprime en consola mensaje
    scanf("%f", &data_input);       //Pide al usuario igresar un dato
    float d = area_circulo(data_input); //Realiza el     llamado a funcion area_circulo para el calculo
    printf("El area es: %.4f [cm2]\n",d);     //Impirime resultado
    getch();                            //Se sale de consola cuando se oprime cualquier tecla
}
//Funcion que realiza el calculo del area del circulo
float area_circulo(float radio){
    return M_PI * pow(radio,2);     //Realiza el calculo y retorna con el resultado 
}
```
## 1.1.3 Tipos de Funciones en C
1. Funciones con retorno → Devuelven un valor usando return.
```c
int cuadrado(int x) {
    return x * x;
}
```
2. Funciones sin retorno (void) → No devuelven ningún valor.
```c
void saludar() {
    printf("¡Hola mundo!\n");
}
```
3. Funciones con parámetros → Reciben datos para procesar.
```c
float dividir(float a, float b) {
    return a / b;
}
```
4. Funciones sin parámetros → No reciben datos de entrada.
```c
int obtener_numero() {
    return 42;
}
```
## 2. Función map
En C estándar y en compiladores para microcontroladores PIC (como MPLAB XC8), no existe una función map() incorporada como en Arduino. Sin embargo se puede implementar fácilmente.

