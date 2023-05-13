# ¿Qué son los datos abstractos?
Los datos abstractos son estructuras de datos que se definen por su comportamiento en lugar de su implementación. En otras palabras, son objetos que se utilizan para almacenar datos y realizar operaciones en ellos, pero que no especifican cómo se llevan a cabo estas operaciones. En lugar de eso, se describen las propiedades y características generales de la estructura de datos, y se dejan los detalles de la implementación para cada caso en particular.

# Ejemplos de datos abstractos
# Lista
Una lista es una colección ordenada de elementos. Los elementos pueden ser de cualquier tipo de datos, y se accede a ellos mediante su posición dentro de la lista. Las operaciones comunes que se pueden realizar en una lista son:

Agregar un elemento al final de la lista.
Eliminar un elemento de la lista.
Buscar un elemento en la lista.
Obtener el número de elementos en la lista.
# Pila
Una pila es una estructura de datos que se utiliza para almacenar elementos en la que el último elemento en ser insertado es el primero en ser eliminado. Las operaciones comunes que se pueden realizar en una pila son:

Empujar un elemento a la pila (añadir un elemento al final de la pila).
Sacar un elemento de la pila (eliminar el último elemento de la pila).
Obtener el número de elementos en la pila.
# Cola
Una cola es una estructura de datos que se utiliza para almacenar elementos en la que el primer elemento en ser insertado es el primero en ser eliminado. Las operaciones comunes que se pueden realizar en una cola son:

Añadir un elemento a la cola (añadir un elemento al final de la cola).
Eliminar un elemento de la cola (eliminar el primer elemento de la cola).
Obtener el número de elementos en la cola.
# Árbol
Un árbol es una estructura de datos jerárquica que se utiliza para representar datos en forma de árbol. El nodo superior se llama la raíz, y cada nodo puede tener varios hijos. Los nodos que no tienen hijos se llaman hojas. Las operaciones comunes que se pueden realizar en un árbol son:

Insertar un nodo en el árbol.
Eliminar un nodo del árbol.
Buscar un nodo en el árbol.
# Ejemplo de implementación de una lista en Python

### class Lista:
###     def __init__(self):
###         self.items = []

###     def agregar(self, item):
###         self.items.append(item)

###     def eliminar(self, item):
###         self.items.remove(item)

###     def buscar(self, item):
###         return item in self.items

###     def obtener_tamaño(self):
###         return len(self.items)
# Ejemplo de implementación de una pila en Python

### class Pila:
###     def __init__(self):
###         self.items = []

###     def esta_vacia(self):
###         return self.items == []

###     def empujar(self, item):
###         self.items.append(item)

###     def sacar(self):
###         return self.items.pop()

###     def obtener_tamaño(self):
###         return len(self.items)
### mi_pila = Pila()
### print(mi_pila.esta_vacia())  # True
### mi_pila.empujar(1)
### mi_pila.empujar(2)
### mi_pila.empujar(3)
### print(mi_pila.esta_vacia())  # False
### print(mi_pila.obtener_tamaño())  # 3
### print(mi_pila.sacar())  # 3
### print(mi_pila.sacar())  # 2
### print(mi_pila.sacar())  # 1
### print(mi_pila.esta_vacia())  # True

# Ejemplo de implementación de una cola en Python
### class Cola:
###     def __init__(self):
###         self.items = []

###     def esta_vacia(self):
###         return self.items == []

###     def encolar(self, item):
###         self.items.insert(0, item)

###     def desencolar(self):
###         return self.items.pop()

###     def obtener_tamaño(self):
###         return len(self.items)
### mi_cola = Cola()
### print(mi_cola.esta_vacia())  # True
### mi_cola.encolar(1)
### mi_cola.encolar(2)
### mi_cola.encolar(3)
### print(mi_cola.esta_vacia())  # False
### print(mi_cola.obtener_tamaño())  # 3
### print(mi_cola.desencolar())  # 1
### print(mi_cola.desencolar())  # 2
### print(mi_cola.desencolar())  # 3
### print(mi_cola.esta_vacia())  # True
### # Ejemplo de implementación de una árbol en Python
### class Nodo:
###     def __init__(self, valor):
###         self.valor = valor
###         self.hijo_izquierdo = None
###         self.hijo_derecho = None

### class Arbol:
###     def __init__(self):
###         self.raiz = None

###     def agregar_nodo(self, valor):
###         nuevo_nodo = Nodo(valor)
###         if self.raiz is None:
###             self.raiz = nuevo_nodo
###         else:
###             self._agregar_nodo(valor, self.raiz)

###     def _agregar_nodo(self, valor, nodo_actual):
###         if valor < nodo_actual.valor:
###             if nodo_actual.hijo_izquierdo is None:
###                 nodo_actual.hijo_izquierdo = Nodo(valor)
###             else:
###                 self._agregar_nodo(valor, nodo_actual.hijo_izquierdo)
###         else:
###             if nodo_actual.hijo_derecho is None:
###                 nodo_actual.hijo_derecho = Nodo(valor)
###             else:
###                 self._agregar_nodo(valor, nodo_actual.hijo_derecho)

###     def buscar(self, valor):
###         if self.raiz is not None:
###             return self._buscar(valor, self.raiz)
###         else:
###             return None

###     def _buscar(self, valor, nodo_actual):
###         if valor == nodo_actual.valor:
###             return nodo_actual
###         elif valor < nodo_actual.valor and nodo_actual.hijo_izquierdo is not None:
###             return self._buscar(valor, nodo_actual.hijo_izquierdo)
###         elif valor > nodo_actual.valor and nodo_actual.hijo_derecho is not None:
###             return self._buscar(valor, nodo_actual.hijo_derecho)

###     def eliminar(self, valor):
###         if self.raiz is not None:
###             self.raiz = self._eliminar(valor, self.raiz)

###     def _eliminar(self, valor, nodo_actual):
###         if nodo_actual is None:
###             return nodo_actual
###         if valor == nodo_actual.valor:
###             if nodo_actual.hijo_izquierdo is None and nodo_actual.hijo_derecho is None:
###                 return None
###             if nodo_actual.hijo_izquierdo is None:
###                 return nodo_actual.hijo_derecho
###             if nodo_actual.hijo_derecho is None:
###                 return nodo_actual.hijo_izquierdo
###             nodo_min = self._buscar_min(nodo_actual.hijo_derecho)
###             nodo_actual.valor = nodo_min.valor
###             nodo_actual.hijo_derecho = self._eliminar(nodo_min.valor, nodo_actual.hijo_derecho)
###         elif valor < nodo_actual.valor:
###             nodo_actual.hijo_izquierdo = self._eliminar(valor, nodo_actual.hijo_izquierdo)
###         else:
###             nodo_actual.hijo_derecho = self._eliminar(valor, nodo_actual.hijo_derecho)
###         return nodo_actual

###     def _buscar_min(self, nodo_actual):
###         while nodo_actual.hijo_izquierdo is not None:
###             nodo_actual = nodo_actual.hijo_izquierdo
###         return nodo_actual
### mi_arbol = ArbolBinario()

### # Agregar nodos al árbol
### mi_arbol.agregar_nodo(5)
### mi_arbol.agregar_nodo(3)
### mi_arbol.agregar_nodo(7)
### mi_arbol.agregar_nodo(2)
### mi_arbol.agregar_nodo(4)
### mi_arbol.agregar_nodo(6)
### mi_arbol.agregar_nodo(8)

### # Buscar un nodo en el árbol
### nodo_buscado = mi_arbol.buscar_nodo(4)
### if nodo_buscado is not None:
###     print("El nodo con valor 4 ha sido encontrado en el árbol.")
### else:
###     print("El nodo con valor 4 no ha sido encontrado en el árbol.")

### # Eliminar un nodo del árbol
### mi_arbol.eliminar_nodo(7)

### # Imprimir los nodos del árbol en orden ascendente
### def imprimir_nodos_orden_ascendente(nodo_actual):
###     if nodo_actual is not None:
###         imprimir_nodos_orden_ascendente(nodo_actual.izquierdo)
###         print(nodo_actual.valor)
###         imprimir_nodos_orden_ascendente(nodo_actual.derecho)

### print("Los nodos del árbol en orden ascendente son:")
### imprimir_nodos_orden_ascendente(mi_arbol.raiz)

