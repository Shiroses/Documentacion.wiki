# [🏠 Volver a Home](Home)


# 🛠️ **¿Qué es Git, GitHub y VS Code?**

- 🧱 **Git**

    - Git es un sistema de control de versiones que permite registrar los cambios en tus archivos a lo largo del tiempo. Es muy usado en desarrollo de software para trabajar en equipo sin perder el historial del proyecto.

- 🌍 **GitHub**

    - GitHub es una plataforma online que almacena repositorios Git. Permite colaborar con otras personas, revisar cambios, reportar errores y más. Es como una red social para desarrolladores.

- 🖥️ **VS Code (Visual Studio Code)**

    - VS Code es un editor de código ligero y potente, creado por Microsoft. Es altamente personalizable, con muchas extensiones útiles (como Git y GitHub), y facilita la escritura y organización de código.

---

## 🚀 **Empezando con GitHub**

### * 🛠️ Creando un nuevo repositorio

Para empezar un repositorio hay dos formas principales de hacerlo: directamente desde GitHub o desde un editor como Visual Studio Code (VS Code). ¡Vamos paso a paso!

#### * 📦 **Como crear un repositorio desde GitHub**

1. **Ir a la página principal de GitHub**  
  Haz clic en el botón verde o en la parte superior derecha y selecciona "Crear nuevo repositorio".

    ![Crear repositorio](https://github.com/Shiroses/Documentacion/blob/main/Resources/Git_Github_Y_VSCode/Images/CGit.png)

2. **Configurando el repositorio**  
  En la siguiente pantalla podremos:  

    - Elegir el nombre del repositorio y el propietario.  
    - Definir si será público o privado (esto determina la visibilidad).  
  Cuando tengamos los datos en orden podremos hacer Click en "Crear repositorio".  

    ![Configuración del repositorio](https://github.com/Shiroses/Documentacion/blob/main/Resources/Git_Github_Y_VSCode/Images/CGitPag1.png)

3. **Getting Started de GitHub**  
  GitHub te mostrará una guía rápida para configurar tu repositorio y distintas formas de conectar tu editor de texto.

  ![Guía de inicio](https://github.com/Shiroses/Documentacion/blob/main/Resources/Git_Github_Y_VSCode/Images/CGitPag2.png)

¡Listo! Ya tienes tu repositorio creado en GitHub. Ahora vamos a configurarlo para trabajar desde tu editor de texto.

---

#### * 🖥️ Configuración de Visual Studio Code

4. **Abrir VS Code**  
   Selecciona la carpeta donde vas a almacenar tu repositorio.

   ![Abrir VS Code](https://github.com/Shiroses/Documentacion/blob/main/Resources/Git_Github_Y_VSCode/Images/CVSCodePag1.png)

5. **Explorador y terminal**  
   - A la izquierda tienes el **explorador de archivos** para ver y crear carpetas/archivos.
   - Abajo está la **terminal integrada**. Puedes abrirla con el atajo:  
     **Ctrl + Shift + ñ** o **Ctrl + Shift + `** (según tu configuración).

   ![Explorador y terminal](https://github.com/Shiroses/Documentacion/blob/main/Resources/Git_Github_Y_VSCode/Images/CVSCodePag2.png)

6. **Conectar el repositorio local con GitHub**  
   En la terminal, ejecuta los siguientes comandos:

   ```bash
   git init
   git remote add origin TuURL.git
   ```

   > Reemplaza `TuURL.git` por la URL de tu repositorio en GitHub.

¡Con esto ya tienes tu repositorio local conectado con GitHub y listo para trabajar desde VS Code! Ahora puedes crear, editar y sincronizar tus archivos fácilmente.

---

#### * 📦 Cómo crear un repositorio desde VS Code

1. **Abrir VS Code y crear una carpeta**  
   Abre VS Code, selecciona una nueva carpeta y crea un archivo, por ejemplo: `README.md`.
   >💡 **Recuerda:**  
   > La extensión `.md` corresponde a **Markdown**, un formato de texto ligero que permite dar formato y estructura a tus documentos de manera sencilla, similar a un bloc de notas pero con opciones de estilo y organización.  

   ![Abrir carpeta en VS Code](https://github.com/Shiroses/Documentacion/blob/main/Resources/Git_Github_Y_VSCode/Images/CVSCodePag1.png)

- Así se verá tu espacio de trabajo:

  ![Vista de carpeta y archivo](https://github.com/Shiroses/Documentacion/blob/main/Resources/Git_Github_Y_VSCode/Images/CVSCodePag3.1.png)

2. **Ir al control de versiones**  
   Haz clic en el ícono de control de versiones (barra lateral izquierda). Aparecerán dos opciones, selecciona **Publicar en GitHub**.

   ![Control de versiones](https://github.com/Shiroses/Documentacion/blob/main/Resources/Git_Github_Y_VSCode/Images/CVSCodePag4.png)

3. **Configurar el repositorio**  
   En la parte superior aparecerá una ventana para configurar el nombre y la visibilidad del repositorio (público o privado).

   ![Configuración de repositorio](https://github.com/Shiroses/Documentacion/blob/main/Resources/Git_Github_Y_VSCode/Images/CVSCodePag4.1.png)

- Confirma los archivos que se subirán (por ejemplo, `README.md`) y haz clic en **OK**.

  ![Confirmar archivos](https://github.com/Shiroses/Documentacion/blob/main/Resources/Git_Github_Y_VSCode/Images/CVSCodePag4.2.png)

¡Listo! Así terminas de crear y conectar tu repositorio con GitHub directamente desde VS Code, todo en unos pocos clics.

---

En resumen, crear y conectar un repositorio en GitHub es un proceso sencillo tanto desde la web como desde VS Code. Siguiendo estos pasos, puedes comenzar a gestionar tus proyectos de forma organizada y colaborativa en pocos minutos.

---

### * 🚩 Haciendo tu primer commit

Una vez que tengas tu repositorio creado y conectado con VS Code, puedes empezar a enviar cambios desde tu editor al repositorio en GitHub.

Existen varias formas de hacerlo. Aquí veremos las más comunes: usando la **terminal integrada** y la **interfaz gráfica de VS Code**. ¡Empecemos!

> 💭 **Recuerda:**  
> Un *commit* es como un "guardado" del estado de tus archivos editados.  
> Esto te permite corregir errores, ver el historial de cambios y saber quién hizo cada modificación.

---

#### * 💻 Commit desde la terminal integrada

1. **Abrir la terminal integrada**  
   Usa el atajo `Ctrl + Shift + ñ` o ``Ctrl + Shift + ` `` para abrir una nueva terminal, o ve al menú `Terminal` en la parte superior y selecciona `Nueva Terminal`.

   ![Abrir terminal en VS Code](https://github.com/Shiroses/Documentacion/blob/main/Resources/Git_Github_Y_VSCode/Images/CVSCodePag2.png)

2. **Preparar los archivos para el commit**  
   Indica a Git cuáles archivos quieres preparar con el comando:

   ```bash
   git add README.md
   ```

> Si quieres preparar todos los archivos modificados, puedes usar: ```git add .```

3. **Hacer el commit**  
   Guarda los cambios preparados con el siguiente comando:

   ```bash
   git commit -m "Mensaje descriptivo del commit"
   ```

> 💡 **Tip:**  
> Puedes saltarte el `git add .` si usas:
>
> ```bash
> git commit -a -m "Mensaje descriptivo del commit"
> ```
>
> La opción `-a` prepara automáticamente todos los archivos editados y los incluye en el commit.  
> **Úsalo solo cuando estés seguro de los cambios que realizaste!**.

> 📝 **Recomendación:**  
> El mensaje del commit debe ser claro y explicar brevemente qué cambios realizaste. Esto facilita el seguimiento y la colaboración en el proyecto.

4. **Publicar los cambios en Github**  
   Sube tu commit al repositorio remoto con:

   ```bash
   git push origin main
   ```

> 💭 **Recuerda**
> `main` es la rama principal. Cambia estos valores con los nombres respectivos en tu repositorio

Con esto terminamos de hacer el commit desde la terminal. Como puedes ver, es un proceso sencillo y rápido que te permitirá mantener tu proyecto actualizado en GitHub.

---

#### * 🖥️ Commit desde VS Code

1. **Ir al control de versiones**  
   Haz clic en el ícono de control de versiones (generalmente tres puntos unidos formando una ramificación) en la barra lateral izquierda.

   Aquí verás dos herramientas principales:
   - **Pestaña de cambios y staging:** donde puedes preparar archivos para el commit.
   - **Pestaña de historial:** donde puedes ver los commits realizados y sus mensajes.

   ![Control de versiones en VS Code](https://github.com/Shiroses/Documentacion/blob/main/Resources/Git_Github_Y_VSCode/Images/ComVSCodePag1.png)

2. **Preparar archivos para el commit**  
   En la pestaña de cambios, al pasar el mouse sobre "Changes" verás varios íconos:
   - El ícono `+` en la pestaña Changes prepara **todos** los archivos editados o agregados.
   - El ícono `+` junto a cada archivo prepara **solo ese archivo**.

   ![Preparar archivos para commit](https://github.com/Shiroses/Documentacion/blob/main/Resources/Git_Github_Y_VSCode/Images/ComVSCodePag1.1.png)

3. **Hacer el commit**  
   Una vez seleccionados los archivos, aparecerán como preparados y el botón de **Commit** se volverá azul. Escribe un mensaje descriptivo y haz clic en el botón para realizar el commit.

> 💭 **Recuerda:**  
> El mensaje del commit debe ser claro y explicar brevemente qué cambios realizaste. Esto facilita el seguimiento y la colaboración en el proyecto.

   ![Botón de commit](https://github.com/Shiroses/Documentacion/blob/main/Resources/Git_Github_Y_VSCode/Images/ComVSCodePag1.2.png)

4. **Publicar los cambios (Push) al repositorio**  
   Tienes dos formas de subir tus cambios a GitHub:
   - **Botón de sincronizar:** Toma el archivo editado más reciente y sincroniza entre tu computadora y el repositorio trayendo tambien los archivos mas recientes. Es útil para proyectos personales donde sabes exactamente qué se ha editado.
   - **Botón de push en la pestaña de historial:** Publica el último commit hecho en tu computadora, pero **no** trae cambios del repositorio remoto.

   ![Sincronizar o hacer push](https://github.com/Shiroses/Documentacion/blob/main/Resources/Git_Github_Y_VSCode/Images/ComVSCodePag1.3.png)

Realizar commits y publicar tus cambios en GitHub desde VS Code es un proceso sencillo y fundamental para mantener tu proyecto organizado y respaldado. Ya sea usando la terminal o la interfaz gráfica, lo importante es documentar bien tus cambios y mantener tu repositorio actualizado. ¡Sigue practicando y verás cómo se vuelve parte natural de tu flujo de trabajo!

---

### * 🚚 Trayendo cambios desde el repositorio remoto

A veces estamos trabajando desde dos dispositivos o hay varias personas colaborando en el mismo proyecto. En estos casos, es importante mantener el proyecto local sincronizado con el repositorio remoto. Para esto existen dos comandos principales: **pull** y **fetch**.

Aunque son parecidos, se usan de manera diferente:

- **pull**: Actualiza tu computadora con los cambios del repositorio remoto. Esto significa que toma el contenido remoto y sobreescribe lo que tengas en tu proyecto local. Si se borró un archivo en el remoto, también se borrará en tu local. Por eso, es recomendable usarlo solo si trabajas solo o sabes exactamente qué cambios se hicieron, para evitar confusiones.

- **fetch**: Trae los cambios del repositorio remoto, pero **no los aplica** automáticamente. Así puedes revisar qué cosas cambiaron antes de integrarlas, sin correr el riesgo de perder archivos locales.

> 💡 **Consejo:**  
> Usa cada comando según tu flujo de trabajo y la colaboración en tu equipo.

---

- 🔎 Situación Fetch

Imagina que es un proyecto de dos personas: tu compañero hizo unos cambios en la noche y ahora tú necesitas continuar con el proyecto. Veamos cómo hacerlo de forma segura.

---

#### * 💻 Fetch desde la Terminal

1. **Abrir la terminal integrada en VS Code**  
   Usa el atajo `Ctrl + Shift + ñ` o ve al menú `Terminal` y selecciona `Nueva Terminal`.

2. **Traer los cambios del repositorio remoto sin aplicarlos**  
   Ejecuta el siguiente comando:

   ```bash
   git fetch origin
   ```

3. **Ver el historial de cambios traídos desde el remoto**  
   Usa este comando para revisar los commits nuevos:

   ```bash
   git log origin/main
   ```

   > Donde `main` es el nombre de la rama que quieres revisar.

4. **Comparar tu rama local con la remota**  
   Si quieres ver la diferencia entre tu rama local y la remota, ejecuta:

   ```bash
   git diff main origin/main
   ```

   > Así puedes comparar los cambios entre tu rama local `main` y la rama remota `origin/main`. Recuerda cambiar los nombres de las ramas si es necesario.

De esta forma, puedes usar `fetch` para mantenerte informado de los cambios en el repositorio remoto antes de aplicarlos a tu proyecto local.

---

#### * 🖥️ Fetch desde VS Code

1. **En la ventana de control de versiones y en la pestaña de historial**  
   Podemos ver varios botones de izquierda a derecha: el selector de ramas, volver al punto actual de la rama, fetch, pull, push y actualizar el historial.

   ![Botones de control de versiones en VS Code](https://github.com/Shiroses/Documentacion/blob/main/Resources/Git_Github_Y_VSCode/Images/PVSCodePag1.png)

   Vamos a enfocarnos en las ramas y en fetch.  
   - Con el botón de **ramas** puedes cambiar qué ramas se muestran en la pestaña del historial.
   - Con el botón de **fetch** traes los cambios del repositorio remoto al historial **sin aplicarlos**. Además, podrás ver una previsualización de los cambios si los seleccionas.

2. Haz clic en el botón de fetch para traer los cambios.  
   Verás que aparece un commit de otro color; estos colores son autoasignados para facilitar la diferenciación de las ramas. Ahora puedes previsualizar los cambios haciendo clic en el commit y seleccionando el archivo editado.

   En la previsualización se abren dos ventanas: a la izquierda el archivo viejo y a la derecha el más nuevo. Las líneas rojas indican datos borrados y las verdes, datos agregados.

   ![Previsualización de cambios](https://github.com/Shiroses/Documentacion/blob/main/Resources/Git_Github_Y_VSCode/Images/PVSCodePag2.png)

Ya tienes los cambios del repositorio remoto. Ahora hay que combinarlos con la rama principal usando un `merge`.

---

##### * 🔀 ¿Qué es Merge?

Si estás de acuerdo con los cambios traídos con `fetch`, puedes combinarlos con tu rama local usando `merge`.  
El comando `merge` en Git sirve para unir dos ramas, integrando los cambios de una en otra.

---

#### * 💻 Merge desde la Terminal

5. **Confirma que estás en tu rama principal (`main`)**  
   Ejecuta:

   ```bash
   git checkout main
   ```

   > Si sabes que estás en la rama principal puedes saltarte este paso.

6. **Combina los cambios de la rama remota con la local**  
   Ahora, aplica el merge:

   ```bash
   git merge origin/main
   ```

   > Esto integrará los cambios de `origin/main` en tu rama local `main`. Si hay conflictos, Git te avisará para que los resuelvas manualmente.

¡Y así has sincronizado tu proyecto local con el repositorio remoto desde la terminal!  

Ahora vamos a hacer lo mismo desde la interfaz de VS Code.

---

#### * 🖥️ Merge desde VS Code

En VS Code no se puede hacer un merge directamente desde la interfaz, pero puedes hacerlo usando un **pull**, que explico a continuación.

> este articulo esta en revisión, ya que hay formas de hacer el merge desde VS Code, pero no las entiendo del todo si encuentras una forma házmelo saber!

---

#### * 💻 Pull desde la Terminal

Para hacer un pull (es decir, hacer un fetch y merge automáticamente)

1. **Ejecuta el siguiente comando en la terminal:**

   ```bash
   git pull origin main
   ```

Con este comando traerás y aplicarás los cambios del repositorio remoto a tu proyecto local de forma automática.

---

#### * 🖥️ Pull desde VS Code

Para hacer un pull desde VS Code
1. **En la ventana de control de versiones**
   
   Haz clic en el botón de **pull** en la pestaña de historial. Esto traerá y aplicará todos los cambios del repositorio remoto.

   También puedes usar el botón de **sincronizar**. Esto realiza un pull y un push, priorizando los archivos más recientes para la sobreescritura.

   ![alt text](https://github.com/Shiroses/Documentacion/blob/main/Resources/Git_Github_Y_VSCode/Images/PVSCodePag3.png)

---

Realizar fetch, merge y pull es fundamental para mantener tu proyecto actualizado y sincronizado, especialmente cuando trabajas en equipo. Ya sea desde la terminal o desde la interfaz de VS Code, estos comandos te ayudarán a colaborar de manera eficiente y segura.

### * **Ramas y cómo usarlas**

Las ramas en Git son una característica fundamental que permite desarrollar diferentes versiones de un proyecto de una forma aislada y mantener un historial de los cambios. Es como una línea paralela de trabajo que parte de un punto específico en el historial del repositorio.

Cuando creas una rama nueva, estás copiando el estado actual del proyecto. Esto te permite trabajar en cambios sin afectar directamente al código principal. Esta práctica es útil para desarrollar nuevas funcionalidades, corregir errores, experimentar o trabajar en equipo sin interferir con el trabajo de los demás.

**Por ejemplo:** si estás trabajando en una nueva función para una aplicación o página web, puedes crear una rama llamada nueva-funcion, hacer todos los cambios ahí y luego, cuando esté lista y probada, unirla con la rama principal.

**En resumen:** las ramas sirven para:

- Aislar cambios del resto del proyecto.  
- Facilitar el trabajo en equipo.  
- Probar nuevas ideas sin riesgos.  
- Organizar mejor el desarrollo (por ejemplo, ramas para cada tarea, error o versión).

---

#### * **Creando ramas en la terminal**

Para crear una **nueva rama** además de la principal *(comúnmente llamada: `main` o `master`)* lo podemos hacer desde la terminal con `branch` y con `checkout`:

> *Recuerda:*  
> *Vamos a escribir en la terminal; puedes abrir una nueva con* ``Ctrl + Shift + ` `` *o con* `Ctrl + Shift + ñ`, *o en la pestaña* `Terminal` *en la parte superior.*

1. Creando la rama **y cambiando** inmediatamente con `checkout`:

    ```bash
    git checkout -b nombre-de-la-nueva-rama
    ```

    Esto va a crear la rama `nombre-de-la-nueva-rama` **Y** va a cambiar a la misma.

> *Recuerda:*  
> `nombre-de-la-nueva-rama` *se cambia por el nombre que desees usar.*

2. Creando la rama **sin cambiar** inmediatamente a la nueva rama con `branch`:

    ```bash
    git branch nombre-de-la-nueva-rama
    ```

    Con esto vamos a crear la **nueva rama** sin cambiar a la misma. Si queremos cambiar a esa rama usamos `switch` para hacer el cambio:

    ```bash
    git switch nombre-de-la-nueva-rama
    ```

Así podemos crear nuevas ramas **a partir de la principal**. Sin embargo, de vez en cuando vamos a necesitar crear una **nueva rama** de una **rama existente**. Esto lo podemos hacer con `branch` y `checkout` de la siguiente forma:

1. Creando la nueva rama a partir de una existente **y cambiando** inmediatamente con `checkout`:

    ```bash
    git checkout -b nombre-de-la-nueva-rama nombre-de-la-rama-existente
    ```

    Esto va a crear la rama `nombre-de-la-nueva-rama` que tomará el estado más reciente de `nombre-de-la-rama-existente` **Y** va a cambiar a esa rama.

> También podemos crear una rama desde un commit si se necesita con
>
> ```bash
> git checkout -b nombre-de-la-rama hash-del-commit
> ```
>
> El `hash-del-commit` se puede obtener con `git log`.

2. Creando la nueva rama **sin** cambiar directamente con `branch`:

    ```bash
    git branch nombre-de-la-nueva-rama nombre-de-la-rama-existente
    ```

    > Al igual que con `checkout`, podemos crear una rama desde un commit con
    >
    > ```bash
    > git branch nombre-de-la-nueva-rama hash-del-commit
    > ```
    >
    > Con esto creamos la nueva rama en el commit que deseemos, sin cambiar a ella.  
    > Recuerda que el `hash-del-commit` se puede obtener con `git log`.

    Con esto vamos a crear la **nueva rama** sin cambiar a la misma. Si queremos cambiar a esa rama usamos `switch` para hacer el cambio:

    ```bash
    git switch nombre-de-la-nueva-rama
    ```

Y asi de rapido se pueden crear nuevas ramas apartir de ramas o commits ya existentes desde la terminal.

---

#### * **Creando ramas en VS Code**

Para crear ramas desde VS Code vamos a trabajar desde la página de control de versiones y nos vamos a enfocar en la *`pestaña de gráfica`* y *`cambios`*:

![Inicio VS Code](<../Resources/Git_Github_Y_VSCode/Images/ComVSCodePag1.png>)

- **En el panel de Cambios:**

  - Le damos a los tres puntos.  
  - En el menú seleccionamos `Rama...`
  - En el submenú seleccionamos `Crear Rama...`
  - En la `toolbar` le ponemos un nuevo nombre y confirmamos.

    <video controls src="../Resources/Git_Github_Y_VSCode/Videos/NRama.mp4" title="Title"></video>

    Así quedaría la pestaña de gráfico. Como podemos ver, cambia de una vez a la nueva rama como si de `git checkout -b` se tratase.

También podemos crearla desde una rama existente:

- **En el panel de Cambios:**

  - En el menú seleccionamos `Rama...`
  - En el submenú seleccionamos `Crear de Rama...`
  - En la `toolbar` seleccionamos la rama de la que vamos a sacar la nueva.  
  - Le ponemos un nuevo nombre y confirmamos.

    <video controls src="../Resources/Git_Github_Y_VSCode/Videos/CRRama.mp4" title="Title"></video>

O incluso desde un commit:

- **En el panel de gráfica:**

  - Seleccionamos el commit y le damos clic derecho.  
  - En el menú seleccionamos `Crear rama...`
  - En la `toolbar`

    <video controls src="../Resources/Git_Github_Y_VSCode/Videos/CCRama.mp4" title="Title"></video>

Terminada la creación de rama, vamos a mirar cómo cambiar de ramas en VS Code:

- **En el panel de Cambios:**

  - Le damos a los tres puntos.  
  - En el menú seleccionamos `Checkout a...`
  - En la `toolbar` seleccionamos la rama a la que queremos cambiar.

    <video controls src="../Resources/Git_Github_Y_VSCode/Videos/SRama.mp4" title="Title"></video>

Y así de sencillo podemos crear y cambiar de ramas en VS Code.

---

#### * **Borrando ramas en la terminal y VS Code**

En esta pequeña sección vamos a revisar las raras ocasiones en las que es necesario eliminar ramas y cómo hacerlo. Esto puede suceder por varias razones:

- La rama ya no se utiliza.  
- Los cambios realizados no convencen o no son lo que se buscaba.  
- Se utilizó la rama para hacer pruebas temporales y no se desea hacer `merge` con una rama oficial.  
- Es una rama antigua que quedó olvidada en el proyecto.  

> Eliminar ramas innecesarias ayuda a mantener el repositorio **limpio** y **organizado**.

⚠️⚠️**TEN EN CUENTA QUE ELIMINAR UNA RAMA NO TE PIDE CONFIRMACION!!!. USAR CON PRECAUCION**⚠️⚠️

1. **Borrando desde la terminal**

    > Antes de seguir, recuerda que **NO** debes estar en la rama que vas a eliminar. Puedes revisar en qué rama estás con `git status`.
  
    Para borrar una rama desde la terminal usamos el comando `branch`:

    ```bash
    git branch -d nombre-de-la-rama
    ```

    Esto va a borrar la rama si los cambios se ha hecho `merge` en otra rama. Si quieres forzar el borrado puedes cambiarlo a:

    ```bash
    git branch -D nombre-de-la-rama
    ```

2. **Borrando desde VS Code**

    En VS Code tenemos que hacer lo siguiente:

- **En el panel de gráfica:**

  - Seleccionamos un commit que tenga una rama.

    > Si el commit no tiene rama no se puede eliminar.
  
  - Le damos clic derecho y seleccionamos `Eliminar rama...`
  - Seleccionamos la rama a eliminar para confirmar.

    > No se puede eliminar la rama si estamos en la misma, asegúrate de estar en otra.

    <video controls src="../Resources/Git_Github_Y_VSCode/Videos/DRama.mp4" title="Title"></video>

> En el video no se mostró, pero como la rama no ha hecho `merge` con otra rama, me pidió confirmación; solo deben darle a aceptar.