# DashboardDP

A bookmark folder tells you where a link is. DashboardDP gives you a place to **use those links**: open a study workspace, check which references still work, or put a calendar, notes, and calculators beside the pages you visit every day.

**Build your own browser dashboard.** Use it as your new-tab page or open your pinned bookmarks, groups, and workspaces in the browser side panel without leaving the page you're on.

[**Download DashboardDP**](https://github.com/PraenaDP/DashboardDP/releases/latest) · [Installation guide](docs/MANUAL_INSTALACION.md) · [Screenshots](#screenshots)

Runs locally on desktop Brave, Chrome, and Edge. No DashboardDP account required. This distribution does not support Firefox.

![DashboardDP in light and dark mode](docs/images/inicio-claro-oscuro.png)

## Get started

1. Download `DashboardDP-1.11.6.zip` from the [latest release](https://github.com/PraenaDP/DashboardDP/releases/latest) and extract it to a permanent folder.
2. Open `brave://extensions`, `chrome://extensions`, or `edge://extensions`.
3. Turn on **Developer mode**, select **Load unpacked**, and choose the folder containing `manifest.json`.
4. Open a new tab and choose whether to import your browser bookmarks.

**Updating?** Download a full backup from **Settings → Data** first. Close dashboard tabs, replace the extension files in the same folder, and select **Reload** on the browser's extensions page. Do not uninstall the extension to update. See the [installation and recovery manual](docs/MANUAL_INSTALACION.md) for details.

## What makes DashboardDP different?

### Make your bookmarks the starting point, not the end

Build your own folders and pinned groups, switch between icon, list, and card views, and open related pages together as a workspace. Keep quick access in the browser side panel while you work, or use the full dashboard every time you open a new tab.

- **Save a page with a drag.** Select its address in the browser's URL bar and drag it onto the dashboard to open the bookmark form.
- **Bring browsers together.** Import bookmark HTML exports from different browsers into one library, then keep it in a single full JSON backup.
- **Keep your browser bookmarks in sync.** Enable optional **two-way sync** with a folder in your current browser. This is separate from importing bookmarks from other browsers; it does not require a DashboardDP cloud account.

### Find broken links and decide what to do

Run a bookmark audit and work through the results at your pace. Inspect a link, correct its title or URL, recheck it individually, or remove it yourself. DashboardDP saves the results and does not delete bookmarks automatically. A blocked or inconclusive check is not proof that a page is gone.

![Bookmark audit](docs/images/auditoria.png)

### Turn links and notes into a working project

Build a Kanban project around a YouTube course, organize an assignment's references, or create a resource collection for each subject. Add saved links and project notes, then track what you plan to read, watch, or finish. Keep standalone notes visible on demand, and reuse Markdown text in tools such as Obsidian without relying on a dedicated integration.

### Assemble the tools you want on your new tab

Create up to nine dashboard sidebars and decide which tools belong in each. Start with **1,309 catalog entries** spanning calculators, converters, maps, visual tools, and PhET simulations. Preview a widget before adding it.

Already found a public site with embeddable tools? Give DashboardDP the repository URL and use a **static HTML or dynamic scan** to discover supported embeds in bulk. Review matches and duplicates, resume interrupted searches, or add an individual HTTPS widget or iframe when you only need one.

![Widget library](docs/images/biblioteca-widgets.png)

### Bring your calendar and web search into the same space

Use a local calendar or connect Google Calendar or Microsoft 365. Switch from a yearly overview to an hourly agenda, optionally display country holidays, and keep local tasks separate from events. Search the web directly from the dashboard with your choice of supported search engines and turn on search suggestions only if you want them.

### Make it yours, from colors to code

Change the theme, background, fonts, views, and panel layouts in Settings. Want to go further? DashboardDP is open source: customize the CSS or add your own functionality in a fork. The extension and built-in help are available in English and Spanish.

## Documentation

- [User guide](docs/USER_GUIDE.md)
- [Installation, updates, and recovery](docs/MANUAL_INSTALACION.md)
- [Calendar integrations](INTEGRACIONES_CALENDARIO.md)
- [Privacy](PRIVACIDAD.md), [security](SECURITY.md), and [release validation](docs/VALIDACION_1.11.5.md)
- [Changelog](CHANGELOG.md) and [third-party notices](THIRD-PARTY-NOTICES.md)

Inside the extension, open **Settings → Help** for searchable step-by-step articles.

## Screenshots

<details><summary>View more screenshots</summary>

![Themes](docs/images/temas.png)
![Appearance settings](docs/images/ajustes-aspecto.png)
![Browser side panel](docs/images/panel-lateral.png)
![Bookmarks in card view](docs/images/favoritos-tarjetas.png)
![Bookmarks in list view](docs/images/favoritos-lista.png)
![Bookmarks in icon view](docs/images/favoritos-iconos.png)
![Groups and workspaces](docs/images/grupos-espacios.png)
![Notes](docs/images/notas.png)
![Widget importer](docs/images/importador.png)
![Repository reading setup](docs/images/configurar-lectura.png)
![Annual calendar](docs/images/calendario-anual.png)
![Daily calendar](docs/images/calendario-diario.png)
![Project board](docs/images/proyectos.png)
![Local tasks](docs/images/tareas-kanban.png)
![Built-in help](docs/images/ayuda.png)
![Bookmark audit](docs/images/auditoria.png)
![Trash](docs/images/papelera.png)

Screenshots use fictional data. Audit results shown here are simulated.

</details>

## Privacy and support

DashboardDP has no server of its own. Optional integrations and embedded tools contact their respective providers. Full backups are unencrypted and may contain personal data; store them privately and never attach them to public reports.

Report bugs or suggest improvements in [GitHub Issues](https://github.com/PraenaDP/DashboardDP/issues). Report vulnerabilities through [GitHub's private reporting channel](https://github.com/PraenaDP/DashboardDP/security/advisories/new).

Created by David ([PraenaDP](https://github.com/PraenaDP)). Licensed under [GPL-3.0-only](LICENSE.md). External services retain their own licenses and terms; see the [third-party notices](THIRD-PARTY-NOTICES.md).

[Buy me a coffee on Ko-fi](https://ko-fi.com/K8E42B9WDB/?hidefeed=true&widget=true&embed=true&preview=true) — optional support, with no features locked behind payment.
