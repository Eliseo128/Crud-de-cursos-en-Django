# Crud-de-cursos-en-Django
Aplicación crud de cursos en Python django.
¡Excelente! Aquí tienes una guía completa y detallada para crear tu aplicación CRUD de Cursos en Django, siguiendo paso a paso cada una de tus solicitudes. Este material está diseñado para que un estudiante pueda seguirlo desde cero hasta tener un proyecto funcional y atractivo.

---

### **Estructura Final del Proyecto**

Antes de empezar, así es como se verá la estructura de tus carpetas y archivos al finalizar este tutorial. Te ayudará a tener una visión clara del objetivo.

```
Crud_cursos/
├── backend_cursos/
│   ├── backend_cursos/
│   │   ├── __init__.py
│   │   ├── asgi.py
│   │   ├── settings.py
│   │   ├── urls.py
│   │   └── wsgi.py
│   ├── app_cursos/
│   │   ├── migrations/
│   │   ├── templates/
│   │   │   ├── app_cursos/
│   │   │   │   ├── editarCurso.html
│   │   │   │   └── gestionCursos.html
│   │   │   ├── base.html
│   │   │   ├── footer.html
│   │   │   ├── header.html
│   │   │   └── navbar.html
│   │   ├── __init__.py
│   │   ├── admin.py
│   │   ├── apps.py
│   │   ├── models.py
│   │   ├── tests.py
│   │   ├── urls.py
│   │   └── views.py
│   ├── manage.py
│   └── db.sqlite3
└── venv/
    └── ... (Archivos del entorno virtual)
```

---

### **Paso 1: Preparación del Entorno de Trabajo (Windows)**

Vamos a preparar todo lo necesario en tu sistema.

#### **1.1. Acceder a la Terminal de Windows**
La terminal, también conocida como Símbolo del sistema o CMD, es donde ejecutaremos nuestros comandos.

*   **Procedimiento:**
    1.  Presiona la tecla `Windows` + `R`.
    2.  En la ventana que aparece, escribe `cmd` y presiona `Enter`.
    3.  Se abrirá una ventana negra, esa es la terminal.

#### **1.2. Crear Carpeta de Trabajo "Crud_cursos"**
Crearemos una carpeta principal para nuestro proyecto para mantener todo organizado.

*   **Procedimiento:**
    1.  En la terminal, navega al lugar donde guardas tus proyectos (por ejemplo, el Escritorio) usando el comando `cd` (change directory).
        ```cmd
        cd Desktop
        ```
    2.  Crea la carpeta del proyecto con el comando `mkdir` (make directory).
        ```cmd
        mkdir Crud_cursos
        ```
    3.  Accede a la nueva carpeta.
        ```cmd
        cd Crud_cursos
        ```

#### **1.3. Abrir Visual Studio Code desde la Terminal**
VS Code es un editor de código excelente para trabajar con Django. Abrirlo desde la terminal lo configurará directamente en nuestra carpeta de trabajo.

*   **Procedimiento:**
    1.  Asegúrate de estar dentro de la carpeta `Crud_cursos` en la terminal.
    2.  Ejecuta el siguiente comando:
        ```cmd
        code .
        ```
    *   **Nota:** El `.` significa "abrir en la carpeta actual". Si el comando no funciona, necesitas [agregar VS Code al PATH de Windows](https://code.visualstudio.com/docs/setup/windows#_launching-from-the-command-line) durante su instalación.

#### **1.4. Verificar la Instalación de Python**
Asegurémonos de que Python esté correctamente instalado y disponible en la terminal.

*   **Procedimiento:**
    1.  En la terminal de VS Code (puedes abrirla con `Ctrl + Shift + Ñ` o desde el menú `Terminal > New Terminal`), escribe:
        ```cmd
        python --version
        ```
    2.  Deberías ver la versión de Python que tienes instalada (ej. `Python 3.10.5`).

---

### **Paso 2: Entorno Virtual y Django**

Un entorno virtual es fundamental para aislar las dependencias de nuestro proyecto.

#### **2.1. Crear Entorno Virtual**
Crearemos un entorno llamado `venv`.

*   **Procedimiento:**
    1.  Asegúrate de estar en la carpeta `Crud_cursos`.
    2.  Ejecuta el siguiente comando:
        ```cmd
        python -m venv venv
        ```
    *   **Descripción:** Este comando utiliza el módulo `venv` de Python para crear un nuevo entorno virtual llamado `venv` dentro de tu carpeta actual.

#### **2.2. Activar Entorno Virtual**
Para usar el entorno, debemos activarlo.

*   **Procedimiento:**
    1.  En la misma terminal, ejecuta:
        ```cmd
        .\venv\Scripts\activate
        ```
    2.  Notarás que el prompt de tu terminal ahora comienza con `(venv)`. Esto indica que el entorno virtual está activo.

#### **2.3. Seleccionar Intérprete de Python en VS Code**
Le diremos a VS Code que use el Python de nuestro entorno virtual.

*   **Procedimiento:**
    1.  Presiona `Ctrl + Shift + P` para abrir la paleta de comandos de VS Code.
    2.  Escribe `Python: Select Interpreter`.
    3.  Selecciona la opción que aparece.
    4.  Elige el intérprete que incluye `.\venv\Scripts\python.exe`. Usualmente está marcado con una estrella como recomendado.

#### **2.4. Instalar Django**
Con el entorno activo, instalamos Django.

*   **Procedimiento:**
    1.  En la terminal con `(venv)` activo, ejecuta:
        ```cmd
        pip install django
        ```

#### **2.5. Verificar Django**
Comprobamos que se instaló correctamente.

*   **Procedimiento:**
    1.  Ejecuta el siguiente comando:
        ```cmd
        django-admin --version
        ```
    2.  Deberías ver la versión de Django instalada (ej. `4.1.7`).

---

### **Paso 3: Creación del Proyecto y Aplicación Django**

Ahora creamos la estructura base de nuestro proyecto Django.

#### **3.1. Crear Proyecto "backend_cursos"**
Crearemos el proyecto Django. El punto `.` al final evita crear una carpeta extra.

*   **Procedimiento:**
    1.  Asegúrate de estar en la carpeta `Crud_cursos` con el entorno `(venv)` activo.
    2.  Ejecuta:
        ```cmd
        django-admin startproject backend_cursos .
        ```
    *   **Descripción:** Esto crea un proyecto llamado `backend_cursos` en la carpeta actual (`.`), evitando la duplicación de carpetas que ocurre si omites el punto. Ahora tendrás `manage.py` directamente dentro de `Crud_cursos`.

#### **3.2. Ejecutar el Servidor Django (Prueba inicial)**
Verifiquemos que el proyecto base funciona.

*   **Procedimiento:**
    1.  Ejecuta:
        ```cmd
        python manage.py runserver
        ```
    2.  Verás un mensaje indicando que el servidor está corriendo en `http://127.0.0.1:8000/`. Puedes abrir esta URL en tu navegador para ver la página de bienvenida de Django.

#### **3.3. Parar el Servidor Django**
*   **Procedimiento:**
    1.  Vuelve a la terminal donde se está ejecutando el servidor.
    2.  Presiona `Ctrl + C`.

#### **3.4. Crear Aplicación "app_cursos"**
Las aplicaciones son módulos dentro de un proyecto Django que se encargan de una funcionalidad específica (en nuestro caso, gestionar cursos).

*   **Procedimiento:**
    1.  En la terminal (con el servidor detenido), ejecuta:
        ```cmd
        python manage.py startapp app_cursos
        ```
    *   **Descripción:** Esto crea una nueva carpeta llamada `app_cursos` con todos los archivos necesarios para una aplicación Django (`models.py`, `views.py`, etc.).

---

### **Paso 4: Modelo de Datos y Migraciones**

Definiremos la estructura de nuestra tabla de cursos en la base de datos.

#### **4.1. Código del Modelo (`app_cursos/models.py`)**

Abre el archivo `app_cursos/models.py` y reemplaza su contenido con el siguiente código.

*   **Código:**
    ```python
    # app_cursos/models.py
    
    from django.db import models
    
    # Definición del modelo para la tabla Curso
    class Curso(models.Model):
        # Campo para el código del curso. Es la clave primaria y tiene una longitud máxima de 6 caracteres.
        codigo = models.CharField(primary_key=True, max_length=6)
        # Campo para el nombre del curso, con una longitud máxima de 50 caracteres.
        nombre = models.CharField(max_length=50)
        # Campo para los créditos, debe ser un número entero positivo.
        creditos = models.PositiveSmallIntegerField()
    
        # Método para representar el objeto Curso como una cadena de texto.
        def __str__(self):
            texto = "{0} ({1} créditos)"
            return texto.format(self.nombre, self.creditos)
    ```

#### **4.2. Realizar Migraciones**
Las migraciones son la forma en que Django aplica los cambios de tus modelos a la base de datos.

*   **Procedimiento:**
    1.  Primero, preparamos las migraciones basadas en los cambios del modelo:
        ```cmd
        python manage.py makemigrations
        ```
    2.  Luego, aplicamos estas migraciones para crear la tabla en la base de datos:
        ```cmd
        python manage.py migrate
        ```

---

### **Paso 5: Configuración del Proyecto**

Conectaremos nuestra nueva aplicación `app_cursos` con el proyecto `backend_cursos`.

#### **5.1. Configuración en `backend_cursos/settings.py`**
Debemos registrar `app_cursos` en la lista de aplicaciones instaladas.

*   **Procedimiento:**
    1.  Abre el archivo `backend_cursos/settings.py`.
    2.  Busca la lista `INSTALLED_APPS`.
    3.  Añade `'app_cursos.apps.AppCursosConfig'` al final de la lista.
        ```python
        # backend_cursos/settings.py
        
        INSTALLED_APPS = [
            'django.contrib.admin',
            'django.contrib.auth',
            'django.contrib.contenttypes',
            'django.contrib.sessions',
            'django.contrib.messages',
            'django.contrib.staticfiles',
            'app_cursos.apps.AppCursosConfig', # <-- AÑADIR ESTA LÍNEA
        ]
        ```

#### **5.2. Configuración en `backend_cursos/urls.py`**
Le diremos al proyecto principal que las URLs de nuestra aplicación serán gestionadas por la propia aplicación.

*   **Procedimiento:**
    1.  Abre `backend_cursos/urls.py`.
    2.  Importa la función `include`.
    3.  Añade una nueva ruta que redirija al archivo de URLs de `app_cursos`.

*   **Código:**
    ```python
    # backend_cursos/urls.py
    
    from django.contrib import admin
    from django.urls import path, include # <-- IMPORTAR 'include'
    
    urlpatterns = [
        path('admin/', admin.site.urls),
        path('', include('app_cursos.urls')), # <-- AÑADIR ESTA LÍNEA
    ]
    ```

---

### **Paso 6: Rutas y Vistas de la Aplicación**

Crearemos la lógica (vistas) y las rutas (URLs) para manejar las peticiones del CRUD.

#### **6.1. Crear `urls.py` en `app_cursos`**
Este archivo no se crea automáticamente, así que lo haremos nosotros.

*   **Procedimiento desde la terminal de VS Code:**
    1.  Asegúrate de estar en la carpeta raíz `Crud_cursos`.
    2.  Ejecuta el siguiente comando para crear un archivo vacío en la ubicación correcta:
        ```cmd
        type nul > app_cursos\urls.py
        ```
        (En Git Bash o Linux/Mac sería `touch app_cursos/urls.py`)

#### **6.2. Código de `app_cursos/urls.py`**
Abre el nuevo archivo `app_cursos/urls.py` y pega el siguiente código.

*   **Código:**
    ```python
    # app_cursos/urls.py
    
    from django.urls import path
    from . import views # Importamos las vistas de la app
    
    urlpatterns = [
        # Ruta para la página principal
        path('', views.home, name='home'),
        # Ruta para el formulario de registro de curso
        path('registrarCurso/', views.registrarCurso, name='registrarCurso'),
        # Ruta para eliminar un curso, pasando el código como parámetro
        path('eliminarCurso/<codigo>', views.eliminarCurso, name='eliminarCurso'),
        # Ruta para la página de edición de un curso
        path('editarCurso/<codigo>', views.editarCurso, name='editarCurso'),
        # Ruta para procesar la edición del curso
        path('edicionCurso/', views.edicionCurso, name='edicionCurso'),
    ]
    ```
    *   **Nota:** He añadido el parámetro `name` a cada `path`. Esto es una buena práctica que nos permitirá referenciar estas URLs de forma segura en las plantillas.

#### **6.3. Código de Vistas (`app_cursos/views.py`)**
Abre el archivo `app_cursos/views.py` y reemplaza su contenido con tu código.

*   **Código:**
    ```python
    # app_cursos/views.py
    
    from django.shortcuts import render, redirect
    from .models import Curso
    from django.contrib import messages
    
    # Vista para la página de inicio que lista todos los cursos
    def home(request): 
        cursos_listados = Curso.objects.all()
        # messages.success(request, '¡Cursos listados!') # Comentado para no mostrar en cada carga
        return render(request, "app_cursos/gestionCursos.html", {"cursos": cursos_listados})
    
    # Vista para registrar un nuevo curso
    def registrarCurso(request):
        # Recogemos los datos del formulario enviado por POST
        codigo_nuevo = request.POST['txtCodigo']
        nombre_nuevo = request.POST['txtNombre']
        creditos_nuevo = request.POST['numCreditos']
    
        # Creamos el nuevo objeto Curso y lo guardamos en la base de datos
        curso = Curso.objects.create(codigo=codigo_nuevo, nombre=nombre_nuevo, creditos=creditos_nuevo)
        messages.success(request, '¡Curso registrado exitosamente!')
        return redirect('/') # Redirigimos a la página de inicio
    
    # Vista para mostrar el formulario de edición de un curso
    def editarCurso(request, codigo):
        curso = Curso.objects.get(codigo=codigo)
        return render(request, "app_cursos/editarCurso.html", {"curso": curso})
    
    # Vista para guardar los cambios de un curso editado
    def edicionCurso(request):
        # Recogemos los datos del formulario
        codigo_nuevo = request.POST['txtCodigo']
        nombre_nuevo = request.POST['txtNombre']
        creditos_nuevo = request.POST['numCreditos']
    
        # Buscamos el curso y actualizamos sus datos
        curso = Curso.objects.get(codigo=codigo_nuevo)
        curso.nombre = nombre_nuevo
        curso.creditos = creditos_nuevo
        curso.save() # Guardamos los cambios
        messages.success(request, '¡Curso actualizado exitosamente!')
        return redirect('/')
    
    # Vista para eliminar un curso
    def eliminarCurso(request, codigo):
        curso = Curso.objects.get(codigo=codigo)
        curso.delete() # Eliminamos el curso de la base de datos
        messages.success(request, '¡Curso eliminado exitosamente!')
        return redirect('/')
    
    ```
    *   **Nota:** He cambiado el `render` para que apunte a `app_cursos/nombre_template.html`. Esta es una buena práctica de Django para evitar conflictos de nombres entre plantillas de diferentes aplicaciones. También he ajustado los mensajes para que sean más informativos.

---

### **Paso 7: Creación y Diseño de las Plantillas (Templates)**

Ahora crearemos la parte visual de nuestra aplicación.

#### **7.1. Crear Subcarpeta "templates"**
*   **Procedimiento:**
    1.  Dentro de la carpeta `app_cursos`, crea una nueva carpeta llamada `templates`.

#### **7.2. Crear Archivos Base dentro de "templates"**
*   **Procedimiento:**
    1.  Dentro de `app_cursos/templates`, crea los siguientes archivos:
        *   `base.html`
        *   `navbar.html`
        *   `header.html`
        *   `footer.html`

#### **7.3. Código de `base.html`**
Este archivo será nuestra plantilla principal, con Bootstrap para los estilos.

*   **Código:**
    ```html
    <!-- app_cursos/templates/base.html -->
    
    <!DOCTYPE html>
    <html lang="es">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>{% block title %}Gestión de Cursos{% endblock %}</title>
        <!-- Bootstrap CSS -->
        <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-QWTKZyjpPEjISv5WaRU9OFeRpok6YctnYmDr5pNlyT2bRjXh0JMhjY6hW+ALEwIH" crossorigin="anonymous">
        <!-- Estilo para el footer -->
        <style>
            body {
                display: flex;
                flex-direction: column;
                min-height: 100vh;
            }
            .main-content {
                flex: 1;
            }
        </style>
    </head>
    <body class="bg-light">
    
        <!-- Barra de Navegación -->
        {% include 'navbar.html' %}
    
        <!-- Contenido principal -->
        <div class="main-content">
            <!-- Cabecera opcional -->
            {% include 'header.html' %}
    
            <div class="container py-4">
    
                <!-- Mensajes Flash de Django -->
                {% if messages %}
                    {% for message in messages %}
                    <div class="alert alert-{{ message.tags }} alert-dismissible fade show" role="alert">
                        {{ message }}
                        <button type="button" class="btn-close" data-bs-dismiss="alert" aria-label="Close"></button>
                    </div>
                    {% endfor %}
                {% endif %}
    
                <!-- Bloque de contenido que será reemplazado por otras plantillas -->
                {% block body %}
                {% endblock %}
            </div>
        </div>
    
        <!-- Pie de página -->
        {% include 'footer.html' %}
    
        <!-- Bootstrap JS -->
        <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js" integrity="sha384-YvpcrYf0tY3lHB60NNkmXc5s9fDVZLESaAA55NDzOxhy9GkcIdslK1eN7N6jIeHz" crossorigin="anonymous"></script>
    </body>
    </html>
    ```

#### **7.4. Código de `navbar.html`**

*   **Código:**
    ```html
    <!-- app_cursos/templates/navbar.html -->
    
    <nav class="navbar navbar-expand-lg navbar-dark bg-primary shadow-sm">
        <div class="container">
            <a class="navbar-brand" href="{% url 'home' %}">Administración de Cursos</a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav" aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item">
                        <a class="nav-link active" aria-current="page" href="{% url 'home' %}">Inicio</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="https://github.com/tu_usuario_github" target="_blank">GitHub</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="/admin/">Admin</a>
                    </li>
                </ul>
            </div>
        </div>
    </nav>
    ```

#### **7.5. Código de `header.html`**

*   **Código:**
    ```html
    <!-- app_cursos/templates/header.html -->
    
    <div class="container mt-4">
        <div class="p-5 mb-4 bg-white rounded-3 shadow-sm">
            <div class="container-fluid py-2">
                <h1 class="display-5 fw-bold">Sistema de Gestión de Cursos</h1>
                <p class="col-md-8 fs-4">Aplicación CRUD desarrollada con Python y Django para administrar cursos académicos.</p>
            </div>
        </div>
    </div>
    ```

#### **7.6. Código de `footer.html`**

*   **Código:**
    ```html
    <!-- app_cursos/templates/footer.html -->
    
    <footer class="bg-dark text-white text-center text-lg-start mt-auto">
        <div class="container p-4">
            <div class="text-center">
                © <span id="year"></span> Derechos de Autor:
                <a class="text-white" href="#">MiProyecto.com</a>
            </div>
        </div>
    </footer>
    
    <script>
        // Script para obtener el año actual automáticamente
        document.getElementById("year").textContent = new Date().getFullYear();
    </script>
    ```

#### **7.7. Crear la subcarpeta `app_cursos/templates/app_cursos`**
Esta estructura ayuda a Django a diferenciar plantillas de distintas apps.

*   **Procedimiento:**
    1.  Dentro de `app_cursos/templates`, crea una nueva carpeta llamada `app_cursos`.
    2.  Dentro de esta nueva carpeta, crea los archivos:
        *   `gestionCursos.html`
        *   `editarCurso.html`

#### **7.8. Código de `gestionCursos.html`**
Esta es la página principal con el formulario y la tabla.

*   **Código:**
    ```html
    <!-- app_cursos/templates/app_cursos/gestionCursos.html -->
    
    {% extends "base.html" %}
    
    {% block title %}Gestión de Cursos{% endblock %}
    
    {% block body %}
    <div class="row">
        <!-- Columna Izquierda: Formulario de Gestión de Cursos -->
        <div class="col-md-4">
            <div class="card shadow-sm">
                <div class="card-body">
                    <h5 class="card-title text-center text-primary">Gestión de Cursos</h5>
                    <hr>
                    <form action="{% url 'registrarCurso' %}" method="POST">
                        {% csrf_token %} <!-- Token de seguridad de Django -->
                        
                        <!-- Campo Código -->
                        <div class="mb-3">
                            <label for="txtCodigo" class="form-label">Código:</label>
                            <input type="text" id="txtCodigo" name="txtCodigo" class="form-control" maxlength="6" required>
                        </div>
    
                        <!-- Campo Nombre -->
                        <div class="mb-3">
                            <label for="txtNombre" class="form-label">Nombre del Curso:</label>
                            <input type="text" id="txtNombre" name="txtNombre" class="form-control" maxlength="50" required>
                        </div>
    
                        <!-- Campo Créditos -->
                        <div class="mb-3">
                            <label for="numCreditos" class="form-label">Créditos:</label>
                            <input type="number" id="numCreditos" name="numCreditos" class="form-control" min="1" max="10" required>
                        </div>
                        
                        <!-- Botón de Guardar -->
                        <div class="d-grid">
                            <button type="submit" class="btn btn-primary">Guardar Curso</button>
                        </div>
                    </form>
                </div>
            </div>
        </div>
    
        <!-- Columna Derecha: Listado de Cursos -->
        <div class="col-md-8">
            <h5 class="text-center mb-3 text-primary">Listado de Cursos</h5>
            <div class="table-responsive">
                <table class="table table-striped table-hover table-bordered shadow-sm">
                    <thead class="table-primary">
                        <tr>
                            <th scope="col">#</th>
                            <th scope="col">Código</th>
                            <th scope="col">Nombre del Curso</th>
                            <th scope="col">Créditos</th>
                            <th scope="col" colspan="2">Opciones</th>
                        </tr>
                    </thead>
                    <tbody>
                        {% for c in cursos %}
                        <tr>
                            <td>{{ forloop.counter }}</td> <!-- Contador de bucle -->
                            <td>{{ c.codigo }}</td>
                            <td>{{ c.nombre }}</td>
                            <td>{{ c.creditos }}</td>
                            <td>
                                <a href="{% url 'editarCurso' c.codigo %}" class="btn btn-sm btn-info">Editar</a>
                            </td>
                            <td>
                                <a href="{% url 'eliminarCurso' c.codigo %}" class="btn btn-sm btn-danger btn-eliminar">Eliminar</a>
                            </td>
                        </tr>
                        {% endfor %}
                    </tbody>
                </table>
            </div>
        </div>
    </div>
    {% endblock %}
    ```

#### **7.9. Código de `editarCurso.html`**
Este es el formulario para editar un curso existente.

*   **Código:**
    ```html
    <!-- app_cursos/templates/app_cursos/editarCurso.html -->
    
    {% extends "base.html" %}
    
    {% block title %}Editar Curso{% endblock %}
    
    {% block body %}
    <div class="row justify-content-center">
        <div class="col-md-6">
            <div class="card shadow-sm">
                <div class="card-body">
                    <h5 class="card-title text-center text-primary">Edición de Curso</h5>
                    <hr>
                    <form action="{% url 'edicionCurso' %}" method="POST">
                        {% csrf_token %}
                        
                        <!-- Campo Código (solo lectura) -->
                        <div class="mb-3">
                            <label for="txtCodigo" class="form-label">Código:</label>
                            <input type="text" id="txtCodigo" name="txtCodigo" class="form-control" value="{{ curso.codigo }}" readonly>
                        </div>
    
                        <!-- Campo Nombre -->
                        <div class="mb-3">
                            <label for="txtNombre" class="form-label">Nombre del Curso:</label>
                            <input type="text" id="txtNombre" name="txtNombre" class="form-control" value="{{ curso.nombre }}" maxlength="50" required>
                        </div>
    
                        <!-- Campo Créditos -->
                        <div class="mb-3">
                            <label for="numCreditos" class="form-label">Créditos:</label>
                            <input type="number" id="numCreditos" name="numCreditos" class="form-control" value="{{ curso.creditos }}" min="1" max="10" required>
                        </div>
                        
                        <!-- Botón de Guardar Cambios -->
                        <div class="d-grid">
                            <button type="submit" class="btn btn-success">Guardar Cambios</button>
                        </div>
                    </form>
                </div>
            </div>
        </div>
    </div>
    {% endblock %}
    ```

---

### **Paso 8: Ejecución Final y Prueba del Proyecto**

¡Hemos terminado de configurar todo! Es hora de ver el resultado.

1.  **Crear un Superusuario (Opcional pero recomendado):**
    Para acceder al panel de administrador de Django (`/admin/`), necesitas un usuario administrador.
    ```cmd
    python manage.py createsuperuser
    ```
    Sigue las instrucciones para crear tu nombre de usuario, email y contraseña.

2.  **Ejecutar el Servidor:**
    Finalmente, ejecuta el servidor para ver tu aplicación en acción.
    ```cmd
    python manage.py runserver
    ```

3.  **Probar la Aplicación:**
    *   Abre tu navegador y ve a `http://127.0.0.1:8000/`.
    *   Deberías ver la página principal con el formulario a la izquierda y la tabla (inicialmente vacía) a la derecha.
    *   **Prueba el CRUD:**
        *   **Crear:** Llena el formulario y guarda un nuevo curso. Deberías ver un mensaje de éxito y el curso aparecer en la tabla.
        *   **Leer:** La tabla muestra todos los cursos existentes.
        *   **Actualizar:** Haz clic en el botón "Editar" de un curso. Serás llevado a la página de edición. Modifica los datos y guarda. Deberías volver a la página principal con los datos actualizados.
        *   **Eliminar:** Haz clic en "Eliminar". El curso desaparecerá de la tabla.

¡Felicidades! Has construido una aplicación CRUD completamente funcional y atractiva con Django.
