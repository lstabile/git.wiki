# Instalación

Descargamos la herramienta del siguiente link [https://git-scm.com](https://git-scm.com) y seguimos los pasos de la instalación. Chequeamos que haya quedado correctamente instalado por medio del siguiente comando:

```console
lulu:~ lstabile$ git version
git version 2.31.1
```

# Ventajas

* Permite regresar a versiones anteriores de forma sencilla y muy rápida.
* Facilita el trabajo colaborativo.
* Permite respaldar tus proyectos en la nube (ej con github).
* Reduce considerablemente los tiempos de deploy.
* Las "branches" o ramas, permiten trabajar con una base de código paralela al proyecto en sí.

# Instalación de Certificados

https://stackoverflow.com/questions/9072376/configure-git-to-accept-a-particular-self-signed-server-certificate-for-a-partic

Podemos ignorar el chequeo de certificados con `git config --global http.sslVerify false` pero no es recomendable.

