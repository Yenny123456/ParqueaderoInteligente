# ParqueaderoInteligente
Algoritmo ParqueaderoInteligente
    Definir tipoDia, horas, total, recargo Como Real
    Definir diaTexto Como Cadena
    
    Escribir " PARQUEADERO INTELIGENTE "
    Escribir "Seleccione el tipo de día:"
    Escribir "1 - Día laborable (Lun-Vie)"
    Escribir "2 - Fin de semana (Sáb-Dom)"
    Escribir "3 - Festivo"
    Leer tipoDia
    
    Escribir "Ingrese horas de estacionamiento:"
    Leer horas
    
 
    Segun tipoDia Hacer
        1:
            tarifaBase <- 5
            diaTexto <- "laborable"
        2:
            tarifaBase <- 8
            diaTexto <- "fin de semana"
        3:
            tarifaBase <- 10
            diaTexto <- "festivo"
        De Otro Modo:
            Escribir "Opción inválida."
            tarifaBase <- 0
    FinSegun
    
    
    total <- horas * tarifaBase
    
    
    Si horas % 2 <> 0 Entonces
        recargo <- total * 0.20
        total <- total + recargo
        Escribir "Se aplica recargo del 20% por horario impar."
    FinSi
    
    Escribir " RESUMEN "
    Escribir "Día: ", diaTexto
    Escribir "Horas: ", horas
    Escribir "Tarifa base: $", tarifaBase, "/hora"
    Si horas % 2 <> 0 Entonces
        Escribir "Recargo: $", recargo
    FinSi
    Escribir "Total a pagar: $", total

FinAlgoritmo
