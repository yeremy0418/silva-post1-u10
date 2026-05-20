# Productos Service — Análisis SonarQube

## Estado inicial del análisis

| Categoría | Cantidad | Rating |
|-----------|----------|--------|
| Bugs | 3 | C |
| Vulnerabilidades | 0 | A |
| Code Smells | 8 | A |
| Cobertura | 2.4% | -- |

## Hallazgos principales identificados

### Bug 1: Comparación de tipos boxed con `==`
- **Archivo:** `Producto.java`, línea 37
- **Regla:** S4973 — Strings and Boxed types should be compared using "equals()"
- **Descripción:** Se compara `precio` (Double) con `otro.precio` usando el operador `==` en lugar de `equals()`. La comparación con `==` en tipos wrapper compara referencias, no valores.
- **Severidad:** Major

### Bug 2: Estructura condicional con ramas idénticas
- **Archivo:** `Producto.java`, línea 42
- **Regla:** S3923 — Remove this conditional structure or edit its code blocks so that they're not all the same
- **Descripción:** El método `procesar()` contiene un `if-else` donde ambas ramas ejecutan la misma acción (`return`). La estructura condicional es redundante.
- **Severidad:** Major

### Bug 3: Acceso a Optional sin verificar presencia
- **Archivo:** `ProductoService.java`, línea 47
- **Regla:** S3655 — Call "Optional#isPresent()" before accessing the value
- **Descripción:** El método `buscarConGet()` invoca `get()` sobre el `Optional` retornado por `findById()` sin verificar si el valor está presente mediante `isPresent()`. Puede lanzar `NoSuchElementException`.
- **Severidad:** Major

### Code Smell 1: Inyección de campo con `@Autowired`
- **Archivo:** `ProductoService.java`, línea 14
- **Regla:** S6813 — Remove this field injection and use constructor injection instead
- **Descripción:** Se usa `@Autowired` sobre un campo privado. Se recomienda inyección por constructor para mejor testabilidad e inmutabilidad.
- **Severidad:** Major

### Code Smell 2: Parámetros de método no utilizados
- **Archivo:** `ProductoService.java`, línea 17
- **Regla:** S1172 — Remove these unused method parameters
- **Descripción:** Los parámetros `cat`, `activo` y `proveedor` del método `procesarProducto()` nunca se usan dentro del cuerpo.
- **Severidad:** Major

### Code Smell 3: Variable local no utilizada
- **Archivo:** `ProductoService.java`, línea 60
- **Regla:** S1854 / S1481 — Remove this useless assignment / Remove this unused local variable
- **Descripción:** La variable `x` se asigna pero nunca se utiliza, y su asignación es innecesaria.
- **Severidad:** Major / Minor

### Code Smell 4: Variable temporal retornada inmediatamente
- **Archivo:** `ProductoService.java`, línea 55
- **Regla:** S1488 — Immediately return this expression instead of assigning it to the temporary variable
- **Descripción:** La variable `total` se declara, se asigna y se retorna inmediatamente sin uso intermedio. Puede retornarse la expresión directamente.
- **Severidad:** Minor

## Cómo ejecutar el análisis

### Prerrequisitos
- JDK 21+, Maven 3.9+, Docker Desktop
- SonarQube corriendo en `http://localhost:9000`

### Pasos

```bash
# 1. Levantar SonarQube
docker run -d --name sonarqube -p 9000:9000 -e SONAR_ES_BOOTSTRAP_CHECKS_DISABLE=true sonarqube:community

# 2. Compilar, ejecutar tests y generar reporte JaCoCo
mvn clean verify

# 3. Ejecutar análisis SonarQube (reemplazar TOKEN)
mvn sonar:sonar -Dsonar.token=TOKEN

# 4. Ver resultados en
# http://localhost:9000/dashboard?id=com.universidad%3Aproductos-service
```

## Capturas del dashboard

### Dashboard general
![Dashboard SonarQube](docs/dashboard-general.png)

### Bugs detectados
![Detalle Bugs](docs/bug.png)

### Code Smells
![Detalle Code Smells](docs/code-smell.png)
