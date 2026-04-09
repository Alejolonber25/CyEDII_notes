# Recursión de Cola (Tail Recursion) en Scala

## 📌 ¿Qué es la recursión?

La recursión es una técnica donde una función se llama a sí misma para resolver un problema dividiéndolo en subproblemas más pequeños.

Ejemplo típico:

* Procesar una lista
* Recorrer un árbol
* Calcular acumulaciones

---

## ⚠️ Problema de la recursión tradicional

En la recursión clásica, cada llamada queda “pendiente” en la pila de ejecución.

Esto puede causar:

* Alto consumo de memoria
* Riesgo de **StackOverflowError**

---

## 🚀 ¿Qué es la recursión de cola?

La **recursión de cola** es un tipo especial de recursión donde:

👉 La llamada recursiva es **la última operación** que realiza la función.

Esto permite que el compilador la optimice como un **bucle (`while`)**, evitando crecer la pila.

---

## ✅ Condición clave

Una función es *tail recursive* si:

```scala
def f(...) =
  ...
  f(...) // última operación
```

❌ No es tail recursive si haces algo después:

```scala
def f(...) =
  1 + f(...) // ❌ NO es tail recursion
```

---

## 🧩 Patrón común

La mayoría de funciones con recursión de cola siguen esta estructura:

```scala
def funcion(lista: List[T]): R =
  @annotation.tailrec
  def helper(lista: List[T], acumulador: R): R =
    lista match
      case Nil => acumulador
      case head :: tail =>
        helper(tail, nuevoAcumulador)

  helper(lista, valorInicial)
```

---

## 🔑 Conceptos clave

### 1. **Función auxiliar (`helper`)**

* Lleva el estado de la operación
* Tiene parámetros adicionales (acumuladores)

### 2. **Acumulador (`acc`)**

* Guarda el resultado parcial
* Evita operaciones pendientes

### 3. **Caso base**

```scala
case Nil => resultado
```

### 4. **Paso recursivo**

```scala
helper(tail, nuevoEstado)
```

---

## 🛠 Ejemplo sencillo

Contar elementos en una lista:

```scala
def count(list: List[Int]): Int =
  @annotation.tailrec
  def helper(list: List[Int], acc: Int): Int =
    list match
      case Nil => acc
      case _ :: tail => helper(tail, acc + 1)

  helper(list, 0)
```

---

## 🧪 Cómo analizar ejercicios en un examen

Cuando veas una función con recursión de cola, pregúntate:

### 🔍 1. ¿Qué hace el acumulador?

* ¿Está contando?
* ¿Está guardando un máximo?
* ¿Está construyendo algo?

---

### 🔍 2. ¿Qué pasa en cada caso?

```scala
case Nil => ...
case head :: tail => ...
```

* ¿Cuándo se reinicia el acumulador?
* ¿Cuándo se incrementa?
* ¿Cuándo se actualiza el resultado final?

---

### 🔍 3. ¿Qué representa cada parámetro?

Ejemplo típico:

```scala
helper(lista, acc, mejor)
```

* `acc` → estado actual
* `mejor` → mejor resultado hasta ahora

---

### 🔍 4. ¿Qué devuelve?

Siempre revisa:

```scala
case Nil => ???
```

Ese valor es clave para entender el objetivo.

---

## ⚡ Tips para el examen

* ✅ Identifica rápidamente el **caso base**
* ✅ Sigue el flujo del acumulador paso a paso
* ✅ Simula con una lista pequeña
* ✅ Verifica si hay reinicios del acumulador
* ✅ Pregunta: *¿qué está optimizando o buscando la función?*

---

## 🧠 Regla de oro

> Si la función puede transformarse en un ciclo `while`, probablemente es recursión de cola.

---

## 🧪 Ejercicio recomendado (para practicar)

Intenta implementar funciones con recursión de cola para:

* Contar elementos que cumplen una condición
* Encontrar el máximo en una lista
* Calcular sumas acumuladas
* Detectar secuencias consecutivas
