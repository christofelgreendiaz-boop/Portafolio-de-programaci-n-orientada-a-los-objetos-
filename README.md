# Portafolio-de-programaci-n-orientada-a-los-objetos-
Para subir mis practicas 
# Practica en Python - Calificaciones
# Uso de bucles, condiciones y funciones

# Funcion para pedir las calificaciones
def pedir_calificaciones():
    # Lista vacia para guardar las notas
    notas = []
    
    # Bucle para pedir varias calificaciones
    for i in range(5):  # aqui pedimos 5 calificaciones
        nota = float(input("Ingresa la calificacion " + str(i+1) + ": "))
        notas.append(nota)
    return notas

# Funcion para calcular el promedio
def calcular_promedio(lista):
    suma = 0
    # recorremos la lista para sumar
    for n in lista:
        suma = suma + n
    promedio = suma / len(lista)
    return promedio

# Programa principal
print("=== Practica de Calificaciones ===")

# Llamamos a la funcion para pedir notas
calificaciones = pedir_calificaciones()

# Calculamos promedio con otra funcion
promedio = calcular_promedio(calificaciones)

# Condicion para ver si aprobo o no
if promedio >= 70:
    print("El promedio es:", promedio, "-> Aprobado")
else:
    print("El promedio es:", promedio, "-> Reprobado")
