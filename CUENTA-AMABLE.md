# Cuenta Amable: el mismo usuario en todas las apps y en todos los aparatos

Decidido por Gustavo el 6-11-2026 («camino 2»).

Dominio propio **amableapp.com** (comprado 1-1-2027): calendar.amableapp.com = Amable Calendar, meta.amableapp.com = Amable Meta. De momento son redirecciones 302 a las direcciones de antes; la mudanza completa la hacen DeepSeek (Calendar) y ChatGPT (Meta).

## La regla
**La Cuenta Amable es la cuenta de Google de la persona.** Google da a cada cuenta un número fijo (`sub`), igual en todas
las apps y en todos los aparatos. El registro diario y Grow Panel identifican a la persona por ese número, así que:
- entra con «Continuar con Google» en cualquier app o en Grow Panel → es la misma persona en todas;
- móvil y PC ven lo mismo, sin claves ni códigos.

Hoy cada app tiene su propio sistema de cuentas:

| App | Cuentas | ¿Google? |
|---|---|---|
| Amable Calendar | Firebase `equilibra-6aff8` | sí («Continuar con Google») |
| Amable Fit | Firebase `app-unbreakable` | sí |
| Amable PC | Worker propio `amable-pc-api` | sí («Continuar con Google») |
| Amable Meta | Worker propio `metas-amables-api` | por confirmar |
| Grow Panel | ninguna → «Entrar con Google» (usa el proyecto Firebase de Amable Calendar, que admite gcalabro12.github.io y amable-calendar.practicaintegral.com; calendar.amableapp.com aún no: lo añade DeepSeek en su Fase 1) |

No hace falta mover las cuentas de cada app: basta con que todas reconozcan el mismo `sub` de Google.

## Fases
1. **Registro diario con Google** (Grow Panel, este chat):
   - El Worker `registro-diario` acepta, además de la clave, un token de Firebase (de `equilibra-6aff8` o `app-unbreakable`)
     de una persona que entró con Google. Lo verifica de verdad (firma RS256 con las claves públicas de Google, `aud`, `iss`, `exp`)
     y guarda sus números bajo `google:<sub>`.
   - `POST /vincular`: une la clave que ya usaba ese navegador con su cuenta de Google y pasa sus datos. Desde entonces, lo que
     llegue con esa clave va a su cuenta. Así las apps que ya envían con clave (PC 2.55, Life 3.54, Fit 2.25) siguen funcionando.
   - Grow Panel: botón «Entrar con Google» en «Mi registro diario». Al entrar, vincula sola la clave del navegador y enseña
     el registro de la cuenta: el mismo en el móvil y en el PC.
2. **Apps con Firebase + Google (Life, Fit):** envían con su token de Firebase en vez de la clave. Funciona en cualquier aparato
   donde la persona haya entrado con Google, también en las apps instaladas.
3. **Apps con Worker propio (PC, Meta):** su Worker guarda el `sub` de Google al entrar y lo usa para enviar al registro
   (por ejemplo, reenviando el token de Google o con una firma entre Workers). Se decide con sus chats.
4. **«Mismo nivel» dentro de cada app:** es la sincronización en la nube de cada app con su cuenta. Cada chat revisa que,
   entrando con Google, sus datos sean los mismos en el móvil y en el PC.

## Regla actual (Gustavo, 6-11-2026): «Unir con Google», sin cambiar de cuenta
- Nadie tiene que cambiar de cuenta ni entrar en todas las apps con el mismo Gmail. Cada persona sigue con su cuenta de
  siempre en cada app (usuario y contraseña, otro correo, lo que tenga), con todos sus datos.
- Cada app ofrece UNA vez «Unir con Google»: une a la cuenta actual el Gmail que la persona usa en Grow Panel
  (`GrowPanel.correo()` / «#gpcorreo=», como pista de login). No crea otra cuenta ni mueve datos.
  - Apps con Firebase (Life, Fit, Flow): `currentUser.linkWithPopup(new GoogleAuthProvider())` → mismo uid y datos; desde
    entonces su token lleva `firebase.identities["google.com"]` y el registro lo acepta.
  - Apps con servidor propio (PC, Meta): `POST /unir-google` guarda el `google_sub` en la cuenta actual; `/yo` devuelve
    `registro` = SHA-256 de «google:»+sub.
- Texto obligatorio, muy claro: «Une tu cuenta a tu Gmail (<correo>). Sigues en tu misma cuenta, con todos tus datos: no
  cambias de cuenta ni pierdes nada. Solo sirve para ver tus números en Grow Panel.» Botón: «Unir con Google».
- Solo se pide si Grow Panel no reconoce la cuenta (registro:"" / 401 «no está unida a Google») y la persona usa Grow Panel.
- Lo único que tiene que coincidir es el Gmail unido: el mismo que usa en Grow Panel.

## Cómo aseguramos que es la misma persona
- En todas las apps, **«Continuar con Google» es la forma principal de entrar** (primer botón).
- El registro solo acepta identidades verificadas por Google (nunca un correo escrito a mano).
- Si alguien entró con correo y contraseña en una app, esa app le propone «Unir con tu cuenta de Google».

## Varios Gmail de la misma persona (desde Grow Panel v1.37 y Worker 22:00)
- Grow Panel → Ajustes → Tu cuenta → «Otros Gmail que usas en tus apps» → «+ Añadir otro Gmail»: la persona entra en ese
  otro Gmail (así demuestra que es suyo) y el registro lo apunta como suyo (tabla alias_google). Lo que llegue con ese Gmail
  va a la persona principal, y lo ya enviado se pasa. Sirve para cualquier persona y para cualquier app (también Amable Fit,
  donde solo se entra con Google y no se puede unir un segundo Gmail).
