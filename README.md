# Location Quick Toggle

<table>
    <tbody>
        <tr>
            <td>
                <p>Es una extensión para GNOME Shell que añade un interruptor <b>Ubicación</b> al panel de <b>Ajustes
                        rápidos</b>. El interruptor controla la opción global de GNOME
                    <code>org.gnome.system.location enabled</code>, la misma preferencia que habilita o deshabilita los
                    servicios de ubicación del sistema.
                </p>
            </td>
            <td>
                <p>It's a GNOME Shell extension that adds a <b>Location</b> toggle to the <b>Quick Settings</b> panel.
                    The
                    toggle controls the global GNOME setting <code>org.gnome.system.location enabled</code>, the same
                    preference that enables or disables system-wide location services.</p>
            </td>
        </tr>
    </tbody>
</table>

## Compatibilidad | Compatibility

<table>
    <tbody>
        <tr>
            <td>
                <p>El código utiliza las APIs de extensiones basadas en ES Modules y Quick Settings, disponibles desde
                    GNOME Shell 45. Los metadatos incluyen las versiones 45 a 51. No se usan APIs privadas ni
                    específicas de
                    una versión dentro de este rango.</p>
            </td>
            <td>
                <p>The code uses the ES Modules-based extension APIs and Quick Settings APIs available since GNOME Shell
                    45. The metadata includes versions 45 through 51. No private or version-specific APIs are used
                    within
                    this range.</p>
            </td>
        </tr>
    </tbody>
</table>

## Comportamiento y límites | Behavior and Limitations

<table>
    <tbody>
        <tr>
            <td>
                <ul>
                    <li>Muestra el estado activado o desactivado y un icono distinto para cada estado.</li>
                    <li>Al cambiar el estado desde el toggle, muestra un OSD con el mensaje y el icono de ubicación
                        correspondientes. Los cambios externos no generan OSD.</li>
                    <li>Se actualiza al cambiar la preferencia desde Configuración de GNOME u otra aplicación.</li>
                    <li>No solicita la ubicación ni modifica permisos de aplicaciones. Solo cambia el interruptor
                        maestro de los servicios de ubicación.</li>
                    <li>La ubicación efectiva también requiere que los componentes del sistema, como GeoClue, estén
                        disponibles y que las aplicaciones tengan permiso para usarla.</li>
                </ul>
            </td>
            <td>
                <ul>
                    <li>Displays the enabled or disabled state with a distinct icon for each state.</li>
                    <li>When the state is changed using the toggle, an OSD displays the corresponding location message
                        and icon. External changes do not trigger an OSD.</li>
                    <li>Updates automatically when the preference is changed through GNOME Settings or another
                        application.</li>
                    <li>Does not request location data or modify application permissions. It only changes the master
                        switch for location services.</li>
                    <li>Actual location functionality also requires system components such as GeoClue to be available
                        and applications to have permission to use location services.</li>
                </ul>
            </td>
        </tr>
    </tbody>
</table>

## Galería | Gallery

| Versión Version | Inactiva \| Disabled | Activa \| Enabled |
| :-------------: | :--------------------------------------------: | :------------------------------------------: |
| **GNOME 45** | ![Location disabled](src/imgs/gnome45-off.png) | ![Location enabled](src/imgs/gnome45-on.png) |
| **GNOME 50** | ![Location disabled](src/imgs/gnome50-off.png) | ![Location enabled](src/imgs/gnome50-on.png) |

## Instalación | Installation

### Desde Extensions GNOME Online (recomendado) | From GNOME Extensions Online (Recommended)

<table>
    <tbody>
        <tr>
            <td>
                <ol>
                    <li>Abra la página de Location Quick Toggle en <a
                            href="https://extensions.gnome.org/extension/11622/location-quick-toggle/" target="_blank"
                            rel="noopener noreferrer">Extensions GNOME Online</a>.</li>
                    <li>Active el interruptor de instalación de la página y confirme la acción.</li>
                    <li>Abra el menú superior derecho: el toggle <b>Ubicación</b> aparecerá en Ajustes rápidos.</li>
                </ol>
            </td>
            <td>
                <ol>
                    <li>Open the Location Quick Toggle page on <a
                            href="https://extensions.gnome.org/extension/11622/location-quick-toggle/" target="_blank"
                            rel="noopener noreferrer">Extensions GNOME Online</a>.</li>
                    <li>Turn on the installation switch on the page and confirm the action.</li>
                    <li>Open the top-right menu. The <b>Location</b> toggle will appear in Quick Settings.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>
                <blockquote>
                    <p>Nota:</b> Si el navegador solicita el conector de GNOME Shell, instálelo y vuelva a cargar la
                        página para completar la instalación.</p>
                </blockquote>
            </td>
            <td>
                <blockquote>
                    <p><b>Note:</b> If your browser prompts you to install the GNOME Shell connector, install it and
                        reload the page to complete the installation.</p>
                </blockquote>
            </td>
        </tr>
    </tbody>
</table>

### Instalación manual | Manual Installation

<table>
    <tbody>
        <tr>
            <td>
                <p>1. Copie la carpeta <code>location-quick-toggle@mguel-cr</code> a:</p>
            </td>
            <td>
                <p>1. Copy the <code>location-quick-toggle@mguel-cr</code> folder to:</p>
            </td>
        </tr>
        <tr>
            <td colspan="2">
                <pre><code>~/.local/share/gnome-shell/extensions/</code></pre>
            </td>
        </tr>
        <tr>
            <td>
                <p>2. Active la extensión:</p>
            </td>
            <td>
                <p>2. Enable the extension:</p>
            </td>
        </tr>
        <tr>
            <td colspan="2">
                <pre><code>gnome-extensions enable location-quick-toggle@mguel-cr</code></pre>
            </td>
        </tr>
        <tr>
            <td>
                <p>3. Abra el menú superior derecho (Quick Settings):</p>
                <p>El nuevo toggle <b>Ubicación</b> aparecerá en "Ajustes rápidos".</p>
            </td>
            <td>
                <p>3. Open the top-right menu (Quick Settings).</p>
                <p>The new <b>Location</b> toggle will appear in Quick Settings.</p>
            </td>
        </tr>
        <tr>
            <td>
                <blockquote>
                    <p><b>Nota:</b> En una sesión X11, reinicie GNOME Shell con <code>Alt+F2</code>,
                        escriba
                        <code>r</code> y pulse <code>Enter</code>. En Wayland cierre
                        e inicie
                        sesión, o active la extensión desde la aplicación <i>Extensiones</i>.
                    </p>
                </blockquote>
            </td>
            <td>
                <blockquote>
                    <p><b>Note:</b> On an X11 session, restart GNOME Shell by pressing <code>Alt+F2</code>, typing
                        <code>r</code>, and pressing <code>Enter</code>. On Wayland, log out and log back in, or enable
                        the extension from the <i>Extensions</i> application.
                    </p>
                </blockquote>
            </td>
        </tr>
    </tbody>
</table>

### Script de instalación | Installation Script

<table>
    <tbody>
        <tr>
            <td>
                <p>Desde el directorio <code>src/scripts/</code>, ejecute:</p>
            </td>
            <td>
                <p>From the <code>src/scripts/</code> directory, run:</p>
            </td>
        </tr>
        <tr>
            <td colspan="2">
                <pre><code> chmod +x installer.sh && ./installer.sh</code></pre>
            </td>
        </tr>
        <tr>
            <td>
                <p>El script copia <code>extension.js</code>, <code>metadata.json</code>, <code>LICENSE</code> y los
                    catálogos de <code>locale/</code> en el directorio de extensiones del usuario.
                </p>
            </td>
            <td>
                <p>The script copies <code>extension.js</code>, <code>metadata.json</code>, <code>LICENSE</code>, and
                    the catalogs in <code>locale/</code> to the user's extensions directory.</p>
            </td>
        </tr>
        <tr>
            <td>
                <ul>
                    <li>Agrega <code>--enable</code> para copiar los archivos e intentar activar la extensión.</li>
                    <li>Agrega <code>--force</code> para sobrescribir una instalación existente y actualizarla.</li>
                </ul>
            </td>
            <td>
                <ul>
                    <li>Add <code>--enable</code> to copy the files and attempt to enable the extension.</li>
                    <li>Add <code>--force</code> to overwrite and update an existing installation.</li>
                </ul>
            </td>
        </tr>
    </tbody>
</table>

## Paquete para EGO | EGO Package
<table>
    <tbody>
        <tr>
            <td>
                <p>Para crear el ZIP que se sube a <a href="https://extensions.gnome.org/accounts/login/?next=/upload/"
                        target="_blank" rel="noopener noreferrer">EGO</a>.</li> (extensions.gnome.org), ejecute desde
                    <code>src/scripts/</code>:
                </p>
            </td>
            <td>
                <p>To create the ZIP file for uploading to <a
                        href="https://extensions.gnome.org/accounts/login/?next=/upload/" target="_blank"
                        rel="noopener noreferrer">EGO</a> (extensions.gnome.org), run the following from
                    <code>src/scripts/</code>:
                </p>
            </td>
        </tr>
        <tr>
            <td colspan="2">
                <pre><code>chmod +x publisher.sh &amp;&amp; ./publisher.sh</code></pre>
            </td>
        </tr>
        <tr>
            <td>
                <p>El script usa <code>gnome-extensions pack</code> para compilar los catálogos de <code>po/</code> e
                    incluye los archivos necesarios en
                    <code>dist/location-quick-toggle@mguel-cr.shell-extension.zip</code>. También comprueba la
                    integridad del archivo si <code>unzip</code> está disponible.
                </p>
            </td>
            <td>
                <p>The script uses <code>gnome-extensions pack</code> to compile the catalogs in <code>po/</code> and
                    includes the required files in <code>dist/location-quick-toggle@mguel-cr.shell-extension.zip</code>.
                    It also checks the archive's integrity if <code>unzip</code> is available.</p>
            </td>
        </tr>
    </tbody>
</table>

## Traducciones | Translations
<table>
    <tbody>
        <tr>
            <td>
                <p>Las cadenas de la interfaz usan gettext con el dominio <code>location-quick-toggle</code>. La
                    plantilla para
                    traductores está en <code>src/po/location-quick-toggle.po</code>; use ese archivo para crear un
                    nuevo catálogo
                    <code>src/po/lang/&lt;idioma&gt;.po</code>.
                </p>
                <p>La traducción inicial al español se encuentra en <code>src/po/lang/es.po</code> y su catálogo
                    compilado se instala en
                    <code>locale/es/LC_MESSAGES/location-quick-toggle.mo</code>.
                </p>
                <p>Por ejemplo, para iniciar una traducción al <b>francés</b>:</p>
            </td>
            <td>
                <p>The interface strings use gettext with the <code>location-quick-toggle</code> domain. The translation
                    template is
                    located at <code>src/po/location-quick-toggle.pot</code>. Use this file to create a new catalog at
                    <code>src/po/lang/&lt;language&gt;.po</code>.
                </p>
                <p>The initial Spanish translation is located at <code>src/po/lang/es.po</code>, and its compiled
                    catalog is
                    installed at
                    <code>locale/es/LC_MESSAGES/location-quick-toggle.mo</code>.
                </p>
                <p>For example, to start a <b>French</b> translation:</p>
            </td>
        </tr>
        <tr>
            <td colspan="2">
                <pre><code>msginit --input=src/po/location-quick-toggle.pot --locale=fr --output-file=src/po/lang/fr.po</code></pre>
            </td>
        </tr>
        <tr>
            <td>
                <p>Después de editar un archivo PO, compile su catálogo:</p>
            </td>
            <td>
                <p>After editing a PO file, compile its catalog</p>
            </td>
        </tr>
        <tr>
            <td colspan="2">
                <pre><code>mkdir -p locale/fr/LC_MESSAGES
msgfmt --check --output-file locale/fr/LC_MESSAGES/location-quick-toggle.mo src/po/lang/fr.po</code></pre>
            </td>
        </tr>
        <tr>
            <td>
                <p>Cuando se añadan cadenas a <code>extension.js</code>, regenere la plantilla antes de actualizar los
                    archivos PO:</p>
            </td>
            <td>
                <p>When new strings are added to <code>extension.js</code>, regenerate the template before updating the
                    PO files</p>
            </td>
        </tr>
        <tr>
            <td colspan="2">
                <pre><code>xgettext --language=JavaScript --from-code=UTF-8 --keyword=_ \--output=src/po/location-quick-toggle.pot extension.js</code></pre>
            </td>
        </tr>
    </tbody>
</table>