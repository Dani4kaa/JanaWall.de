# Jana Wall Fotografie - Website

Eine moderne, responsive Portfolio-Website für Jana Wall, professionelle Hochzeitsfotografin aus Bremen.

## 📋 Inhaltsverzeichnis

- [Überblick](#überblick)
- [Features](#features)
- [Projektstruktur](#projektstruktur)
- [Verwendete Technologien](#verwendete-technologien)
- [Installation & Verwendung](#installation--verwendung)
- [Seiten & Sektionen](#seiten--sektionen)
- [Dateistruktur](#dateistruktur)
- [Todo-Liste](#-todo-liste)

---

## 🎯 Überblick

Die JanaWall-Website ist eine professionelle Portfolio-Website, die Jana Walls Hochzeitsfotografie-Arbeiten präsentiert. Die Website bietet ein elegantes Design mit modernen Web-Technologien und ist vollständig responsive für alle Geräte optimiert.

---

## ✨ Features

- **Responsive Design**: Optimiert für Desktop, Tablet und Smartphone
- **Hero-Slideshow**: Automatische Bildergalerie im Hero-Bereich mit SVG-Textanzeige
- **Portfolio-Section**: Interaktive Portfolio mit Navigation zwischen Bildern
- **Navbar mit dynamischem Theming**: Navbar-Farbe ändert sich basierend auf Scroll-Position
- **Kontaktformular**: Formular mit automatischer E-Mail-Versendung (FormSubmit.co)
- **Feedback-Sektion**: Kundenbewertungen und Testimonials
- **Instagram-Integration**: Feed-Anzeige von Instagram-Bildern
- **Lazy Loading**: Bilder werden optimiert geladen für bessere Performance
- **CSS-Animationen**: Sanfte Übergänge und Animationen
- **SEO-optimiert**: Meta-Tags, strukturiertes HTML

---

## 🛠 Verwendete Technologien

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Framework**: Bootstrap 5.3.2
- **Fonts**: Google Fonts (Cormorant Garamond, Poppins)
- **Icons**: Benutzerdefinierte Icon-Assets
- **Form Handling**: FormSubmit.co (PHP-Backend)
- **Build/Deployment**: Statische HTML-Website

---

## 📁 Projektstruktur

```
JanaWall-main/
├── index.html                    # Hauptseite mit allen Sektionen
├── datenschutz.html             # Datenschutzerklärung
├── impressum.html               # Impressum
├── instagram-feed.php           # PHP-Backend für Instagram-Integration
├── style.css                    # Hauptstil-Datei
├── README.md                    # Diese Datei
│
├── assets/
│   ├── bilder/
│   │   ├── Hero/                # Hero-Slideshow Bilder
│   │   ├── Portfolio/           # Portfolio-Galeriebilder
│   │   ├── logoneu.png          # Logo
│   │   ├── logoneublack.png     # Logo (schwarz)
│   │   ├── about.jpg            # About-Sektion Bilder
│   │   ├── about_3.jpeg         # About-Sektion Bild
│   │   ├── arbeit4.jpg          # About-Sektion Bild
│   │   ├── hero_text.svg        # Hero-Text (SVG)
│   │   ├── portfolie.png        # Portfolio-Überschrift
│   │   ├── liebevolle-worte.png # Feedback-Überschrift
│   │   ├── follow_me.svg        # Instagram-Überschrift
│   │   └── *.png                # Social Media Icons
│   └── fonts/                   # Lokale Font-Dateien (optional)
│
└── js/
    ├── main.js                  # Hauptscript mit Scroll-Events
    ├── feedback.js              # Feedback-Verwaltung
    ├── feedback-display.js      # Feedback-Anzeige
    ├── config.js                # Konfiguration
    └── instagram-feed.js        # Instagram-Integration
```

---

## 🚀 Installation & Verwendung

### Lokal testen:
1. Dateiensystem-Explorer öffnen
2. Im Ordner `JanaWall-main` den `index.html` mit dem Browser öffnen

### Auf Server deployen:
1. Alle Dateien auf den Webserver hochladen
2. Sicherstellen, dass PHP aktiviert ist (für `instagram-feed.php`)
3. E-Mail-Konfiguration in den JavaScript-Files überprüfen (Formular-Versand)

---

## 📄 Seiten & Sektionen

### index.html - Hauptseite

| Sektion | ID | Beschreibung |
|---------|-------|-------------|
| **Header/Navbar** | `header` | Feste Navigationsleiste oben, dynamische Farbgebung |
| **Hero** | `#home` | Slideshow mit animierten Bildern und SVG-Text |
| **About Me 1** | `#about` | Erste About-Sektion mit Intro-Text und Bildern |
| **About Me 2** | `#about2` | Zweite About-Sektion mit detaillierten Infos |
| **About Me 3** | `#about3` | Dritte About-Sektion - weitere Infos |
| **About Me 4** | `#about4` | Vierte About-Sektion mit Abschlussbild |
| **Portfolio** | `#portfolio` | Interaktive Bildergalerie mit Navigation |
| **Kontakt** | `#contact` | Kontaktformular |
| **Feedback** | `#feedback` | Kundenbewertungen/Testimonials |
| **Instagram** | `#Instagram` | Instagram-Feed Integration |
| **Footer** | `footer` | Fußzeile mit Links und Social Media |

### Weitere Seiten

- **datenschutz.html**: Datenschutzerklärung
- **impressum.html**: Impressum und rechtliche Informationen

---

## 🎨 CSS-Struktur

### Hauptvariablen (style.css)
```css
:root {
  --beige: #f5f0ea;
  --weiss: #ffffff;
  --dunkelgrau: #333333;
  --hellgrau: #888888;
}
```

### Responsive Breakpoints

- **Desktop**: 992px+
- **Tablet**: 768px - 992px
- **Smartphone**: < 768px
- **Mobile Small**: < 600px
- **Mobile Extra Small**: < 480px

---

## 📱 JavaScript-Funktionalität

### main.js
- Navbar-Scroll-Event für dynamische Farbgebung
- Auto-Collapse der Navbar beim Scrollen
- Smooth Scrolling (falls aktiviert)

### feedback.js & feedback-display.js
- Lädt Kundenbewertungen
- Zeigt diese dynamisch an

### instagram-feed.js
- Verbindung zu Instagram API (über instagram-feed.php)
- Lädt und zeigt aktuelle Instagram-Posts

### config.js
- Zentrale Konfiguration der Website

---

## 🔧 Wichtige Anpassungen & Known Issues

### Performance-Optimierungen durchgeführt:
- ✅ Lazy Loading für Bilder
- ✅ Reduzierte Bildgrößen für Mobile
- ✅ Optimierte CSS (entfernte redundante Regeln)
- ✅ JavaScript-Event-Konsolidierung

---


## ✅ Todo-Liste

### Design & Layout
- [ ] SVG-Bilder komplett testen und optimieren
- [ ] Footer-Layout auf allen Geräten testen
- [ ] Portfolio-Sektion auf Tablet/Mobile optimieren

### Funktionalität
- [ ] Kontaktformular vollständig testen
- [ ] Instagram-Feed 

### Performance
- [ ] Mit HTML-Validator testen auf Fehler
- [ ] Mit CSS-Validator testen auf Fehler
- [ ] Mit JavaScript Console auf Errors prüfen
- [ ] Google PageSpeed Insights überprüfen
- [ ] Bildoptimierung durchführen (Kompression)

### SEO & Marketing
- [ ] Google Analytics hinzufügen
- [ ] Google Search Console registrieren

### Security & Rechtliches
- [ ] Datenschutz-Seite komplett ausfüllen
- [ ] Impressum aktualisieren
- [ ] AGB-Seite erstellen
- [ ] Cookie-Consent Banner überprüfen
- [ ] Footer Email & Telefon anpassen 


**Zuletzt aktualisiert**: April 2026
