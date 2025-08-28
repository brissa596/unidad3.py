#ejercicio1

edad=int(input("ingrese su edad:"))
if (edad > 18 ) :
    print("es mayor de edad")
else:
    pass



#ejercicio2
nota=int(input("ingrese su nota:"))

if (nota >= 6) :
    print("aprobado")
else :
    print("desaprobado")



#ejercicio3
numero=int(input("ingrese un numero par:"))

if (numero % 2==0) :
    print("ha ingresado un numero par")
else:
    print(" por favor, ingrese un numero par")


#ejercicio4
edad=int(input("ingrese su edad:"))

if (edad < 12 ) :
    print("niño/a")
elif (edad >= 12) and (edad < 18) :
    print("adolescente")
elif  (edad >=18) and (edad < 30):
    print("adulto/a joven")
else:
    print("adulto/a")


#ejercicio5
contraseña=input("ingrese una contraseña:")
if len(contraseña) >=8 and len(contraseña) <=14 :
    print("ha ingresado una contraseña correcta")
else:
    print("Por favor, ingrese una contraseña de entre 8 y 14 caracteres")


#ejercicio6
import random
import statistics

numeros_aleatorios=[random.randint(1,100) for i in range(50)]


print("Lista:", numeros_aleatorios)

media = statistics.mean(numeros_aleatorios)
mediana = statistics.median(numeros_aleatorios)


modas = statistics.multimode(numeros_aleatorios)
moda = modas[0]  

print(f"Media: {media}")
print(f"Mediana: {mediana}")
print(f"Moda: {moda}")

if media > mediana > moda:
    print("La distribución tiene sesgo positivo (a la derecha).")
elif media < mediana < moda:
    print("La distribución tiene sesgo negativo (a la izquierda).")
elif media == mediana == moda:
    print("La distribución no tiene sesgo.")
else:
    print("La distribución no cumple exactamente con las condiciones de sesgo.")



#ejercicio7
palabra=input("ingrese una palabra" )
ultima_letra=palabra[-1].lower()
if ultima_letra in "aeiou" :
    palabra+= "!"
print(palabra)


#ejercicio8

nombre = input("Ingrese su nombre: ")

opcion = input("Ingrese 1 para mayúsculas, 2 para minúsculas, 3 para primera letra mayúscula: ")

if opcion == "1":
    print(nombre.upper())
elif opcion == "2":
    print(nombre.lower())
elif opcion == "3":
    print(nombre.title())
else:
    print("Opción no válida")



#ejercicio9
terremoto=int(input("ingrese la magnitud del terremoto:"))

if terremoto < 3 :
    print("muy leve")
elif terremoto >= 3 and terremoto < 4 :
    print("leve")
elif terremoto >= 4 and terremoto < 5:
    print("moderado")
elif terremoto >=5 and terremoto < 6:
    print("fuerte")
elif terremoto >=6 and terremoto < 7:
    print("muy fuerte")
else:
    print("extremo")


#ejercicio10

hemisferio = input("Ingrese su hemisferio (N para Norte, S para Sur): ").upper()
mes = int(input("Ingrese el mes (1-12): "))
dia = int(input("Ingrese el día (1-31): "))

if (mes == 12 and dia >= 21) or (mes <= 3 and (mes != 3 or dia <= 20)) or (mes == 3 and dia <= 20):
    estacion_norte = "Invierno"
    estacion_sur = "Verano"
elif (mes == 3 and dia >= 21) or (mes <= 6 and (mes != 6 or dia <= 20)) or (mes == 6 and dia <= 20):
    estacion_norte = "Primavera"
    estacion_sur = "Otoño"
elif (mes == 6 and dia >= 21) or (mes <= 9 and (mes != 9 or dia <= 20)) or (mes == 9 and dia <= 20):
    estacion_norte = "Verano"
    estacion_sur = "Invierno"
elif (mes == 9 and dia >= 21) or (mes <= 12 and (mes != 12 or dia <= 20)) or (mes == 12 and dia <= 20):
    estacion_norte = "Otoño"
    estacion_sur = "Primavera"
else:
    print("Fecha inválida")
 

if hemisferio == "N":
    print(f"En el hemisferio norte es {estacion_norte}")
elif hemisferio == "S":
    print(f"En el hemisferio sur es {estacion_sur}")
else:
    print("Hemisferio inválido")