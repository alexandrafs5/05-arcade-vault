# Arcade Vault

Plataforma web para jugar juegos arcade clásicos en el navegador y competir por el puntaje más alto en tablas de clasificación reales.

**Demo:** https://arcade-vault-omega-ten.vercel.app

## Qué tiene

- **5 juegos jugables:** Asteroids, Tetris, Arkanoid, Snake y Frogger. Cada uno corre sobre su propio motor en canvas, sin frameworks de juegos.
- **Tablas de clasificación reales** por juego y un salón de la fama, guardadas en Supabase (sin datos falsos).
- **Cuentas de usuario:** registro con correo y contraseña, inicio de sesión con Google y GitHub, y recuperación de contraseña. También se puede jugar como invitado.
- **Skins** por juego (clásico, neón y retro), con cambio en vivo sin reiniciar la partida.
- **Controles táctiles:** un gamepad en pantalla para jugar desde el celular.
- **Formulario de contacto** con envío de correo por Resend.

## Stack

Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS v4 · Supabase (Postgres, Auth, RLS) · Resend

## Cómo está hecho

El proyecto sigue **Spec Driven Design**: cada funcionalidad empieza como una especificación en [`specs/`](specs/) y se implementa paso a paso, con una rama y un pull request por spec. Las specs cubren desde las primeras pantallas hasta la integración con Supabase, la autenticación, la seguridad y la medición de rendimiento de los juegos.

- **Motores de juego desacoplados:** cada juego vive en `lib/games/<id>/` y expone la misma interfaz (`start`, `stop`, `setPaused`, `restart`). La interfaz del jugador no cambia al agregar un juego nuevo.
- **Base de datos con migraciones versionadas** en `supabase/migrations/` y políticas RLS: lectura pública, y los puntajes solo se insertan como invitado o como el usuario dueño.
- **Seguridad:** cabeceras HTTP en `next.config.ts`, protección de redirecciones y respuestas 404 para rutas que suelen buscar los escáneres.
- **Rendimiento:** costo por cuadro medido con Playwright, con el objetivo de menos de 8 ms por cuadro con el CPU limitado a 4×.

Desarrollado con Claude Code durante el curso de Claude Code de DevTalles, usando las skills de [Klerith/fernando-skills](https://github.com/Klerith/fernando-skills).

## Correr en local

```bash
npm install
cp .env.example .env.local   # llena las variables de Supabase y Resend
npm run dev                   # http://localhost:3000
```
