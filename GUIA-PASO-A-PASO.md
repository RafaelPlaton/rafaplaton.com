# Portafolio público en Cloudflare — guía paso a paso

Dominio registrado el 2026-12-18: **rafaplaton.com** en Cloudflare Registrar ($11.17, vigencia hasta el 2027-12-18, auto-renew activado). Objetivo: landing + deck, con el código en un repo público de
GitHub y despliegue automático en Cloudflare. Costo base: solo el dominio
(aprox. 11 USD/año en `.com`); el hosting estático es gratis.

## 0. Decisiones antes de pagar

- [ ] Nombre del dominio: marca personal (`tunombre.com` / `.dev` / `.me`)
      o nombre de proyecto. Para portafolio, marca personal envejece mejor.
- [ ] Revisa SIEMPRE precio de registro **y de renovación**. Hay extensiones
      baratas el primer año que renuevan 3-5x (ej. `.online`).
- [ ] Evita `.ai` y `.io` para empezar: renuevan carísimo (~50-80 USD/año).
- [ ] Si el nombre exacto está tomado o es "premium", cambia el nombre,
      no pagues premium.

Referencia de precios en Cloudflare Registrar (verificar en el dashboard,
cambian con la tarifa del registro): `.com` ~11.17 USD/año,
`.dev` ~8.20 el primer año / 12.20 renovación, `.me` ~16.56 USD/año.
Cloudflare vende a costo, sin margen, así que registro y renovación suelen
ser iguales o cercanos.

## 1. Cuentas (15 min)

- [ ] Cuenta de GitHub (si no tienes): github.com → Sign up.
      Activa 2FA en Settings → Password and authentication.
- [ ] Cuenta de Cloudflare: dash.cloudflare.com → Sign up (plan Free).
      Activa 2FA en My Profile → Authentication.
- [ ] Usa un correo personal que controles a largo plazo en ambas,
      no el del trabajo: el dominio es tuyo, no del banco.

## 2. Comprar el dominio en Cloudflare

1. En el dashboard de Cloudflare: **Domain Registration → Register Domains**.
2. Busca el nombre y elige la extensión.
3. Antes de pagar verifica: precio de renovación, que no diga "premium",
   WHOIS privacy incluida (en Cloudflare viene activada) y auto-renew ON.
4. Paga con tu tarjeta. El dominio queda en tu cuenta y su DNS ya vive
   en Cloudflare, que es justo lo que Workers necesita.

No compres extras que te ofrezca el flujo (hosting, correo, certificados):
el HTTPS lo da Cloudflare gratis y el correo se puede agregar después.

## 3. Repo público en GitHub

1. GitHub → **New repository**: nombre corto (ej. `portafolio`), **Public**,
   sin README inicial (este kit ya trae uno).
2. Sube el contenido de esta carpeta (arrastrar archivos en
   "uploading an existing file" funciona para empezar; luego aprendes git).
3. Regla de oro: repo público = todo el mundo lo ve, para siempre,
   incluso si después lo borras. Nada de claves, `.env`, datos del banco,
   clientes, ni decks internos. Ver `AGENTS.md`.

## 4. Conectar Cloudflare con GitHub (despliegue automático)

Cloudflare hoy recomienda **Workers** (con static assets) para proyectos
nuevos; **Pages** sigue funcionando pero ya no recibe funciones nuevas.
Como tu dominio estará en Cloudflare, Workers es la ruta correcta y te
deja crecer a APIs/agentes después sin migrar.

1. Cloudflare → **Workers & Pages → Create application**.
2. Elige importar/conectar un repositorio de Git y autoriza GitHub
   (dale acceso solo al repo del portafolio, no a todos).
3. Selecciona el repo. Este kit ya trae `wrangler.jsonc`, que le dice a
   Cloudflare que sirva la carpeta `site/` tal cual: sin build command.
4. Deploy. Obtienes una URL tipo `portafolio.<tu-cuenta>.workers.dev`.
5. Cada `push` a la rama principal redespliega solo. Las ramas/PRs generan
   URLs de preview para revisar antes de publicar.

Si el dashboard te empuja a Pages en vez de Workers, también sirve:
build command vacío y output directory = `site`. Mándame captura de la
pantalla en la que estés y te digo exactamente qué poner.

## 5. Conectar tu dominio

1. En tu Worker: **Settings → Domains & Routes → Add → Custom domain**.
2. Agrega el dominio raíz (`tunombre.com`) y también `www.tunombre.com`.
3. Cloudflare crea los registros DNS y el certificado HTTPS solo.
   Puede tardar unos minutos en propagar.
4. Deja una sola versión como principal y redirige la otra
   (regla de redirección `www` → raíz, o al revés).

## 6. Landing + deck

- Landing: `site/index.html` (edita textos marcados `[COMPLETAR]`).
- Deck: `site/deck/index.html` es una presentación HTML simple
  (flechas ← → para avanzar). Alternativa: sube un PDF a
  `site/deck/deck.pdf` y enlázalo desde la landing.
- Publicar un cambio = editar → commit → push. Nada más.

## 7. Suscripción de IA (los 20 USD)

No es necesaria para que el sitio exista; es para programar con ayuda.
Con **una** basta para empezar:

- **Claude Pro (Anthropic, ~20 USD/mes)**: habilita Claude Code, que ya
  tienes instalado sin usar. Bueno para trabajar directo sobre el repo.
- **ChatGPT Plus (OpenAI, ~20 USD/mes)**: habilita Codex, similar idea.

Elige una, úsala un mes en el repo real y luego decides. No pagues las dos
desde el día uno.

## 8. Después (cuando ya esté vivo)

- [ ] Cloudflare Web Analytics (gratis) para ver visitas.
- [ ] Email Routing de Cloudflare si quieres `hola@tudominio.com`
      reenviado a tu correo personal, sin pagar buzón.
- [ ] Cada proyecto de la clase = una sección o subpágina con su deck.
- [ ] Revisa una vez al año: auto-renew del dominio y método de pago.

## Presupuesto total

| Concepto | Costo |
|---|---|
| Dominio `.com` en Cloudflare | ~11 USD/año |
| Hosting (Workers static assets, plan Free) | 0 |
| HTTPS | 0 |
| GitHub público | 0 |
| Suscripción IA (opcional, una) | ~20 USD/mes |
