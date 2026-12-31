# Rackety de Pádel 2027

Aplicación web para gestionar el ranking, emparejamientos automáticos (`Q1+Q4 vs Q2+Q3`), resultados con Super Tiebreak (Set 3 a 11 pts) y Set de Oro (+1 pt extra).

🌐 **Demo en vivo:** https://tazo1996.github.io/rackety-padel-2027/

## Archivos del proyecto
- `index.html`: Aplicación principal (interfaz, lógica, estilos y soporte localStorage / Firebase v11).
- `manifest.json`: Configuración para instalarla como app en el móvil (PWA).
- `sw.js`: Service Worker básico para caché y funcionamiento offline.
- `README.md`: Documentación del repositorio.

## Reglas principales
1. **Primer partido:** Parejas manuales (intercambiables con flechas) y **5 puntos base** para los ganadores.
2. **Partidos siguientes:** Parejas automáticas `Q1+Q4 vs Q2+Q3`. Puntos al ganador: `Q1=8`, `Q2=7`, `Q3=6`, `Q4=5`.
3. **Set 3 (Super Tiebreak):** Si hay 3.er set, se juega Super Tiebreak a 11 puntos.
4. **Set de Oro:** +1 punto extra para cada jugador de la pareja ganadora del set extra, independientemente del resultado principal.
5. **Ranking único:** Ordenado estrictamente por `AVG > PTS > Victorias (V)`.
6. **Acceso Administrador:** Protegido con PIN validado en el servidor de Firebase Authentication (solo el administrador autenticado puede escribir en Firestore).

## Persistencia (localStorage y Firebase)
- Sin configuración adicional, todos los jugadores y partidos se guardan automáticamente en `localStorage` del navegador.
- Para activar sincronización en la nube entre dispositivos, pega las credenciales de tu proyecto en el objeto `FIREBASE_CONFIG` dentro de `index.html`.
