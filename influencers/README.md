# Seguimiento de influencers — HNS

Aplicación de una sola página para controlar las colaboraciones con influencers
de las marcas que representa HNS (Dynutrition, BioTech USA, BPI Sports, BSN,
ProSupps, Swanson, Nutriversum, Nature's Way, Nutrend, 4Active y Global Nutrition).

**Artifact publicado:** https://claude.ai/artifact/4k6pqEHf2BWPd4T7EHPmCK

## Qué registra

- **Influencer:** nombre, Instagram, seguidores, TikTok, correo, teléfono, dirección de despacho, comuna, RUT y notas.
- **Colaboración:** influencer, marca, fecha, monto del canje (CLP), productos enviados, estado, código de descuento.
- **OC Skualo:** número de OC, enlace al pedido y el archivo de la OC (PDF o imagen) adjunto.
- **Videos (uno o varios por colaboración):** enlace, formato, fecha, vistas, alcance, impresiones,
  me gusta, comentarios, compartidos, guardados, clics y captura de estadísticas como respaldo.

## Métricas calculadas

| Métrica | Fórmula |
|---|---|
| Engagement | (me gusta + comentarios + compartidos + guardados) ÷ alcance |
| CPM | monto del canje ÷ alcance × 1.000 |
| Costo por vista | monto del canje ÷ vistas |
| Alcance / seguidores | alcance ÷ seguidores |

**Nota 0–6:** engagement (2 pts ≥ 6 %, 1 pt ≥ 3 %), CPM (2 pts ≤ $5.000, 1 pt ≤ $15.000),
alcance/seguidores (2 pts ≥ 50 %, 1 pt ≥ 20 %). 5–6 Excelente, 3–4 Bueno, 0–2 Bajo.
Los umbrales están en la constante `UMB` de `index.html`.

## Datos y permisos

Los datos viven en la base de datos del artifact. Solo leen y escriben quienes tengan
nivel Colaborador o superior (la ficha incluye teléfonos y direcciones). Las métricas se
ingresan a mano desde las estadísticas de cada publicación: Instagram no entrega las
estadísticas de cuentas de terceros sin que la influencer autorice el acceso.
