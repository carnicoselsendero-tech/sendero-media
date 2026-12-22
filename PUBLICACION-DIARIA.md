# Publicación diaria de Cárnicos El Sendero (hasta el 31 de diciembre de 2026)

1. Lee `calendario.json` de este repositorio (o https://raw.githubusercontent.com/carnicoselsendero-tech/sendero-media/main/calendario.json).
2. Busca la entrada cuya `fecha` sea hoy, en hora de Colombia (America/Bogota). Si no hay entrada para hoy, no publiques nada.
3. Revisa con Windsor (connector `instagram`, cuenta 17841407227911223, `get_action_history`) que ese `archivo` no se haya publicado ya. Si ya salió, no lo repitas.
4. Publica con Windsor `execute_action` → `create_video_post` con `video_url` = https://raw.githubusercontent.com/carnicoselsendero-tech/sendero-media/main/<archivo>, `caption` exactamente como viene en el calendario y `share_to_feed: true`. Si la llamada tarda más de 60 s, no la repitas: espera 1 minuto y confírmala con `get_action_history`.
5. Después publica la Story con `create_story` y el mismo `video_url`. El video es 9:16, así que se ve completo.
6. Si tienes acceso al panel (artifact b833dab5-65d9-4973-9105-0b32e8ffc11c), crea `publicaciones/p<fecha sin guiones>-<archivo corto>` con pieza, fecha, estado "Publicado", caption, formato "Reel" y storyId.
7. Termina con un resumen de 1 o 2 líneas en español.

Reglas: no cambies el texto del calendario. Nunca publiques algo que no esté en el calendario. Nunca uses la palabra "parce", números de registro INVIMA, gramajes ni "sin desperdicio".

## Ya publicado
- 2026-12-17 Carrusel de chuzos navideños
- 2026-12-19 Reel tocineta ahumada (lo subió el dueño)
- 2026-12-20 Reel filete de pollo (lo subió el dueño)
- 2026-12-22 Reel Calidad certificada Invima + Story
- 2026-12-22 Reel Filete de Contramuslo Navidad + Story
- 2026-12-22 Reel Pechuga "El primer diciembre de Lucía" + Story
