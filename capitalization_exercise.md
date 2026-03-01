# Ejercicio: Capitalización de Productos con Programación Funcional en Scala

En este ejercicio trabajaremos con **listas**, **recursión** y **pattern matching**, tres pilares fundamentales de la programación funcional en Scala.
El objetivo es **recibir una lista de productos escritos en minúsculas y devolver una nueva lista donde cada palabra de cada producto comience con mayúscula**.

---

## 📌 Código del ejercicio

```scala
def capitalization(product: List[String]): String =
  product match
    case Nil => ""
    case actualWord :: rest =>
      actualWord.capitalize + " " + capitalization(rest)

def concat(products: List[String]): List[String] =
  products match
    case Nil => Nil
    case actualProduct :: rest =>
      capitalization(actualProduct.split(" ").toList) :: concat(rest)

concat(List("auriculares inalámbricos", "bateria yamaha", "galaxy buds"))
```

---

## 🧠 ¿Cuál es la estrategia general?

1. **Cada producto es un String** como `"bateria yamaha"`.
2. Se divide en palabras usando `.split(" ")`, por ejemplo:
   `"bateria yamaha" → List("bateria", "yamaha")`.
3. Cada palabra se capitaliza con una función recursiva.
4. La función principal aplica ese proceso a todos los productos de la lista.
5. Se devuelve una **lista nueva**, donde cada producto tiene sus palabras capitalizadas.

---

## 🔎 Explicación por funciones

### 1️⃣ `capitalization(product: List[String]): String`

**Responsabilidad:**
Recibe una *lista de palabras* y devuelve **un solo String**, donde cada palabra comienza en mayúscula.

**Ejemplo:**
`List("bateria", "yamaha") → "Bateria Yamaha "` (incluye un espacio extra final)

### ¿Cómo funciona?

Usa **pattern matching** sobre la lista:

* **Caso base**

  ```scala
  case Nil => ""
  ```

  Si la lista está vacía, devolvemos un string vacío. Aquí la recursión termina.

* **Caso recursivo**

  ```scala
  case actualWord :: rest =>
      actualWord.capitalize + " " + capitalization(rest)
  ```

  * `actualWord` es la primera palabra.
  * `rest` es la lista con el resto de palabras.
  * Se capitaliza la palabra actual y se concatena con el resultado de procesar el resto de la lista.

Esto construye el resultado paso a paso de forma recursiva.

---

### 2️⃣ `concat(products: List[String]): List[String]`

**Responsabilidad:**
Recibe una *lista de productos* y devuelve una *lista de productos con capitalización aplicada*.

**Retorna:**
Una **lista de Strings**, porque cada producto procesado es un nuevo String.

### ¿Cómo funciona?

También usa pattern matching:

* **Caso base**

  ```scala
  case Nil => Nil
  ```

  Cuando ya no hay productos que procesar, devolvemos la lista vacía.

* **Caso recursivo**

  ```scala
  case actualProduct :: rest =>
    capitalization(actualProduct.split(" ").toList) :: concat(rest)
  ```

  * Toma el primer producto.
  * Lo divide en palabras (`split` → `toList`).
  * Llama a `capitalization` para procesarlo.
  * Agrega el resultado a la **lista final** usando el operador `::`.
  * Llama recursivamente a `concat` con el resto de productos.

---

## 🧩 ¿Por qué una función devuelve `String` y la otra `List[String]`?

### `capitalization` → **String**

Porque capitaliza palabras **dentro de un solo producto**, y el resultado natural es un String:

```
List("galaxy", "buds") → "Galaxy Buds "
```

### `concat` → **List[String]**

Porque procesa **muchos productos**, devolviendo un String por cada uno:

```
List("auriculares inalámbricos", "bateria yamaha")
→
List("Auriculares Inalámbricos ", "Bateria Yamaha ")
```

La estructura de entrada es una lista → la estructura de salida también.

---

## 🧩 ¿Qué es el pattern matching y por qué se usa aquí?

El **pattern matching** en Scala permite “separar” una estructura de datos en partes, de forma clara y funcional.

Para listas, los patrones clásicos son:

* `Nil` → lista vacía
* `head :: tail` → primer elemento y el resto

Es ideal para **recursión**, porque facilita definir:

* un **caso base** (cuando terminar)
* un **caso recursivo** (cómo continuar procesando)
