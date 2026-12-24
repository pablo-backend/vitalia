# Vitalia

Aplicación web para registrar comidas, agua, peso y entrenamientos desde el celular, hecha con HTML, CSS y JavaScript en un solo archivo, sin frameworks.

**[Abrir Vitalia](https://vitalia-app-7u92.netlify.app)**

## Funcionalidades

- Registro de comidas con calorías, proteínas, carbohidratos, grasas y fibra, y foto opcional
- Metas diarias calculadas según el perfil de cada persona
- Registro de agua por vasos o botellas
- 20 recetas que se registran con un toque, y sugerencias según los ingredientes que tengas
- Gráficos de los últimos 7 días y de la evolución del peso
- Rutinas para la casa y el gimnasio, con contador de series
- Ayuno intermitente, calculadora de IMC y puntaje de productos envasados

## Decisiones técnicas

- Las metas usan la ecuación de Mifflin-St Jeor, con un mínimo de calorías para no proponer metas demasiado bajas.
- Con menos de 18 años o con bajo peso, la app no propone una meta para bajar de peso y muestra un aviso.
- Los datos se guardan solo en el dispositivo (`localStorage`). No hay cuentas ni servidor.
- Las fotos se reducen antes de guardarlas. Si el navegador se queda sin espacio, la comida se guarda sin la foto.
- El coach responde con reglas simples a partir de tus datos y de las recetas: no usa un modelo de inteligencia artificial.

## Cómo ejecutar el proyecto

Descarga el repositorio y abre `index.html` en el navegador. No hay nada que instalar.

## Alcance

Es un proyecto de aprendizaje. Los valores son aproximados y no reemplazan la orientación de un profesional de salud.

## Autor

Pablo Contreras
