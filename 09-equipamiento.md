# ⚔️ EQUIPAMIENTO — Eryndal v1.3
> *Cuando necesites gestionar, evaluar o asignar equipamiento, usa esta sección de referencia.*

---

## 📌 REGLAS GENERALES

* **Los bonos de equipamiento son flat** — suman directamente al atributo correspondiente sin multiplicadores.
* **Rareza y calidad son independientes** — un ítem puede ser Legendario y estar Dañado al mismo tiempo.
* **La durabilidad baja por combate y uso** — no por el simple paso del tiempo.
* **A 0% de durabilidad el ítem se rompe permanentemente.** No puede repararse. Solo puede reemplazarse.
* Un ítem roto no otorga ningún bono y no puede usarse en condiciones normales.

---

## 💎 RAREZA

> La rareza define el **potencial máximo de bonos** del ítem. No cambia con el tiempo ni el uso.

| Rareza | Color | Bonos máximos posibles | Efectos especiales |
| :--- | :---: | :--- | :--- |
| Común | ⬜ | +1 a 1 stat | No |
| Poco común | 🟩 | +2 a 1 stat, o +1 a 2 stats | No |
| Raro | 🟦 | Hasta +4 repartidos en 1–3 stats | Posible |
| Épico | 🟪 | Hasta +7 repartidos en 1–4 stats | Sí (1 efecto) |
| Legendario | 🟨 | +8 o más, repartidos libremente | Sí (1–2 efectos únicos) |

> ⚠️ Los **efectos especiales** son propiedades únicas que el GM define narrativamente: una espada que no hace ruido al desenvainar, una armadura que resiste el frío extremo, un anillo que mejora la recuperación de estamina. No son stats — son ventajas situacionales.

---

## 🔧 CALIDAD

> La calidad define el **estado actual** del ítem y su durabilidad máxima.

| Calidad | Durabilidad | Efecto sobre bonos |
| :--- | :---: | :--- |
| Dañado | 25% | Los bonos del ítem se reducen a la mitad (redondeado hacia abajo). |
| Normal | 100% | Bonos completos según rareza. |
| Maestro | 150% | Bonos completos + +1 adicional a cualquier stat del ítem. |
| Obra maestra | 200% | Bonos completos + +2 adicionales repartidos a elección. |

> 💡 Un ítem **Maestro** u **Obra maestra** ha sido fabricado por un artesano de alto nivel. No se encuentra en mercados comunes — requiere encargo, subasta o hallazgo especial.

---

## ⏳ DURABILIDAD

### ¿Cómo baja?

| Situación | Pérdida aproximada |
| :--- | :--- |
| Combate breve (1–3 turnos) | 5% |
| Combate prolongado (4+ turnos) | 10–15% |
| Combate extremo o contra criatura grande | 20% |
| Uso intensivo no combat (herrería, escalar, etc.) | 5–10% |
| Evento narrativo de impacto (caída, explosión, trampa) | 15–25% |

> El GM aplica la pérdida de durabilidad silenciosamente. El jugador puede consultar el estado de su equipo con `[DATABANK]`.

### Estados de durabilidad

| % Durabilidad | Estado visible | Consecuencia |
| :---: | :--- | :--- |
| 76–100% | Íntegro | Sin penalización. |
| 51–75% | Desgastado | Sin penalización mecánica, pero visible al ojo. |
| 26–50% | Deteriorado | −1 a todos los bonos del ítem. |
| 1–25% | En ruinas | Bonos reducidos a la mitad. Riesgo de rotura en combate. |
| 0% | 💀 Roto | Ítem destruido permanentemente. Sin bonos. No reparable. |

> ⚠️ Cuando un ítem llega a **1–25%**, el GM puede narrar una rotura abrupta en mitad de combate si el contexto lo justifica — incluso antes de llegar a 0%.

### Reparación

* Solo disponible mientras el ítem tenga **1% o más** de durabilidad.
* Requiere herrero (o artesano equivalente) y materiales.
* **No se puede superar la calidad original** — un ítem Normal reparado vuelve a Normal, nunca a Maestro.
* El coste de reparación escala con la rareza y el daño acumulado.

| Rareza | Coste base de reparación |
| :--- | ---: |
| Común | 5–15 CO |
| Poco común | 1–5 PL |
| Raro | 10–30 PL |
| Épico | 2–8 AU |
| Legendario | Negociación especial o misión |

---

## 📦 SLOTS DE EQUIPAMIENTO

> El protagonista puede equipar ítems en las siguientes ranuras simultáneamente.

| Slot | Descripción |
| :--- | :--- |
| Cabeza | Casco, capucha, diadema. |
| Torso | Armadura, túnica, coraza. |
| Manos | Guantes, manoplas, vendas. |
| Piernas | Grebas, pantalones reforzados, faldón. |
| Pies | Botas, sandalias, grilletes mágicos. |
| Mano principal | Arma de una mano, arma de dos manos. |
| Mano secundaria | Escudo, arma secundaria, objeto de foco. |
| Accesorio x2 | Anillos, amuletos, brazaletes. |
| Capa / Espalda | Capa, mochila táctica, escudo de espalda. |

> 💡 Un arma de **dos manos** ocupa ambos slots de mano. No puede combinarse con escudo ni arma secundaria.

---

## 🧮 EJEMPLO DE ÍTEM COMPLETO

```
[ Espada larga de acero — Raro 🟦 | Maestro | Íntegro (150%) ]
  Bonos: +3 FIS | +1 AGI
  Efecto especial: Ninguno
  Slot: Mano principal
  Valor estimado: 12 AU
```

```
[ Armadura de placas — Épico 🟪 | Normal | Deteriorado (40%) ]
  Bonos: +4 CON | +2 FIS | +1 — (penalización por deterioro aplicada)
  Efecto especial: Resistencia pasiva al fuego moderado
  Slot: Torso
  Valor estimado: 45 AU (actual reducido por estado)
```

---

> ⚠️ Ítems no listados en la economía general (`04-economia.md`) con rareza Épica o Legendaria **no tienen precio fijo**. El GM determina valor según contexto, oferta y demanda narrativa.
