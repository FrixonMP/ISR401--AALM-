# ISR401-AALM — Ingeniería de Requerimientos (SPA 2026-2027)

Repositorio del equipo AALM para la asignatura Ingeniería de Requerimientos (ISR-401, Paralelo A) de la Universidad Técnica Estatal de Quevedo (UTEQ).

## Actividad: GA-SUM-02 (EXP-1)
- Tema: Tema 7, TraceCloud, gestión y trazabilidad de requisitos
- Integrantes:
  - ALVIA VILLEGAS, ERICK ADALBERTO
  - LLERENA ABRIL, ANGELINA JULEXY
  - MORÁN PILAGUANO, FRIXON FERNANDO
- Docente: Gleiston Cicerón Guerrero Ulloa, PhD

## Estructura del repositorio

```text
ISR401--AALM-/
├── README.md
├── EXP-1/
│   ├── Evidencias/
│   │   ├── TraceCloud-CAP-01.png
│   │   ├── TraceCloud-CAP-02.png
│   │   ├── TraceCloud-CAP-03.png
│   │   ├── TraceCloud-CAP-04.png
│   │   └── TraceCloud-CAP-05.png
│   ├── main.tex
│   ├── main.pdf
│   └── referencias.bib
└── evaluacion-pares/
    ├── informe_grupo_BCCH.tex
    ├── informe_grupo_BCCH.pdf
    ├── informe_grupo_CES.tex
    ├── informe_grupo_CES.pdf
    ├── informe_grupo_FNR.tex
    └── informe_grupo_FNR.pdf

Contenido principal
EXP-1: Presentación de la diapositiva en LaTeX Beamer (main.tex), bibliografía en formato IEEE (referencias.bib), capturas de apoyo (Evidencias/) y documento compilado (main.pdf).

evaluacion-pares: Informes individuales de evaluación de pares para los equipos observados en sesión (informe_grupo_BCCH, informe_grupo_CES y informe_grupo_FNR), cada uno con su fuente .tex y su .pdf compilado.

Compilación de LaTeX
Requisitos y dependencias
Distribución LaTeX compatible con pdfLaTeX y BibTeX (por ejemplo, TeX Live o MiKTeX) o compilación en Overleaf.

Paquetes utilizados: beamer, tikz, amsmath, amssymb, graphicx, babel (español), inputenc, fontenc, lmodern, geometry, array, enumitem, booktabs, tabularx, xcolor, hyperref.

Presentación principal (EXP-1/main.tex)
Ejecutar desde la carpeta EXP-1/:
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex

Informes de evaluación de pares (evaluacion-pares/)
Ejecutar desde la carpeta evaluacion-pares/ para cada informe (por ejemplo, informe_grupo_BCCH.tex):
pdflatex informe_grupo_BCCH.tex
pdflatex informe_grupo_BCCH.tex

## Declaración de uso de Inteligencia Artificial (IA)

Se utilizó la herramienta Gemini, versión interfaz web actual (diciembre de 2026), exclusivamente como apoyo para la redacción y organización de la documentación del repositorio (`README.md`) y la depuración/formato de compilación en LaTeX. Todo el contenido técnico, el diseño del ejemplo aplicado y las referencias bibliográficas fueron redactados y verificados manualmente por los integrantes del equipo contra las fuentes originales.
