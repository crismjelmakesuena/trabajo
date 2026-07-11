import os
import math
import hashlib
from datetime import datetime
from tabulate import tabulate

USUARIOS_AUTORIZADOS = {
    "22634909K": hashlib.sha256("Inacap2026".encode("utf-8")).hexdigest(),
    "83852879": hashlib.sha256("Gemelas".encode("utf-8")).hexdigest()
}
INTENTOS_MAXIMOS = 3

def validar_rut(rut_ingresado):

    rut_limpio = rut_ingresado.strip().replace(".", "").replace("-", "").upper()

    if len(rut_limpio) < 2:
        return False

    cuerpo, dv_ingresado = rut_limpio[:-1], rut_limpio[-1]

    if not cuerpo.isdigit():
        return False

    suma = 0
    multiplicador = 2
    for digito in reversed(cuerpo):
        suma += int(digito) * multiplicador
        multiplicador = 2 if multiplicador == 7 else multiplicador + 1

    resto = 11 - (suma % 11)
    if resto == 11:
        dv_calculado = "0"
    elif resto == 10:
        dv_calculado = "K"
    else:
        dv_calculado = str(resto)

    return dv_calculado == dv_ingresado

def iniciar_sesion():
    print("\nInicio de sesion")
    intentos = INTENTOS_MAXIMOS

    while intentos > 0:
        rut_ingresado = input("Ingrese su RUT: ").strip()

        if not validar_rut(rut_ingresado):
            intentos -= 1
            print(f" RUT con dígito verificador inválido. Intentos restantes: {intentos}")
            continue

        rut_limpio = rut_ingresado.replace(".", "").replace("-", "").upper()

        if rut_limpio not in USUARIOS_AUTORIZADOS:
            intentos -= 1
            print(f" RUT no autorizado para usar este sistema. Intentos restantes: {intentos}")
            continue

        contrasena = input("Ingrese su contraseña: ").strip()
        contrasena_hash = hashlib.sha256(contrasena.encode("utf-8")).hexdigest()

        if contrasena_hash == USUARIOS_AUTORIZADOS[rut_limpio]:
            print("\n Acceso concedido. Bienvenido/a al sistema.")
            return True

        intentos -= 1
        print(f" Contraseña incorrecta. Intentos restantes: {intentos}")

    print("\n Número máximo de intentos alcanzado. Cerrando el sistema.")
    return False

inventario = {
    "P001": ["Mouse Gamer RGB", "PERIFERICOS", 25, 15990, []],
    "P002": ["Teclado Mecanico", "PERIFERICOS", 15, 34990, []],
    "P003": ["Monitor 24 Pulgadas", "MONITORES", 10, 129990, []],
    "P004": ["Silla Gamer", "MOBILIARIO", 8, 89990, []],
}

def agregar_producto():
    print("\nAgregar Nuevo Producto")
    codigo = input("Código del nuevo producto (ej: P005): ").strip().upper()

    try:
        codigo[0]  
    except IndexError:
        print(" El código no puede quedar vacío.")
        return

    if codigo in inventario:
        print(f" El código {codigo} ya existe en el inventario. No se agregó nada.")
        return

    while True:
        nombre = input("Nombre del producto: ").strip().upper()
        if nombre != "":
            break
        print(" El nombre no puede quedar vacío.")

    while True:
        categoria = input("Categoría del producto: ").strip().upper()
        if categoria != "":
            break
        print(" La categoría no puede quedar vacía.")

    while True:
        cantidad_texto = input("Cantidad en stock: ").strip()
        try:
            cantidad = int(cantidad_texto)
            if cantidad < 0:
                print(" La cantidad no puede ser negativa.")
                continue
            break
        except ValueError:
            print(" Debe ingresar un número entero válido.")

    while True:
        precio_texto = input("Precio unitario ($): ").strip().replace(",", ".")
        try:
            precio = float(precio_texto)
            if precio < 0:
                print(" El precio no puede ser negativo.")
                continue
            break
        except ValueError:
            print(" Debe ingresar un número válido.")

    inventario[codigo] = [nombre, categoria, cantidad, precio, []]
    print(f" Producto '{nombre}' agregado con éxito bajo el código {codigo}.")

def eliminar_producto():
    print("\nEliminar Productos")
    codigo = input("Código del producto a eliminar: ").strip().upper()
    try:
        datos = inventario.pop(codigo)  
        print(f" El producto '{datos[0]}' ({codigo}) fue eliminado con éxito.")
    except KeyError:
        print(f"No existe ningún producto con el código '{codigo}'.")

def menu_gestionar_productos():
    print("\nGestionar productos")
    print("1. Agregar producto")
    print("2. Eliminar producto")
    opcion = input("Seleccione una opción: ").strip()

    if opcion == "1":
        agregar_producto()
    elif opcion == "2":
        eliminar_producto()
    else:
        print(" Opción inválida.")

def buscar_por_categoria():
    print("\nbuscar productor por categoria")
    categoria_buscada = input("Ingrese la categoría a buscar: ").strip().upper()

    resultados = []
    for codigo, datos in inventario.items():
        if datos[1] == categoria_buscada:
            fila = [codigo, datos[0], datos[1], datos[2], f"${datos[3]:,.0f}"]
            resultados.append(fila)

    if resultados:
        encabezados = ["Código", "Nombre", "Categoría", "Cantidad", "Precio"]
        print(tabulate(resultados, headers=encabezados, tablefmt="grid"))
    else:
        print(f" No se encontraron productos en la categoría '{categoria_buscada}'.")

def agregar_movimiento(datos):
    texto = input("Ingrese el movimiento a registrar: ").strip().upper()
    if texto == "":
        print(" El movimiento no puede quedar vacío.")
        return
    fecha_hora = datetime.now().strftime("%d-%m-%Y %H:%M")
    datos[4].append(f"[{fecha_hora}] {texto}")
    print(f" Movimiento agregado. Total movimientos: {len(datos[4])}")

def modificar_movimiento(datos):
    if not datos[4]:
        print(" No hay movimientos registrados para este producto.")
        return

    print("\nMovimientos actuales:")
    for i, movimiento in enumerate(datos[4], start=1):
        print(f"{i}. {movimiento}")

    try:
        numero = int(input("Número del movimiento a modificar: "))
        if 1 <= numero <= len(datos[4]):
            nuevo_texto = input("Nuevo texto para ese movimiento: ").strip().upper()
            if nuevo_texto == "":
                print(" El texto no puede quedar vacío.")
                return
            datos[4][numero - 1] = nuevo_texto
            print(" Movimiento modificado con éxito.")
        else:
            print(" Número fuera de rango.")
    except ValueError:
        print(" Debe ingresar un número entero válido.")

def eliminar_movimiento(datos):
    if not datos[4]:
        print(" No hay movimientos registrados para este producto.")
        return

    print("\nMovimientos actuales:")
    for i, movimiento in enumerate(datos[4], start=1):
        print(f"{i}. {movimiento}")

    try:
        numero = int(input("Número del movimiento a eliminar: "))
        if 1 <= numero <= len(datos[4]):
            eliminado = datos[4].pop(numero - 1)
            print(f" Movimiento eliminado: '{eliminado}'")
        else:
            print(" Número fuera de rango.")
    except ValueError:
        print(" Debe ingresar un número entero válido.")

def ver_movimientos(datos):
    print(f"\n Movimiento de {datos[0]} ")
    if not datos[4]:
        print("(Sin movimientos registrados todavía)")
        return
    for i, movimiento in enumerate(datos[4], start=1):
        print(f"{i}. {movimiento}")

def gestionar_movimientos():
    print("\nmovimientos de un producto")
    codigo = input("Código del producto: ").strip().upper()

    try:
        datos = inventario[codigo]
    except KeyError:
        print(f" No existe ningún producto con el código '{codigo}'.")
        return

    print(f"\n Gestionando movimientos de: {datos[0]}")
    while True:
        print("\n--- SUBMENÚ MOVIMIENTOS ---")
        print("1. Agregar movimiento")
        print("2. Modificar movimiento")
        print("3. Eliminar movimiento")
        print("4. Ver movimientos")
        print("5. Volver al menú principal")
        opcion = input("Seleccione una opción: ").strip()

        if opcion == "1":
            agregar_movimiento(datos)
        elif opcion == "2":
            modificar_movimiento(datos)
        elif opcion == "3":
            eliminar_movimiento(datos)
        elif opcion == "4":
            ver_movimientos(datos)
        elif opcion == "5":
            break
        else:
            print(" Opción inválida en el submenú.")

def mostrar_inventario():
    filas = []
    for codigo, datos in inventario.items():
        fila = [codigo, datos[0], datos[1], datos[2], f"${datos[3]:,.0f}", len(datos[4])]
        filas.append(fila)
    encabezados = ["Código", "Nombre", "Categoría", "Cantidad", "Precio", "Movimientos"]
    print("\n" + tabulate(filas, headers=encabezados, tablefmt="grid"))

def calcular_estadisticas():
    print("\n Estadisticas Del Inventario")
    if not inventario:
        print(" No hay productos registrados para calcular estadísticas.")
        return

    umbral_stock_bajo = 10
    contador_productos = 0
    contador_stock_bajo = 0
    acumulador_unidades = 0
    acumulador_valor_total = 0

    for datos in inventario.values():
        cantidad = datos[2]
        precio = datos[3]

        contador_productos += 1
        if cantidad < umbral_stock_bajo:
            contador_stock_bajo += 1

        acumulador_unidades += cantidad
        acumulador_valor_total += cantidad * precio

    try:
        promedio_precio = math.ceil(acumulador_valor_total / contador_productos)
    except ZeroDivisionError:
        promedio_precio = 0

    print(f" Contador   -> Productos distintos registrados: {contador_productos}")
    print(f" Contador   -> Productos con stock bajo (<{umbral_stock_bajo}): {contador_stock_bajo}")
    print(f" Acumulador -> Unidades totales en stock: {acumulador_unidades}")
    print(f" Acumulador -> Valor total del inventario: ${acumulador_valor_total:,.0f}")
    print(f" Precio promedio ponderado aproximado: ${promedio_precio:,.0f}")

def mostrar_menu_principal():
    print(" tienda virtual")

    mostrar_inventario()
    print("\n1. Gestionar productos (agregar / eliminar)")
    print("2. Buscar productos por categoría")
    print("3. Gestionar movimientos de un producto")
    print("4. Ver estadísticas del inventario")
    print("5. Salir")

def menu_principal():
    while True:
        try:
            mostrar_menu_principal()
            opcion = input("\nSeleccione una opción (1-5): ").strip()
            if opcion == "1":
                menu_gestionar_productos()
            elif opcion == "2":
                buscar_por_categoria()
            elif opcion == "3":
                gestionar_movimientos()
            elif opcion == "4":
                calcular_estadisticas()
            elif opcion == "5":
                print("\nGracias por usar el sistema. ¡Hasta pronto!")
                break
            else:
                raise ValueError("Opción fuera de rango")

            input("\nPresione ENTER para continuar...")
            os.system("cls" if os.name == "nt" else "clear")

        except ValueError as error:
            print(f"[Opción inválida] {error}. Ingrese un número del 1 al 6.")
        except TypeError as error:
            print(f"[Error de tipo de dato] {error}")

def main():
    os.system("cls" if os.name == "nt" else "clear")
    print("Bienvenido/a al Sistema de Inventario - Evaluación N°4")
    if iniciar_sesion():
        menu_principal()

if __name__ == "__main__":
    main()
