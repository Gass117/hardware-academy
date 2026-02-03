# Hardware Academy - Software & Tool Utili

Sito web moderno e responsive per la condivisione di software e tool gratuiti per informatica e tecnologia.

## 🚀 Caratteristiche

- **Design Moderno e Responsive**: Perfettamente ottimizzato per desktop, tablet e smartphone
- **Rubrica Tool**: Oltre 15 software e tool organizzati per categoria (programmazione, grafica, video, sicurezza, produttività)
- **Ricerca e Filtri**: Sistema di ricerca avanzato e filtri per categoria
- **Pagina Corsi Udemy**: Sezione dedicata ai corsi completi di informatica
- **Animazioni Fluide**: Effetti hover, transizioni e animazioni moderne
- **SEO Optimized**: Meta tags e struttura ottimizzata per i motori di ricerca
- **Performance**: Caricamento veloce e ottimizzato

## 📁 Struttura del Progetto

```
hardware-academy/
├── index.html          # Homepage
├── rubrica.html        # Pagina con tutti i tool
├── corsi.html          # Pagina corsi Udemy
├── styles.css          # Stili personalizzati e animazioni
├── script.js           # Funzionalità JavaScript
└── README.md           # Questo file
```

## 🛠️ Tecnologie Utilizzate

- **HTML5**: Struttura semantica e accessibile
- **Tailwind CSS**: Framework CSS utility-first via CDN
- **JavaScript Vanilla**: Nessuna dipendenza, codice pulito
- **Font Awesome**: Icone professionali
- **Google Fonts**: Font ottimizzati

## 📝 Come Modificare il Contenuto

### Aggiungere un Nuovo Tool nella Rubrica

1. Apri `rubrica.html`
2. Cerca `<!-- Tools Grid -->` 
3. Copia una card esistente e modifica:
   - Immagine (`src` dell'`<img>`)
   - Categoria (`data-category` del div principale)
   - Titolo, descrizione e rating
   - Link al tutorial e download

```html
<div class="tool-card" data-category="CATEGORIA">
    <div class="bg-white rounded-xl overflow-hidden shadow-lg hover:shadow-2xl transition duration-300">
        <!-- Contenuto della card -->
    </div>
</div>
```

### Modificare i Corsi Udemy

1. Apri `corsi.html`
2. Cerca la sezione `<!-- Courses Section -->`
3. Modifica titoli, descrizioni, prezzi e link

### Personalizzare i Colori

Nel file `styles.css` puoi modificare i colori principali. I colori Tailwind possono essere modificati inline negli HTML.

## 🚀 Deployment su GitHub e Cloudflare Pages

### Passo 1: Creare un Repository su GitHub

1. Vai su [github.com](https://github.com) e accedi
2. Clicca su "New repository" (pulsante verde in alto a destra)
3. Compila i campi:
   - **Repository name**: `hardware-academy` (o il nome che preferisci)
   - **Description**: "Sito web per software e tool gratuiti"
   - **Public/Private**: Scegli Public
   - ✅ NON selezionare "Add a README file"
4. Clicca su "Create repository"

### Passo 2: Preparare il Progetto Localmente

Apri il terminale nella cartella del progetto ed esegui:

```bash
# Inizializza Git
git init

# Aggiungi tutti i file
git add .

# Crea il primo commit
git commit -m "Initial commit - Hardware Academy website"

# Collega il repository remoto (sostituisci USERNAME con il tuo username GitHub)
git remote add origin https://github.com/USERNAME/hardware-academy.git

# Pusha i file su GitHub
git branch -M main
git push -u origin main
```

**Nota**: Ti verrà chiesto di inserire username e password GitHub. Se usi l'autenticazione a due fattori, dovrai creare un [Personal Access Token](https://github.com/settings/tokens).

### Passo 3: Deployment su Cloudflare Pages

1. **Accedi a Cloudflare**
   - Vai su [dash.cloudflare.com](https://dash.cloudflare.com)
   - Accedi o crea un account gratuito

2. **Crea un Nuovo Progetto**
   - Nel menu laterale, clicca su "Workers & Pages"
   - Clicca su "Create application"
   - Seleziona la tab "Pages"
   - Clicca su "Connect to Git"

3. **Connetti GitHub**
   - Clicca su "Connect GitHub"
   - Autorizza Cloudflare ad accedere ai tuoi repository
   - Seleziona il repository `hardware-academy`
   - Clicca su "Begin setup"

4. **Configura il Deploy**
   - **Project name**: `hardware-academy` (verrà usato per l'URL)
   - **Production branch**: `main`
   - **Build settings**: 
     - Framework preset: `None`
     - Build command: (lascia vuoto)
     - Build output directory: `/` (root)
   - Clicca su "Save and Deploy"

5. **Attendi il Deploy**
   - Cloudflare Pages inizierà automaticamente il deployment
   - Dopo 1-2 minuti, il sito sarà online!
   - L'URL sarà: `https://hardware-academy.pages.dev`

### Passo 4: Configurare un Dominio Personalizzato (Opzionale)

1. Nella dashboard di Cloudflare Pages, vai al tuo progetto
2. Clicca su "Custom domains"
3. Clicca su "Set up a custom domain"
4. Inserisci il tuo dominio (es: `hardwareacademy.com`)
5. Segui le istruzioni per configurare il DNS

## 🔄 Aggiornare il Sito

Ogni volta che vuoi aggiornare il sito:

```bash
# Modifica i file nel tuo editor

# Aggiungi le modifiche
git add .

# Crea un commit con un messaggio descrittivo
git commit -m "Aggiunti nuovi tool nella rubrica"

# Pusha su GitHub
git push
```

Cloudflare Pages rileverà automaticamente le modifiche e aggiornerà il sito in 1-2 minuti! ✨

## 📱 Preview del Sito

Il sito sarà accessibile a:
- **URL Cloudflare**: `https://hardware-academy.pages.dev`
- **URL personalizzato** (se configurato): `https://tuodominio.com`

## 🐛 Risoluzione Problemi

### Il sito non si aggiorna su Cloudflare
- Vai nella dashboard di Cloudflare Pages
- Clicca su "Deployments"
- Verifica lo stato del deployment
- Se necessario, clicca su "Retry deployment"

### Errore durante il push su GitHub
- Verifica di aver configurato correttamente le credenziali Git
- Assicurati di avere i permessi sul repository
- Usa un Personal Access Token se hai l'autenticazione a due fattori

### Le immagini non si caricano
- Verifica che gli URL delle immagini siano corretti
- Assicurati che le immagini siano accessibili pubblicamente

## 💡 Suggerimenti

- **Backup**: GitHub funge da backup automatico del tuo sito
- **Versioning**: Ogni commit è una "fotografia" del sito in quel momento
- **Collaborazione**: Puoi invitare altri collaboratori su GitHub
- **Analytics**: Aggiungi Google Analytics per monitorare il traffico
- **Performance**: Cloudflare CDN garantisce caricamento veloce in tutto il mondo

## 📧 Supporto

Per problemi o domande:
- **GitHub Issues**: Crea un issue nel repository
- **Email**: Inserisci qui la tua email

## 📄 Licenza

Questo progetto è di tua proprietà. Puoi modificarlo e distribuirlo liberamente.

---

**Creato con ❤️ per Hardware Academy**

🚀 Buon deployment!