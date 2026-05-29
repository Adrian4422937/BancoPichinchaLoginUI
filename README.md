# BancoPichinchaLoginUI

## Descripción del proyecto

Este proyecto corresponde al diseño UI/UX responsivo del inicio de sesión de una aplicación móvil Android, tomando como referencia visual la aplicación móvil del Banco Pichincha.

El objetivo principal es replicar únicamente la interfaz gráfica de la pantalla de inicio de sesión, aplicando conceptos de diseño responsivo, distribución visual, colores institucionales, imágenes, iconos y componentes XML dentro de Android Studio.

## Tema

Diseño Responsivo del Inicio de Sesión de una Aplicación Móvil.

## Aplicación de referencia

App móvil del Banco Pichincha.

## Materia

Aplicaciones Móviles.

## Herramientas utilizadas

* Android Studio
* Java
* XML Layout
* ConstraintLayout
* LinearLayout
* ScrollView
* ImageView
* TextView
* Vector Asset
* Git
* GitHub

## Elementos del diseño

La pantalla de inicio de sesión contiene los siguientes elementos visuales:

* Logo superior del Banco Pichincha.
* Texto de versión de la aplicación.
* Imagen principal relacionada con el inicio de sesión.
* Mensaje de seguridad para el usuario.
* Botones principales de autenticación:

  * Usuario y contraseña.
  * Huella / Face ID.
  * Pin de 6 dígitos.
* Opciones adicionales:

  * Ubícanos.
  * Clave digital.
  * Llámanos.
* Enlace inferior:

  * ¿Ingresar con otro usuario?

## Diseño responsivo

El diseño fue desarrollado considerando la adaptación a diferentes tamaños de pantalla. Para lograrlo, se utilizaron contenedores como ConstraintLayout, LinearLayout y ScrollView, permitiendo que los elementos se organicen correctamente tanto en orientación vertical como horizontal.

También se utilizaron medidas en dp y sp para mantener proporciones adecuadas en distintos dispositivos Android.

## Estructura principal del proyecto

```text
app/
 └── src/
     └── main/
         ├── java/
         │   └── com.example.bancopichincha/
         │       └── MainActivity.java
         └── res/
             ├── drawable/
             │   ├── logobancopichincha.png
             │   ├── logoimagenportadaa.png
             │   ├── bg_card_boton.xml
             │   ├── ic_usuario.xml
             │   ├── ic_huella.xml
             │   ├── ic_pin.xml
             │   ├── ic_ubicacion.xml
             │   ├── ic_clave.xml
             │   └── ic_llamada.xml
             ├── layout/
             │   └── activity_main.xml
             └── values/
                 ├── colors.xml
                 ├── strings.xml
                 └── themes.xml
```

## Archivo principal del diseño

El diseño principal de la interfaz se encuentra en:

```text
app/src/main/res/layout/activity_main.xml
```

En este archivo se construyó la pantalla de inicio de sesión utilizando componentes XML de Android.

## Objetivo académico

Este proyecto fue desarrollado como actividad académica para la materia de Aplicaciones Móviles, con el propósito de practicar el diseño de interfaces móviles nativas Android y aplicar principios básicos de UI/UX.

## Resultado esperado

El resultado final es una pantalla de inicio de sesión visualmente similar a la aplicación móvil del Banco Pichincha, organizada, clara, funcional y adaptable a diferentes tamaños de pantalla.

## Autor

Guizado Verdezoto Adrian Joel
