# Rackety de Pádel 2027

Aplicación web para gestionar el ranking, emparejamientos automáticos (`Q1+Q4 vs Q2+Q3`), resultados con Super Tiebreak (Set 3 a 11 pts) y Set de Oro (+1 pt extra).

## Archivos del proyecto
- `index.html`: Aplicación principal (interfaz, lógica y estilos).
- `manifest.json`: Configuración para instalarla como app en el móvil (PWA).
- `sw.js`: Service Worker básico para caché y funcionamiento offline.
- `README.md`: Documentación del repositorio.

## Reglas principales
1. **Primer partido:** Parejas manuales y **5 puntos base** para los ganadores.
2. **Partidos siguientes:** Parejas automáticas `Q1+Q4 vs Q2+Q3`. Puntos al ganador: Q1=8, Q2=7, Q3=6, Q4=5.
3. **Set de Oro:** +1 punto extra para cada jugador de la pareja ganadora del set extra.
4. **Ranking único:** Ordenado por `AVG > PTS > Victorias (V)`.
5. **PIN de Administrador por defecto:** `2027`.