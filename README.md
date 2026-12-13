# Agenda-de-contactos
#Agenda de contactos que elimine, actualice, agrege un contacto

"""Agenda de contactos: Lista de diccionarios con contactos (nombre, teléfono, email)
permitiendo agregar, buscar, actualizar, eliminar y listar contactos."""

def agregar_contacto(contactos, nombre, telefono, email):
    "Agrega un nuevo contacto a la agenda."
    contacto = {
        "nombre": nombre,
        "telefono": telefono,
        "email": email
    }
    contactos.append(contacto)
    print(f"Contacto '{nombre}' agregado.")

def buscar_contacto(contactos, nombre):
    """Busca un contacto por nombre."""
    for c in contactos:
        if c["nombre"].lower() == nombre.lower():
            return c
    return None

def actualizar_contacto(contactos, nombre):
    "Actualiza el teléfono o email de un contacto existente."
    contacto = buscar_contacto(contactos, nombre)
    if contacto:
        print(f"Datos actuales -> Teléfono: {contacto['telefono']} | Email: {contacto['email']}")
        nuevo_tel = input("Nuevo teléfono (deja vacío para conservar el actual): ")
        nuevo_email = input("Nuevo email (deja vacío para conservar el actual): ")

        if nuevo_tel:
            contacto["telefono"] = nuevo_tel
        if nuevo_email:
            contacto["email"] = nuevo_email

        print(f"Contacto '{contacto['nombre']}' actualizado.")
        return True
    print(f"No se encontró el contacto '{nombre}'.")
    return False

def eliminar_contacto(contactos, nombre):
    "Elimina un contacto por nombre."
    contacto = buscar_contacto(contactos, nombre)
    if contacto:
        contactos.remove(contacto)
        print(f"Contacto '{nombre}' eliminado.")
        return True
    print(f"No se encontró el contacto '{nombre}'.")
    return False

def listar_contactos(contactos):
    "Muestra todos los contactos de la agenda formateados."
    print("=" * 55)
    print(f"{'Nombre':<15}{'Teléfono':<15}{'Email':<25}")
    print("-" * 55)
    for c in contactos:
        print(f"{c['nombre']:<15}{c['telefono']:<15}{c['email']:<25}")
    print("=" * 55)

if __name__ == "__main__":
    contactos = [
        {"nombre": "Cristian", "telefono": "4438974603", "email": "cristian@mail.com"},
        {"nombre": "Luis", "telefono": "4431098735", "email": "luis@mail.com"},
        {"nombre": "Ignacio", "telefono": "4437659812", "email": "ignacio@mail.com"}
    ]

    while True:
        print("\n" + "=" * 40)
        print("AGENDA DE CONTACTOS")
        print("=" * 40)
        print("1. Listar todos los contactos")
        print("2. Agregar un contacto nuevo")
        print("3. Buscar un contacto por nombre")
        print("4. Actualizar un contacto")
        print("5. Eliminar un contacto")
        print("6. Salir")
        print("=" * 40)

        opcion = input("Elige una opción (1-6): ")

        if opcion == "1":
            print()
            listar_contactos(contactos)

        elif opcion == "2":
            nombre = input("Nombre: ")
            telefono = input("Teléfono: ")
            email = input("Email: ")
            agregar_contacto(contactos, nombre, telefono, email)

        elif opcion == "3":
            nombre = input("Nombre a buscar: ")
            resultado = buscar_contacto(contactos, nombre)
            if resultado:
                print(f"Encontrado -> Teléfono: {resultado['telefono']}, Email: {resultado['email']}")
            else:
                print("Contacto no encontrado.")

        elif opcion == "4":
            nombre = input("Nombre del contacto a actualizar: ")
            actualizar_contacto(contactos, nombre)

        elif opcion == "5":
            listar_contactos(contactos)
            nombre = input("Escribe el nombre del contacto a eliminar: ")
            eliminar_contacto(contactos, nombre)

        elif opcion == "6":
            print("Saliendo")
            break

        else:
            print("Opción no válida, elige nuevamente.")
