Contenido:

* [Actualizar Office desde linea de comandos](#actualizar-office-desde-linea-de-comandos)
* [Actualizar Office desde linea de comandos de forma silenciosa](#actualizar-office-desde-linea-de-comandos-de-forma-silenciosa)
* [Forzar a que Office actualice a una determinada versión](#forzar-a-que-office-actualice-a-una-determinada-versión)
* [Cambiar el canal de actualización](#cambiar-el-canal-de-actualización)

***

# Actualizar Office desde linea de comandos
```dosbatch
"C:\Program Files\Common Files\microsoft shared\officec2rclient.exe" /update user
```

# Actualizar Office desde linea de comandos de forma silenciosa
```dosbatch
"C:\Program Files\Common Files\microsoft shared\officec2rclient.exe" /update user displaylevel=false forceappshutdown=true
```

# Forzar a que Office actualice a una determinada versión
```dosbatch
"C:\Program Files\Common Files\microsoft shared\officec2rclient.exe" /update user updatetoversion=16.0.12827.20470
```

# Cambiar el canal de actualización
```dosbatch
"C:\Program Files\Common Files\microsoft shared\officec2rclient.exe" /changesetting Channel=Current
```