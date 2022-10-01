# Reproducción de animación

### Primer momento: la animación no se está reproduciendo

1. En el modelo existe un objeto (**Clock**) encargado de enviar notificaciones a quien tenga registrado como _observer_ (**CaminiToons**) avisándole que transcurrió el tiempo equivalente a un cuadro de animación
2. La instancia de **CaminiToons** (_facade_) le avisa al objeto que representa la animación (**AnimationDocument**) que acaba de transcurrir un cuadro.
3. La animación delega en su _estado_ actual (**IdleAnimationState**) la responsabilidad de decirle qué hacer. Como en este punto no se encuentra en modo reproducción, no se produce ningun efecto

![Entrega 1 - Diagrama de arquitectura 1](https://user-images.githubusercontent.com/31224430/193383836-41092c4b-265f-453d-9e9e-542c71db3f17.png)

### Segundo momento: el usuario inicia la reproducción de la animación

1. El usuario presiona un **botón para iniciar la reproducción**, lo que dispara un envio de mensaje a la instancia de **CaminiToons** con tal fin
2. **CaminiToons** le indica a la animación que debe comenzar a reproducirse
3. La instancia de **AnimationDocument** se prepara para comenzar y se pone en modo reproducción cambiando su estado por un **PlayingAnimationState**
4. La **AnimationDocument** le envia el mensaje **showFrame** a todas sus capas (**AnimationLayer**) pidiendoles que muestren el frame 1.
5. Cada capa le envia el mensaje **hide** a su frame actual (**Frame**)
6. El frame tiene una instancia de un objeto de **PaperJS** representando un dibujo, al cual se encargara de prepararlo para que se oculte.
7. Luego, cada capa le envia el mensaje **show** a su primer frame.
8. El primer frame se encarga de preparar su dibujo de **PaperJS** para ser mostrado
9. Cuando este proceso termine para todas las capas la libreria **PaperJS** actualizara el HTML canvas con todos los dibujos que fueron preparados
 
![Entrega 1 - Diagrama de arquitectura 2](https://user-images.githubusercontent.com/31224430/193383845-5cc9bd53-2129-4d3d-9ba0-600cd5b3b89a.png)

### Tercer momento: comienza la reproducción

1. El **Clock** notifica a la instancia de **CaminiToons** el paso del tiempo equivalente a un cuadro
2. **CaminiToons** se lo comunica a la animación
3. El **AnimationDocument** delega en su _estado_ actual (**PlayingAnimationState**) la decisión de que hacer.
4. El **PlayingAnimationState** le indica a la animación que debe prepararse para un nuevo cuadro de animación
5. El **AnimationDocument** prepara el cuadro para que el objeto de la libreria **PaperJS** lo pueda dibujar
6. El nuevo cuadro es dibujado en el **canvas de HTML**

![Entrega 2 - Diagrama de arquitectura 3](https://user-images.githubusercontent.com/31224430/193383851-0ec16e08-7c01-4a73-bb07-1b531831cc5a.png)
