# Proyecto-Grupo-1-UNAL
## Proyecto final – Programación de Computadores
## Grupo 1: Calentamiento de un motor con ventilador

Simulador interactivo en Python que modela el cambio de temperatura de un motor eléctrico que recibe potencia y se enfría mediante un ventilador (refrigeración por aire), utilizando el método numérico de Euler.

---

## 📌 Problema y modelo matemático

La variación de temperatura del motor en el tiempo se modela mediante la ecuación diferencial:

$$\frac{dT}{dt} = \frac{P - h(T - T_{amb})}{C}$$

Donde:
- **$T$**: temperatura actual del motor (°C).
- **$T_{amb}$**: temperatura ambiente (°C).
- **$P$**: potencia térmica generada (W), calculada a partir del balance entre la potencia eléctrica ($P_{eléctrica} = V \times I$) y la potencia mecánica útil.
- **$h$**: coeficiente de transferencia de calor (W/°C). Aumenta automáticamente cuando la temperatura alcanza el umbral de encendido del ventilador.
- **$C$**: capacidad calorífica del motor (J/°C), dada por $C = m \times c_p$.

### Método numérico de Euler
$$T_{siguiente} = T_{actual} + \Delta t \left(\frac{P - h(T_{actual} - T_{amb})}{C}\right)$$

---

## ⚙️ Características principales

- **Perfiles de motor predefinidos:** Incluye rangos didácticos y valores sugeridos para motores **Pequeño**, **Mediano** y **Grande**, además de permitir el ingreso personalizado con validación de datos.
- **Control térmico con ventilador:** Evalúa paso a paso el umbral de encendido del ventilador y cambia el coeficiente de enfriamiento ($h_{apagado}$ / $h_{encendido}$).
- **Gestión de escenarios:** Permite simular y guardar hasta **2 escenarios distintos** para compararlos.
- **Sistema de alertas:** Detecta y registra automáticamente eventos de sobrecalentamiento ($T > T_{max}$) o temperaturas por debajo del mínimo permitido ($T < T_{min}$).
- **Estabilidad numérica:** Verifica la condición de estabilidad del intervalo de tiempo ($\Delta t$) antes de iniciar la simulación.
- **Pruebas unitarias integradas:** Incluye una función `probar()` con 5 casos conocidos para verificar el correcto funcionamiento del cálculo de Euler.

---

## 🚀 Cómo ejecutarlo

1. Abre el archivo del cuaderno (`.ipynb`) en **Google Colab** o **Jupyter Notebook**.
2. Ejecuta **todas las celdas en orden**, desde la primera hasta la última.
3. La última celda (`menu_principal()`) iniciará el menú interactivo en consola.

*(No requiere librerías externas; solo utiliza módulos estándar de Python como `unittest.mock`, `contextlib` e `io` para las pruebas).*

---

## 📋 Opciones del menú interactivo

1. **Definir el sistema:** Selecciona el tamaño del motor, usa valores sugeridos o ingrésalos manualmente, y confirma la refrigeración por aire.
2. **Simular el calentamiento del motor:** Configura el nombre del escenario, intervalo de tiempo ($\Delta t$), máximo de pasos y frecuencia de muestreo.
3. **Mostrar tabla de resultados:** Imprime el paso, tiempo, temperatura, estado del ventilador y coeficiente $h$.
4. **Mostrar alertas:** Lista las alertas de sobrecalentamiento o temperatura mínima registradas.
5. **Mostrar resumen:** Presenta temperaturas máxima, mínima, final, tiempo transcurrido, paso y motivo de parada.
6. **Comparar dos escenarios:** Muestra una tabla comparativa con los indicadores principales de dos simulaciones guardadas.
7. **Ejecutar pruebas:** Corre los 5 casos de prueba automáticos de la función `calcular_paso()`.
0. **Salir del programa** (también puedes escribir `salir` en cualquier pregunta).

---

## 📂 Estructura del código

- `leer_texto()` / `leer_numero()`: Validación de entradas por teclado y salida controlada (`SalidaPrograma`).
- `seleccionar_refrigerante()`: Verifica el tipo de refrigeración compatible con el modelo (Aire).
- `mostrar_perfil()` / `definir_sistema()`: Carga rangos, valida potencias y temperaturas, y guarda los parámetros del modelo.
- `calcular_paso()`: Implementa un paso del método de Euler y el estado del ventilador.
- `simular()`: Ejecuta el ciclo principal de simulación y almacena los resultados.
- `mostrar_tabla()`, `mostrar_alertas()`, `mostrar_resumen()`, `comparar_escenarios()`: Reportes y análisis de resultados.
- `probar()`, `esperar_accion()`, `menu_principal()`: Verificación e interfaz de usuario.
```[span_0](start_span)[span_0](end_span)

---

### Cómo pegarlo en GitHub (recordatorio rápido)
1. En tu repositorio `Proyecto-programacion-UNAL`, entra al archivo **`README.md`**.
2. Toca el icono del **lápiz** (arriba a la derecha).
3. Borra lo que esté escrito, pega todo el bloque de arriba y toca **Commit changes...** dos veces para guardar.
