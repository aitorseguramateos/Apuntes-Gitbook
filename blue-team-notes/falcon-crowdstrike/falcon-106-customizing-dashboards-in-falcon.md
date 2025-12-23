# FALCON 106: Customizing Dashboards in Falcon

## ¿Que son los Falcon Dashboards?

Los Dashboards de Falcon son interfaces visuales personalizables dentro de la plataforma CrowdStrike Falcon que permiten a los usuarios monitorear, analizar y responder a los datos de seguridad en tiempo real.

De forma predeterminada, los paneles son lo primero que ve al iniciar sesión, lo que le ofrece una visión instantánea del estado de seguridad de su organización. Y lo mejor de todo: puede personalizarlos para que muestren exactamente lo que más le importa.

Los Dashboards de Falcon te permiten:

* Visualice la actividad de amenazas en toda su organización.  \
  Realice un seguimiento de las detecciones, el comportamiento del host y las alertas.
* Organice los datos con widgets como gráficos y listas.
* Filtre y personalice las vistas según el rol o el enfoque (p. ej., búsqueda de amenazas, operaciones del SOC).

En resumen, los paneles de Falcon convierten los datos de seguridad sin procesar en información útil, lo que ayuda a su equipo a mantenerse proactivo, eficiente e informado.

## Acceder a la interfaz del panel de control

La sección Paneles e informes le ayuda a comprender y trabajar con detecciones e incidentes, así como a revisar archivos en cuarentena y remediaciones.

Antes de poder crear o administrar paneles en Falcon, es importante comprender cómo acceder al menú Panel y navegar por su diseño.

```
Dashboards and reports > Dashboards > All dashboards
```

<figure><img src="../../.gitbook/assets/image (393).png" alt=""><figcaption></figcaption></figure>

La interfaz del Panel de Control es el punto de partida para crear y personalizar paneles de control que satisfagan las necesidades únicas de visibilidad y monitoreo de su equipo. Hay cinco tipos de paneles de control disponibles.

<figure><img src="../../.gitbook/assets/image (394).png" alt=""><figcaption></figcaption></figure>

* **Private Dashboards:** Sólo visible para ti.
* **Shared Dashboards:** Accesible para otros usuarios de su organización.
* **Preset Dashboards:** Proporcionado por Falcon y no se puede editar, pero ofrece puntos de partida útiles.
* **Legacy Dashboards:** Panel de control original que ofrece personalización básica mediante widgets vinculados a fuentes de datos individuales o múltiples.
* **Foundry Dashboards:** El motor de panel de control más nuevo y avanzado de Falcon es ideal para obtener información más profunda sobre los datos y obtener capacidades de informes personalizados.

### Navegando por la interfaz del panel de control

{% file src="../../.gitbook/assets/20250423-0745-15.3001039.mp4" %}

## Compartir paneles

En un SOC que funciona las 24 horas del día, los 7 días de la semana, las transferencias de turnos pueden romper la continuidad, lo que genera amenazas no detectadas, demoras o trabajo duplicado sin visibilidad compartida.

Falcon te permite compartir paneles para fomentar un mejor trabajo en equipo y la coordinación en toda tu organización. Los paneles compartidos permiten que otros usuarios vean o desarrollen tus conocimientos personalizados, lo que ayuda a los equipos a mantenerse informados y a trabajar desde una fuente de información común.

### Compartir un panel personalizado

Puedes compartir tus paneles personalizados con tu equipo para que todos puedan usar tu versión ajustada.

<figure><img src="../../.gitbook/assets/image (252).png" alt=""><figcaption></figcaption></figure>

### Beneficios de compartir paneles de control

Veamos cómo ayuda compartir paneles:

* Permite la monitorización colaborativa de amenazas entre equipos.
* Garantiza que todos trabajen con vistas de datos consistentes.
* Facilita los traspasos de turnos, las sesiones informativas y los informes con una visión compartida en tiempo real.

Una vez compartidos, los paneles aparecen en la sección Compartido del menú del panel para otros usuarios de su organización.

## Edición y eliminación de paneles

### Editar un panel

Al editar un panel, puede agregar nuevos widgets, reorganizar su ubicación y personalizar los tipos de datos y las visualizaciones de cada widget individualmente. Recuerde: Editar un panel le permite adaptarlo a sus necesidades específicas de monitoreo e informes.

* Solo se pueden editar los paneles privados y compartidos.
* Los paneles predefinidos están bloqueados, pero puedes duplicar uno y personalizarlo.

Para editar un panel privado o compartido, navegue hasta él usando el menú Paneles a la izquierda, luego haga clic en Editar.

<figure><img src="../../.gitbook/assets/image (253).png" alt=""><figcaption></figcaption></figure>

### Duplicar un tablero

Duplicar un panel es una forma útil de crear una versión personalizada de una configuración existente, especialmente al trabajar con paneles predefinidos que no se pueden editar directamente. Duplicar es una forma rápida y flexible de aprovechar la información existente sin tener que empezar desde cero.

Al duplicar, puede conservar la estructura y los widgets del panel original y, al mismo tiempo, realizar cambios que se adapten a sus necesidades. Duplique un panel cuando:

* Quieres personalizar un panel preestablecido.
* Necesitas una versión ligeramente modificada de un panel existente para otro equipo o caso de uso.
* Estás experimentando con diferentes visualizaciones o filtros de datos y quieres conservar el original.

El panel duplicado aparecerá en su lista de paneles como un panel privado de forma predeterminada.

Si ya no necesita un panel, puede eliminarlo para mantener su lista de paneles organizada.

### Eliminar un panel

Al eliminar un panel, se elimina permanentemente de Falcon. Si se comparte con tu organización, se eliminará para todos los usuarios.

Solo puedes eliminar:

* **Paneles privados:** Paneles que creaste y no compartes con otros.
* **Paneles compartidos:** Paneles que creaste y compartiste con tu equipo u organización (si tienes los permisos necesarios).

```
Advertencia: Los paneles eliminados no se pueden recuperar. 
Asegúrese de que ya no necesite un panel antes de eliminarlo definitivamente.
```

Duplicar o eliminar un panel sigue un proceso similar. Puede realizar cualquiera de las dos acciones mediante uno de los dos métodos que se describen a continuación.

#### Desde la lista del panel

1. Vaya a la **Dashboard List**.
2. Encuentre el panel que desea eliminar.
3. Haga clic en el **icono cuadrado** a la derecha del nombre del panel.
4. Seleccione **Duplicate** o **Delet**e.
5. Para Duplicar, asigne un nombre al nuevo informe y haga clic en **Create Dashboard**.
6. Para Eliminar, confirme haciendo clic en **Delete Dashboard**.

<figure><img src="../../.gitbook/assets/image (254).png" alt=""><figcaption></figcaption></figure>

#### Mientras se visualiza o edita un panel

1. Haga clic para visualizar el panel.
2. Seleccione **Settings** en la esquina superior izquierda.
3. Seleccione **Duplicate** o **Delete**.
4. Para Duplicar, asigne un nombre al nuevo informe y haga clic en **Create** a **Dashboard**.
5. Para Eliminar, confirme haciendo clic en **Delete Dashboard**.

<figure><img src="../../.gitbook/assets/image (255).png" alt=""><figcaption></figcaption></figure>

## Programación de paneles como informes

Los informes programados le permiten automatizar la entrega de datos del panel a las partes interesadas clave dentro de su organización.

Puede programar la entrega periódica de paneles como informes. Esto resulta especialmente útil para compartir actualizaciones periódicas con las partes interesadas o para mantener la visibilidad de las métricas clave sin necesidad de iniciar sesión manualmente.

Puede acceder a los informes programados seleccionando Paneles e informes > Informes programados.

<figure><img src="../../.gitbook/assets/image (256).png" alt=""><figcaption></figcaption></figure>

Veamos los pasos para programar un informe en Falcon.

* **Seleccionar informe:** Navegue hasta el panel que desea programar y seleccione Crear informe programado en el menú Acciones.

<figure><img src="../../.gitbook/assets/image (257).png" alt=""><figcaption></figcaption></figure>

* **Seleccione el tipo de informe:** Seleccione el tipo de informe que desea crear y luego haga clic en Siguiente.

<figure><img src="../../.gitbook/assets/image (259).png" alt=""><figcaption></figcaption></figure>

* **Seleccione el tipo de panel:** Seleccione el tipo de panel y elija el nombre específico de la lista. Haga clic en Siguiente.

<figure><img src="../../.gitbook/assets/image (260).png" alt=""><figcaption></figcaption></figure>

* **Seleccionar destinatarios:** En la ventana "Programar informe", introduzca un nombre para el informe. Seleccione los destinatarios (deben ser usuarios de su organización). Haga clic en "Siguiente".

<figure><img src="../../.gitbook/assets/image (261).png" alt=""><figcaption></figcaption></figure>

* **Configurar horario:** Configure los detalles del cronograma, incluidas las fechas de inicio y finalización, la frecuencia y el tiempo de entrega.

<figure><img src="../../.gitbook/assets/image (262).png" alt=""><figcaption></figcaption></figure>

* **Seleccionar tipo de notificación:** Seleccione cómo se notificará a los destinatarios y haga clic en "Añadir notificación". Puede añadir varios métodos de notificación si lo necesita.

<figure><img src="../../.gitbook/assets/image (263).png" alt=""><figcaption></figcaption></figure>

* **Editar y guardar:** Para modificar la configuración del informe en cualquier momento, utilice el icono de edición en el panel derecho. Una vez que todo esté correcto, haga clic en Guardar.

<figure><img src="../../.gitbook/assets/image (264).png" alt=""><figcaption></figcaption></figure>

### Beneficios clave

Las principales ventajas de crear informes programados son:

* **Automatización:** Ahorre tiempo al entregar paneles según un calendario establecido sin esfuerzo manual.
* **Consistencia:** Garantice intervalos de informes consistentes entre equipos o departamentos.
* **Visibilidad:** Mantenga a los directivos y a otros usuarios no pertenecientes a Falcon informados sobre información clave, incluso si no inician sesión en la plataforma con regularidad.

En lugar de acceder manualmente a la plataforma Falcon para ver los paneles, los usuarios pueden recibir información periódica y formateada, lo que ayuda a los equipos a mantenerse informados y alineados con las métricas de seguridad importantes. Con esto concluimos la lección.
