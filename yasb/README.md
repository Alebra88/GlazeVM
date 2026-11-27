# YASB Configuration - Dual Monitor Setup

YASB (Yet Another Status Bar) konfiguration til dual monitor setup med GlazeWM.

## 📁 Filer

```
yasb/
├── config.yaml   # YASB hovedkonfiguration (monitor_exclusive: True)
├── styles.css    # CSS styling med mellemrum mellem skærme
└── README.md     # Denne fil
```

## 🎯 Funktioner

### 1. **Monitor Exclusive Workspaces**
- Monitor 1 (venstre) viser kun workspace 1-5
- Monitor 2 (højre) viser kun workspace 6-9
- Hver skærm har sin egen workspace widget

### 2. **CSS Spacing mellem Monitors**
- 24px mellemrum efter workspace 5
- Visuel separator linje mellem monitor grupper
- Forskellige farver for hver monitor (valgfri)
- Hover effects og transitions

## 📋 Installation

### 1. Backup nuværende config
```powershell
cd C:\Users\alexander.brandt\.config\yasb
Copy-Item config.yaml config.yaml.backup
Copy-Item styles.css styles.css.backup  # Hvis den findes
```

### 2. Kopier nye filer
```powershell
# Kopier fra dette repo til din YASB config mappe
Copy-Item .\yasb\config.yaml C:\Users\alexander.brandt\.config\yasb\config.yaml
Copy-Item .\yasb\styles.css C:\Users\alexander.brandt\.config\yasb\styles.css
```

### 3. Genstart YASB
YASB burde automatisk genindlæse hvis `watch_stylesheet: True` og `watch_config: False` er sat.

Eller manuelt:
1. Luk YASB (højreklik på systray icon → Exit)
2. Start YASB igen

## 🎨 Customization

### Juster mellemrum mellem monitors

I `styles.css`, find linje ~39:

```css
.workspace-widget .workspace:nth-child(5) {
    margin-right: 24px !important;  /* Skift tallet */
}
```

**Anbefalede værdier:**
- `16px` - Lille mellemrum
- `24px` - Medium mellemrum (standard)
- `32px` - Stort mellemrum

### Skift separator linje farve

I `styles.css`, find linje ~44:

```css
.workspace-widget .workspace:nth-child(5)::after {
    background: rgba(255, 255, 255, 0.15);  /* Skift farve */
}
```

**Eksempler:**
- `rgba(255, 255, 255, 0.15)` - Hvid, 15% opacity
- `rgba(142, 174, 232, 0.5)` - Blå, 50% opacity
- `transparent` - Ingen linje

### Deaktiver separator linje

Kommenter linjen ud eller sæt `display: none`:

```css
.workspace-widget .workspace:nth-child(5)::after {
    display: none;
}
```

### Skift monitor farver

I `styles.css`, find linje ~74-84:

```css
/* Monitor 1 workspaces (1-5) - Blå tone */
.workspace-widget .workspace:nth-child(-n+5) {
    border-bottom: 2px solid rgba(142, 174, 232, 0.4);  /* Blå */
}

/* Monitor 2 workspaces (6-9) - Grøn tone */
.workspace-widget .workspace:nth-child(n+6) {
    border-bottom: 2px solid rgba(166, 227, 161, 0.4);  /* Grøn */
}
```

## 🔧 Vigtige ændringer fra original

### config.yaml
- `monitor_exclusive: True` (linje 408)
  - **Før:** `False` (viste alle workspaces på begge skærme)
  - **Efter:** `True` (viser kun workspace for den pågældende skærm)

### styles.css
- Nyt: Mellemrum efter workspace 5
- Nyt: Separator linje mellem monitors
- Nyt: Monitor-specifikke farver

## 🎯 Resultat

### Monitor 1 (Venstre):
```
[1] [2] [3] [4] [5] |←── MELLEMRUM
```

### Monitor 2 (Højre):
```
←── MELLEMRUM | [6] [7] [8] [9]
```

## 📝 Notes

- YASB skal køre på BEGGE skærme for at vise workspaces korrekt med `monitor_exclusive: True`
- Hvis du kun har YASB på én skærm, brug `monitor_exclusive: False` og CSS spacing i stedet
- CSS filen indeholder alternative styling muligheder (kommenteret ud) nederst

## 🔗 Links

- [YASB GitHub](https://github.com/amnweb/yasb)
- [YASB Wiki](https://github.com/amnweb/yasb/wiki)
- [GlazeWM Documentation](https://github.com/glzr-io/glazewm)
