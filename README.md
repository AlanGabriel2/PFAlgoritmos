![Portada de Mega-Calabozo DAG](media/portada.webp)

**¿Y si tu malla curricular fuera un calabozo?** En este RPG cada materia es una sala, cada prerrequisito es una puerta cerrada y para titularte hay que vencer al jefe final.

Proyecto final grupal de Algoritmos · Python y Pygame · [Jugar](#jugar) · [El algoritmo](#el-algoritmo) · [Controles](#controles)

## Aprobar una materia

Eliges una sala disponible, superas el combate y el mapa abre las materias que dependían de ella.

![Desde el mapa se entra a Fundamentos de Matemática, se eliminan seis enemigos y, al aprobar, se desbloquean Matemáticas Discretas y Álgebra Lineal.](media/aprobar-materia.webp)

Entrar a una materia cuesta 1 de energía. Al descansar la recuperas y pasas al siguiente semestre.

## El algoritmo

La malla de Ingeniería en Sistemas de Información es un **grafo dirigido acíclico** con 59 materias y 54 prerrequisitos. El motor de [`dag_engine.py`](dag_engine.py) lo recorre para responder dos preguntas: qué puedes cursar ahora y cuál es el mínimo de semestres para terminar.

```mermaid
flowchart LR
    Malla["59 materias<br/>54 prerrequisitos"] --> Orden["Orden topológico<br/>(Kahn)"]
    Orden --> DP["Programación dinámica<br/>camino más largo"]
    DP --> Minimo["Mínimo teórico<br/>10 semestres"]
    DP --> DFS["Búsqueda en<br/>profundidad"]
    DFS --> Rutas["8 rutas críticas<br/>23 materias"]
```

| Paso | Qué aporta al juego |
| --- | --- |
| **Orden topológico** | Procesa cada materia después de sus prerrequisitos. |
| **Camino más largo con programación dinámica** | Calcula el "tiempo récord" del marcador: ninguna ruta permite terminar en menos de 10 semestres. |
| **Búsqueda en profundidad** | Encuentra las 8 rutas críticas y les da un color en el mapa. |
| **Desbloqueo por prerrequisitos** | Abre una sala solo cuando todas las anteriores están aprobadas. La de titulación exige aprobar las otras 58. |

![Mapa del quinto semestre con materias aprobadas en verde, disponibles en crema y bloqueadas en gris. Las líneas de color marcan las rutas críticas.](media/mapa.webp)

Atrasarte en una materia de la ruta crítica retrasa toda la carrera. Por eso esas salas esconden un minijefe.

## Titulación

El último nodo guarda al Mega Boss, que persigue, dispara misiles y cambia de fase durante el combate.

![Combate contra el Mega Boss en la arena de titulación.](media/jefe.webp)

## Jugar

Necesitas Python 3.10 o superior.

```bash
git clone https://github.com/AlanGabriel2/PFAlgoritmos.git
cd PFAlgoritmos
pip install -r requirements.txt
python main.py
```

El juego incluye tutorial, bestiario y tres ranuras con guardado automático.

## Controles

| Acción | Teclado y ratón | Mando |
| --- | --- | --- |
| Elegir materia en el mapa | Flechas o clic | Stick izquierdo o cruceta |
| Entrar a la materia | `Enter` o doble clic | A / Cross |
| Mover el mapa | Clic derecho y arrastrar | Stick derecho |
| Descansar y avanzar de semestre | `Espacio` o `R` | Y / Triangle |
| Moverse en combate | `W` `A` `S` `D` | Stick izquierdo o cruceta |
| Disparar | Ratón o flechas | Stick derecho, RT / R2 |
| Pausa | `Esc` | Start / Options |
| Pantalla completa | `F11` | |

Funciona con mandos de Xbox, PlayStation y genéricos. La interfaz muestra los botones del mando conectado.

## Por dentro

- **Velocidad estable:** la simulación avanza a 60 pasos por segundo aunque cambie el límite de FPS.
- **Una sola resolución lógica:** todo se dibuja en 1280×720 y se adapta a la ventana sin deformarse.
- **Arenas editables:** los obstáculos viven en [`levels/`](levels) como JSON, separados del dibujo.
- **Enemigos que rodean obstáculos:** buscan su camino con A* en [`pathfinding.py`](pathfinding.py).

<details>
<summary>Mapa del código</summary>

| Archivo | Responsabilidad |
| --- | --- |
| [`main.py`](main.py) | Bucle principal, estados del juego y combate |
| [`data.py`](data.py) | Las 59 materias y sus prerrequisitos |
| [`dag_engine.py`](dag_engine.py) | Orden topológico, rutas críticas y desbloqueos |
| [`map_generator.py`](map_generator.py) | Distribución y dibujo del grafo |
| [`player.py`](player.py), [`enemy.py`](enemy.py), [`enemy_ai.py`](enemy_ai.py) | Jugador, enemigos y su comportamiento |
| [`level.py`](level.py), [`collision_manager.py`](collision_manager.py) | Carga de arenas y colisiones |
| [`animation_controller.py`](animation_controller.py), [`animator.py`](animator.py) | Animaciones independientes de los FPS |
| [`gamepad.py`](gamepad.py), [`audio.py`](audio.py) | Mandos, vibración, música y efectos |
| [`menu.py`](menu.py), [`tutorial.py`](tutorial.py), [`transitions.py`](transitions.py) | Menús, tutorial y transiciones |
| [`save_manager.py`](save_manager.py) | Guardado de partidas y opciones |

</details>

Para ejecutar las 60 pruebas automáticas:

```bash
pip install pytest
python -m pytest tests
```

## Créditos y licencia

El código usa la [licencia MIT](LICENSE). La música y los efectos son CC0 y sus autores aparecen en [CREDITOS.md](CREDITOS.md). Los títulos usan [BoldPixels by YukiPixels](https://yukipixels.itch.io/boldpixels), con licencia [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

¿Quieres colaborar? Empieza por la [guía de contribución](CONTRIBUTING.md).
