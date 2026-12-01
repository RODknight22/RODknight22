<div align="center">

# Hi, I'm RODknight22 ♞

**IT Support & Systems · AI Automation · Cybersecurity**

*"The impediment to action advances action. What stands in the way becomes the way."*<br>
<sub>Marcus Aurelius, who never had to debug DNS</sub>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rodrigo-tar22)
[![Hack The Box](https://img.shields.io/badge/Hack_The_Box-111927?style=for-the-badge&logo=hackthebox&logoColor=9FEF00)](https://profile.hackthebox.com/profile/01a1d48c-1c46-7262-b50d-6edd3f77bab2)
[![Cybrary](https://img.shields.io/badge/Cybrary-1A1A2E?style=for-the-badge)](https://app.cybrary.it/profile/RODknight22)

<img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java"> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript"> <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git"> <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux"> <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js"> <img src="https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white" alt="MCP">

<sub>🇪🇸 Versión en español al final</sub>

</div>

## About

My day job is IT support and systems administration: networks, VLANs, Wi-Fi dead zones and the occasional printer that has chosen violence. Once the tickets are closed I switch sides and build software: full-stack apps, AI-driven automations and the tooling around them.

Three rules I work by:

- **Local-first.** Your data should live on your machine, not in someone else's cloud.
- **Automate, then understand.** If a task repeats, it gets a workflow. If it breaks, I want to know why.
- **Six hours to automate a five-minute task is a fair trade.** I will not be taking questions.

Next stop: cybersecurity. I'm training on Hack The Box and Cybrary, learning to break things on purpose instead of by accident.

<details>
<summary>📂 <b>Projects and what I'm up to</b></summary>

<br>

<details>
<summary>🚀 <b>Featured projects</b></summary>

<br>

**📚 [BookHub-API](https://github.com/RODknight22/BookHub-API)** · a REST API for your personal library

**Self-taught:** I learned backend development on my own by building this API, almost 100% by myself, from an empty `package.json` to the last endpoint.

- 10 endpoints: sign-up, login, profile, full book CRUD, import and recommendations
- Passwords hashed with bcrypt, routes protected with JWT, and a CRUD where each user only reaches their own books
- Book data validated with Zod before it reaches the create and update controllers, plus a central error handler
- Book import and recommendations through Google Books, with MongoDB as a fallback for recommendations
- Request logging with Winston (status, duration, user) and a Postman collection to try it all

`TypeScript` `Node.js` `Express 5` `MongoDB` `Mongoose` `JWT` `bcrypt` `Zod` `Winston` `Postman`

**💸 [appFinanzas](https://github.com/RODknight22/appFinanzas)** · local-first personal finance app

A personal finance app that runs entirely on your computer, built for people who earn in one currency and spend in another.

- Multi-currency accounts with historical exchange rates and real transfer costs
- Bank statement import (CSV / Excel) with automatic categorization and no duplicates
- Customizable dashboard, budgets with a monthly plan, savings goals, wishlist, debts and recurring payments
- New in v1.4: "good time to exchange?" alerts, transfer route comparison, recurring payment detection and bulk editing
- Ships as a Windows or Linux executable or a Docker image, with tests, CI and versioned releases

`React 19` `TypeScript` `Tailwind` `FastAPI` `SQLModel` `SQLite` `Docker` `PyInstaller`

**📰 [n8n-daily-briefing-ai](https://github.com/RODknight22/n8n-daily-briefing-ai)** · a newsletter that writes itself

An automated morning newsletter covering cybersecurity, AI and finance.

- Pulls 6 RSS feeds in parallel and has Google Gemini compile a structured HTML briefing
- Delivers over SMTP, so it works on a home lab with no OAuth callbacks
- Sends an alert email if any step fails; runs on Gemini's free tier at zero cost

`n8n` `Google Gemini` `SMTP` `RSS`

**🧹 [NEXØRA](https://github.com/RODknight22/nexora)** · Windows disk analyzer and cleaner (early stage)

A lightweight desktop app to see what is eating your disk and clean it safely through the Recycle Bin. The Tauri skeleton and CI are in place; the features come next.

`Tauri v2` `Rust` `React` `TypeScript`

**🧠 second-brain** · Obsidian + AI agents (private)

A knowledge system built on Obsidian and connected to AI coding agents through MCP. Voice recordings and web clippings go in; a linked, searchable wiki comes out.

`Obsidian` `MCP` `Node.js` `Python`

</details>

<details>
<summary>🛠️ <b>Skills</b></summary>

<br>

**Backend: what I know best, from BookHub API**<br>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"> <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js"> <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express"> <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB"> <img src="https://img.shields.io/badge/Mongoose-880000?style=flat-square&logo=mongoose&logoColor=white" alt="Mongoose"> <img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT"> <img src="https://img.shields.io/badge/bcrypt-4A5568?style=flat-square" alt="bcrypt"> <img src="https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white" alt="Zod"> <img src="https://img.shields.io/badge/Winston-231F20?style=flat-square" alt="Winston"> <img src="https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white" alt="Postman">

**Languages**<br>
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java"> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript"> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">

**Also used in my projects**<br>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"> <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite"> <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React"> <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">

**Systems & tools**<br>
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux"> <img src="https://img.shields.io/badge/Windows-0078D4?style=flat-square" alt="Windows"> <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git"> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"> <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">

**Automation & AI**<br>
<img src="https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white" alt="n8n"> <img src="https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Google Gemini"> <img src="https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white" alt="MCP">

</details>

<details>
<summary>📌 <b>Currently</b></summary>

<br>

- Just finished the core of **BookHub API**; next up, automated tests
- Next for **appFinanzas (v1.5)**: logging expenses from your phone as an installed app, and an English version
- Starting **NEXØRA**, a desktop app with Tauri
- Training in **offensive security** and network fundamentals
- Exploring **AI agents and MCP** as everyday working tools

</details>

</details>

---

<details>
<summary>🇪🇸 <b>Leer en español</b></summary>

<br>

<div align="center">

**Soporte IT y Sistemas · Automatización con IA · Ciberseguridad**

*"El obstáculo a la acción impulsa la acción. Lo que se interpone en el camino se convierte en el camino."*<br>
<sub>Marco Aurelio, que nunca tuvo que depurar un DNS</sub>

</div>

## Sobre mí

Mi trabajo es soporte IT y administración de sistemas: redes, VLANs, zonas sin Wi-Fi y alguna impresora que ha elegido la violencia. Cuando cierro los tickets cambio de bando y desarrollo software: aplicaciones full-stack, automatizaciones con IA y las herramientas que las rodean.

Tres reglas con las que trabajo:

- **Local primero.** Tus datos deben vivir en tu equipo, no en la nube de otro.
- **Automatizar y después entender.** Si una tarea se repite, se convierte en un flujo. Si falla, quiero saber por qué.
- **Seis horas para automatizar una tarea de cinco minutos es un trato justo.** No acepto preguntas.

Siguiente parada: ciberseguridad. Entreno en Hack The Box y Cybrary, aprendiendo a romper cosas a propósito y no por accidente.

<details>
<summary>📂 <b>Proyectos y en qué ando</b></summary>

<br>

<details>
<summary>🚀 <b>Proyectos destacados</b></summary>

<br>

**📚 [BookHub-API](https://github.com/RODknight22/BookHub-API)** · una API REST para tu biblioteca personal

**Aprendido por cuenta propia:** aprendí backend de forma autodidacta construyendo esta API, casi al 100% por mí mismo, desde un `package.json` vacío hasta el último endpoint.

- 10 endpoints: registro, login, perfil, CRUD completo de libros, importación y recomendaciones
- Contraseñas hasheadas con bcrypt, rutas protegidas con JWT y un CRUD en el que cada usuario solo accede a sus libros
- Datos de los libros validados con Zod antes de llegar a los controladores de crear y actualizar, y un manejador de errores central
- Importación y recomendaciones con Google Books, con MongoDB como respaldo en las recomendaciones
- Registro de peticiones con Winston (estado, duración, usuario) y colección de Postman para probarlo todo

`TypeScript` `Node.js` `Express 5` `MongoDB` `Mongoose` `JWT` `bcrypt` `Zod` `Winston` `Postman`

**💸 [appFinanzas](https://github.com/RODknight22/appFinanzas)** · finanzas personales en tu propio equipo

App de finanzas personales que funciona por completo en tu ordenador, pensada para quien cobra en una moneda y gasta en otra.

- Cuentas multidivisa con tipos de cambio históricos y el coste real de cada transferencia
- Importación de extractos bancarios (CSV / Excel) con categorización automática y sin duplicados
- Panel personalizable, presupuestos con plan del mes, metas de ahorro, lista de deseos, deudas y pagos fijos
- Novedades de la v1.4: aviso de buen momento para cambiar divisa, comparación de vías de envío, detección de pagos fijos y edición en lote
- Se distribuye como ejecutable de Windows o Linux o imagen de Docker, con tests, CI y versiones publicadas

`React 19` `TypeScript` `Tailwind` `FastAPI` `SQLModel` `SQLite` `Docker` `PyInstaller`

**📰 [n8n-daily-briefing-ai](https://github.com/RODknight22/n8n-daily-briefing-ai)** · un boletín que se escribe solo

Boletín matutino automatizado sobre ciberseguridad, IA y finanzas.

- Lee 6 feeds RSS en paralelo y Google Gemini compila un resumen estructurado en HTML
- Envía por SMTP, así que funciona en un home lab sin callbacks de OAuth
- Avisa por correo si algún paso falla; usa la capa gratuita de Gemini, con coste cero

`n8n` `Google Gemini` `SMTP` `RSS`

**🧹 [NEXØRA](https://github.com/RODknight22/nexora)** · analizador y limpiador de disco para Windows (fase inicial)

App de escritorio ligera para ver qué ocupa tu disco y limpiarlo con seguridad a través de la Papelera. El esqueleto de Tauri y el CI ya están; ahora tocan las funciones.

`Tauri v2` `Rust` `React` `TypeScript`

**🧠 second-brain** · Obsidian + agentes de IA (privado)

Sistema de conocimiento sobre Obsidian, conectado a agentes de IA mediante MCP. Entran grabaciones de voz y recortes web; sale una wiki enlazada y consultable.

`Obsidian` `MCP` `Node.js` `Python`

</details>

<details>
<summary>🛠️ <b>Habilidades</b></summary>

<br>

**Backend: lo que más domino, de BookHub API**<br>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"> <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js"> <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express"> <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB"> <img src="https://img.shields.io/badge/Mongoose-880000?style=flat-square&logo=mongoose&logoColor=white" alt="Mongoose"> <img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT"> <img src="https://img.shields.io/badge/bcrypt-4A5568?style=flat-square" alt="bcrypt"> <img src="https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white" alt="Zod"> <img src="https://img.shields.io/badge/Winston-231F20?style=flat-square" alt="Winston"> <img src="https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white" alt="Postman">

**Lenguajes**<br>
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java"> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript"> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">

**También usado en mis proyectos**<br>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"> <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite"> <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React"> <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">

**Sistemas y herramientas**<br>
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux"> <img src="https://img.shields.io/badge/Windows-0078D4?style=flat-square" alt="Windows"> <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git"> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"> <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">

**Automatización e IA**<br>
<img src="https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white" alt="n8n"> <img src="https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Google Gemini"> <img src="https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white" alt="MCP">

</details>

<details>
<summary>📌 <b>Ahora mismo</b></summary>

<br>

- Recién terminado lo principal de **BookHub API**; lo siguiente, pruebas automatizadas
- Lo próximo en **appFinanzas (v1.5)**: anotar gastos desde el móvil como app instalada, y versión en inglés
- Empezando **NEXØRA**, una app de escritorio con Tauri
- Formándome en **seguridad ofensiva** y fundamentos de redes
- Explorando **agentes de IA y MCP** como herramientas de trabajo diarias

</details>

</details>

</details>
