# Plan de Calidad: Calculador de Notas

## 1. Política de calidad
Entregamos software mantenible, probado y documentado.

## 2. Objetivos medibles
- O1: Cobertura de ramas ≥ 80 % al final del taller.
- O2: 0 advertencias de ESLint en la rama main.
- O3: Todo cambio entra por Pull Request revisado.

## 3. Estrategias
- Análisis estático automático (ESLint + SonarQube for IDE).
- Pruebas automatizadas con Jest en cada commit.
- Revisión por pares antes de integrar.

## 4. Roles y responsabilidades
| Rol | Responsabilidad |
|---|---|
| Líder de calidad (QA) | Define estándares, checklists y audita el proceso |
| Desarrollador | Escribe código y pruebas unitarias |
| Tester (QC) | Diseña y ejecuta casos de prueba, reporta defectos |
| Revisor | Inspecciona Pull Requests |
| Product Owner / Cliente | Acepta el producto |