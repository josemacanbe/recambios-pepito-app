# Práctica de la sesión 16. Contenedores y despliegue

Se hace sobre tu proyecto, con Pepito como ejemplo. 25 minutos en clase.

## Pasos

- [ ] Lista tus secretos y dónde va a vivir cada uno
- [ ] Pide al agente el Dockerfile y el `.dockerignore`. Pásale las condiciones
- [ ] Constrúyelo y arráncalo. Que responda en una ruta de salud
- [ ] Comprueba que no corre como administrador y que no lleva tu `.env`
- [ ] Quita un secreto obligatorio. ¿Se niega a arrancar?
- [ ] Elige plataforma y escribe los pasos para llegar a staging

## Qué entregas

- Dockerfile y `.dockerignore`
- Compose que arranca con una orden
- Lista de secretos y dónde viven
- Pipeline de despliegue revisado

## Está bien si

- La URL de staging contesta en su ruta de salud
- No hay secretos ni en el repositorio ni en la imagen
- Has vuelto a la versión anterior al menos una vez

## Para casa

- Despliega en staging y apunta la URL
- Publica una versión y vuelve a la anterior
- Pasa la lista de seis puntos a tu pipeline
