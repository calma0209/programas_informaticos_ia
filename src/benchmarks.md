| N (Cantidad de datos) | Tiempo Python (s) | Tiempo NumPy (s) | Aceleracion (x veces) |
|---|---|---|---|
| 10,000,000 | 0.3892 | 0.0180 | 21.7x |
| 10,000,000 | 0.4022 | 0.0182 | 22.1x |
| 10,000,000 | 0.3585 | 0.0176 | 20.4x |
| 10,000,000 | 0.3491 | 0.0178 | 19.7x |

### Conclusión
En este experimento hemos comprobado que **Python no es lento, lo lento es usarlo mal** (bucles explícitos).

1.  **Diferencia abismal:** NumPy ha resultado ser extremadamente más rápido que el bucle nativo (ver columna de Aceleración).
2.  **Razón técnica:** NumPy utiliza **vectorización**. Delega los cálculos a librerías optimizadas en C y aprovecha las instrucciones SIMD de la CPU, evitando la sobrecarga (overhead) que tiene Python al comprobar tipos de datos en cada iteración del bucle.
3.  **Aprendizaje:** Para Big Data o IA, **nunca** debemos usar bucles `for` para cálculos matemáticos. Siempre debemos buscar la función equivalente en NumPy o Pandas.
