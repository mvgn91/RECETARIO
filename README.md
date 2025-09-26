# 🍳 Recetario Dinámico

Una aplicación web moderna para calcular ingredientes de recetas automáticamente según las porciones deseadas.

## 🌟 Características

- **Cálculo automático**: Los ingredientes se recalculan dinámicamente según las porciones
- **Múltiples recetas**: Dropdown para cambiar entre diferentes recetas
- **Interfaz moderna**: Diseño responsivo con Tailwind CSS
- **Escalable**: Estructura preparada para hasta 30+ recetas
- **Fácil de usar**: Interfaz intuitiva y amigable

## 📋 Recetas incluidas

1. **🌶️ Salsa Roja** - Receta tradicional mexicana (base: 2700 ml)
2. **🍫 Brownies** - Brownies de chocolate (base: 16 piezas)
3. **🍪 Galletas de Chocolate** - Galletas caseras (base: 24 galletas)
4. **🍝 Pasta Alfredo** - Pasta cremosa (base: 4 porciones)
5. **🥞 Panqueques** - Panqueques esponjosos (base: 8 panqueques)

## 🚀 Despliegue en Vercel

### Opción 1: Despliegue automático
1. Haz fork de este repositorio
2. Ve a [Vercel](https://vercel.com)
3. Conecta tu cuenta de GitHub
4. Importa el proyecto
5. Despliega automáticamente

### Opción 2: Vercel CLI
```bash
# Instalar Vercel CLI
npm i -g vercel

# Desde el directorio del proyecto
vercel

# Seguir las instrucciones en pantalla
```

## 📁 Estructura del proyecto

```
RECETARIO/
├── index.html          # Aplicación principal
├── recetas.json        # Base de datos de recetas
├── vercel.json         # Configuración de Vercel
├── README.md           # Este archivo
└── RECETAS.txt         # Recetas originales de referencia
```

## 🛠️ Cómo usar

1. Abre la aplicación en tu navegador
2. Selecciona una receta del dropdown
3. Ajusta la cantidad deseada en el input numérico
4. Los ingredientes se recalcularán automáticamente
5. Consulta el procedimiento paso a paso

## ➕ Agregar nuevas recetas

Para agregar una nueva receta, edita el archivo `recetas.json`:

```json
{
  "mi-nueva-receta": {
    "nombre": "🥘 Mi Nueva Receta",
    "base": 4,
    "unidad": "porciones",
    "labelPorciones": "¿Para cuántas personas?",
    "ingredientes": [
      { "nombre": "ingrediente 1", "cantidad": 100, "unidad": "g" },
      { "nombre": "ingrediente 2", "cantidad": 200, "unidad": "ml" }
    ],
    "procedimiento": [
      "Paso 1 del procedimiento",
      "Paso 2 del procedimiento"
    ]
  }
}
```

Luego actualiza el dropdown en `index.html`:

```html
<option value="mi-nueva-receta">🥘 Mi Nueva Receta</option>
```

## 🎨 Personalización

### Cambiar colores
Modifica las clases de Tailwind en `index.html` para personalizar los colores:
- `bg-blue-500` → Color principal
- `bg-gray-50` → Color de fondo de ingredientes
- `text-blue-600` → Color de texto de cantidades

### Agregar campos adicionales
Puedes extender el JSON de recetas con campos como:
- `tiempoCoccion`
- `dificultad`
- `calorias`
- `imagen`

## 🔧 Desarrollo local

1. Clona el repositorio
2. Abre `index.html` directamente en el navegador
3. O usa un servidor local:
   ```bash
   # Python
   python -m http.server 3000
   
   # Node.js
   npx http-server
   ```

## 📱 Compatibilidad

- ✅ Navegadores modernos (Chrome, Firefox, Safari, Edge)
- ✅ Dispositivos móviles (responsive)
- ✅ Sin dependencias externas (solo Tailwind CDN)

## 🤝 Contribuir

1. Fork el proyecto
2. Crea una rama para tu feature
3. Haz commit de tus cambios
4. Push a la rama
5. Abre un Pull Request

## 📝 Notas técnicas

- **Sin frameworks**: Vanilla JavaScript para máximo rendimiento
- **Responsive**: Funciona en todos los tamaños de pantalla
- **Accesible**: Labels apropiados y navegación por teclado
- **Optimizado**: Carga rápida y sin dependencias pesadas

## 🐛 Solución de problemas

### La aplicación no carga
- Verifica que todos los archivos estén en el mismo directorio
- Asegúrate de que `recetas.json` tenga formato JSON válido

### Los cálculos no funcionan
- Revisa que los valores en `recetas.json` sean números
- Verifica que el campo `base` esté definido correctamente

### Error en Vercel
- Revisa que `vercel.json` esté configurado correctamente
- Asegúrate de que todos los archivos estén committed en Git

## 📄 Licencia

Este proyecto es de código abierto. Úsalo libremente para tus propios proyectos.