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