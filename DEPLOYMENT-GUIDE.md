# 🚀 GUIDA RAPIDA - DEPLOYMENT SU GITHUB E CLOUDFLARE PAGES

## ✅ PREREQUISITI

Prima di iniziare, assicurati di avere:
- [ ] Un account GitHub ([registrati gratis qui](https://github.com/signup))
- [ ] Un account Cloudflare ([registrati gratis qui](https://dash.cloudflare.com/sign-up))
- [ ] Git installato sul tuo computer ([scarica qui](https://git-scm.com/downloads))

---

## 📦 PASSO 1: PREPARARE I FILE

1. **Scarica tutti i file del progetto** in una cartella sul tuo computer
2. **Apri il terminale/prompt dei comandi** nella cartella del progetto
   - **Windows**: Shift + Click destro nella cartella → "Apri finestra PowerShell qui"
   - **Mac**: Click destro nella cartella → "Nuovo Terminale nella cartella"
   - **Linux**: Click destro → "Apri nel terminale"

---

## 🐙 PASSO 2: CREARE REPOSITORY SU GITHUB

### A. Crea il Repository Online

1. Vai su [github.com](https://github.com)
2. Accedi con il tuo account
3. Clicca sul pulsante verde **"New"** (in alto a sinistra)
4. Compila il form:
   ```
   Repository name: hardware-academy
   Description: Sito web per software e tool gratuiti
   Public ✓
   NON selezionare "Add a README file"
   ```
5. Clicca su **"Create repository"**
6. **LASCIA APERTA QUESTA PAGINA** - ti servirà tra poco!

### B. Collega il Progetto Locale a GitHub

Nel terminale, nella cartella del progetto, esegui questi comandi **uno alla volta**:

```bash
# 1. Inizializza Git
git init

# 2. Aggiungi tutti i file
git add .

# 3. Crea il primo commit
git commit -m "Initial commit - Hardware Academy website"

# 4. Collega a GitHub (SOSTITUISCI "TUO-USERNAME" con il tuo username!)
git remote add origin https://github.com/TUO-USERNAME/hardware-academy.git

# 5. Rinomina il branch principale
git branch -M main

# 6. Carica i file su GitHub
git push -u origin main
```

**IMPORTANTE**: 
- Quando esegui `git push`, ti chiederà username e password
- Se hai l'autenticazione a due fattori, devi creare un **Personal Access Token**:
  1. Vai su GitHub → Settings → Developer settings → Personal access tokens
  2. Genera un nuovo token con permesso "repo"
  3. Usa il token al posto della password

### C. Verifica su GitHub

1. Ricarica la pagina del repository su GitHub
2. Dovresti vedere tutti i tuoi file!

---

## ☁️ PASSO 3: DEPLOYMENT SU CLOUDFLARE PAGES

### A. Crea il Progetto su Cloudflare

1. Vai su [dash.cloudflare.com](https://dash.cloudflare.com)
2. Accedi (o registrati se non hai un account)
3. Nel menu laterale sinistro, clicca su **"Workers & Pages"**
4. Clicca sul pulsante blu **"Create application"**
5. Clicca sulla tab **"Pages"**
6. Clicca su **"Connect to Git"**

### B. Connetti GitHub

1. Clicca su **"Connect GitHub"**
2. Una finestra popup ti chiederà di autorizzare Cloudflare
3. Clicca su **"Authorize Cloudflare Pages"**
4. Seleziona il repository **"hardware-academy"**
5. Clicca su **"Begin setup"**

### C. Configura il Build

Nella schermata di configurazione:

```
Project name: hardware-academy
Production branch: main

Build settings:
  Framework preset: None
  Build command: (LASCIA VUOTO)
  Build output directory: / 
```

6. Clicca sul pulsante blu **"Save and Deploy"**

### D. Attendi il Deployment

1. Vedrai una schermata con il progresso del deployment
2. Dopo 1-2 minuti apparirà: **"Success! Your site is live!"**
3. Il tuo sito sarà disponibile all'URL: `https://hardware-academy.pages.dev`

---

## 🎉 PASSO 4: VISITA IL TUO SITO!

1. Clicca sul link fornito da Cloudflare
2. Il tuo sito è online e accessibile da tutto il mondo! 🌍

**URL del tuo sito**: `https://hardware-academy.pages.dev`

---

## 🔄 COME AGGIORNARE IL SITO IN FUTURO

Ogni volta che vuoi modificare il sito:

1. **Modifica i file** nel tuo editor
2. **Apri il terminale** nella cartella del progetto
3. **Esegui questi comandi**:

```bash
# Aggiungi le modifiche
git add .

# Crea un commit con messaggio
git commit -m "Descrivi cosa hai modificato"

# Carica su GitHub
git push
```

4. **Cloudflare aggiornerà automaticamente** il sito in 1-2 minuti!

---

## 🆘 PROBLEMI COMUNI E SOLUZIONI

### "git: command not found"
**Soluzione**: Devi installare Git
- Vai su [git-scm.com/downloads](https://git-scm.com/downloads)
- Scarica e installa Git per il tuo sistema operativo
- Riavvia il terminale e riprova

### "Permission denied" quando fai push
**Soluzione**: Problemi con le credenziali
1. Vai su GitHub → Settings → Developer settings
2. Clicca su "Personal access tokens" → "Tokens (classic)"
3. Clicca su "Generate new token (classic)"
4. Seleziona "repo" scope
5. Copia il token generato
6. Quando fai push, usa il token al posto della password

### "Failed to deploy" su Cloudflare
**Soluzione**: Controlla la configurazione
1. Vai nella dashboard di Cloudflare Pages
2. Clicca sul progetto
3. Vai su "Settings" → "Builds & deployments"
4. Verifica che:
   - Framework preset: None
   - Build command: (vuoto)
   - Build output directory: /

### Il sito non si aggiorna
**Soluzione**: Forza un nuovo deployment
1. Vai nella dashboard di Cloudflare Pages
2. Clicca sul progetto
3. Tab "Deployments"
4. Clicca sui tre puntini → "Retry deployment"

---

## 💡 SUGGERIMENTI EXTRA

### Dominio Personalizzato

Se vuoi usare un tuo dominio (es: `miosito.com`):

1. Vai nel progetto Cloudflare Pages
2. Tab "Custom domains"
3. Clicca "Set up a custom domain"
4. Inserisci il tuo dominio
5. Segui le istruzioni per configurare il DNS

### Analitica del Sito

Per vedere quante persone visitano il sito:

1. Crea un account su [Google Analytics](https://analytics.google.com)
2. Crea una proprietà per il tuo sito
3. Copia il codice di tracking
4. Incollalo prima del tag `</head>` in ogni pagina HTML

### Backup

I tuoi file sono al sicuro su GitHub! Se perdi i file locali:

```bash
# Scarica di nuovo il progetto
git clone https://github.com/TUO-USERNAME/hardware-academy.git
```

---

## ✨ CONGRATULAZIONI!

Il tuo sito è online e professionale! 🎊

**Link utili**:
- 🐙 Repository GitHub: `https://github.com/TUO-USERNAME/hardware-academy`
- ☁️ Dashboard Cloudflare: `https://dash.cloudflare.com`
- 🌐 Sito Live: `https://hardware-academy.pages.dev`

---

**Hai bisogno di aiuto?** Crea un Issue su GitHub o contattami via email!

Buon lavoro! 🚀