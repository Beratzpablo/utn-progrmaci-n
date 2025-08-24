# utn-progrmacion
#ejercicio 1

input("hola mundo")
print("hola mundo")

#ejercicio 2

nombre=input("ingrese su nombre")

print(f"Hola,{nombre}")

#ejercicio 3

#Crear un programa que pida al usuario su nombre, apellido, edad y lugar de residencia e#
#imprima por pantalla una oración con los datos ingresados. Por ejemplo: si el usuario ingresa
#“Marcos”, “Pérez”, “30” y “Argentina”, el programa debe imprimir “Soy Marcos Pérez, tengo 30
#años y vivo en Argentina”. Consejo: esto será más sencillo si utilizas print(f…) para realizar
#la impresión por pantalla#

nombre=input("cual es tu nombre")
apellido=input("cual es tu apellido")
edad=input("cual es tu edad")
lugar=input("cual es tu lugar der residencia")

print(f"Mi nombres es",{nombre})
print(f"mi pellido es",{apellido})
print(f"mi edad es",{edad})
print(f"mi lugar de residencia es",{lugar})

print(f"mi nombre es {nombre} {apellido},mi edad es {edad} años,y soy de {lugar}")

#ejercicio 4
#Crear un programa que pida al usuario el radio de un círculo e imprima por pantalla su área y
#su perímetro


radio=float (input("ingrese el radio del circulo"))

diametro=2*radio
perimetro=3.14*diametro
area=3.14*(radio*radio)


print(f"EL radio es, {radio} ,el diametro es, {diametro}")
print(f"El perimetro de la circuferencia es, {perimetro}, y el area de la circufeencia es, {area}")

#ejercicio 5

# Crear un programa que pida al usuario una cantidad de segundos e imprima por pantalla a
#cuántas horas equivale.

segundos=int(input("ingrese la cantidad de segundos"))
horas=segundos/120

print(f"Las horas son: {horas}" )

#ejercicio 6

#Crear un programa que pida al usuario un número e imprima por pantalla la tabla de
#multiplicar de dicho número.

numero=int(input("Ingrese el numero"))
contador=1

while contador<=10:

 resultado=numero*contador
 print ( f" El {numero} x {contador}= {resultado}")
 contador +=1

 #ejercicio 7

 # Crear un programa que pida al usuario dos números enteros distintos del 0 y muestre por
#pantalla el resultado de sumarlos, dividirlos, multiplicarlos y restarlos.

numero1=int(input("Ingrese el numero,distinto a cero"))
numero2=int(input("Ingrese el segundo numero,distinto a cero"))

if numero1==0 or numero2==0:
  print ("error")

else :
  
   suma=numero1+numero2
   resta=numero1-numero2
   multuplicación=numero2*numero1
   división=numero1/numero2
   print(f"Los resultados son los siguientes,{numero1}+{numero2}=  {suma}")
   print(f"Los resultados son los siguientes,{numero1}-{numero2}=  {resta}")
   print(f"Los resultados son los siguientes,{numero1}*{numero2}=  {multuplicación}")
   print(f"Los resultados son los siguientes,{numero1}/{numero2}=  {división}")

   #ejercicio 8
   #Crear un programa que pida al usuario su altura y su peso e imprima por pantalla su índice
#de masa corporal. Tener en cuenta que el índice de masa corporal se calcula del siguiente
#modo:
#𝐼𝑀𝐶 =
#𝑝𝑒𝑠𝑜 𝑒𝑛 𝑘𝑔
#(𝑎𝑙𝑡𝑢𝑟𝑎 𝑒𝑛 𝑚)
#2

altura=float(input("Ingrese su altura"))
peso=float(input("ingrese su peso"))
imc=peso/altura*2

input(f"El imc es,{imc}")

#ejercicio 9

# Crear un programa que pida al usuario una temperatura en grados Celsius e imprima por
#pantalla su equivalente en grados Fahrenheit. Tener en cuenta la siguiente equivalencia:
#𝑇𝑒𝑚𝑝𝑒𝑟𝑎𝑡𝑢𝑟𝑎 𝑒𝑛 𝐹𝑎ℎ𝑟𝑒𝑛ℎ𝑒𝑖𝑡 =95. 𝑇𝑒𝑚𝑝𝑒𝑟𝑎𝑡𝑢𝑟𝑎 𝑒𝑛 𝐶𝑒𝑙𝑠𝑖𝑢𝑠 + 32

temperatura=float(input("Ingresa la temperatura en Celsius"))
grados=(9/2)*temperatura + 32

print(f"Los grados en Fahrenheit son, {grados}")

#ejercicio 10

#Crear un programa que pida al usuario 3 números e imprima por pantalla el promedio de
#dichos números.

a=int(input("Ingrese el primer numero"))
b=int(input("Ingrese el segundo numero"))
c=int(input("Ingrese el tercero numero"))

promedio=(a+b+c)/3

print(f"el promedio total es, {promedio}") 
