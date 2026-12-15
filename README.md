# JEPA · Guía interactiva para ingenieros

Guía en español, autocontenida y offline (un solo `index.html`), pensada para un ingeniero que no sabe nada de JEPA. Parte de los fundamentos (embeddings, ViT, SSL, colapso, SIGReg, planificación latente) y luego profundiza en los 6 papers del hilo de Lucid (@staylucid9, 14 dic 2026).

## Abrir

```bash
xdg-open /mnt/extreme/brain/Jepa/index.html
```

No necesita servidor ni conexión: todo el CSS, los SVG y el JavaScript van inline.

## Contenido

- **Bloque −1 · Introducción profunda** (5 apartados + **Lab 0**)
  - El cuello de botella es la representación del mundo (supervisado vs generativo vs RL vs JEPA)
  - La apuesta latente: `L = ‖pred(z_x) − z_y‖²`, el equilibrio predecible/informativo y el colapso
  - Desambiguación para ingenieros: arquitectura JEPA, objetivo anticolapso, world model accionable y planificador son capas distintas
  - La visión de LeCun (2022), sus módulos y las tres preguntas de Lucid desarrolladas
  - La tensión central: predecible ≠ informativo ≠ geométricamente útil
  - **Lab 0 · ¿Por qué no predecir píxeles?**: futuros inciertos, promedio MSE borroso vs espacio latente
- **Bloque 0 · Fundamentos**
  - 0.1 Representaciones, embeddings y por qué no se predice en píxeles
  - 0.2 Anatomía de un JEPA (diagrama interactivo: I-JEPA / LeWM / LeVJEPA)
  - 0.3 Familia SSL: contrastivo (SimCLR) → EMA/stop-gradient (BYOL, DINO, I-JEPA/V-JEPA) → regularización explícita (VICReg, SIGReg)
  - 0.4 Línea temporal 2022–2026 (LeCun, I-JEPA, V-JEPA, V-JEPA 2, LeJEPA)
  - **Lab 1 · SIGReg**: nube de embeddings, proyecciones 1D, test de Epps–Pulley, rango efectivo
- **Bloque 1 · Los 6 papers** (contexto → mecanismo → evidencia → letra pequeña → laboratorio)
  1. **LeWorldModel** (arXiv:2603.19312) — mundo latente end-to-end con `L_pred + λ·SIGReg`; **Lab 2** planificador CEM/MPC de juguete
  2. **LeVJEPA** (arXiv:2608.27395) — vídeo sin EMA/stop-grad/predictor; 95% token dropping y atención block-causal; **Lab 3** token dropping
  3. **H-JEPA** (arXiv:2610.06805) — jerarquía temporal con stride 2, latentes propios y subobjetivos; **Lab 4** explorador de jerarquía y abstracción selectiva
  4. **SADL** (arXiv:2611.21596) — espacio nulo del proyector BN, oferta vs demanda, pérdida unidireccional; **Lab 5** demanda–oferta
  5. **Counterfactual World Models** (arXiv:2611.24778) — no identificabilidad y reutilización de residuo `ẑ(a′)=z_obs+μ(a′)−μ(a)`; **Lab 6** barco y corriente
  6. **Short Hops, Long Plans** (arXiv:2612.11606) — colapso a largo horizonte, grafo offline con coste por bloques y saltos cortos; **Lab 7** directo vs. hops
- **Bloque 2 · Síntesis**: tabla comparativa, las tres preguntas revisitadas, revisión crítica y mapa de ideas abiertas.
- **Bloque 3 · Quiz** de 12 preguntas con feedback y marcador.
- **Bloque 4 · Glosario** filtrable y referencias enlazadas.

## Notas

- Las cifras provienen de los abstracts y tablas principales de las versiones de arXiv indicadas (consultadas el 15 dic 2026).
- Los laboratorios son simulaciones didácticas simplificadas, no reproducciones de los experimentos originales; cuando un número es ilustrativo se indica en el propio widget.
- Incluye modo claro/oscuro, navegación lateral con progreso y diseño responsive.
- 14 secciones, 8 laboratorios interactivos, quiz de 12 preguntas y glosario filtrable.


## Papers originales descargados (`papers/`)

Los PDFs completos de arXiv (y la versión original de LeCun 2022) están en [`papers/`](papers/), enlazados desde la propia guía:

- `01_LeWorldModel_2603.19312.pdf`
- `02_LeVJEPA_2608.27395.pdf`
- `03_H-JEPA_2610.06805.pdf`
- `04_SADL_2611.21596.pdf`
- `05_Counterfactual-World-Models_2611.24778.pdf`
- `06_Short-Hops-Long-Plans_2612.11606.pdf`
- `base_LeCun2022_A-Path-Towards-AMI.pdf`
- `base_LeJEPA_2511.08544.pdf`
- `base_I-JEPA_2301.08243.pdf`
- `base_V-JEPA_2404.13501.pdf`
- `base_V-JEPA2_2506.09985.pdf`
