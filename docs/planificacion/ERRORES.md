# Errores conocidos

Fallos concretos **sin corregir**. Al corregir uno, se borra de aquí y se apunta en el [CHANGELOG](../CHANGELOG.md). Lo que funciona pero está mal resuelto va en [DEUDA_TECNICA.md](DEUDA_TECNICA.md).

**Gravedad:** 🔴 pierde dinero o datos · 🟠 comportamiento incorrecto · 🟢 detalle.

| ID | Error | Área | Gravedad | Falta |
|---|---|---|---|---|
| E-01 | `ng build` de producción falla: el paquete ocupa 1,39 MB y el límite de `angular.json` es 1 MB | Compilación | 🟢 | Subir el límite o cargar PrimeNG por partes |
