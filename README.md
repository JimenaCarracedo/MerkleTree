# 🌳 Árbol de Merkle en C (C11) — TAD y Pruebas Criptográficas

Implementación modular desde cero de un **Árbol de Merkle** en lenguaje **C (estándar C11)** para verificación eficiente de integridad de datos, desarrollada como proyecto final para **Taller de Programación II** (Instituto Politécnico Superior "Gral. San Martín" - UNR).

📄 **[Ver Informe Técnico Completo (Diseño, Complejidad y Casos de Prueba)](Informe_Tecnico_Jimena_Carracedo_Final.pdf)**

---

### ✨ Características Principales

* **Construcción Bottom-Up en $O(n)$:** Generación del árbol binario completo a partir de un conjunto arbitrario de datos utilizando hash **FNV-1a de 64 bits**, manejando niveles impares mediante duplicación del último nodo.
* **Pruebas de Inclusión y Verificación en $O(\log n)$:** Generación de rutas de auditoría ('MerkleProof') y validación independiente de integridad respetando la propiedad de **orden sensible** (`is_left`).
* **Gestión Estricta de Memoria y *Ownership*:** Todas las estructuras devueltas ('get_root', 'get_proof') son copias independientes en el *heap*, evitando referencias colgantes (*dangling pointers*).
* **Cero Fugas de Memoria:** Auditado exhaustivamente con **Valgrind** ('0 leaks', '0 errors') y compilado bajo estándares estrictos ('-Wall -Wextra -Werror -Wpedantic').

---

### 🧪 Suite de Pruebas y Calidad (QA)

El proyecto incluye una batería de pruebas unitarias automatizadas ('tests.c') diseñada para validar tanto el flujo nominal como escenarios borde:
* **Árboles degenerados y vacíos:** Validación de árbol vacío ('count == 0', raíz nula estándar '0000000000000000'), árbol de una sola hoja y niveles con cantidad impar de nodos.
* **Control de errores e índices:** Manejo seguro de punteros nulos ('data == NULL') e índices fuera de rango.
* **Integridad y Efecto Avalancha:** Verificación de que la alteración de un único carácter en un dato modifica la huella en cascada hasta la raíz e invalida pruebas previas.

---

### 🚀 Compilación y Ejecución
bash

# Compilar el proyecto completo
make

# Ejecutar la demostración principal
make run

# Ejecutar la suite de pruebas unitarias automatizadas
make test

# Auditar gestión de memoria dinámica con Valgrind
make valgrind
