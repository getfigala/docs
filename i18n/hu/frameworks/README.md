---
description: Next.js, Nuxt, React Router, Nitro vagy Astro keretrendszerrel készült appok telepítése a Figalán; minden útmutatót a keretrendszer aktuális verziójával ellenőriztünk.
updated: 2026-11-19
source: frameworks/README.md
source_hash: b37d278f5113eb08
translation: machine
---
# Keretrendszerek

Így telepíthetsz a Figalára egy JavaScript-keretrendszerrel készült appot. Minden útmutatót a keretrendszer
aktuális verziójával ellenőriztünk a Figalán, és a konfigurációja megegyezik a sablon konfigurációjával.

| Keretrendszer | Útmutató | Sablon |
|---|---|---|
| Next.js | [Útmutató](nextjs.md) | `nextjs` (Drizzle-lel és PostgreSQL-lel) |
| Nuxt | [Útmutató](nuxt.md) | `nuxt` |
| React Router (keretrendszer mód) | [Útmutató](react-router.md) | `react-router` |
| Nitro | [Útmutató](nitro.md) | `nitro` |
| Astro (szerveroldali renderelés) | [Útmutató](astro.md) | `astro` |

Bármelyiket telepítheted egy mappából az `npx figala deploy` paranccsal, vagy indulhatsz a sablonból a
`figala templates deploy <template> --repo <name>` paranccsal: ez létrehoz egy repót a GitHub-fiókodban, és telepíti.

Egy AI-ügynök, amely csak a `https://figala.dev/agents.md` címet kapta meg, 2026-11-19-én mindegyik appot 4–9 perc alatt telepítette
(286–508 másodperc); a felhasználó csak a belépési linket nyitotta meg, és két appnál egy-két kérdésre
válaszolt.
