# Vanguard Cyber Security - Enterprise Defenses (Lab 7)

A modular, highly secure multi-page web application prototype built for an enterprise cybersecurity firm. This architecture demonstrates framework template engineering, robust asset separation, and multi-route web server mapping.

---

## 📂 System Architecture & File Structure

The workspace deployment structure maps exactly to standard python web framework protocols:

* **`app.py`** - Core Python/Flask routing engine handling application execution and endpoint pathways.
* 📂 **`static/`**
    * **`style.css`** - Production stylesheet managing custom high-visibility variables, grid matrices, and dark-mode UI properties.
* 📂 **`templates/`**
    * **`base.html`** - Master structural blueprint containing the universal navbar skeleton and asset hooks.
    * **`home.html`** - Landing interface showcasing operational capability overviews.
    * **`services.html`** - Capability matrix built on fluid CSS Grid distribution columns.
    * **`contact.html`** - Secure user communication form intake container.

---

## 🚀 Execution & Deployment Manual

This platform is configured to run flawlessly across two deployment layers depending on machine permissions:

### Deployment Layer A: Client-Side Structural Review (Recommended)
To preview the operational layout without encountering local Windows network port blockages:
1. Access the local `/templates` folder.
2. Launch **`home.html`** directly inside any modern web browser interface.
3. Interact with the system nav-links to evaluate cross-page asset stability.

### Deployment Layer B: Live Flask Server Initialization
To spin up the dynamic micro-framework server backend:
1. Initialize a terminal engine inside the root `/vanguard_project` workspace.
2. Validate framework requirements: `pip install flask`
3. Deploy the network engine script: `python app.py`
4. Access the broadcast hub link printed in the terminal loop (Port `8080`).

---

## 🛠️ Engineered Capabilities
* **Dynamic Framework Mocking:** Utilizes inheritance blocks to load pages dynamically without duplicating heavy markup configurations.
* **Hardened Dark Theme Design:** Uses structural CSS Variables for precise color rendering and response mapping across display viewports.
* **Form Layout Control:** Styled intake nodes featuring micro-interaction hover patterns and active alert feedback loops.