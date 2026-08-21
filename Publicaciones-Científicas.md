# Publicaciones Científicas

El desarrollo de **GENis** ha sido acompañado por un riguroso proceso de validación y documentación científica. Las metodologías implementadas en el software han sido publicadas en revistas internacionales con revisión por pares, garantizando la transparencia y reproducibilidad de los cálculos estadísticos.

---

## Artículos en Revistas de Alto Impacto (Q1)

Publicaciones revisadas por pares en revistas del primer cuartil según SCImago Journal Rank.

---

### El problema de personas desaparecidas desde la perspectiva de la teoría de la información

| Campo | Detalle |
|---|---|
| **Revista** | *Forensic Science International: Genetics* (Q1) |
| **Año** | 2024 |
| **DOI** | [10.1016/j.fsigen.2024.103025](https://doi.org/10.1016/j.fsigen.2024.103025) |
| **Autores** |Franco Marsico, Gustavo Sibilla, Ma. Soledad Escobar, Ariel Chernomoretz |

**¿De qué trata?**  
Metodología basada en teoría de la información para responder preguntas críticas en identificación de personas desaparecidas:

- ¿Cuánta información aporta cada familiar al proceso de identificación?
- ¿A qué familiares conviene priorizar para obtener muestras de ADN?
- ¿Qué tan confiable será el resultado con los datos disponibles?

**¿Cómo funciona?**
1. Se construye un árbol genealógico con la información conocida.
2. Se calcula cuánto “reduce la incertidumbre” cada familiar disponible.
3. Se genera un ranking de prioridad para maximizar las chances de identificación.

**Implementación en GENis:** metodología integrada vía el paquete [forensIT (CRAN)](https://cran.r-project.org/package=forensIT)  
**Recursos:** [Paquete fbnet (CRAN)](https://cran.r-project.org/package=fbnet)

📄 **Descargar (preprint / versión de autor):** [SSRN — Abstract + descarga](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4531590)  
🔗 **Acceso en editorial (DOI):** [doi.org/10.1016/j.fsigen.2024.103025](https://doi.org/10.1016/j.fsigen.2024.103025)



### GENis: Software de genética forense de código abierto para cooperación judicial

| Campo | Detalle |
|---|---|
| **Revista** | *Communications of the ACM* |
| **Año** | 2024 |
| **DOI** | [10.1145/3653291](https://doi.org/10.1145/3653291) |
| **Autores** | Gustavo Sibilla, Fernando Schapachnik, María Soledad Escobar |

**¿De qué trata?**  
Presentación de GENis como bien público digital, destacando su posición como software de base de datos de ADN forense de código abierto disponible sin acuerdos ni requerimientos formales.

**Puntos relevantes:**
- Adoptado por la Corte Suprema de Justicia de Argentina, el Banco Nacional de Datos Genéticos, más de 20 sistemas judiciales provinciales, la Fiscalía de Ciudad de México y República Dominicana.
- Desarrollado desde 2014 por un equipo multidisciplinario de más de 100 expertos siguiendo estándares de la International Society of Forensic Genetics.
- Framework "security by design": autenticación de doble factor, control de acceso basado en roles, trazabilidad y criptografía.
- Consulta formal al Comité Nacional de Bioética para limitar por diseño los tipos de datos y análisis disponibles.

**Relevancia para GENis:** Artículo de alta visibilidad en revista líder de computación. 

🔗 DOI: [doi.org/10.1145/3653291](https://doi.org/10.1145/3653291)
---



## Proceedings de Congresos y Documentación Técnica

---

### GENis: Sistema de información forense de ADN multi-nivel

| Campo | Detalle |
|---|---|
| **Revista** | *Forensic Science International: Reports* |
| **Año** | 2020 |
| **DOI** | [10.1016/j.fsir.2020.100132](https://doi.org/10.1016/j.fsir.2020.100132) |

Referencia técnica principal: arquitectura del sistema, algoritmos de matching, framework estadístico y validación.

📄 **Descargar PDF:** [Paper.FSI.GENis.2020.pdf](https://doi.org/10.1016/j.fsir.2020.100132)

---

### Validación del módulo de identificación de personas desaparecidas

| Campo | Detalle |
|---|---|
| **Congreso** | ISFG Congress 2022 |
| **Revista** | *FSI: Genetics Supplement Series* |
| **DOI** | [10.1016/j.fsigss.2022.10.008](https://doi.org/10.1016/j.fsigss.2022.10.008) |

Validación del módulo MPI comparando con *Familias* y *forrel*. Resultados: correlación casi perfecta y hasta **227×** más rápido para bases grandes.

📄 **Descargar PDF:** [Paper.FSI.Modulo.MPI.GENis.2022.Full.pdf](https://doi.org/10.1016/j.fsigss.2022.10.008)

---

### Coincidencias de parentesco en base de datos de Jujuy

| Campo | Detalle |
|---|---|
| **Congreso** | ISFG Congress 2019 |
| **Revista** | *FSI: Genetics Supplement Series* |
| **DOI** | [10.1016/j.fsigss.2019.10.148](https://doi.org/10.1016/j.fsigss.2019.10.148) |

Análisis de coincidencias adventicias en búsquedas de parentesco. Demuestra la importancia de *likelihood ratios* y marcadores adicionales en poblaciones con alta endogamia.

📄 **Descargar PDF:** [Paper.FSI.Base.de.datos.de.Jujuy.2019.pdf](https://doi.org/10.1016/j.fsigss.2019.10.148)
