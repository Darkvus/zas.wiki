🇬🇧 [[English|Windows]]

# Selector de ventanas

`win` lista las ventanas abiertas y `win chrome` las filtra por título. `Enter` trae la elegida al frente y la restaura si estaba minimizada.

- Las ventanas minimizadas se listan; las ocultas por el sistema ("cloaked") no.
- Las ventanas de otros escritorios virtuales no se listan.
- Zas solo envía un identificador al backend, que vuelve a comprobar el manejador con la lista de ventanas actual.
