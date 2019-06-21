# Inicia con A-Frame

Puedes empezar con A-Frame desde un archivo de html común y corriente sin tener que instalar ninguna aplicación adicional. Un buen lugar para comenzar con el desarrollo con esta herramienta es con el ejemplo que realizamos con glitch, que es un editor de código en la web que permite el desarrollo de forma gratuita. También de forma alternativa se puede crear un archivo .html e incluir en el `<head>` CDN de A-Frame.

```html
<html>
  <head>
    <script src="https://aframe.io/releases/0.9.2/aframe.min.js"></script>
  </head>
  <body>
    <a-scene>
      <a-box position="-1 0.5 -3" rotation="0 45 0" color="#4CC3D9"></a-box>
      <a-sphere position="0 1.25 -5" radius="1.25" color="#EF2D5E"></a-sphere>
      <a-cylinder position="1 0.75 -3" radius="0.5" height="1.5" color="#FFC65D"></a-cylinder>
      <a-plane position="0 0 -4" rotation="-90 0 0" width="4" height="4" color="#7BC8A4"></a-plane>
      <a-sky color="#ECECEC"></a-sky>
    </a-scene>
  </body>
</html>
``` 

La página de instalación te puede dar mas opciones para empezar con A-frame. Para empezar a aprender como puedes usar este framework, puedes mirar la Escuela de A-Frame para empezar paso por paso de una forma más gráfica y visual, lo puedes usar también para complementar la guía actual.

# ¿Qué es A-Frame?

A-Frame es un framework para construir experiencias basadas en la realidad virtual (RV). A-Frame esta basado en html, permitiendo que este framework  


## Features

:eyeglasses: **Realidad Virtual Hecho simple like symbol**: Solo deja en una etiqueta `<script>` y `<a-scene>`.
A-Frame manejará plantillas 3D, set de realidad virtual ,  controles por defecto. Nada para instalar, no hay pasos de construcción.

:heart: **HTML Declarativo**: HTML es facil para leer, entender, y copiar-y-pegar. Estando basado en el top de HTML, A-Frame es accesible para todos: desarrolladores web, entusiastas de Realidad Virtual, artistas, diseñadres, educadores, fabricantes, niños.

:electric_plug: **Arquitectura entidad-componente**: A-Frame es un framework poderoso
[three.js] , que proporciona una estructura entidad-componente [ecs] declarativa, reusable, componible, reusable
[entity-component structure][ecs]. HTML is just the tip of the iceberg;
developers have unlimited access to JavaScript, DOM APIs, three.js, WebVR, and
WebGL.

:globe_with_meridians: **Cross-Platform VR**: Build VR applications for Vive,
Rift, Windows Mixed Reality, Daydream, GearVR, and Cardboard with support for
all respective controllers. Don't have a headset or controllers? No problem!
A-Frame still works on standard desktop and smartphones.

[ecs]: ./entity-component-system.md

[A-Painter]: https://github.com/aframevr/a-painter
[Tilt Brush]: https://www.tiltbrush.com/

:zap: **Performance**: A-Frame is optimized from the ground up for WebVR. While
A-Frame uses the DOM, its elements don't touch the browser layout engine. 3D
object updates are all done in memory with little garbage and overhead. The most
interactive and large scale WebVR applications have been done in A-Frame
running smoothly at 90fps.

[inspector]: ./visual-inspector-and-dev-tools.md

:mag: **Visual Inspector**: A-Frame provides a handy built-in [visual 3D
inspector][inspector]. Open up *any* A-Frame scene, hit `<ctrl> + <alt> + i`,
and fly around to peek under the hood!

![Inspector](https://cloud.githubusercontent.com/assets/674727/25377018/27be9cce-295b-11e7-9098-3e85ac1fe172.gif)

[augmented reality]: https://github.com/jeromeetienne/AR.js#augmented-reality-for-the-web-in-less-than-10-lines-of-html
[environment]: https://github.com/supermedium/aframe-environment-component
[multiuser]: https://github.com/haydenjameslee/networked-aframe
[oceans]: https://github.com/donmccurdy/aframe-extras/tree/master/src/primitives
[particle systems]: https://github.com/IdeaSpaceVR/aframe-particle-system-component
[physics]: https://github.com/donmccurdy/aframe-physics-system
[state]: https://npmjs.com/package/aframe-state-component
[super hands]: https://github.com/wmurphyrd/aframe-super-hands-component
[teleportation]: https://github.com/fernandojsg/aframe-teleport-controls

:runner: **Components**: Hit the ground running with A-Frame's core components
such as geometries, materials, lights, animations, models, raycasters, shadows,
positional audio, text, and controls for most major headsets. Get even further
from the hundreds of community components including [environment], [state], [particle
systems], [physics], [multiuser], [oceans], [teleportation], [super hands], and
[augmented reality].

:earth_americas: **Proven and Scalable**: A-Frame has been used by companies
such as Google, Disney, Samsung, Toyota, Ford, Chevrolet, Amnesty
International, CERN, NPR, Al Jazeera, The Washington Post, NASA. Companies such
as Google, Microsoft, Oculus, and Samsung have made contributions to A-Frame.

## Off You Go!

[Discord]: https://supermedium.com/discord

If it's your first time here, here's a plan for success for getting into
A-Frame:

1. For inspiration, check out what other people have built with A-Frame on the
[Weekly Blog](https://aframe.io/blog/) or [WebVR Directory](https://webvr.directory).

2. Read through the documentation to get a grasp.
[Glitch](https://glitch.com/~aframe) is used as a recommended coding playground
and for examples.

3. Run through [A-Frame School](https://aframe.io/school/), a brief
step-by-step visual tutorial.

4. [Join us on Slack](https://aframe.io/slack-invite) or [Discord] and if
you have any questions, [search and ask on
StackOverflow](http://stackoverflow.com/questions/ask/?tags=aframe), and
someone will try to get to you!

5. When you build something, share your project online and we'll try to feature
it on [*A Week of A-Frame*](https://aframe.io/blog/)!

And it really helps to have a dig into the fundamentals on JavaScript and
three.js. Have fun!
