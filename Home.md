<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8" />
<title>Mostrar contenido por botón</title>
<style>
  button {
    margin: 5px;
  }
  .contenido {
    display: none;
    margin-top: 20px;
  }
  .activo {
    display: block;
  }
</style>
</head>
<body>

<!-- Botones -->
<button onclick="mostrarContenido('contenido1')">Botón 1</button>
<button onclick="mostrarContenido('contenido2')">Botón 2</button>
<button onclick="mostrarContenido('contenido3')">Botón 3</button>
<button onclick="mostrarContenido('contenido4')">Botón 4</button>

<!-- Contenidos -->
<div id="contenido1" class="contenido">Contenido del Botón 1</div>
<div id="contenido2" class="contenido">Contenido del Botón 2</div>
<div id="contenido3" class="contenido">Contenido del Botón 3</div>
<div id="contenido4" class="contenido">Contenido del Botón 4</div>

<script>
function mostrarContenido(id) {
  // Ocultar todos los contenidos
  const contenidos = document.querySelectorAll('.contenido');
  contenidos.forEach(div => {
    div.classList.remove('activo');
  });

  // Mostrar el contenido elegido
  document.getElementById(id).classList.add('activo');
}
</script>

</body>
</html>
