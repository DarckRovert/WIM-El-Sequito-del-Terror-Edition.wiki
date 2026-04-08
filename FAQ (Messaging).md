# â“ Wiki: FAQ [El SÃ©quito del Terror] â€” WIM

Preguntas frecuentes y resoluciÃ³n de problemas tÃ©cnicos para el cliente de mensajerÃ­a v9.4+.

## ðŸ› ï¸ Error: Los susurros no se traducen en la ventana.
- **Causa**: El **Puente Neural** requiere que el **Traductor Universal v2.0** estÃ© activado en pfUI.
- **SoluciÃ³n**: AsegÃºrate de que `pfUI -> Traductor -> Puente WIM` estÃ© marcado. Si acabas de activarlo, realiza un `/reloadui`.

## âš™ï¸ Â¿Por quÃ© mi historial de chat estÃ¡ vacÃ­o?
- **Carga TardÃ­a**: WIM carga el historial de forma asÃ­ncrona para que no bloquee tu entrada al mundo. Dale 5-10 segundos en ciudades densas.
- **Persistencia**: Si has borrado tu carpeta `WTF`, el historial local se habrÃ¡ perdido irremediablemente.

## âš¡ El juego da picos de lag al recibir un susurro largo.
**Estado**: âœ… Optimizado en v1.3.1.
- El parser de intercepciÃ³n de WIM ahora usa throttles para el renderizado del texto, evitando el stuttering.

---
Â© 2026 **DarckRovert** â€” El SÃ©quito del Terror.
*ComunicaciÃ³n sin fronteras para la conquista de Azeroth.*

