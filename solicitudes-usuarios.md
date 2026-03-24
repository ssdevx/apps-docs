# Análisis de Código — AppSolicitudesUsuarios (SAPUI5)
> Fecha: Marzo 2026 | Compatibilidad objetivo: Firefox 47 (sin `async/await`, uso de Promises)

---

## 1. Estructura General del Proyecto

```
webapp/
├── controller/
│   ├── App.controller.js
│   ├── BaseController.js
│   ├── Dashboard.controller.js
│   ├── admin/
│   │   └── Credenciales.controller.js
│   ├── insumos/
│   │   ├── Insumos.controller.js
│   │   ├── InsumosCart.controller.js
│   │   └── InsumosHome.controller.js      ⬅ 905 líneas
│   ├── minucias/
│   │   ├── Minucias.controller.js
│   │   ├── MinuciasCart.controller.js
│   │   └── MinuciasHome.controller.js     ⬅ 825 líneas
│   ├── shared/
│   │   └── Mantenimiento.controller.js
│   └── uniformes/
│       ├── Uniformes.controller.js        ⬅ 1425 líneas
│       ├── UniformesCart.controller.js
│       └── UniformesHome.controller.js
├── model/
│   ├── RedUnica.js
│   ├── cart.js
│   ├── formatter.js
│   ├── models.js
│   ├── ajax/Ajax.js
│   ├── insumos/Insumos.js
│   ├── minucias/Minucias.js
│   └── uniformes/Uniformes.js
├── utils/
│   └── ManualHelper.js
└── view/
    ├── App.view.xml
    ├── Dashboard.view.xml
    ├── fragments/
    └── ...
```

---

## 2. Análisis del FlexibleColumnLayout (FCL)

### Implementación actual

El `FlexibleColumnLayout` está declarado en `App.view.xml` como contenedor raíz, con el modelo `appView` controlando la propiedad `/layout`:

```xml
<f:FlexibleColumnLayout
    id="layout"
    layout="{appView>/layout}"
    stateChange=".onStateChange">
```

El layout se gestiona desde `BaseController._setLayout()`:

```js
_setLayout: function (sColumns) {
    this.getModel("appView").setProperty(
        "/layout",
        sColumns + "Column" + (sColumns === "One" ? "" : "sMidExpanded")
    );
}
```

### ✅ Lo que está bien

- El uso del FCL con un modelo compartido (`appView`) para controlar el layout es correcto.
- El patrón de lazy-loading de fragments con `Fragment.load()` y caché en instancias privadas (`_pDialog...`) es adecuado para SAPUI5.
- Se limpia correctamente el `setTimeout` del carrusel al navegar entre pantallas.

### ⚠️ Observaciones sobre el FCL

| # | Observación | Impacto |
|---|-------------|---------|
| 1 | **FCL vacío en el XML:** El `<f:FlexibleColumnLayout>` no tiene columnas (`beginColumnPages`, `midColumnPages`, `endColumnPages`) declaradas explícitamente en el view. Las páginas se agregan por enrutamiento, lo que es válido, pero impide ver la estructura en tiempo de diseño. | Bajo |
| 2 | **Colisión de diseño:** `<App id="app">` envuelve al FCL dentro de un `<VBox>`, lo que agrega un contenedor de flexbox innecesario. El FCL ya es un contenedor flexible y el `<App>` puede actuar como shell de navegación alternativa, creando confusión arquitectónica. | Medio |
| 3 | **`onStateChange` en BaseController pero FCL en App.view.xml:** El manejador `onStateChange` está en `BaseController`, pero el FCL está en `App.view.xml` con controlador `App.controller.js`. El binding `.onStateChange` en el XML apunta al controlador de App, pero la función real está en BaseController (que App hereda). Funciona pero genera ambigüedad de responsabilidad. | Medio |
| 4 | **Solo se usan layouts "One", "Two" y "Three":** Se usa `OneColumn`, `TwoColumnsMidExpanded` y `ThreeColumnsMidExpanded`. Nunca se aprovechan los layouts de expansión de columnas como `TwoColumnsBeginExpanded` o `MidColumnFullScreen`. | Bajo |
| 5 | **Transiciones de layout inconsistentes:** En `Dashboard._onRouteMatched` se setea `"One"`, en módulos internos se setea `"Two"` y el carrito setea `"Three"`. No hay una gestión centralizada de estas transiciones, lo que puede generar estados inconsistentes si se navega de forma anómala. | Alto |

### 💡 Mejor práctica recomendada para FCL

Centralizar la gestión de layout en un servicio o helper dedicado:

```js
// model/util/LayoutManager.js (nuevo archivo sugerido)
var LAYOUTS = {
    ONE:   "OneColumn",
    TWO:   "TwoColumnsMidExpanded",
    THREE: "ThreeColumnsMidExpanded"
};

function setLayout(oAppViewModel, sKey) {
    var sLayout = LAYOUTS[sKey] || LAYOUTS.ONE;
    oAppViewModel.setProperty("/layout", sLayout);
}
```

---

## 3. Observaciones por Controlador

### 3.1 `App.controller.js`

```
Tamaño: 58 líneas
```

**Problema — Uso de `const` en `onBeforeRendering`:**
```js
const currentHash = this._router.getHashChanger().getHash();
const oInfoBash = this._router.getRouteInfoByHash(currentHash);
const nameRoute = oInfoBash.name;
```
> ⚠️ `const` no existe en ES5. Firefox 47 soporta `const` solo en contexto de módulo estricto. Aunque en la práctica puede funcionar, todo el código debería ser consistente usando `var` para ES5 real.

**Problema — Condicional largo y frágil en `onBeforeRendering`:**
```js
if(nameRoute !== "insumos" && nameRoute !== "minucias" && nameRoute !== "home" && ...)
```
> Se deberían definir las rutas excluidas como una constante de array y usar `.indexOf()`:
```js
var RUTAS_SIN_PERFILAMIENTO = ["insumos", "minucias", "home", "cart", "cart-insumos", "cart-minucias", "administrador-uniformes"];
if (RUTAS_SIN_PERFILAMIENTO.indexOf(nameRoute) === -1) { ... }
```

**Código comentado:**
```js
// onAfterRendering: function(){ window.addEventListener('beforeunload', ...
```
> Código muerto. Eliminar o implementar definitivamente.

---

### 3.2 `BaseController.js`

```
Tamaño: 275 líneas | 12+ métodos de carga de dialogs
```

**🔴 Problema crítico — Duplicación masiva de `getDialog*`:**

Existen **11 funciones prácticamente idénticas** para cargar fragments:

```js
getDialogSolicitudes: function() { ... Fragment.load({ name: "...SolicitudesConAutorizacion" }) ... },
getDialogAyuda: function() { ... Fragment.load({ name: "...Ayuda" }) ... },
getDialogCreditos: function() { ... Fragment.load({ name: "...Creditos" }) ... },
getDialogSolicitudesInsumos: function() { ... Fragment.load({ name: "...insumos.Solicitudes" }) ... },
getDialogSolInsLCO: function() { ... },
getDialogSolInsLCOExt: function() { ... },
getDialogSolEquiPusLco: function() { ... },
getDialogSolInsReceptora: function() { ... },
getDialogSolEquipamientoReceptora: function() { ... },  // ← BUG: usa _pDialogSolInsReceptora (misma clave que getDialogSolInsReceptora)
getDialogSolicitudesMinucias: function() { ... },
getDialogTallas: function() { ... },
getDialogRecepcion: function() { ... },
```

**🐛 Bug real encontrado:** `getDialogSolEquipamientoReceptora` usa `this._pDialogSolInsReceptora` (el mismo campo de caché que `getDialogSolInsReceptora`). Esto significa que si se llama `getDialogSolInsReceptora` primero, `getDialogSolEquipamientoReceptora` devolverá el fragment incorrecto.

**Solución propuesta — Método genérico `_loadFragment`:**

```js
// Agregar a BaseController
_loadFragment: function(sCacheKey, sFragmentName, fnSetup) {
    var oView = this.getView();
    var _this = this;
    if (!this[sCacheKey]) {
        this[sCacheKey] = Fragment.load({
            id: oView.getId(),
            name: sFragmentName,
            controller: this
        }).then(function(oDialog) {
            oView.addDependent(oDialog);
            if (typeof fnSetup === "function") {
                fnSetup.call(_this, oDialog);
            }
            return oDialog;
        });
    }
    return this[sCacheKey];
},

// Uso:
getDialogSolicitudes: function() {
    return this._loadFragment(
        "_pDialogSolicitudes",
        "redunica.AppSolicitudesUsuarios.view.fragments.SolicitudesConAutorizacion",
        function(oDialog) {
            this.setModel(new JSONModel(), "solicitudAuth");
        }
    );
},
```

> Esto reduce ~150 líneas a ~15 líneas más llamadas simples.

---

### 3.3 `Dashboard.controller.js`

```
Tamaño: 165 líneas | 8 funciones de navegación
```

**Problema — Repetición de `getOwnerComponent().getRouter()` en cada función nav:**

```js
onNavUniformes: function () {
    var oRouter = this.getOwnerComponent().getRouter();
    clearTimeout(this._iCarouselTimeout);
    oRouter.navTo("home", {}, true);
},
onNavInsumos: function () {
    var oRouter = this.getOwnerComponent().getRouter();  // ← repetido
    ...
```

**Solución:** Usar `this.getRouter()` (ya disponible en `BaseController`) o crear un helper:

```js
_navTo: function(sRoute) {
    clearTimeout(this._iCarouselTimeout);
    this.getRouter().navTo(sRoute, {}, true);
},

onNavUniformes: function() { this._navTo("home"); },
onNavInsumos:   function() { this._navTo("insumos"); },
onNavMinucias:  function() { this._navTo("minucias"); },
onNavAdmin:     function() { this._navTo("admin"); },
// etc.
```

> Eliminaría ~35 líneas y centralizaría el `clearTimeout`.

**URLs hardcodeadas en código:**
```js
const urlEnergia = "https://appenergia-d3701d124.dispatcher.us2.hana.ondemand.com/...";
const url = "https://prod-boff-ayc-cf-aws-eastva.launchpad.cfapps.us10.hana.ondemand.com/...";
```
> Las URLs externas deberían estar en `i18n.properties` o en un archivo de constantes, igual que `urlSistemaUniformes` que ya usa `oBundle.getText()` correctamente.

**Código comentado con URL de DEV:**
```js
//const url = "https://dev-boff-ayc-19f78kyc.launchpad.cfapps.us10.hana.ondemand.com/...";
```
> Eliminar URLs de entorno de desarrollo comentadas del código.

---

### 3.4 `InsumosHome.controller.js`

```
Tamaño: 905 líneas | ~5 patrones de búsqueda duplicados
```

**🔴 Problema crítico — Triplicación de la lógica de búsqueda:**

Las funciones `onSearchFolioSolicitudes`, `onSearchFolioSolicitudesLCO`, `onSearchFolioSolicitudesLCOExt`, y `onSearchFolioSolicitudesForaneas` son casi idénticas (diferencia: qué array filtran y en qué propiedad del modelo lo guardan):

```js
// Las 3+ funciones tienen exactamente esta estructura:
try {
    const query = oParameters.query.toLowerCase();
    const clearButtonPressed = oParameters.clearButtonPressed;
    if (clearButtonPressed) { this._solicitudes...(status, tipo); return; }
    if (!query) { MessageToast.show('Ingrese un folio...'); }
    else {
        const solicitudes = aSolicitudes.filter(function(el) {
            return el.folioSolicitud.toString().includes(query) || ...
        });
        if (solicitudes.length > 0) { oModel.setProperty(..., solicitudes); }
        else { MessageToast.show("No se encontraron..."); }
    }
} catch(error) { MessageToast.show(error); }
```

**Solución propuesta — Función genérica de búsqueda:**

```js
// Compatible con Firefox 47 (Promises, sin async/await)
_buscarEnSolicitudes: function(oEvent, oModel, sModelPath, fnClearCallback) {
    try {
        var oParameters = oEvent.getParameters();
        var query = oParameters.query ? oParameters.query.toLowerCase() : "";
        var clearButtonPressed = oParameters.clearButtonPressed;

        if (clearButtonPressed) { fnClearCallback(); return; }
        if (!query) { MessageToast.show("Ingrese un folio, SKU ó descripción"); return; }

        var aSolicitudes = oModel.getProperty(sModelPath) || [];
        var aResultado = aSolicitudes.filter(function(el) {
            return (
                el.folioSolicitud.toString().includes(query) ||
                el.material.descripcion.toLowerCase().includes(query) ||
                el.material.sku.toString().includes(query)
            );
        });

        if (aResultado.length > 0) {
            oModel.setProperty(sModelPath, aResultado);
        } else {
            MessageToast.show("No se encontraron solicitudes para: " + query);
        }
    } catch(error) {
        MessageToast.show(error);
    }
},

// Uso (40 líneas → 3 líneas por función):
onSearchFolioSolicitudesLCO: function(oEvent) {
    var status = this.byId("idIconTabBarLCO").getSelectedKey();
    this._buscarEnSolicitudes(oEvent, this.oModelInsumos, "/solicitudes/tracking",
        this._solicitudesInsumosPorEstatus.bind(this, status, undefined));
},
```

**Bug — Uso de `_this` en `getRespuesta()` sin declararlo:**
```js
getRespuesta: function () {
    window.top.JSSetUpdate = function (RespuestaPopUp) {
        Insumos.msgTelegram(_this.oBundle, ...);  // ← _this no definido en este scope
    };
}
```
> `_this` no se declara dentro de `getRespuesta`. Debería ser `var _this = this;` al inicio de la función. Causa un `ReferenceError` silencioso al invocar `JSSetUpdate`.

**`debugger` en producción:**
```js
// Uniformes.controller.js, línea ~424
debugger;
```
> Hay un `debugger;` activo en `Uniformes.controller.js` dentro de `onIconAddToCartPress`. Esto detiene la ejecución de Firefox cuando DevTools está abierto.

---

### 3.5 `MinuciasHome.controller.js`

```
Tamaño: 825 líneas
```

**🔴 Bug — `_getFolioSeleccionado` duplicado en el mismo archivo:**

La función `_getFolioSeleccionado` aparece **dos veces** en `MinuciasHome.controller.js` (líneas ~650 y ~719). Las dos versiones además son diferentes entre sí:

```js
// Versión 1 (~línea 650): context.getPath()  + data.herramienta.folioMaterial
// Versión 2 (~línea 719): context.sPath      + data.folioMaterial
```

> En JavaScript, la segunda declaración sobrescribe a la primera silenciosamente. Una de las dos versiones nunca se ejecuta. Se debe decidir cuál es la correcta y eliminar la otra.

**Bug — `_this` sin scope en `getRespuesta`:**
```js
getRespuesta: function () {
    window.top.JSSetUpdate = function (RespuestaPopUp) {
        Minucias.msgTelegram(_this.oBundle, ...);  // ← _this no definido
    };
}
```
> Mismo bug que en `InsumosHome`. El `_this` no está declarado en este scope.

**`console.log` de debug activo:**
```js
// MinuciasHome, línea ~682
console.log("ite", item);
console.log("oData", oData);
```

**Función de prueba expuesta públicamente:**
```js
onConfirmHuellaDialogTEst: function() { ... }
```
> Función cuyo nombre indica que es de testing ("TEst"). Si no es necesaria en producción, debería eliminarse.

---

### 3.6 `Uniformes.controller.js`

```
Tamaño: 1425 líneas — el archivo más grande del proyecto
```

**Problema de tamaño:** Con 1425 líneas, este controlador maneja demasiadas responsabilidades:
- Carrusel de imágenes
- Solicitudes presolicitadas
- Solicitudes con autorización
- Búsqueda de socios
- Cálculo de importes
- Solicitudes de ayuda
- Tallas

**Propuesta de modularización:**

| Archivo nuevo propuesto | Responsabilidad | Líneas estimadas |
|------------------------|-----------------|-----------------|
| `UniformesCarrusel.mixin.js` | Autoplay del carrusel | ~30 |
| `UniformesAuth.controller.js` | Flujo de solicitudes con autorización | ~300 |
| `UniformesPresolicitudes.controller.js` | Flujo de pre-solicitudes | ~150 |

**Modelos duplicados en `onInit`:**
```js
this.oModel = oComponent.getModel("herramientas");
this.oModelHtas = oComponent.getModel("herramientas");  // ← mismo modelo, dos variables
```
> `this.oModel` y `this.oModelHtas` apuntan al mismo modelo. Eliminar una.

**`console.log` en `onOpenSolicitudesConAuth`:**
```js
} catch (err) {
    console.log("Error", err)
}
```

---

## 4. Patrones Generales y Anti-patrones

### 4.1 Patrón `var _this = this` — uso irregular

Muchas funciones usan `var _this = this;` para preservar el contexto, pero de forma inconsistente. En algunas funciones que usan `_this` en callbacks, se usa correctamente; en otras, `_this` se declara pero nunca se usa (código muerto).

**Consistencia recomendada:** Usar `.bind(this)` en callbacks de Promise — ya está siendo usado parcialmente — y eliminar las declaraciones `var _this = this;` que no se usan.

```js
// En vez de:
var _this = this;
this.getDialogX().then(function(oDialog) {
    _this.algo();
})

// Preferir:
this.getDialogX().then(function(oDialog) {
    this.algo();
}.bind(this))
```

### 4.2 `new sap.ui.model.json.JSONModel()` — dependencia global

En `InsumosHome` y `MinuciasHome` se usa:
```js
const oModel = new sap.ui.model.json.JSONModel(data);
```
> Acceso directo al namespace global de SAP en lugar de usar el `JSONModel` ya importado a través de `sap.ui.define`. Debería usarse el parámetro de la función define.

### 4.3 `console.log` de debug en producción

| Archivo | Cantidad aproximada |
|---------|-------------------|
| `Insumos.controller.js` | 4+ |
| `MinuciasHome.controller.js` | 2+ |
| `Uniformes.controller.js` | 1+ |
| `BaseController.js` | 2 (comentados) |

> Todos los `console.log` de depuración deben eliminarse antes de ir a producción.

### 4.4 Inicialización `onInit` repetitiva

El bloque de inicialización es casi idéntico en todos los controladores:

```js
onInit: function () {
    const oComponent = this.getOwnerComponent();
    var userLogin = oComponent.getModel("user-sesion").getData();
    this.socio = userLogin.socio;
    this.oModelPerfil = oComponent.getModel("perfil");
    this.oBundle = this.getResourceBundle();
    this._router = oComponent.getRouter();
    ...
```

**Propuesta:** Agregar a `BaseController` un método `_initBase()` que centralice esta lógica:

```js
// BaseController.js
_initBase: function() {
    var oComponent = this.getOwnerComponent();
    this.socio = oComponent.getModel("user-sesion").getData().socio;
    this.oModelPerfil = oComponent.getModel("perfil");
    this.oBundle = this.getResourceBundle();
    this._router = oComponent.getRouter();
},

// En cada sub-controlador:
onInit: function() {
    this._initBase();
    // Solo lo específico del módulo
    this.oModelInsumos = this.getOwnerComponent().getModel("insumos");
    ...
}
```

### 4.5 Código comentado extenso

En `Uniformes.controller.js` hay bloques comentados de más de **40 líneas** consecutivas (líneas 752–788). Este código muerto debe eliminarse del repositorio y manejarse con control de versiones (git) si se necesita recuperar.

---

## 5. Resumen de Prioridades

### Alta Prioridad 🔴

| # | Problema | Archivo(s) | Acción |
|---|----------|-----------|--------|
| 1 | `_getFolioSeleccionado` duplicado con lógicas distintas | `MinuciasHome.controller.js` | Eliminar duplicado, decidir versión correcta |
| 2 | `_this` sin declarar en `getRespuesta` (ReferenceError) | `InsumosHome`, `MinuciasHome` | Añadir `var _this = this;` al inicio de la función |
| 3 | Mismo cache key en `getDialogSolEquipamientoReceptora` y `getDialogSolInsReceptora` | `BaseController.js` | Corregir `_pDialogSolInsReceptora` → `_pDialogSolEquipamientoReceptora` |
| 4 | `debugger;` activo en producción | `Uniformes.controller.js` ~L424 | Eliminar |

### Media Prioridad 🟡

| # | Problema | Acción |
|---|---------|--------|
| 5 | 11 funciones `getDialog*` casi idénticas en BaseController | Refactorizar con `_loadFragment()` genérico |
| 6 | 4+ funciones de búsqueda duplicadas en InsumosHome | Refactorizar con `_buscarEnSolicitudes()` genérico |
| 7 | 8 funciones `onNav*` duplicadas en Dashboard | Refactorizar con `_navTo(sRoute)` |
| 8 | URLs hardcodeadas en Dashboard | Mover a `i18n.properties` o constantes |
| 9 | `new sap.ui.model.json.JSONModel` acceso global | Usar import declarado en `sap.ui.define` |

### Baja Prioridad 🟢

| # | Problema | Acción |
|---|---------|--------|
| 10 | `console.log` de debug en prod | Eliminar todos |
| 11 | Bloques de código comentado largos | Limpiar, usar git para historial |
| 12 | `var _this = this;` declarado pero no usado | Limpiar declaraciones muertas |
| 13 | Onit repetitivo en todos los controladores | Centralizar con `_initBase()` en BaseController |
| 14 | `this.oModel` y `this.oModelHtas` mismo modelo | Eliminar alias redundante en Uniformes |
| 15 | Condicional largo de rutas en App.controller | Refactorizar con array + indexOf |

---

## 6. Propuesta de Modularización

### 6.1 Nueva estructura sugerida

```
model/
└── util/
    ├── LayoutManager.js    ← NUEVO: gestión centralizada de layouts FCL
    └── DialogLoader.js     ← NUEVO: carga genérica de fragments (opcional, alternativa a _loadFragment en Base)

controller/
├── BaseController.js      ← MODIFICAR: agregar _initBase(), _loadFragment(), _buscarEnSolicitudes()
├── Dashboard.controller.js ← MODIFICAR: refactor onNav*, URLs a constantes/i18n
├── insumos/
│   └── InsumosHome.controller.js ← MODIFICAR: unificar funciones de búsqueda
├── minucias/
│   └── MinuciasHome.controller.js ← MODIFICAR: corregir bugs, unificar búsqueda
└── uniformes/
    └── Uniformes.controller.js ← DIVIDIR: separar flujo auth de flujo presolicitudes
```

### 6.2 `LayoutManager.js` propuesto

```js
// webapp/model/util/LayoutManager.js
sap.ui.define([], function() {
    "use strict";

    var LAYOUTS = {
        "One":   "OneColumn",
        "Two":   "TwoColumnsMidExpanded",
        "Three": "ThreeColumnsMidExpanded"
    };

    return {
        setLayout: function(oAppViewModel, sKey) {
            var sLayout = LAYOUTS[sKey] || LAYOUTS["One"];
            oAppViewModel.setProperty("/layout", sLayout);
        },
        getLayout: function(sKey) {
            return LAYOUTS[sKey] || LAYOUTS["One"];
        }
    };
});
```

---

## 7. Nota sobre Compatibilidad Firefox 47

El proyecto usa correctamente `Promise` en lugar de `async/await`. Sin embargo, se detectaron usos mezclados de `const`/`let` (ES6) con `var` (ES5). Firefox 47 soporta parcialmente ES6 (incluye `const`, `let`, arrow functions `=>`), pero:

- **✅ Soportado en FF47:** `const`, `let`, arrow functions `=>`, `Promise`, template literals `` ` ``
- **❌ No soportado en FF47:** `async/await`, `Object.entries()`, `Object.values()` (verificar usos)

> Se detectó uso de `Object.values()` en `Insumos.controller.js`:
> ```js
> const cantidadCarrito = Object.values(carrito).filter(...)
> ```
> `Object.values()` **no existe en Firefox 47**. Alternativa compatible:
> ```js
> var cantidadCarrito = Object.keys(carrito).map(function(k){ return carrito[k]; }).filter(...);
> ```

---

## 8. Análisis de `manifest.json` — Configuración y Rutas

### 8.1 Configuración general

```json
"_version": "1.12.0"
"minUI5Version": "1.65.6"
"routerClass": "sap.f.routing.Router"
```

| Aspecto | Valor actual | Observación |
|---------|-------------|-------------|
| Versión manifest | `1.12.0` | Desactualizada. La versión actual para UI5 ≥1.65 es `1.21.0+` |
| minUI5Version | `1.65.6` | Coherente con el uso del `sap.f.routing.Router` (requiere ≥1.46) |
| applicationVersion | `1.0.0` | No se actualiza con los cambios. Considerar versionado semántico real |
| `flexEnabled` | `false` | Correcto si no se usa Key User Adaptation |

**Iconos vacíos:**
```json
"icons": { "icon": "", "favIcon": "", "phone": "", ... }
```
> Todos los campos de icono están vacíos. La app aparecerá sin icono en el Launchpad de SAP y en marcadores del navegador. Se recomienda agregar al menos `icon` y `favIcon`.

---

### 8.2 Análisis de rutas — Mapa visual

```
dashboard  ("")  → target: dashboard         [beginColumnPages, level:1]
   │
   ├── uniformes  ("uniformes")  → targets: [home, uniformes]
   │       ├── home              → beginColumnPages (UniformesHome), level:1
   │       ├── uniformes         → midColumnPages   (Uniformes),     level:0
   │       ├── assigned ("assigned") → targets: [home, uniformes]   ← ⚠️
   │       └── cart     ("cart")     → targets: [home, uniformes, cart]
   │                                             endColumnPages (UniformesCart)
   │
   ├── insumos  ("insumos") → targets: [home-insumos, insumos]
   │       ├── home-insumos      → beginColumnPages (InsumosHome),   level:1
   │       ├── insumos           → midColumnPages   (Insumos),       level:0
   │       ├── home-insumos ("home-insumos") → targets: [home-insumos, insumos] ← ⚠️ duplicado
   │       └── cart-insumos      → endColumnPages   (InsumosCart)
   │
   ├── minucias ("minucias") → targets: [home-minucias, minucias]
   │       ├── home-minucias     → beginColumnPages (MinuciasHome)
   │       ├── minucias          → midColumnPages   (Minucias)
   │       ├── home-minucias ("home-minucias") → targets: [home-minucias, minucias] ← ⚠️ duplicado
   │       └── cart-minucias     → endColumnPages   (MinuciasCart)
   │
   └── admin/módulos (todos → beginColumnPages, level:1)
           ├── admin             → admin/insumos/Admin
           ├── autoriza          → admin/equipamiento/AutorizarSolicitudes
           ├── adminsolicitudes  → admin/equipamiento/AdministrarSolicitudes
           ├── administrador     → admin/equipamiento/Administrador
           ├── administrador-uniformes → admin/uniformes/AdministradorUniformes
           ├── administrador-solicitudes → admin/solicitudes/Solicitudes
           ├── admin-uniformes   → admin/uniformes/AdminUniformes     ← ⚠️ ver nota
           ├── reporteria        → admin/reportes/ReporteSolicitudes
           ├── credenciales      → admin/credenciales/Credenciales
           └── mantenimiento     → shared/Mantenimiento
```

---

### 8.3 Observaciones del sistema de rutas

| # | Observación | Impacto |
|---|-------------|---------|
| 1 | **Rutas duplicadas con el mismo par de targets:** Las rutas `"insumos"` y `"home-insumos"` apuntan exactamente a los mismos targets `["home-insumos", "insumos"]`. Lo mismo ocurre con `"minucias"` y `"home-minucias"`. | Medio |
| 2 | **Ruta `assigned` carga los mismos targets que `uniformes`:** La ruta `"assigned"` carga `[home, uniformes]`, exactamente igual que la ruta `"uniformes"`. El comportamiento diferenciado se maneja solo en el controlador, no en el routing. | Bajo |
| 3 | **`admin-uniformes` vs `administrador-uniformes`:** Existen dos rutas/targets para administración de uniformes con nombres casi idénticos (`admin-uniformes` → `AdminUniformes` y `administrador-uniformes` → `AdministradorUniformes`). En `Dashboard.controller.js` se navega con `navTo("administrador-uniformes")` pero el botón está comentado. Posible ruta huérfana. | Medio |
| 4 | **Patrones de URL con ofuscación:** Las rutas de acceso restringido usan patrones Base64-like: `"cvbjs"` para credenciales y `"bWFud"` para mantenimiento. No es seguridad real (la URL completa tampoco lo es), pero genera confusión en el mantenimiento. | Bajo |
| 5 | **`clearControlAggregation: false`:** Con esta configuración, al navegar entre rutas que comparten el mismo target en la misma columna (p. ej., `home` en `beginColumnPages`), el view anterior no se destruye sino que se mantiene apilado. Esto puede causar memory leaks si se navega repetidamente. | Alto |
| 6 | **Todos los targets admin usan `beginColumnPages`:** Los módulos de administración solo usan la columna `begin`, nunca `mid`. Esto significa que el FCL siempre queda en modo `OneColumn` para los módulos admin, desaprovechando el layout de dos columnas. | Bajo |
| 7 | **`level` inconsistente en target `uniformes`:** El target `uniformes` (la vista de detalle/mid) tiene `"level": 0`, mientras que `home` (la lista/begin) tiene `"level": 1`. En SAPUI5, el nivel más alto representa la vista de detalle. Aquí está invertido respecto a la semántica estándar (`home` debería ser `level:0` y `uniformes` podría ser `level:1` o no definido). | Bajo |

### 8.4 Rutas huérfanas o sin uso detectado

| Ruta | Pattern | Referencia en código |
|------|---------|---------------------|
| `autoriza` | `"autoriza"` | No se encontró `navTo("autoriza")` en ningún controlador |
| `admin-uniformes` | `"admin-uniformes"` | Comentado en `Dashboard.controller.js`: `//oRouter.navTo("administrador-uniformes")` |
| `reporteria` | `"reporteria"` | No se encontró `navTo("reporteria")` visible en los controladores analizados |

> Las rutas huérfanas cargan el view igualmente al inicio (si `clearControlAggregation: false`), pudiendo incrementar el tiempo de carga inicial.

### 8.5 Modelo `i18n` — único modelo declarado en manifest

Solo se declara el modelo `i18n` en el manifest. Todos los demás modelos (`perfil`, `user-sesion`, `insumos`, `minucias`, `herramientas`, etc.) se crean programáticamente en `Component.js`. Esto es funcional pero:

> **Recomendación:** Declarar al menos los modelos de datos base en el manifest para aprovechar la carga automática de SAPUI5 y mejorar la visibilidad arquitectónica de la app.

---

## 9. Análisis de CSS — `css/style.css` y `css/credenciales.css`

### 9.1 Resumen de métricas

| Archivo | Líneas | Tamaño | Carga |
|---------|--------|--------|-------|
| `style.css` | 1,768 líneas | ~40 KB | Global (toda la app) |
| `credenciales.css` | 60 líneas | ~1.2 KB | Global (toda la app) |

> ⚠️ Ambos archivos se cargan globalmente en toda la app (declarados en `manifest.json > resources > css`). Un archivo de 40 KB de CSS específico de módulos se descarga aunque el usuario solo acceda al Dashboard.

---

### 9.2 Problemas críticos en CSS

#### 🔴 Clase `.btn` definida dos veces con propiedades contradictorias

La clase `.btn` aparece declarada **dos veces** en `style.css` con valores diferentes:

```css
/* Primera definición — Línea ~952 */
.btn {
    border-radius: 10px;
    border: transparent;
}
.btn:hover { opacity: .7; }
.btn .sapUiIcon { color: #092950; }
.btn span { margin-left: 5px; }
.btn:hover { cursor: pointer; border: transparent; }   /* ← :hover duplicado también */

/* Segunda definición — Línea ~1389 */
.btn {
    height: 30px;
    color: #fff;
    border-radius: 10px;
    border: transparent;
    margin: 2px
}
.btn:hover { cursor: pointer; border: transparent; }
.btn .sapUiIcon { color: #FFF; }  /* ← contradice la primera: #092950 vs #FFF */
.btn span { margin-left: 5px; }
```

> El color del ícono dentro de `.btn` se sobreescribe: la primera declaración usa `#092950` (azul oscuro) y la segunda usa `#FFF` (blanco). El resultado final depende del orden de aparición en el stylesheet, lo que puede producir comportamientos visuales inesperados dependiendo del contexto de uso.

#### 🔴 Clase de debug `.red` en producción

```css
/* Línea 1200 */
.red {
    border: 1px solid red;
}
```

> Clase de depuración para marcar elementos con borde rojo. Si algún elemento del XML tiene `class="red"` accidentalmente, se pintará en producción.

#### 🔴 Clase `.rfi` — debug sin uso aparente

```css
/* Línea 33 */
.rfi {
    display: flex;
    align-items: center;
    border: 1px solid red;  /* ← borde rojo */
}
```

> Posible clase de depuración visual. Eliminar si no está en uso.

#### 🔴 `.icon-lco` — borde de debug en producción

```css
/* Línea 1001 */
.icon-lco {
    border: 1px solid red !important;
}
```

> Parece ser CSS de depuración con `!important` para forzar un borde rojo. Eliminar.

---

### 9.3 Uso excesivo de `!important`

Se contabilizaron alrededor de **30+ usos de `!important`** en `style.css`. Muchos de ellos sobreescriben clases internas de SAPUI5 (`sapMLabel`, `sapMText`, `sapUiIcon`, etc.):

```css
.cartInsumos .sapMLabel { font-size: 12px !important; color: #707070 !important }
.serieImpresora .sapMLabel { font-size: 11px !important; color: #707070 !important }
.tblSKUConfigurados .rowId { font-size: 13px !important; }
.uploadMasiva .sapMUCNoDataPage .sapUiIcon { font-size: 3rem !important; }
.creditosPrenda { font-size: 11px !important; }
.homeInsumos { height: 4rem !important; background: #006538 !important; }
```

> El uso de `!important` para hackear estilos de SAPUI5 es un antipatrón que:
> 1. Dificulta el mantenimiento al romper la cascada CSS
> 2. Al actualizar la versión de SAPUI5, los selectores internos pueden cambiar y los `!important` dejan de funcionar
> 3. Fuerza a usar más `!important` para sobreescribir lo ya sobreescrito

**Alternativa correcta:** Usar selectores de mayor especificidad en lugar de `!important`:
```css
/* En vez de: */
.cartInsumos .sapMLabel { font-size: 12px !important; }

/* Usar: */
.cartInsumos.sapMScrollCont .sapMLabel,
.cartInsumos .sapMList .sapMLabel { font-size: 12px; }
```

---

### 9.4 Google Fonts via `@import` — problema de compatibilidad y rendimiento

```css
/* Línea 2 de style.css */
@import url('https://fonts.googleapis.com/css2?family=Cabin:ital,wght@0,400..700;1,400..700&display=swap');
```

> **Problemas:**
> 1. **Firefox 47 puede bloquear la carga:** `@import` dentro de un CSS es bloqueante del render. En Firefox antiguo esto puede generar un FOUC (Flash of Unstyled Content) o lentitud de carga.
> 2. **La sintaxis `400..700` (variable font range)** es moderna y puede no ser comprendida por Firefox 47, que podría ignorar la petición completamente.
> 3. **Dependencia de red externa:** Si la app se usa en redes corporativas con restricción de internet, la fuente no cargará.

**Alternativa recomendada para FF47:**
```css
/* Descargar la fuente y alojarla localmente en webapp/fonts/ */
@font-face {
    font-family: 'Cabin';
    src: url('../fonts/Cabin-Regular.woff') format('woff');
    font-weight: 400;
}
@font-face {
    font-family: 'Cabin';
    src: url('../fonts/Cabin-Bold.woff') format('woff');
    font-weight: 700;
}
```
> El formato `.woff` es soportado por Firefox 3.6+.

---

### 9.5 Duplicación de reglas de `background-repeat`

El patrón `background-repeat: no-repeat no-repeat;` aparece repetido en **6+ selectores** de tarjetas de uniformes:

```css
.cardUniformes[data-estatus='ord'] { background-image: url("..."); background-repeat: no-repeat no-repeat; background-size: cover; }
.cardUniformes[data-estatus='ordcosto'] { background-image: url("..."); background-repeat: no-repeat no-repeat; background-size: cover; }
.cardUniformes[data-estatus='ext'] { ... }
/* etc. */
```

**Refactorización propuesta usando selector de atributo genérico:**

```css
/* Una sola regla base para todos los estados */
.cardUniformes[data-estatus],
.uniformes-presolicitadas[data-estatus],
.uniformes-disponibles[data-estatus] {
    background-repeat: no-repeat;
    background-size: cover;
}

/* Solo las imágenes cambian */
.cardUniformes[data-estatus='ord'],
.uniformes-presolicitadas[data-estatus='ord'],
.uniformes-disponibles[data-estatus='ord'] {
    background-image: url("../img/bg/bg_ordinaria.png");
}
/* etc. */
```

> Elimina ~18 líneas duplicadas.

---

### 9.6 Gradientes de negocios con lógica duplicada

El patrón de colores por negocio (`.hMgsSolicitudMensual[data-bgnegocio='...']`) repite el mismo gradiente exacto para `cdt`, `baz` y `cyc`:

```css
/* 'baz' y 'cdt' tienen EXACTAMENTE el mismo gradiente */
.hMgsSolicitudMensual[data-bgnegocio='cdt'] {
    background: linear-gradient(90deg, rgba(112,174,97,1) 0%, rgba(41,98,67,1) 100%);
}
.hMgsSolicitudMensual[data-bgnegocio='baz'] {
    background: linear-gradient(90deg, rgba(112,174,97,1) 0%, rgba(41,98,67,1) 100%);  /* idéntico */
}
.hMgsSolicitudMensual[data-bgnegocio='cyc'] {
    background: linear-gradient(90deg, rgba(112,174,97,1) 0%, rgba(41,98,67,1) 100%);  /* idéntico */
}
```

**Simplificación:**
```css
.hMgsSolicitudMensual[data-bgnegocio='cdt'],
.hMgsSolicitudMensual[data-bgnegocio='baz'],
.hMgsSolicitudMensual[data-bgnegocio='cyc'] {
    background: linear-gradient(90deg, rgba(112,174,97,1) 0%, rgba(41,98,67,1) 100%);
}
```
> Aplica también a `.hMgsSolicitudMensualEquipamiento` y `.hMgsTallas`. Eliminando todas las duplicaciones: ~30 líneas reducibles a ~10.

---

### 9.7 Inconsistencias de nomenclatura CSS

El proyecto mezcla múltiples convenciones de nombres sin un estándar definido:

| Convención | Ejemplos |
|-----------|---------|
| `camelCase` | `.btnConfirma`, `.fontBold`, `.countSolicitudes`, `.cardInsumos` |
| `kebab-case` | `.filter-button`, `.btn-uniformes`, `.module-title`, `.card-equipamiento` |
| `PrefixoSufijo` (SAP-like) | `.sapMPageBgStandard`, `.sapMITBFilter` (clases nativas de SAPUI5) |
| Prefijo `_` | `._roundIcon`, `._btn` (credenciales.css) |
| Prefijo sin prefijo | `.red`, `.bold`, `.white`, `.name`, `.success`, `.error` |

> Las clases genéricas como `.bold`, `.white`, `.name`, `.success`, `.error`, `.red`, `.shadow`, `.move`, `.scale` son **nombres globales muy peligrosos**: pueden colisionar con clases de librerías o del propio SAPUI5. Se recomienda añadir un prefijo del proyecto (ej: `.ru-bold`, `.ru-white`).

---

### 9.8 Propuesta de organización CSS por módulos

Dado que el CSS se carga globalmente, se propone dividir el archivo monolítico en módulos cargados desde el manifest:

```
css/
├── base.css           ← Variables CSS, fuentes, reset básico, scrollbar
├── layout.css         ← FCL, shell, estructura general
├── components.css     ← Cards, botones, badges (compartidos)
├── uniformes.css      ← Estilos específicos del módulo uniformes
├── insumos.css        ← Estilos específicos del módulo insumos
├── minucias.css       ← Estilos específicos del módulo minucias/equipamiento
├── admin.css          ← Estilos específicos del módulo admin
├── credenciales.css   ← Ya separado ✅
└── dashboard.css      ← Estilos del dashboard
```

> Usar variables CSS (`--mi-variable`) para los valores de color repetidos permite mantener la paleta en un solo lugar:

```css
/* base.css */
:root {
    --color-primario:   #092950;
    --color-exito:      #006538;
    --color-advertencia:#FF9400;
    --color-error:      #E52521;
    --color-texto-claro:#647987;
    --card-border-radius: 5px;
    --card-shadow: .5px .5px .5px .5px rgba(0,0,0,0.2);
}

/* En vez de repetir #092950 en >20 reglas: */
.tituloKit { color: var(--color-primario); }
```

> **Nota de compatibilidad:** Las variables CSS (`var()`) **no son soportadas en Firefox 47**. Si se requiere compatibilidad estricta con FF47, usar un preprocesador CSS como **SASS/LESS** para compilar las variables a valores literales, o mantener los valores hardcodeados pero centralizados con comentarios de referencia.

---

### 9.9 Gradient comentado — código muerto

En el selector de `redu` hay un gradiente comentado de múltiples líneas:

```css
.hMgsSolicitudMensual[data-bgnegocio='redu'] {
    background: rgb(229, 41, 28);
    background: linear-gradient(...);
    /*background: rgb(2, 0, 36);*/
    /*background: linear-gradient(90deg, rgba(2,0,36,1) 0%, rgba(245,171,57,1) 0%, ...(muy larga));*/
}
```

> Un gradiente experimental de 12 paradas de color quedó comentado. Limpiar para reducir el tamaño del archivo.

---

### 9.10 Resumen de hallazgos CSS

| # | Problema | Archivo | Impacto |
|---|---------|---------|---------|
| 1 | Clase `.btn` definida 2 veces con propiedades contradictorias | `style.css` L952, L1389 | 🔴 Alto |
| 2 | Clases de debug: `.red`, `.rfi`, `.icon-lco` con borde rojo | `style.css` | 🔴 Alto |
| 3 | `@import` Google Fonts — bloqueante, incompatible con FF47 variable fonts | `style.css` L2 | 🟡 Medio |
| 4 | 30+ usos de `!important` sobreescribiendo clases internas de SAPUI5 | `style.css` | 🟡 Medio |
| 5 | Gradientes idénticos para `cdt`/`baz`/`cyc` repetidos en 3 selectores × 3 clases | `style.css` | 🟡 Medio |
| 6 | `background-repeat: no-repeat no-repeat` duplicado en 6 selectores de cards | `style.css` | 🟢 Bajo |
| 7 | Clases genéricas globales: `.bold`, `.white`, `.name`, `.success`, `.error` | `style.css` | 🟡 Medio |
| 8 | CSS monolítico de 40KB cargado globalmente para todos los módulos | `style.css` | 🟡 Medio |
| 9 | Gradiente experimental de 12 paradas comentado (código muerto) | `style.css` ~L697 | 🟢 Bajo |
| 10 | Mezcla de `camelCase`, `kebab-case`, y prefijos `_` sin estándar | `style.css` | 🟢 Bajo |

---

## 10. Resumen Ampliado de Prioridades

### Alta Prioridad 🔴

| # | Problema | Archivo(s) | Acción |
|---|----------|-----------|--------|
| 1 | `_getFolioSeleccionado` duplicado con lógicas distintas | `MinuciasHome.controller.js` | Eliminar duplicado |
| 2 | `_this` sin declarar en `getRespuesta` (ReferenceError) | `InsumosHome`, `MinuciasHome` | Añadir `var _this = this;` |
| 3 | Cache key colisionado en `getDialogSolEquipamientoReceptora` | `BaseController.js` | Corregir key privado |
| 4 | `debugger;` activo en producción | `Uniformes.controller.js` ~L424 | Eliminar |
| 5 | Clase `.btn` definida 2 veces con propiedades contradictorias | `style.css` | Unificar en una sola definición |
| 6 | Clases de debug activas: `.red`, `.rfi`, `.icon-lco` | `style.css` | Eliminar |

### Media Prioridad 🟡

| # | Problema | Acción |
|---|---------|--------|
| 7 | 11 funciones `getDialog*` casi idénticas en BaseController | Refactorizar con `_loadFragment()` |
| 8 | 4+ funciones de búsqueda duplicadas en InsumosHome | Refactorizar con `_buscarEnSolicitudes()` |
| 9 | 8 funciones `onNav*` duplicadas en Dashboard | Refactorizar con `_navTo(sRoute)` |
| 10 | URLs hardcodeadas en Dashboard | Mover a `i18n.properties` |
| 11 | Rutas huérfanas en manifest: `autoriza`, `admin-uniformes`, `reporteria` | Verificar y eliminar si no están en uso |
| 12 | `clearControlAggregation: false` puede acumular views en memoria | Evaluar cambiar a `true` en rutas de módulo |
| 13 | `@import` Google Fonts bloqueante e incompatible con FF47 variable fonts | Hospedar fuente localmente en `/fonts/` |
| 14 | 30+ `!important` sobreescribiendo clases SAPUI5 | Reemplazar con selectores de mayor especificidad |
| 15 | Gradientes `cdt`/`baz`/`cyc` triplicados | Agrupar selectores |
| 16 | CSS monolítico de 40KB cargado en toda la app | Dividir en archivos por módulo |

### Baja Prioridad 🟢

| # | Problema | Acción |
|---|---------|--------|
| 17 | `console.log` de debug en producción (4+ archivos) | Eliminar todos |
| 18 | Bloques de código comentado extensos | Limpiar, usar git |
| 19 | `onInit` repetitivo en todos los controladores | Centralizar con `_initBase()` |
| 20 | `this.oModel` y `this.oModelHtas` mismo modelo en Uniformes | Eliminar alias redundante |
| 21 | Versión manifest `1.12.0` desactualizada | Actualizar a versión actual |
| 22 | Iconos vacíos en manifest | Agregar `icon` y `favIcon` |
| 23 | Clases genéricas globales sin prefijo: `.bold`, `.name`, `.error` | Renombrar con prefijo `ru-` |
| 24 | Inconsistencia de nomenclatura CSS (camelCase vs kebab-case) | Definir y aplicar convención única |
| 25 | `background-repeat: no-repeat no-repeat` duplicado en 6 selectores | Extraer a selectores base |
| 26 | Gradiente experimental comentado en `redu` | Eliminar |
| 27 | `level` invertido en targets uniformes (home=1, detalle=0) | Corregir a semántica estándar |

---

## 11. Análisis del Endpoint `urlGetArchivos`

### 11.1 Definición en `i18n.properties`

```properties
# Línea 121
urlGetArchivos=/AWS_HERRAMIENTAS_FUSION/utilerias/cache/descarga-archivos/v1
```

> El endpoint es relativo — se resuelve contra el `baseURL` de la app (`/`), lo que significa que en producción apunta a un proxy configurado en el servidor que redirige a la API real (`AWS_HERRAMIENTAS_FUSION`). Este patrón es correcto para SAPUI5 en SAP BTP/HANA Cloud.

---

### 11.2 Especificación técnica

| Campo | Valor |
|-------|-------|
| **Clave i18n** | `urlGetArchivos` |
| **URL** | `/AWS_HERRAMIENTAS_FUSION/utilerias/cache/descarga-archivos/v1` |
| **Método HTTP** | `POST` |
| **Content-Type** | `application/json` |
| **Librería invocadora** | `model/ajax/Ajax.js` → método `Ajax.POST(sUrl, JSON.stringify(body))` |

#### Request body (estructura JSON)

El endpoint acepta dos esquemas distintos dependiendo del caso de uso:

**Esquema 1 — Recuperar imágenes por nombre de archivo:**
```json
{
  "nombreBucket": "string",
  "ruta": "img-negocios",
  "archivos": [
    { "nombre": 123, "extension": "png" }
  ]
}
```

**Esquema 2 — Recuperar archivos de banners/carrusel por ruta de directorio:**
```json
{
  "nombreBucket": "string",
  "ruta": "red-unica/banners/dashboard"
}
```
> Sin campo `archivos` — el servidor retorna todos los archivos dentro de la `ruta` dada.

#### Response esperada

```json
{
  "resultado": [
    {
      "nombre": 123,
      "extension": "png",
      "base64": "iVBORw0KGgoAAAANSUhEUgAA..."
    }
  ]
}
```

---

### 11.3 Mapa de usos en el código — 8 invocaciones en 4 archivos

| # | Archivo | Función | Línea | Propósito | Ruta del bucket |
|---|---------|---------|-------|-----------|----------------|
| 1 | `model/RedUnica.js` | `getDataCarrouselDashboard` | 307 | Carga imágenes del carrusel del **Dashboard** | `red-unica/banners/dashboard` |
| 2 | `model/RedUnica.js` | `getDataCarrouselUniformes` | 324 | Carga imágenes del carrusel de **Uniformes** | `red-unica/banners/uniformes` |
| 3 | `model/insumos/Insumos.js` | `getImagenesInsumos` | 174 | Carga imágenes de **todos** los materiales de insumos en bloque | `img-negocios` |
| 4 | `model/insumos/Insumos.js` | `getImagenesInsumosIndex` | 216 | Carga imágenes de materiales de insumos para un **subnegocio/índice específico** | `img-negocios` |
| 5 | `model/minucias/Minucias.js` | `getImagenesEquipamiento` | 380 | Carga imágenes de **todos** los materiales de equipamiento en bloque | `img-negocios` |
| 6 | `model/minucias/Minucias.js` | `getImagenesEquipamientoIndex` | 426 | Carga imágenes de equipamiento para un **subnegocio/índice específico** | `img-negocios` |
| 7 | `model/solicitudes/Solicitudes.js` | `getImagenes` | 274 | Carga imágenes de uniformes para el módulo **Administrador de solicitudes** | `img-negocios` |
| 8 | `model/uniformes/Uniformes.js` | `_getImagenesUniformes` | 76 | Carga imágenes de prendas disponibles en el módulo de **Uniformes** | `img-negocios` |

---

### 11.4 Diagrama de flujo de uso

```
App.controller.js (onInit)
    └─► RedUnica.getPerfilamiento()
            └─► RedUnica.getDataCarrouselDashboard()  ──► POST /urlGetArchivos
            └─► RedUnica.getDataCarrouselUniformes()  ──► POST /urlGetArchivos

Uniformes.controller.js
    └─► Uniformes.getHtasSocio()
            └─► Uniformes._getImagenesUniformes()     ──► POST /urlGetArchivos

Insumos.controller.js
    └─► Insumos.getCatSubnegocioEtiquetas()
            └─► Insumos.getImagenesInsumos()           ──► POST /urlGetArchivos
    └─► Insumos.getMaterialesInsumos()
            └─► Insumos.getImagenesInsumosIndex()      ──► POST /urlGetArchivos

MinuciasHome.controller.js
    └─► Minucias.getCatSubnegocioEtiquetas()
            └─► Minucias.getImagenesEquipamiento()     ──► POST /urlGetArchivos
    └─► Minucias.getMatEquipamiento()
            └─► Minucias.getImagenesEquipamientoIndex()──► POST /urlGetArchivos

Solicitudes.controller.js (admin)
    └─► Solicitudes.getSolicitudesPorCeco()
            └─► Solicitudes.getImagenes()              ──► POST /urlGetArchivos
```

---

### 11.5 Observaciones y oportunidades de mejora

| # | Observación | Impacto |
|---|-------------|---------|
| 1 | **Lógica duplicada en pares de funciones:** `getImagenesInsumos`/`getImagenesInsumosIndex` y `getImagenesEquipamiento`/`getImagenesEquipamientoIndex` son pares que hacen esencialmente lo mismo. La variante `Index` solo agrega el parámetro `index` para escribir en una ruta de modelo específica. | 🟡 Medio |
| 2 | **Función `getImagenes` duplicada conceptualmente entre módulos:** `Solicitudes.js` y `Minucias.js` tienen su propia función `getImagenes`. Ambas consumen `urlGetArchivos` con el mismo cuerpo. Podrían unificarse en `BaseController` o en un utilitario compartido. | 🟡 Medio |
| 3 | **Dos esquemas de request distintos para el mismo endpoint:** Las funciones de carrusel (usos 1 y 2) NO incluyen el campo `archivos` y usan una `ruta` de directorio. Las funciones de imágenes de productos (usos 3–8) SÍ incluyen `archivos` con `nombre` y `extension`. Documentar esto es crucial para no confundirlos. | 🟢 Bajo |
| 4 | **`Util.getBucket()` acoplado a cada invocación:** Todas las funciones llaman a `Util.getBucket()` individualmente. Si el bucket cambia, hay que actualizar 8 sitios. Se podría centralizar en una función auxiliar `_buildS3Body(ruta, archivos)` que lo encapsule. | 🟡 Medio |
| 5 | **Sin manejo de retry o caché local:** Las imágenes se descargan en cada visita a la vista. Para imágenes que raramente cambian (iconos de tipo de material), se podría agregar un caché simple en memoria o en `sessionStorage` para evitar re-descargar los mismos archivos. | 🟡 Medio |
| 6 | **Errores silenciosos en varios usos:** Los usos 5 y 6 (`Minucias.js`) comentan el `MessageBox.error` en el catch: `// MessageBox.error(Util.errorREST(error));`. Si el endpoint falla, el usuario no recibe ningún feedback. | 🟡 Medio |

#### Propuesta de refactorización — Función utilitaria centralizada

```js
// model/util/S3Helper.js (nuevo archivo sugerido, compatible con Firefox 47)
sap.ui.define(["../ajax/Ajax", "./Util"], function(Ajax, Util) {
    "use strict";
    return {
        /**
         * Descarga archivos de S3 por nombre y extensión
         * @param {object} oBundle - Resource bundle para obtener la URL
         * @param {string} sRuta - Ruta dentro del bucket (ej: "img-negocios")
         * @param {Array} aArchivos - [{ nombre, extension }] o undefined para directorios
         * @returns {Promise}
         */
        getArchivos: function(oBundle, sRuta, aArchivos) {
            var sUrl = oBundle.getText("urlGetArchivos");
            var bucket = Util.getBucket();
            var body = { "nombreBucket": bucket, "ruta": sRuta };
            if (aArchivos) {
                body.archivos = aArchivos;
            }
            return Ajax.POST(sUrl, JSON.stringify(body));
        }
    };
});

// Uso en Insumos.js (reemplaza 20+ líneas por 5):
getImagenesInsumos: function(oBundle, oModel) {
    var aMateriales = oModel.getProperty("/herramientas");
    var archivos = [];
    aMateriales.forEach(function(item) {
        item.materiales.forEach(function(mat) {
            archivos.push({ "nombre": mat.tipo.id, "extension": "png" });
        });
    });
    S3Helper.getArchivos(oBundle, "img-negocios", archivos).then(function(response) {
        // mapear imágenes a materiales
    }).catch(function(error) {
        MessageBox.error(Util.errorREST(error));
    });
},
```

---

*Análisis generado automáticamente — Revisar y validar antes de implementar cambios*
