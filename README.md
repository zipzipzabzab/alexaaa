import random
import string

print("==============================")
print("     GENERADOR DE CONTRASEÑAS")
print("==============================")

longitud = int(input("¿Cuántos caracteres quieres? "))

mayusculas = input("¿Incluir mayúsculas? (s/n): ").lower()
numeros = input("¿Incluir números? (s/n): ").lower()
simbolos = input("¿Incluir símbolos? (s/n): ").lower()

caracteres = string.ascii_lowercase

if mayusculas == "s":
    caracteres += string.ascii_uppercase

if numeros == "s":
    caracteres += string.digits

if simbolos == "s":
    caracteres += "!@#$%&*?"

if longitud < 8:
    print("La contraseña debe tener al menos 8 caracteres.")
else:
    contrasena = ''.join(
        random.choice(caracteres)
        for i in range(longitud)
    )

    print("\nTu contraseña es:", contrasena)
    
