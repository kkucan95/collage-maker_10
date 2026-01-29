# Deployment Anleitung

## 📦 Dateien für Upload

Du brauchst diese Dateien:
- `index.html` (die Haupt-App)
- `README.md` (Dokumentation)
- `vercel.json` (Vercel Konfiguration)
- `.gitignore` (Optional, für Git)

## 🚀 Deployment auf Vercel

### Variante 1: Vercel CLI (Terminal)

1. **Vercel CLI installieren:**
```bash
npm install -g vercel
```

2. **In den Projekt-Ordner navigieren:**
```bash
cd dein-projekt-ordner
```

3. **Deployen:**
```bash
vercel
```

4. Folge den Anweisungen im Terminal
5. Fertig! Du bekommst eine URL wie: `https://dein-projekt.vercel.app`

### Variante 2: Vercel Dashboard (Browser)

1. Gehe zu [vercel.com](https://vercel.com)
2. Melde dich an (mit GitHub, GitLab oder E-Mail)
3. Klicke auf **"Add New Project"**
4. Wähle **"Import Git Repository"** ODER **"Deploy from Template"**

#### Option A: Mit GitHub
1. Verbinde dein GitHub Repository
2. Wähle das Repository aus
3. Klicke auf **"Deploy"**
4. Fertig! ✅

#### Option B: Ohne GitHub (Drag & Drop)
1. Klicke auf **"Import Project"**
2. Wähle **"Continue with"** → **"Deploy from GitHub/GitLab"**
3. Oder nutze die **Drag & Drop** Option
4. Ziehe alle Dateien in den Upload-Bereich
5. Klicke auf **"Deploy"**

## 📁 GitHub Repository erstellen

### Option 1: GitHub Desktop
1. Öffne GitHub Desktop
2. **File** → **New Repository**
3. Name: `collage-maker-pro`
4. Wähle den Ordner mit deinen Dateien
5. **Create Repository**
6. **Publish Repository** (auf GitHub hochladen)

### Option 2: Git Terminal
```bash
# Im Projekt-Ordner
git init
git add .
git commit -m "Initial commit - Collage Maker Pro"

# GitHub Repository erstellen (auf github.com)
# Dann:
git remote add origin https://github.com/DEIN-USERNAME/collage-maker-pro.git
git push -u origin main
```

### Option 3: GitHub.com (Web Interface)
1. Gehe zu [github.com](https://github.com)
2. Klicke auf **"+"** → **"New repository"**
3. Name: `collage-maker-pro`
4. **Create repository**
5. Folge den Anweisungen zum Hochladen der Dateien

## 🔗 Nach dem Deployment

Du bekommst eine URL wie:
- Vercel: `https://collage-maker-pro.vercel.app`
- GitHub Pages: `https://dein-username.github.io/collage-maker-pro`

Diese URL kannst du dann:
- ✅ Als Lesezeichen auf deinem iPhone speichern
- ✅ Mit anderen teilen
- ✅ Auf jedem Gerät öffnen

## 📱 Als App auf iPhone speichern

1. Öffne die Vercel-URL in Safari
2. Tippe auf das **"Teilen"** Symbol
3. Scrolle runter und wähle **"Zum Home-Bildschirm"**
4. Gib einen Namen ein (z.B. "Collage Pro")
5. Fertig! Du hast jetzt ein App-Icon auf deinem Home-Screen 🎉

## 🔄 Updates deployen

### Mit Vercel CLI:
```bash
vercel --prod
```

### Mit GitHub:
1. Ändere die Dateien
2. Commit & Push zu GitHub
3. Vercel deployed automatisch! ✅

## ⚙️ Vercel Einstellungen (Optional)

In deinem Vercel Dashboard kannst du:
- Custom Domain hinzufügen
- Umgebungsvariablen setzen
- Analytics aktivieren
- Build-Settings anpassen

Aber für diese App brauchst du nichts davon - sie funktioniert sofort! 🚀
