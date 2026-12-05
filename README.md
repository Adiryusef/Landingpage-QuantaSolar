# Quanta Solar · Cotizador fotovoltaico

Aplicación web para dimensionar y cotizar un sistema fotovoltaico, tomando como caso inicial un aula escolar. Situación problema *Lámpara Fotovoltaica con Material Reciclado*, TE1020 Análisis de circuitos eléctricos (Gpo 302), Tec de Monterrey.

**Autor:** Adir Yusef Salgado García

## Qué hace
1. **Consumo del aula:** equipos del catálogo o manuales con potencia, cantidad y horas; energía diaria y anual, demanda en kW, corriente y cargas críticas. Días de uso con calendario escolar, semana laboral, todo el año o personalizado.
2. **Presupuesto fijo (opcional):** con un monto y una meta de ahorro recomienda opciones que caben o indica cuánto falta.
3. **Sistema:** interconectado CFE, híbrido o aislado; horas solares pico por ciudad (editables), pérdidas desglosadas y cobertura objetivo.
4. **Paneles:** número de paneles y arreglo serie/paralelo verificado contra el inversor con corrección de voltaje por temperatura.
5. **Inversor:** equipo real recomendado y lista de compatibles con verificación de voltajes, corrientes y relación CD/CA.
6. **Baterías:** capacidad, configuración y autonomía con supuestos y límites.
7. **Economía:** inversión con balance del sistema e IVA, ahorro con medición neta, flujo a 25 años, retorno, VPN, TIR y sensibilidad a la tarifa (MXN/kWh).
8. **Reporte PDF:** propuesta técnico-comercial con portada, resumen, consumo, sistema, componentes, presupuesto, gráficas, supuestos y memoria de cálculo (botón *Imprimir / Guardar PDF*).

Cada paso incluye **Cómo lo calculamos**, con las fórmulas explicadas en palabras y sustituidas con los datos del usuario.

## Catálogo comercial
Productos reales con marca, modelo, especificaciones, precio, proveedor, enlace y fecha de consulta (diciembre 2026; Cyberpuerta, The Home Depot, Walmart, Liverpool, Intercompras). Se pueden agregar y editar productos desde la app; los cambios se guardan en el navegador y en el archivo exportado.

## Implementación
- Un solo archivo `index.html` autocontenido (HTML, CSS y JavaScript), sin base de datos ni compilación.
- Catálogos locales y cálculos ejecutados en el navegador.
- Autoguardado en `localStorage` y exportación/importación en JSON.

## Alcance
El resultado es un **dimensionamiento y una cotización preliminar**, no un proyecto ejecutivo autorizado para construcción. Los ahorros son estimaciones y no están garantizados.

## Publicación
Settings › Pages › Deploy from a branch › `main` / `(root)`.
