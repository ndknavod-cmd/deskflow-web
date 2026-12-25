# DeskFlow Web (Office Remote Console)

Clean browser-based remote desktop inventory and launcher for **Wheel Masters (Pvt) Ltd** branches (Anuradhapura, Kandy, Vavuniya, Nuwarawewa, Abathenna).

## Publish on GitHub Pages
1. Create a new repository on GitHub (e.g. `deskflow-web`).
2. Upload the contents of this folder (`index.html`, `config.example.json`, `.github/workflows/deploy.yml`).
3. In GitHub: **Settings -> Pages -> Build and deployment -> Source: GitHub Actions**.
4. Push to `main` to publish.

## Connecting Real Remote Sessions
GitHub Pages hosts the UI only. To connect real devices:
- **Windows / Linux / macOS:** Deploy RustDesk OSS/Pro or MeshCentral agent and point session launch URLs to your relay/server.
- **Android / iOS:** Use MDM/enterprise support flows; iOS/iPadOS does not support general third-party remote UI control.
