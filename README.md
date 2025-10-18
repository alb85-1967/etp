# etp
etp
# ETP Quest — Ludique (React)

Projet React + Vite — jeu narratif/quiz interactif « ETP Quest » (ludique) avec plusieurs scénarios.

> **Contenu du document** : arborescence du projet et tous les fichiers nécessaires (prêts à copier/coller dans un dépôt GitHub).

---

## Arborescence

```
etp-quest-ludique/
├── package.json
├── vite.config.js
├── index.html
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── public/
│   └── favicon.svg
└── src/
    ├── main.jsx
    ├── App.jsx
    ├── styles.css
    ├── data/
    │   └── scenarios.json
    └── components/
        ├── ScenarioSelector.jsx
        ├── DialogueCard.jsx
        ├── ChoiceButton.jsx
        └── Summary.jsx
```

---

## package.json

```json
{
  "name": "etp-quest-ludique",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "18.2.0",
    "react-dom": "18.2.0",
    "react-router-dom": "6.14.1"
  },
  "devDependencies": {
    "vite": "5.0.0"
  }
}
```

---

## vite.config.js

```js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  base: './'
})
```

---

## index.html

```html
<!doctype html>
<html>
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>ETP Quest — Ludique</title>
    <link rel="icon" href="/favicon.svg" />
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

---

## public/favicon.svg

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100">
  <circle cx="50" cy="50" r="48" fill="#ffd166" stroke="#ef476f" stroke-width="4" />
  <text x="50" y="58" font-size="36" font-family="Arial" font-weight="700" text-anchor="middle" fill="#073b4c">ETP</text>
</svg>
```

---

## src/main.jsx

```jsx
import React from 'react'
import { createRoot } from 'react-dom/client'
import { BrowserRouter, Routes, Route } from 'react-router-dom'
import App from './App'
import './styles.css'

createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <BrowserRouter>
      <Routes>
        <Route path="/*" element={<App />} />
      </Routes>
    </BrowserRouter>
  </React.StrictMode>
)
```

---

## src/App.jsx

```jsx
import React, { useState, useEffect } from 'react'
import { Routes, Route, useNavigate } from 'react-router-dom'
import ScenarioSelector from './components/ScenarioSelector'
import DialogueCard from './components/DialogueCard'
import Summary from './components/Summary'

import scenarios from './data/scenarios.json'

export default function App() {
  const [selected, setSelected] = useState(null)
  const [progress, setProgress] = useState({})
  const navigate = useNavigate()

  useEffect(() => {
    // initial route
    navigate('/')
  }, [])

  function startScenario(id) {
    const sc = scenarios.find(s => s.id === id)
    if (!sc) return
    setSelected({ ...sc, stepIndex: 0, score: 0, history: [] })
    navigate(`/scenario/${id}`)
  }

  function handleChoice(choice) {
    setSelected(prev => {
      if (!prev) return prev
      const nextIndex = prev.stepIndex + 1
      const newScore = prev.score + (choice.score || 0)
      const newHistory = prev.history.concat({ step: prev.stepIndex, choice })
      if (nextIndex >= prev.steps.length) {
        // go to summary
        setProgress(p => ({ ...p, [prev.id]: { score: newScore, history: newHistory } }))
        navigate(`/scenario/${prev.id}/summary`)
        return { ...prev, score: newScore, history: newHistory, stepIndex: nextIndex }
      }
      return { ...prev, stepIndex: nextIndex, score: newScore, history: newHistory }
    })
  }

  return (
    <div className="app">
      <header className="header">
        <h1>ETP Quest — Ludique</h1>
        <p className="tag">Apprends la posture éducative par le jeu</p>
      </header>

      <main className="main">
        <Routes>
          <Route path="/" element={<ScenarioSelector scenarios={scenarios} onStart={startScenario} />} />

          <Route path="/scenario/:id" element={
            selected ? (
              selected.stepIndex < selected.steps.length ? (
                <DialogueCard scenario={selected} onChoose={handleChoice} />
              ) : (
                <Summary scenario={selected} />
              )
            ) : (
              <ScenarioSelector scenarios={scenarios} onStart={startScenario} />
            )
          } />

          <Route path="/scenario/:id/summary" element={<Summary scenario={selected || {}} />} />
        </Routes>
      </main>

      <footer className="footer">Open-source • MIT (code) • CC BY-SA (scénarios)</footer>
    </div>
  )
}
```

---

## src/styles.css

```css
:root{
  --bg:#0f172a;
  --card:#11203b;
  --accent:#ff6b6b;
  --muted:#94a3b8;
  --glass: rgba(255,255,255,0.04);
}
*{box-sizing:border-box}
body{margin:0;font-family:Inter, system-ui, Arial, sans-serif;background:linear-gradient(180deg,#071428 0%, #0f172a 100%);color:#e6eef8}
.app{max-width:900px;margin:28px auto;padding:20px}
.header{display:flex;flex-direction:column;gap:6px;text-align:center}
.header h1{margin:0;font-size:28px;color:var(--accent)}
.tag{margin:0;color:var(--muted)}
.main{margin-top:18px}
.footer{margin-top:26px;text-align:center;color:var(--muted);font-size:13px}

.card{background:var(--card);padding:18px;border-radius:12px;box-shadow:0 6px 18px rgba(2,6,23,0.6)}
.scenario-list{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:12px}
.scenario-item{padding:14px;border-radius:10px;background:var(--glass);cursor:pointer;transition:transform .12s}
.scenario-item:hover{transform:translateY(-6px)}
.scenario-title{font-weight:700;color:#ffd166}
.scenario-context{font-size:13px;color:var(--muted);margin-top:8px}

.dialogue{min-height:220px;padding:18px;border-radius:10px}
.question{font-size:18px;margin-bottom:12px}
.choices{display:flex;flex-direction:column;gap:10px}
.choice-btn{padding:10px 12px;border-radius:8px;border:0;background:#ffffff11;color:#fff;cursor:pointer;text-align:left}
.choice-btn:hover{background:#ffffff22}
.feedback{margin-top:10px;padding:10px;border-radius:8px;background:#0a1b2b;color:#bfe3ff}
.summary{padding:12px}
.badge{display:inline-block;padding:6px 8px;border-radius:999px;background:#06d6a0;color:#032018;font-weight:700}
```

---

## src/data/scenarios.json

```json
[
  {
    "id": "paul",
    "title": "Paul – Diabète et posture éducative",
    "context": "Paul, 54 ans, diabétique de type 2, a du mal à suivre son traitement.",
    "steps": [
      {
        "text": "Paul dit : 'J’en ai marre de mes piqûres, je ne comprends plus rien.'",
        "choices": [
          { "text": "Tu lui expliques le rôle de l'insuline.", "feedback": "Trop centré sur la connaissance.", "score": 0 },
          { "text": "Tu explores son ressenti face au traitement.", "feedback": "Bonne écoute active.", "score": 1 }
        ]
      },
      {
        "text": "Paul dit : 'Je me sens coupable quand je mange mal.'",
        "choices": [
          { "text": "Tu donnes une liste d'aliments 'autorisé'.", "feedback": "Approche directive.", "score": 0 },
          { "text": "Tu explores le sentiment de culpabilité.", "feedback": "Très bon réflexe d'accompagnement.", "score": 1 }
        ]
      },
      {
        "text": "Paul dit : 'Ma femme s'inquiète tout le temps.'",
        "choices": [
          { "text": "Tu proposes une séance conjointe avec son épouse.", "feedback": "Bonne idée, inclusion de l'entourage.", "score": 1 },
          { "text": "Tu dis que c'est surtout à lui de s'organiser.", "feedback": "Pas centré sur l'entourage.", "score": 0 }
        ]
      }
    ]
  },
  {
    "id": "samira",
    "title": "Samira – Asthme et co-construction",
    "context": "Samira, 8 ans, asthmatique, vient avec sa mère.",
    "steps": [
      {
        "text": "La mère dit : 'Elle ne veut plus utiliser son inhalateur.'",
        "choices": [
          { "text": "Tu expliques les risques si elle arrête.", "feedback": "Peu participatif.", "score": 0 },
          { "text": "Tu demandes à Samira ce qui la gêne.", "feedback": "Bonne approche participative.", "score": 1 }
        ]
      },
      {
        "text": "Samira dit : 'C'est gênant devant les copines.'",
        "choices": [
          { "text": "Tu proposes de choisir un lieu discret à l'école.", "feedback": "Bonne co-construction.", "score": 1 },
          { "text": "Tu insists sur l'importance du traitement.", "feedback": "Trop descendant.", "score": 0 }
        ]
      }
    ]
  },
  {
    "id": "jean",
    "title": "Jean – Surpoids et motivation",
    "context": "Jean, 42 ans, en surpoids, dit qu'il 'n'a plus la motivation'.",
    "steps": [
      {
        "text": "Jean dit : 'De toute façon, je n'y arriverai pas.'",
        "choices": [
          { "text": "Tu explores ses réussites passées.", "feedback": "Excellent pour la motivation.", "score": 1 },
          { "text": "Tu lui rappelles les risques du surpoids.", "feedback": "Peu motivant.", "score": 0 }
        ]
      },
      {
        "text": "Jean dit : 'J'ai trop de contraintes au travail.'",
        "choices": [
          { "text": "Tu identifies de petits pas réalisables.", "feedback": "Très bon, approche motivationnelle.", "score": 1 },
          { "text": "Tu lui dis qu'il doit 'faire des efforts'.", "feedback": "Trop moralisateur.", "score": 0 }
        ]
      }
    ]
  }
]
```

---

## src/components/ScenarioSelector.jsx

```jsx
import React from 'react'

export default function ScenarioSelector({ scenarios, onStart }){
  return (
    <div className="card">
      <h2>Choisis un cas clinique</h2>
      <p className="scenario-context">Sélectionne un scénario pour commencer. Chaque scénario cible une compétence ETP.</p>
      <div className="scenario-list">
        {scenarios.map(s => (
          <div key={s.id} className="scenario-item" onClick={() => onStart(s.id)}>
            <div className="scenario-title">{s.title}</div>
            <div className="scenario-context">{s.context}</div>
          </div>
        ))}
      </div>
    </div>
  )
}
```

---

## src/components/DialogueCard.jsx

```jsx
import React, { useState } from 'react'
import ChoiceButton from './ChoiceButton'

export default function DialogueCard({ scenario, onChoose }){
  const step = scenario.steps[scenario.stepIndex]
  const [lastFeedback, setLastFeedback] = useState(null)

  function handle(choice){
    setLastFeedback(choice.feedback)
    // small delay so user sees feedback
    setTimeout(() => {
      setLastFeedback(null)
      onChoose(choice)
    }, 900)
  }

  return (
    <div className="card dialogue">
      <div style={{display:'flex',justifyContent:'space-between',alignItems:'center'}}>
        <div>
          <div className="badge">{scenario.title}</div>
          <div style={{marginTop:8,color:'#cfe8ff'}}>{scenario.context}</div>
        </div>
        <div style={{textAlign:'right'}}>
          <div style={{fontSize:14,color:'#9fb8d8'}}>Étape {scenario.stepIndex + 1} / {scenario.steps.length}</div>
          <div style={{fontSize:12,color:'#7a98b3'}}>Score: {scenario.score}</div>
        </div>
      </div>

      <div style={{marginTop:16}}>
        <div className="question">{step.text}</div>
        <div className="choices">
          {step.choices.map((c, i) => (
            <ChoiceButton key={i} onClick={() => handle(c)} text={c.text} />
          ))}
        </div>

        {lastFeedback && <div className="feedback">{lastFeedback}</div>}
      </div>
    </div>
  )
}
```

---

## src/components/ChoiceButton.jsx

```jsx
import React from 'react'

export default function ChoiceButton({ text, onClick }){
  return (
    <button className="choice-btn" onClick={onClick} aria-label={text}>
      {text}
    </button>
  )
}
```

---

## src/components/Summary.jsx

```jsx
import React from 'react'

export default function Summary({ scenario }){
  if (!scenario) return (
    <div className="card summary">
      <h3>Aucun scénario sélectionné</h3>
    </div>
  )

  const total = scenario.steps.length
  const score = scenario.score || 0
  const percent = Math.round((score / total) * 100)

  return (
    <div className="card summary">
      <h2>Résumé — {scenario.title}</h2>
      <p>{scenario.context}</p>

      <div style={{marginTop:12}}>
        <strong>Score :</strong> {score} / {total} <span style={{marginLeft:8}} className="badge">{percent}%</span>
      </div>

      <div style={{marginTop:12}}>
        <h4>Détails des choix</h4>
        <ol>
          {scenario.history && scenario.history.map((h, idx) => (
            <li key={idx} style={{marginBottom:6}}>
              <div><strong>Question:</strong> {scenario.steps[h.step].text}</div>
              <div><strong>Choix:</strong> {h.choice.text}</div>
              <div><strong>Feedback:</strong> {h.choice.feedback}</div>
            </li>
          ))}
        </ol>
      </div>

      <div style={{marginTop:12}}>
        <p>Suggestions pédagogiques : discutez en groupe des choix et des postures observées. Encouragez l'échange sur les alternatives à proposer au patient.</p>
      </div>
    </div>
  )
}
```

---

## README.md (extrait)

```md
# ETP Quest — Ludique

Jeu narratif/quiz interactif pour l'Education Thérapeutique du Patient (ETP).

## Lancer en local

1. `npm install`
2. `npm run dev`
3. Ouvrir `http://localhost:5173`

## Déployer
- **Vercel** ou **Netlify** : connecter le dépôt GitHub et déployer (build automatique `npm run build`).
- **GitHub Pages** : builder puis publier le dossier `dist` (voir docs GitHub Pages).

## Licence
- Code : MIT
- Scénarios (contenu pédagogique) : CC BY-SA 4.0
```

---

## LICENSE (MIT)

```text
MIT License

Copyright (c) 2025 [Ton Nom]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

... (standard MIT text)
```

---

## CONTRIBUTING.md (extrait)

```md
# Contribuer à ETP Quest

- Ouvrir une issue pour proposer un nouveau scénario.
- Les scénarios sont stockés dans `src/data/scenarios.json` au format JSON.
- Merci d'indiquer la source pédagogique si vous copiez un cas publié.
```

---

### Notes finales

- Ce squelette est volontairement simple et pensé pour être **facilement modifiable** par des formateurs.
- Tu peux ajouter : avatars SVG, sons, suivi des apprenants (backend), export PDF des bilans, mode formateur.

Bonne base — dis-moi si tu veux que je :
- ajoute un **4ᵉ ou 5ᵉ scénario** immédiatement, et je l'ajoute au `scenarios.json`; 
- génère des **fichiers prêts à coller** dans un dépôt (j'ai déjà inclus tout le contenu ci-dessus); ou
- écrive des **templates d'issues** (`good first issue`, `enhancement`) et un `.github` workflow CI.

---

*Fichier généré automatiquement pour toi — tu peux maintenant copier-coller les fichiers dans ton dépôt GitHub.*
