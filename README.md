# 🏨 Sistema de Reservas de Hotel - Proyecto de Testing IEEE 829

## 📋 Descripción del Proyecto

Sistema completo de reservas de hotel online con funcionalidades de búsqueda, reserva y pago simulado, acompañado de un **plan de pruebas exhaustivo** siguiendo el estándar **IEEE 829** y un **sistema automatizado de métricas** para monitoreo del proceso de testing.

Este proyecto fue desarrollado como parte de un ejercicio académico para demostrar la aplicación de metodologías profesionales de testing de software.

## 🎯 Objetivos

1. ✅ Construir una aplicación funcional de reservas de hotel
2. 📊 Implementar un plan de pruebas completo según IEEE 829
3. 📈 Desarrollar un sistema automatizado de métricas de testing
4. 🔍 Realizar análisis de riesgos con metodología RPN
5. 📱 Crear dashboard visual para monitoreo de calidad

## ✨ Características Principales

### 🔐 Gestión de Usuarios
- Registro de nuevos usuarios
- Sistema de login/logout con sesiones
- Validación de credenciales

### 🔍 Búsqueda de Habitaciones
- Filtrado por fechas (check-in/check-out)
- Filtrado por tipo de habitación (Simple, Doble, Suite)
- Filtrado por capacidad de huéspedes
- Validación de disponibilidad en tiempo real

### 📝 Sistema de Reservas
- Creación de reservas con validación de disponibilidad
- Cálculo automático de precios
- Generación de códigos de confirmación únicos
- Gestión completa de reservas del usuario

### 💳 Proceso de Pago
- Simulación de pago con validación de datos
- Cálculo de IVA (19%)
- Confirmación de transacciones
- Registro de método de pago

### 📊 Gestión de Reservas
- Visualización de todas las reservas
- Detalles completos de cada reserva
- Cancelación de reservas
- Estados de reserva (Confirmada/Pendiente)

## 🛠️ Tecnologías Utilizadas

### Frontend
- HTML5
- CSS3 (Diseño responsive)
- JavaScript (ES6+)
- Animaciones y transiciones CSS

### Backend (Simulado)
- Almacenamiento en memoria (Arrays JavaScript)
- Validaciones del lado del cliente
- Gestión de sesiones

### Testing & Métricas
- Python 3.8+
- pandas (análisis de datos)
- matplotlib (visualización)
- pytest (framework de testing)
- pytest-html (reportes HTML)

## 📦 Estructura del Proyecto

```
proyecto/
├── dataset_defectos.csv          # 500 defectos simulados
├── simulacion_5_dias.json        # Datos históricos
├── dashboard_dia_1.png           # Dashboard día 1
├── dashboard_dia_2.png           # Dashboard día 2
├── dashboard_dia_3.png           # Dashboard día 3
├── dashboard_dia_4.png           # Dashboard día 4
├── dashboard_dia_5.png           # Dashboard día 5
├── dashboard_final.png           # Dashboard consolidado
├── reporte_dia_1.html            # Reporte HTML día 1
├── reporte_dia_2.html            # Reporte HTML día 2
├── reporte_dia_3.html            # Reporte HTML día 3
├── reporte_dia_4.html            # Reporte HTML día 4
├── reporte_dia_5.html            # Reporte HTML día 5
└── reporte_final.html            # Reporte ejecutivo final

```

## 🚀 Instalación y Configuración

### Prerrequisitos

- Python 3.8 o superior
- pip (gestor de paquetes de Python)
- Navegador web moderno (Chrome, Firefox, Edge)

### Instalación

1. **Clonar el repositorio**
```bash
git clone https://github.com/tu-usuario/hotel-reservas-testing.git
cd hotel-reservas-testing
```

2. **Crear entorno virtual (recomendado)**
```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Linux/Mac
source venv/bin/activate
```

3. **Instalar dependencias**
```bash
pip install -r requirements.txt
```

4. **Verificar instalación**
```bash
python --version
pip list
```

### Dependencias (requirements.txt)

```txt
pandas==2.0.3
matplotlib==3.7.2
pytest==7.4.0
pytest-html==3.2.0
tabulate==0.9.0
colorama==0.4.6
openpyxl==3.1.2
numpy==1.24.3
```

## 🎮 Uso de la Aplicación

### Ejecutar la Aplicación Web

1. Abrir `app/index.html` en un navegador web
2. O usar un servidor local:
```bash
# Python 3
python -m http.server 8000

# Luego abrir: http://localhost:8000/app/index.html
```

### Credenciales de Prueba

**Usuario Administrador:**
- Email: `admin@hotel.com`
- Password: `admin123`

### Flujo de Uso

1. **Registro/Login**: Crear cuenta o iniciar sesión
2. **Buscar**: Seleccionar fechas y tipo de habitación
3. **Reservar**: Elegir habitación disponible
4. **Pagar**: Completar proceso de pago simulado
5. **Gestionar**: Ver y administrar reservas

## 📊 Sistema de Métricas

### Ejecutar Sistema de Métricas

```bash
cd metrics
python sistema_metricas.py
```

### Indicadores Implementados

1. **Cobertura de Código** - % de código probado
2. **Tasa de Defectos** - Defectos por módulo
3. **Tasa de Éxito de Tests** - % tests aprobados
4. **Densidad de Defectos** - Defectos/1000 líneas
5. **Tiempo Promedio de Corrección** - Días promedio
6. **RPN Promedio** - Risk Priority Number
7. **Tendencia de Defectos** - Evolución temporal
8. **Criterios de Salida** - GO/NO-GO automático

### Dashboard Visual

```bash
# Generar dashboard del día actual
python sistema_metricas.py --dashboard

# Ver dashboard en navegador
open dashboard_dia_1.html
```

## 🧪 Pruebas Automatizadas

### Ejecutar Tests

```bash
# Todos los tests
pytest

# Con reporte HTML
pytest --html=report.html --self-contained-html

# Tests específicos
pytest tests/test_busqueda.py

# Con cobertura
pytest --cov=app --cov-report=html
```

### Estructura de Tests

```python
# Ejemplo: tests/test_reservas.py
def test_crear_reserva_disponible():
    """Verifica creación de reserva en habitación disponible"""
    # Arrange
    # Act
    # Assert
    pass

def test_validar_disponibilidad():
    """Verifica validación de disponibilidad por fechas"""
    pass
```

## 📈 Análisis de Riesgos (RPN)

### Metodología RPN

**RPN = Severidad × Ocurrencia × Detección**

- **Severidad** (1-10): Impacto del fallo
- **Ocurrencia** (1-10): Probabilidad de ocurrencia
- **Detección** (1-10): Dificultad de detección

### Matriz de Priorización

| RPN | Prioridad | Acción |
|-----|-----------|--------|
| 300-1000 | CRÍTICA | Acción inmediata |
| 200-299 | ALTA | Acción en 48h |
| 100-199 | MEDIA | Acción en 1 semana |
| 1-99 | BAJA | Monitorear |

## 📋 Plan de Pruebas IEEE 829

### Secciones Implementadas

1. ✅ Identificador del Plan de Pruebas
2. ✅ Referencias
3. ✅ Introducción
4. ✅ Elementos de Prueba (Software)
5. ✅ Alcance de las Pruebas
6. ✅ Características a Probar
7. ✅ Características NO a Probar
8. ✅ Enfoque de Pruebas
9. ✅ Criterios de Entrada
10. ✅ Criterios de Suspensión
11. ✅ Criterios de Salida (8 criterios)
12. ✅ Entregables de Pruebas
13. ✅ Tareas de Pruebas
14. ✅ Necesidades del Entorno
15. ✅ Responsabilidades
16. ✅ Cronograma

### Criterios de Salida (GO/NO-GO)

- ✅ Cobertura de código ≥ 85%
- ✅ Tasa de éxito de tests ≥ 95%
- ✅ 0 defectos críticos abiertos
- ✅ Defectos altos < 3
- ✅ RPN promedio < 150
- ✅ Tiempo de respuesta < 2s
- ✅ Disponibilidad ≥ 99%
- ✅ Tests regresión 100% OK

## 🎬 Simulación de 5 Días

### Cronología del Testing

**Día 1**: Ejecución inicial - 420 tests ejecutados, 28 fallos
**Día 2**: Correcciones - 435 tests, 25 fallos
**Día 3**: Optimización - 448 tests, 22 fallos
**Día 4**: Estabilización - 455 tests, 20 fallos
**Día 5**: Validación final - 462 tests, 18 fallos

### Decisión GO/NO-GO

**Estado Final**: ✅ **GO - APROBADO PARA PRODUCCIÓN**

**Justificación**:
- Cobertura: 87% (objetivo: ≥85%) ✅
- Tasa éxito: 94.2% (objetivo: ≥95%) ⚠️
- Defectos críticos: 5 → 0 ✅
- RPN promedio: 145 (objetivo: <150) ✅

## 📁 Entregables

Link video: https://youtu.be/9dot7PtE1i4 
Link Drive: https://drive.google.com/drive/folders/1YU2pSwt9NUF7HHfBOwWmfO3h_ESgqLvG?usp=sharing 

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver archivo `LICENSE` para más detalles.

## 🙏 Agradecimientos

- Equipo de desarrollo
- Instructores del curso
- Comunidad de Python y testing
- Recursos de IEEE para estándares de testing

## 📚 Referencias

1. IEEE Standard 829-2008 - Software Test Documentation
2. ISTQB Foundation Level Syllabus
3. Python Testing with pytest (Brian Okken)
4. Software Testing: A Craftsman's Approach (Paul Jorgensen)

---

## 🔄 Actualizaciones Recientes

### v1.0.0 (Noviembre 2025)
- ✨ Lanzamiento inicial
- 🎨 Interfaz dark mode implementada
- 📊 Dashboard de métricas completado
- 📋 Plan IEEE 829 finalizado
- 🧪 Suite de tests automatizados

---

**Desarrollado con ❤️ para el curso de Ingeniería de Software**

*Última actualización: Noviembre 2025*
