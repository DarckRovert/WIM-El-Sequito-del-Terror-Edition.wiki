# ðŸ“ Wiki: Arquitectura 'Diamond Tier' â€” WIM [v1.3.1]

Estructura tÃ©cnica de la intercepciÃ³n de mensajerÃ­a mantenida por **DarckRovert**.

## ðŸ—ï¸ JerarquÃ­a de MensajerÃ­a InstantÃ¡nea (Messenger Hierarchy)

WIM gestiona la comunicaciÃ³n privada mediante una capa de intercepciÃ³n sobre el chat nativo:

1.  **Motor de IntercepciÃ³n (`WIM_Hooks.lua`)**: El punto mÃ¡s crÃ­tico. Captura los eventos `CHAT_MSG_WHISPER` y `CHAT_MSG_WHISPER_INFORM`.
2.  **Gestor de PostMessage (`WIM.lua`)**: Procesa los mensajes capturados y decide quÃ© ventana abrir o actualizar. AquÃ­ es donde se inyecta el **Puente Neural**.
3.  **Sistema de Ventanas (`WIM.xml / window.lua`)**: Controla el renderizado de frames y pestaÃ±as.
4.  **Capa de Persistencia (`WIM_History.lua`)**: Almacena las conversaciones en las variables locales de la cuenta.

---

## ðŸ§­ Diagrama de Flujo: Puente Neural de TraducciÃ³n v9.4

```mermaid
graph TD
    A[Evento WoW: CHAT_MSG_WHISPER] --> B[Captura en WIM_Hooks]
    B --> C[Llamada a WIM_PostMessage]
    C --> D{Â¿Ecosistema Gravity Activo?}
    D -- SÃ­ --> E[InyecciÃ³n pfUI.Translate]
    D -- No --> F[Render EstÃ¡ndar]
    E --> G[TraducciÃ³n EN -> ES]
    G --> H[AÃ±adir Tag [TR] y Formatear]
    H --> I[Apertura/ActualizaciÃ³n de Ventana WIM]
    I --> J[Guardado en Historial Traducido]
```

## âš¡ Estrategias de IngenierÃ­a Diamond Tier

- **Selective Hooking**: El puente solo se activa si `pfUI` y el mÃ³dulo `translator` estÃ¡n cargados, garantizando que WIM funcione de forma independiente si es necesario.
- **Async Metadata**: La traducciÃ³n se realiza en el hilo de procesamiento de mensajes, no en el de renderizado, evitando cualquier parpadeo de la ventana.
- **Branding Sync**: Los colores de las etiquetas de los jugadores en WIM se sincronizan con los colores de clase de pfUI para coherencia total.

---
Â© 2026 **DarckRovert** â€” El SÃ©quito del Terror.
*ComunicaciÃ³n sin fronteras para la conquista de Azeroth.*

