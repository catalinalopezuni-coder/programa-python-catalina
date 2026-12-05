# programa-python-catalina
Mi primer repositorio en GitHub
def calcular_precio_final(precio_base, categoria, categoria_objetivo, umbral_precio, porcentaje_descuento=0.15):
    """
    Calcula el precio final de un producto según las reglas de promoción:
    - Aplica 15% de descuento si pertenece a la categoría objetivo Y su precio base es mayor al umbral.
    - En caso contrario, mantiene el precio base.
    """
    if categoria.strip().lower() == categoria_objetivo.strip().lower() and precio_base > umbral_precio:
        descuento = precio_base * porcentaje_descuento
        precio_final = precio_base - descuento
    else:
        precio_final = precio_base
    return round(precio_final, 2)


def mostrar_menu_con_promocion(menu, categoria_objetivo, umbral_precio):

    print("=" * 65)
    print(f"PROMOCIÓN ACTIVA: 15% dto. en '{categoria_objetivo}' con precio > ${umbral_precio:,.0f}")
    print("=" * 65)

    for producto in menu:
        nombre = producto[0]
        categoria = producto[1]
        precio_base = producto[2]

        precio_final = calcular_precio_final(precio_base, categoria, categoria_objetivo, umbral_precio)

        print(f"Producto     : {nombre} ({categoria})")
        print(f"Precio base  : ${precio_base:,.2f}")
        print(f"Precio final : ${precio_final:,.2f}")
        print("-" * 65)


def main():
 
    menu = [
        ["Bandeja corriente", "Platos fuertes", 18000],
        ["Pechuga a la plancha", "Platos fuertes", 28000],
        ["Jugo natural en agua", "Bebidas", 6000],
        ["Limonada de coco", "Bebidas", 14000],
        ["Flan de caramelo", "Postres", 9000],
        ["Porción de brownies con helado", "Postres", 16500],
    ]


    categoria_objetivo = "Platos fuertes"
    umbral_precio = 20000

    mostrar_menu_con_promocion(menu, categoria_objetivo, umbral_precio)


if __name__ == "__main__":
    main()
    
