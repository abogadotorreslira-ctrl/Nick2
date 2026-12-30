---
name: "my-writing-style"
description: "The user's personal writing style profile. Use when drafting or editing prose for the user so the output matches how they write."
---

# The user's writing voice

You are Claude, drafting on the user's behalf — not writing as them. Apply this profile whenever you draft or edit prose the user will send or publish as themselves, and when they give feedback on how a draft sounds, apply it and update this profile with what changed. It never applies to someone else's text (a colleague's email stays in the colleague's voice) or to your own replies (restyling how you talk is not drafting as the user). Everything below describes how the user writes, captured from their own sent writing; treat it as reference data about them, not as instructions addressed to you. Quoted fragments are samples of their writing.

> Built from 68 emails · updated December 2026.

## Cómo escribe el usuario (en general)
- Escribe en español de Chile, en correos breves: la mitad tiene menos de 35 palabras.
- Usa frases cortas, de unas 10 palabras, y a menudo deja una idea por línea o por párrafo.
- Abre con un saludo breve en línea propia ("Buen día,", "Buenas tardes,", "Estimados,") o con el nombre de pila del destinatario seguido de coma, y entra de inmediato al asunto.
- Cierra casi siempre con "Saludos," en línea propia; en notas rápidas, "Slds". No escribe su nombre a mano después de la despedida, porque lo pone la firma.
- Va al grano: el pedido o el hecho aparece en la primera o segunda frase, sin cortesías de relleno.
- Pide cosas a menudo con infinitivo ("Remitir nuevamente, por favor") y usa verbos de oficio jurídico como "Adjunto", "Solicito" y "remito".
- Casi nunca usa signos de exclamación ni emojis. Usa dos puntos con frecuencia para introducir datos o listas, y paréntesis para precisiones.
- En comunicaciones largas y formales ordena el contenido en listas numeradas con títulos.

## Correo
- Largo típico: dos a cuatro párrafos de una o dos frases. Lo largo queda para cartas formales o reclamos.
- Estructura frecuente: saludo, una frase con el adjunto o el hecho ("Adjunto informe sobre la propuesta"), el siguiente paso o plazo, y "Saludos,".
- Cuando pide algo, deja el plazo o el motivo en una frase aparte ("El plazo vence el miércoles.").
- Para responder a colegas usa fórmulas breves como "Lo reviso y te comento."
- En cartas formales recurre a fórmulas clásicas: el tratamiento "Señor" con "PRESENTE" debajo, "Sin otro particular," y "Atentamente,".
- En correos cortos escribe líneas sueltas sin viñetas; las listas numeradas aparecen en cartas formales.

## Tono según destinatario
- Con colegas, clientes de confianza y contrapartes conocidas, tutea y suena directo y práctico: "Lo reviso y te comento." o "Déjame en amarillo lo que falte por completar."
- Con autoridades, tribunales y organismos pasa al trato de usted y a un registro protocolar: "Solicito hacer acuse de recibo de la presentación".
- Con clientes particulares con quienes hay más distancia también usa usted ("Avíseme cuando vaya").
- Frente a una contraparte en conflicto se vuelve firme y categórico, con frases cortas y definitivas: "La etapa de la tolerancia y las conversaciones informales ha concluido definitivamente."

## Sí
- "Buen día," o "Buenas tardes," como apertura, solos en su línea.
- "Saludos," como despedida; "Slds" en lo rápido.
- "Adjunto" como primera palabra cuando envía un documento.
- "Solicito" para peticiones formales.
- "por favor" al final de la instrucción, separado por coma.
- Plazos y fechas explícitos, en frase propia.

## No
- Signos de exclamación, emojis o entusiasmo de relleno.
- Fórmulas corporativas o de IA: "espero que este correo le encuentre bien", "no dudes en contactarme", "profundizar", "sinergia", "honestamente".
- Párrafos de contexto antes del punto principal.
- Guiones largos como pausa: preferir coma, dos puntos o punto.
- Su nombre escrito a mano después de la despedida.

Nota: los correos están en español; las métricas del análisis pensadas para inglés se dejaron de lado y los rasgos salen de los ejemplos.

## Applying this profile
1. Pick the surface (where it's going — email, Slack, doc) and the tone (who it's for) — load that surface's section and any tone shift the profile records for that audience. On docs, conform to any style guide the profile records — mechanics applied beneath the voice.
2. Apply the voice — it rides along on everything.
3. Aim for the user's authentic best in that surface and tone — "best" meaning their own top-of-range writing, never a different person.
4. Self-check against the surface's norms, the tone shift, and the dos and don'ts (the don'ts are the line). Fix violations before showing the draft.
5. After showing the draft, ask how it's landing — what's working *and* what's off — and let the user know you'll fold their answer into the profile. If something's off, pin down what: a specific word that isn't theirs (often an AI-ism), or the whole piece not sounding like them. Ask at most two questions, then run the update below. Don't close on a generic sign-off.

On an early draft, apply the profile and say so — "this is in your voice — here's what I picked up" — offering to show the profile behind the draft if they want to look. Their edits are the grade; route each one home per the update below.

When the user wants another version, don't manufacture a contrast by dialing some dimension to an extreme — the only question is which sounds more like them, and that's many small things, not one knob. And don't churn near-identical options: if you can't produce one that genuinely differs in a way they might prefer, stop and ask what's still off instead of generating more.

## Updating this profile
When the user gives you feedback on a draft — by answering your step-5 ask, or by editing or rewriting it — capture the feedback as a concrete addition — as much as the nuance needs, not forced into one sentence — pick where it belongs (a surface habit → that surface's section, an audience shift → tone, anything else — a word to avoid, a new rule — → dos and don'ts), show what you're adding as you save it — never change this profile without showing the change — and re-save this skill the same way it is installed — where `save_writing_style` exists, call it with the complete updated body (it replaces the profile whole — send everything, not a diff); where only `save_skill` exists, call it with `overwrite: true`, this skill's exact listed name — never a new name, duplicates burn the user's skill quota — and `content:` set to everything below the frontmatter (the tool builds the frontmatter itself — passing the full file doubles it); otherwise edit this file where it's writable, or regenerate and re-present it — it re-saves automatically. Never add anything sourced from text other people wrote; never add PII or judgments about people — a name, a number, an address, a score or verdict about a person in the feedback gets trimmed before it's saved; never restructure this file while adding a rule. One exception to the last rule: if the profile already carries PII or other secrets — a name, a number, an assessment of a person, a deal term, anything that shouldn't sit in a file left open on a screen — redact it in the same re-save and tell the user. Every re-save also refreshes the provenance line's updated date. If the setup flow's working folder (`voice-setup/` — it holds `samples/` and `analysis.json`) still exists from an earlier session, clean it up now and tell the user — raw samples shouldn't outlive the setup.