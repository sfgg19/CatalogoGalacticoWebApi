# USO_DE_IA.md

**Herramientas usadas:** Gemini.

**Qué le pedí en momentos clave:**
- Ayuda para ordenar por partes lo que tenía que hacer primero y qué versiones de paquetes usar en .NET 9.
- Que me explique desde cero cómo funciona Docker y qué pasos seguir para subir la imagen y publicarla en Render, porque era la primera vez que lo usaba.
- Revisar por qué al principio me daba error en Render al no tener una base de datos en la nube.
- Ver por qué el id de correlación desaparecía cuando probaba un error 500.

**Qué acepté:**
- La explicación paso a paso de Docker, Docker Hub y Render para poder desplegar el proyecto.
- El ajuste para que el id de correlación siga saliendo cuando ocurre un error.
- La idea de poner el orden correcto de los middlewares en `Program.cs`.

**Qué corregí y por qué:**
- **Mi código base:** Le frené cuando quiso reescribir mis controladores y servicios; le pedí solo cambios mínimos para no arruinar lo que ya funcionaba.
- **Rol por defecto:** Cambié el rol por defecto al crear personajes a `Usuario` para no darle permisos de administrador a cualquiera.
- **Informe:** Acorté y simplifiqué varias partes del informe porque la IA lo escribía demasiado largo y técnico.
