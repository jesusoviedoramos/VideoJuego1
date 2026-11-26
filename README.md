# README – Videojuego 2D

## 1. Objetivo
El objetivo del proyecto es desarrollar un videojuego de plataformas 2D utilizando Unity, en el que el jugador debe avanzar por un escenario, recolectar monedas y evitar obstáculos.
El juego busca ofrecer una experiencia sencilla y entretenida, aplicando conceptos fundamentales del desarrollo de videojuegos, como movimiento del personaje, físicas, colisiones, animaciones, sonido e interfaces de usuario.

## 2. Plataforma
- **Motor de desarrollo:** Unity 6.2.
- **Version:** 6000.2.3f1.
- **Lenguaje de programacion:** C#.
- **Tipo de videojuego:** Plataformas 2D.
- **Plataforma objetivo:** PC (Windows).
- **Modo de ejecucion:** Aplicación de escritorio.

## 3. Configuracion clave
El proyecto utiliza los siguientes elementos:
- **Rigidbody2D:** controla las físicas y el movimiento del personaje.
- **Collider2D:** permite detectar colisiones con el escenario, monedas y obstaculos.
- **Animator:** administra las animaciones del personaje y otros objetos.
- **AudioSource:** reproduce los efectos de sonido.
- **TextMeshPro:** muestra información en pantalla, como el contador de monedas.
- **SceneManager:** permite reiniciar la escena actual.
- **Canvas:** contiene los elementos de interfaz, como los menus de pausa y victoria.
Tambien se utilizan etiquetas (Tags) y capas (Layers) para identificar objetos y detectar el suelo.

## 4. Instrucciones de ejecución
### Abrir el proyecto en Unity
1. Descargar o clonar el repositorio.
2. Abrir Unity Hub.
3. Seleccionar la opción **Add / Open Project**.
4. Buscar la carpeta del proyecto.
5. Abrirlo utilizando Unity 6.2 (6000.2.3f1).
6. Esperar a que Unity importe los archivos y termine de cargar.
7. Abrir la escena principal desde la carpeta Assets/Scenes.
8. Presionar el boton Play para ejecutar el videojuego.

### Generar una versión ejecutable
1. Ir a File → Build Profiles.
2. Seleccionar la plataforma Windows.
3. Configurar la escena principal dentro de las escenas incluidas en la compilación.
4. Presionar Build.
5. Seleccionar una carpeta de destino para generar el ejecutable.

## 5. Controles

A / Flecha izquierda | Moverse a la izquierda 
D / Flecha derecha | Moverse a la derecha 
Espacio | Saltar 
Botón de pausa | Pausar el juego
Botón continuar | Reanudar la partida
Botón volver a jugar | Reiniciar el nivel
Botón salir | Cerrar el juego

## 6. Dependencias
Para ejecutar o modificar el proyecto se necesita:
- Unity Hub.
- Unity Editor 6.2 (6000.2.3f1).
- .NET / C# integrado en Unity.
- TextMeshPro, incluido mediante el ecosistema de paquetes de Unity.
- Sistema operativo Windows para generar y ejecutar la versión de escritorio.

No se requieren servicios externos ni conexión a Internet para jugar, una vez generado el ejecutable.

## 7. Riesgos y mitigaciones

Errores de compilación en los scripts C#: Revisar la consola de Unity y corregir los errores antes de ejecutar.
Colisiones incorrectas con el suelo u obstáculos: Verificar los Collider2D, Tags y Layers.
Referencias faltantes en el Inspector: Comprobar que los objetos y componentes estén correctamente asignados.
Problemas con los efectos de sonido: Verificar los componentes AudioSource y los archivos de audio.
El personaje queda detenido al reiniciar: Restablecer Time.timeScale = 1 antes de cargar nuevamente la escena.
Pérdida de archivos del proyecto: Mantener copias de seguridad y utilizar Git para controlar las versiones.
Este proyecto permite aplicar conocimientos de programación en C# y desarrollo de videojuegos con Unity, integrando movimiento, físicas, detección de colisiones, animaciones, sonido y sistemas de interfaz.

El resultado es un videojuego de plataformas 2D sencillo, funcional y con posibilidades de ampliación mediante nuevos niveles, obstáculos y mecánicas.
