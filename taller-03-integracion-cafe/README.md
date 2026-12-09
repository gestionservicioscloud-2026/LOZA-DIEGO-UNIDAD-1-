# Taller – Integración de aplicaciones en Café Nube

**Materia:** Gestión de Servicios Cloud  
**Estudiante:** Diego Loza  
**Usuario de GitHub:** didanloza-eng  
**Número de lista:** 03  
**Puerto utilizado:** 8003

## Parte 1 — Transferencia de archivos

### a) ¿Cuánto vendió Café Nube en total y cuánto por producto?

| Producto | Ventas |
|---|---:|
| Café americano | $4.50 |
| Jugo natural | $5.40 |
| Sanduche mixto | $8.25 |
| **Total** | **$18.15** |

### b) ¿Qué sucede si se agrega una columna descuento?

El resultado del cálculo sería incorrecto porque el comando awk utiliza posiciones específicas de las columnas. Al agregar una nueva columna, las posiciones de cantidad y precio cambian. Para evitar este problema, caja y contabilidad deben acordar una estructura fija del archivo CSV y comunicar cualquier modificación de su formato.

### Evidencia

![Transferencia de archivos](evidencias/01-ventas.png)