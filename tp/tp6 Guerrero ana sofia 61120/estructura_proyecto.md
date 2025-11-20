# Explicación de la estructura del proyecto

## Backend

- **api-tests.http**: Archivo para pruebas de la API usando peticiones HTTP (útil para testear endpoints manualmente).
- **database.py**: Maneja la conexión y operaciones con la base de datos.
- **main.py**: Punto de entrada principal de la aplicación backend (probablemente inicia el servidor FastAPI).
- **productos.json**: Archivo de datos, probablemente contiene información de productos en formato JSON.
- **pyproject.toml**: Archivo de configuración para dependencias y herramientas de Python (usado por Poetry, por ejemplo).
- **pytest.ini**: Configuración para el framework de testing pytest.
- **requirements.txt**: Lista de dependencias de Python necesarias para el proyecto.
- **__pycache__/**: Carpeta generada automáticamente por Python para almacenar archivos compilados.
- **auth/**: Módulos relacionados con autenticación.
  - **__init__.py**: Permite que la carpeta sea reconocida como un paquete Python.
  - **schemas.py**: Define los esquemas (modelos de datos) usados en autenticación.
  - **security.py**: Funciones y utilidades para la seguridad (hashing, validación de tokens, etc.).
  - **__pycache__/**: Archivos compilados de Python.
- **imagenes/**: Probablemente almacena imágenes usadas por la aplicación (no se ven archivos listados).
- **models/**: Modelos de datos de la aplicación.
  - **__init__.py**: Inicializa el paquete de modelos.
  - **models.py**: Define los modelos principales de la base de datos.
  - **productos.py**: Modelo específico para productos.
  - **__pycache__/**: Archivos compilados.

## Frontend

- **eslint.config.mjs**: Configuración de ESLint para análisis de calidad de código.
- **next-env.d.ts**: Tipos de Next.js para TypeScript.
- **next.config.ts**: Configuración personalizada de Next.js.
- **package.json**: Lista de dependencias y scripts del proyecto frontend.
- **postcss.config.mjs**: Configuración de PostCSS (procesador de CSS).
- **tailwind.config.js**: Configuración de Tailwind CSS.
- **tsconfig.json**: Configuración de TypeScript.
- **app/**: Carpeta principal de la aplicación Next.js.
  - **CartContext.tsx**: Contexto global para el carrito de compras.
  - **globals.css**: Estilos globales de la aplicación.
  - **layout.tsx**: Layout general de la app (estructura base de las páginas).
  - **page.tsx**: Página principal (home).
  - **types.ts**: Definiciones de tipos TypeScript usados en la app.
  - **checkout/page.tsx**: Página de checkout (finalización de compra).
  - **components/**: Componentes reutilizables.
    - **Carrito.tsx**: Componente del carrito de compras.
    - **Navbar.tsx**: Barra de navegación.
    - **ProductoCard.tsx**: Tarjeta para mostrar productos.
  - **compras/page.tsx**: Página de compras.
  - **compras/[id]/page.tsx**: Página de detalle de compra por ID.
  - **context/**: Contextos globales de la app.
    - **AuthContext.tsx**: Contexto de autenticación.
    - **CartContext.tsx**: Contexto de carrito (parece duplicado, revisar).
  - **login/page.tsx**: Página de login.
  - **register/AuthContext.tsx**: Contexto de autenticación para registro (posible duplicado).
  - **register/page.tsx**: Página de registro de usuario.
  - **services/**: Servicios para consumir APIs.
    - **api.ts**: Configuración general para llamadas a la API.
    - **productos.ts**: Funciones para interactuar con la API de productos.
- **public/**: Archivos estáticos públicos (imágenes, favicon, etc.).
