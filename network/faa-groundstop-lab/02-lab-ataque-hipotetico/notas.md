## Lab:

Vamos a tomar nuestra topologia arreglada que la encontramos en la fase-b del lab-1.

Eliminamos la ruta estatica obsoleta del R-EDGE para que nuestra red este un poco mas limpia.

## Lo que este lab demuestra

Que un flood degrada el servicio sin alterar la tabla de rutas, con asimetria de entrada y descartes de cola como firmas (No pude simular esto).
La contecion es apagar el origen que causa ese trafico masivo.

## Lo que este lab no demuestra

PT no modela CPU (lo he dicho mucho lo se...) ni ando de banda real. Un ping masivo no es un DoS: es una aproximacion de volumen, aunque bastante floja no considere esto cuando estaba planeando hacer este laboratorio. No hay un atacante real ni trafico de Internet. Los servicios se degrada, no caen.

---

## Topologia que usaremos en las dos hipotesis de ataques

![Ping hacia pc L3Harris](../capturas/02-ataque-hipotetico/ping-attc-to-pc.png)

# FASE - A FLOOD por medio de una PC-Attack

En esta fase observamos desde packet Tracer que el ataque no da los resultados esperados, no satura la red y por ende no podemos degradar los servicios.
Input y Output iguales, sin perdida ni descarte por saturacion.

![Ping hacia pc L3Harris](../capturas/02-ataque-hipotetico/no-dgg.png)

# FASE - B INYECCION DE RUTA RIP

Ahora lo primero sera la configuracion del entorno configuramos el rip de los 2 Routers R-EDGE y R-CORE y vemos que R-EDGE aprender la ruta con metrica 2 y que esta funcionando normal.
