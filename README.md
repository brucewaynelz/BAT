[README.md](https://github.com/user-attachments/files/37068066/README.md)
# ORDENADOR · versión GitHub

## Archivos
- `index.html`: el HUD completo (rojo y negro) con pantalla de acceso. Está cifrado; no lo edite a mano.
- `paneles.json`: datos de los paneles DÓLAR ARGENTINA, GEOPOLÍTICA y CRIMINALÍSTICA AR (con fecha de actualización, fuente y enlaces). Se lee cada minuto.
- `memoria.json` (opcional): base de solo lectura para la Bitácora. Se combina con lo que se dicta en el dispositivo.
- `ALFRED.md` (opcional): instrucciones para un agente que administre `memoria.json`.

## Publicar con GitHub Pages
1. Suba los archivos a la raíz de un repositorio (rama `main`).
2. Settings → Pages → "Deploy from a branch" → `main` / raíz.
3. Abra la dirección que GitHub muestre e ingrese la contraseña.
Para probar en su computadora: en la carpeta, `python3 -m http.server` y abra `http://localhost:8000`. Abierto como archivo suelto, el navegador bloquea la lectura de los `.json`.

## Qué hace cada pestaña
- **INICIO**: paneles de dólar, criminalística y geopolítica, ALFRED · IA y estado del dispositivo.
- **MAPA · AVELLANEDA**: captura recoloreada y modos interactivos (OpenStreetMap y Google Maps).
- **BITÁCORA**: gimnasio, recordatorios y notas.

## Dictado (ALFRED · IA)
Use el campo de texto o el micrófono. Frases que entiende:
- "press banca 3 por 10 con 40 kilos" (compara con su récord y avisa si lo supera)
- "anotá comprar cinta" / "guardá esta idea: …"
- "recordame pagar la luz mañana a las 10"
- "ya pagué la luz" / "tachá turno"
- "qué me toca entrenar hoy" / "informe de situación"
Si falta el peso, las series o las repeticiones, pregunta en lugar de suponerlas. Las categorías y la prioridad se deducen con reglas simples y pueden equivocarse: cada entrada tiene un botón ✕ para borrarla.

## Límites que debe conocer
- **Todo lo dictado se guarda en el `localStorage` de ese navegador**: se pierde si borra los datos del sitio, usa modo privado o cambia de dispositivo; el celular y la computadora no se sincronizan. Use EXPORTAR RESPALDO de vez en cuando.
- El micrófono usa el reconocimiento de voz del navegador. No puedo confirmar en qué navegadores funciona; suele estar disponible en Chrome y Android. Si no lo admite, el botón se oculta.
- **Alfred aquí no es una IA conversacional**: el chat con IA de la versión de Claude no funciona fuera de Claude. Interpreta frases simples y nada más.
- **Los paneles no se actualizan solos.** Cambian cuando se sube un `paneles.json` nuevo. Quedan marcados en ámbar si tienen más de 15 minutos; el contenido incluido es del 31/12/2026.
- **Privacidad**: la contraseña protege el HUD, no los `.json`. Si el sitio es público, `paneles.json` y `memoria.json` son legibles por quien conozca la dirección. Lo dictado en `localStorage` no sale de su navegador. La contraseña WAYNEENTERPRISES es fácil de adivinar y el bloqueo por intentos fallidos solo actúa dentro de la página.
