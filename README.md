# Secretaría DPSN — Guía de puesta en marcha y uso

Sistema de registro de la Secretaría de la Dirección de Policía de Seguridad de la Navegación: **Claves PC, Notas, Correos Electrónicos, Agenda y Archivo**, sincronizado en vivo entre las PC autorizadas.

El repositorio tiene dos archivos:

| Archivo | Qué es |
|---|---|
| `index.html` | El sistema completo (todo en un solo archivo). |
| `README.md` | Esta guía. |

> ⚠️ **Nunca subir documentación (PDF, notas, correos) al repositorio.** Los documentos se cargan únicamente desde el sistema y quedan guardados en Firebase, protegidos por usuario.

---

## Resumen de la puesta en marcha

- [ ] 1. Cuenta de Google de la secretaría creada.
- [ ] 2. Proyecto Firebase creado y en plan Blaze, con alerta de presupuesto.
- [ ] 3. Ingreso con Google habilitado.
- [ ] 4. Firestore creado y con las reglas de los 5 usuarios.
- [ ] 5. Storage creado y con las reglas de los 5 usuarios.
- [ ] 6. App web registrada y `firebaseConfig` copiado.
- [ ] 7. Repositorio GitHub creado, con `index.html` y `README.md`.
- [ ] 8. `firebaseConfig` pegado en `index.html`.
- [ ] 9. GitHub Pages activado y URL anotada.
- [ ] 10. Dominio de GitHub Pages autorizado en Firebase.
- [ ] 11. Prueba de ingreso con un usuario autorizado y con uno **no** autorizado.
- [ ] 12. Primer ingreso de las 5 PC, recordatorios activados.
- [ ] 13. Listado Excel de autoridades importado.
- [ ] 14. Link de Intranet cargado (pendiente).

---

## 1. Cuenta de Google de la secretaría

Crear (o usar) el Gmail institucional de la secretaría. Con esa cuenta se administran **GitHub** y **Firebase**. Guardar usuario y contraseña en un lugar seguro y activar la verificación en dos pasos.

Anotar también los **5 correos de Google** de las personas que van a usar el sistema; se usan en los pasos 4 y 5.

---

## 2. Proyecto Firebase

1. Entrar a <https://console.firebase.google.com> con la cuenta de la secretaría.
2. **Crear un proyecto** → nombre sugerido: `secretaria-dpsn`. Google Analytics: se puede desactivar.
3. **Pasar a plan Blaze** (abajo a la izquierda, "Actualizar"). Es obligatorio para guardar los PDF y adjuntos; el uso de la secretaría entra en la franja sin costo.
4. **Alerta de presupuesto:** en Google Cloud → *Facturación* → *Presupuestos y alertas* → crear un presupuesto de bajo monto (por ejemplo USD 5) con aviso por correo al 50 % y al 100 %. Así cualquier consumo anómalo se detecta en el acto.

---

## 3. Ingreso con Google

1. Menú **Authentication** → *Comenzar*.
2. Pestaña **Método de acceso** → **Google** → *Habilitar* → elegir el correo de asistencia → *Guardar*.

(El dominio de GitHub Pages se agrega en el paso 10.)

---

## 4. Base de datos (Firestore)

1. Menú **Firestore Database** → *Crear base de datos*.
2. Ubicación: **`southamerica-east1` (San Pablo)**. *No se puede cambiar después.*
3. Modo: **producción**.
4. Pestaña **Reglas** → borrar todo, pegar lo siguiente **reemplazando los 5 correos** → *Publicar*:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{db}/documents {
    function autorizado() {
      return request.auth != null && request.auth.token.email in [
        'usuario1@gmail.com',
        'usuario2@gmail.com',
        'usuario3@gmail.com',
        'usuario4@gmail.com',
        'usuario5@gmail.com'
      ];
    }
    match /{coleccion}/{id} {
      allow read, write: if coleccion.matches('secretaria_.*') && autorizado();
    }
  }
}
```

> Los correos van **en minúscula**, entre comillas simples y separados por coma (el último sin coma).

---

## 5. Archivos adjuntos (Storage)

1. Menú **Storage** → *Comenzar* → misma ubicación (`southamerica-east1`) → modo producción.
2. Pestaña **Reglas** → borrar todo, pegar lo siguiente **con los mismos 5 correos** → *Publicar*:

```
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /secretaria_adjuntos/{todo=**} {
      allow read, write: if request.auth != null && request.auth.token.email in [
        'usuario1@gmail.com',
        'usuario2@gmail.com',
        'usuario3@gmail.com',
        'usuario4@gmail.com',
        'usuario5@gmail.com'
      ];
    }
  }
}
```

> ⚠️ La lista de correos de **Firestore y Storage tiene que ser siempre la misma.** Si se agrega o se saca a alguien, se modifica en los dos lugares.

---

## 6. Registrar la app web y copiar la configuración

1. ⚙️ **Configuración del proyecto** → sección *Tus apps* → ícono **`</>`** (Web).
2. Nombre: `Secretaria DPSN`. **No** tildar Firebase Hosting → *Registrar app*.
3. Aparece un bloque de código. Copiar **solamente** el objeto `firebaseConfig`, que se ve así:

```js
{
  apiKey: "AIza...",
  authDomain: "secretaria-dpsn.firebaseapp.com",
  projectId: "secretaria-dpsn",
  storageBucket: "secretaria-dpsn.firebasestorage.app",
  messagingSenderId: "1234567890",
  appId: "1:1234567890:web:abc123"
}
```

> Estos datos **no son secretos**: identifican el proyecto, pero no dan acceso. La protección la dan las reglas de los pasos 4 y 5.

---

## 7. Repositorio en GitHub

1. Entrar a <https://github.com> con la cuenta de la secretaría.
2. **New repository** → nombre sugerido: `secretaria-dpsn` → **Public** → *Create repository*.
   - GitHub Pages en un repositorio privado requiere plan pago. El repositorio público solo expone el código del sistema; **los datos quedan protegidos en Firebase**.
3. *Add file* → *Upload files* → subir `index.html` y `README.md` → *Commit changes*.

---

## 8. Pegar la configuración en `index.html`

1. En el repositorio, abrir `index.html` → ícono del lápiz (*Edit*).
2. Buscar (Ctrl+F) la línea:

```js
  FIREBASE: null,
```

3. Reemplazarla por el objeto copiado en el paso 6, **conservando la coma final**:

```js
  FIREBASE: {
    apiKey: "AIza...",
    authDomain: "secretaria-dpsn.firebaseapp.com",
    projectId: "secretaria-dpsn",
    storageBucket: "secretaria-dpsn.firebasestorage.app",
    messagingSenderId: "1234567890",
    appId: "1:1234567890:web:abc123"
  },
```

4. *Commit changes*.

---

## 9. Publicar con GitHub Pages

1. En el repositorio: **Settings** → **Pages**.
2. *Source*: **Deploy from a branch** → Branch: **main** / carpeta **/(root)** → *Save*.
3. A los 1–2 minutos aparece la dirección, del tipo:
   `https://<usuario-github>.github.io/secretaria-dpsn/`
4. **Anotar esa URL**: es la dirección del sistema.

---

## 10. Autorizar el dominio en Firebase

1. Firebase → **Authentication** → **Configuración** → **Dominios autorizados** → *Agregar dominio*.
2. Escribir solo el dominio, sin `https://` ni carpeta: `<usuario-github>.github.io`

Sin este paso, el botón "Ingresar con Google" da error.

---

## 11. Prueba de funcionamiento

1. Abrir la URL en Chrome → debe aparecer la pantalla **"Ingresar con Google"**.
2. Ingresar con uno de los 5 correos → arriba a la derecha debe decir **"En vivo"** (punto verde).
3. Cargar una nota de prueba, abrir la URL en **otra PC** y verificar que aparezca sola.
4. Probar con un correo **no autorizado** → tiene que mostrar *"La cuenta … no está autorizada"*.
5. Borrar la nota de prueba.

---

## 12. Primer ingreso en cada PC

En cada una de las 5 PC:

1. Abrir la URL en **Google Chrome** e ingresar con el correo de esa persona. La sesión queda recordada; no se vuelve a pedir.
2. Clic derecho en la pestaña → **Fijar** (queda siempre abierta y ocupa poco lugar).
3. Tocar la **campana** de arriba → *Permitir* notificaciones. Así llega el aviso **1 hora antes** de cada evento de la agenda.
   - El aviso funciona **mientras el sistema esté abierto** en esa PC (por eso conviene fijar la pestaña).
4. Opcional: agregar la URL a favoritos.

Para cerrar sesión en una PC (por ejemplo, si cambia el usuario): clic en el nombre, arriba a la derecha.

---

## 13. Carga inicial: autoridades

1. Botón **Autoridades** (barra superior) → **Importar Excel**.
2. El Excel tiene que tener una fila de títulos. El sistema reconoce solas las columnas que contengan estas palabras:
   - **Dependencia** (o *Unidad*, *Sigla*): puede ser el cuatrigrama (`SLOR`) o el nombre (`San Lorenzo`).
   - **Cargo** (o *Función*), **Jerarquía** (o *Grado*), **Apellido / Nombre**, **Teléfono** (o *Celular*, *Interno*), **Mail** (o *Correo*).
3. Importar **reemplaza** el listado completo. Para actualizarlo, se vuelve a importar el Excel corregido.

---

## Uso diario

### Claves PC y Notas
- **Cargar PDF** (o arrastrar el PDF a la pantalla): lee solo número GDE, fecha, referencia, destinatarios, copias, origen, ejecutivo/informativo, embebidos, plazo y firmante. Los campos completados automáticamente quedan resaltados: **revisarlos antes de guardar**.
- Si en *Notas* se carga una Clave PC, el sistema lo advierte y permite moverla.
- **Criterio de cumplimiento:** *Acción inmediata* / *Con plazo* (fecha) / *Sin plazo*.
- **Derivar:** registrar a quién se derivó, número de la nota de remisión y plazo otorgado. Cuando llega la respuesta, **Cargar desde PDF** en esa derivación.
- **Contestación final:** número de la NO/IF de respuesta (también desde PDF). Al cargarla, el registro pasa a *Contestada* y sale de "En curso".

### Correos electrónicos
- Desde el correo: **Guardar como / Descargar** el mensaje en formato **`.eml`** → **Cargar .eml** en el sistema. Toma remitente, destinatarios, copias, asunto, fecha, cuerpo y **adjuntos**.
- Si no se puede bajar el `.eml`: **Registrar correo** y completar a mano; los adjuntos se suben desde la sección *Adjuntos*.

### Agenda
- Clic en un día → nuevo evento (título, horario, lugar, detalle).
- Los vencimientos de Claves PC, notas y correos aparecen solos en rojo.

### Archivo
- Contiene todo lo **contestado, respondido o archivado**.
- El buscador encuentra por cualquier palabra (sin importar tildes ni mayúsculas): número GDE, referencia, texto del documento, dependencia, derivaciones, respuestas, observaciones.
- Para recuperar un registro: abrirlo → **Restaurar**.

### Atajos de teclado
| Tecla | Acción |
|---|---|
| `/` | Ir al buscador |
| `N` | Carga manual en la pestaña actual |
| `Ctrl + S` | Guardar |
| `Esc` | Cerrar ventana |

### Criterios de trabajo sugeridos
- **Archivar** en lugar de eliminar. *Eliminar* borra definitivamente y no se puede recuperar.
- Cada cambio queda registrado en el **Historial** del registro, con fecha, hora y usuario.
- Si dos personas editan lo mismo a la vez, el sistema avisa; se conservan los cambios de quien guarda último.

---

## Mantenimiento

| Tarea | Cómo se hace |
|---|---|
| **Agregar o quitar un usuario** | Editar la lista de correos en **Firestore → Reglas** *y* en **Storage → Reglas** → *Publicar* en ambos. |
| **Cargar el link de Intranet** | En `index.html` buscar `label:'Intranet'` y pegar la dirección entre las comillas de `url:''`. |
| **Cambiar otro link** | Mismo lugar (`CONFIG` → `LINKS`) en `index.html`. |
| **Actualizar el sistema** | Reemplazar `index.html` en GitHub por la versión nueva **volviendo a pegar el `firebaseConfig`** (paso 8) si la versión nueva viene con `FIREBASE: null`. Los datos no se pierden: están en Firebase. |
| **Controlar costos** | Revisar de vez en cuando *Firebase → Uso y facturación*. |

---

## Problemas frecuentes

| Síntoma | Causa probable / solución |
|---|---|
| Arriba dice **"Modo demo"** | `index.html` tiene `FIREBASE: null`. Hacer el paso 8. |
| Error al tocar **Ingresar con Google** | Falta el dominio autorizado (paso 10) o se abrió el archivo con doble clic en lugar de la URL. |
| **"Cuenta no autorizada"** | El correo no está en las reglas, o está escrito distinto (mayúsculas, espacios). Revisar pasos 4 y 5. |
| Los datos **no se ven en otra PC** | Verificar que en ambas diga "En vivo". Recargar la página (F5). |
| No se pueden **subir PDF/adjuntos** | Storage no creado, reglas sin publicar, o el proyecto no está en plan Blaze. |
| El PDF **no se lee automáticamente** | El PDF es una imagen escaneada (sin texto). Cargar a mano con *Carga manual* y adjuntar el PDF. |
| **No llegan los recordatorios** | Campana desactivada, notificaciones de Chrome bloqueadas para el sitio, o el sistema estaba cerrado. |
| Se cambió la versión y **dejó de conectar** | Se perdió el `firebaseConfig` al reemplazar `index.html`. Volver a pegarlo (paso 8). |
