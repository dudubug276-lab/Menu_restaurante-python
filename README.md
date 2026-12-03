# Matriz del menú
# [Nombre del producto, Categoría, Precio base]

menu = [
    ["Hamburguesa Clásica", "Comida Rápida", 18000],
    ["Pizza Personal", "Comida Rápida", 22000],
    ["Ensalada César", "Saludable", 15000],
    ["Jugo Natural", "Bebida", 8000],
    ["Salmón a la Plancha", "Plato Fuerte", 35000],
    ["Limonada de Coco", "Bebida", 12000]
]

# Categoría objetivo para la promoción
categoria_objetivo = "Comida Rápida"

# Precio mínimo para aplicar descuento
umbral_precio = 20000


# Función que calcula el precio final
def calcular_precio_final(categoria, precio):
    
    # Verificar si cumple ambas condiciones
    if categoria == categoria_objetivo and precio > umbral_precio:
        descuento = precio * 0.15
        precio_final = precio - descuento
    else:
        precio_final = precio

    return precio_final


# Mostrar resultados
print("PROMOCIÓN DEL RESTAURANTE")
print("-" * 50)

for producto in menu:
    nombre = producto[0]
    categoria = producto[1]
    precio_base = producto[2]

    precio_final = calcular_precio_final(categoria, precio_base)

    print("Producto:", nombre)
    print("Precio base: $", precio_base)
    print("Precio final: $", round(precio_final))
    print("-" * 50)
