# El teu primer component React amb TypeScript

En aquest exercici veurem com crear una pàgina web amb un component de React fent servir TypeScript. Utilitzarem [Vite](https://vitejs.dev/) per inicialitzar el projecte de forma ràpida.

## Pas 1: Crear el projecte amb Vite

Obre el teu terminal i executa la següent comanda per crear un projecte nou anomenat `el-meu-primer-react` amb la plantilla de React i TypeScript:

```bash
bun create vite el-meu-primer-react --template react-ts
```
o
```bash
npm create vite el-meu-primer-react --template resact-ts
```

A continuació, entra a la carpeta del projecte i instal·la les dependències:

```bash
cd el-meu-primer-react
bun install
```
o
```bash
cd el-meu-primer-react
npm install
```

## Pas 2: Entendre l'estructura base (El fitxer HTML)

Si obres el projecte al teu editor de codi, veuràs un fitxer `index.html` a l'arrel. Aquest és el punt d'entrada de la teva aplicació. 

Obre'l i observa el seu contingut. Hauria de ser similar a això:

```html
<!doctype html>
<html lang="ca">
  <head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/svg+xml" href="/vite.svg" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Vite + React + TS</title>
  </head>
  <body>
    <!-- Aquest és el contenidor on React renderitzarà la nostra app -->
    <div id="root"></div>
    
    <!-- Aquí es carrega el fitxer TypeScript que inicialitza React -->
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

L'element `<div id="root"></div>` és crucial: és on React "enganxarà" tota la nostra interfície.

## Pas 3: Crear el nostre primer Component (El fitxer TSX)

Ara anem a crear el nostre propi component. Dins de la carpeta `src/`, crea un fitxer anomenat `HolaMon.tsx`. 

> **Nota:** L'extensió `.tsx` indica que és un fitxer TypeScript que conté codi JSX (la sintaxi d'etiquetes tipus HTML dins de JavaScript/TypeScript).

Afegeix el següent codi a `HolaMon.tsx`:

```tsx
import React from 'react';

// Definim la interfície per les propietats (props) del component
interface HolaMonProps {
  nom: string;
}

// Creem el component funcional de React utilitzant TypeScript
export default function HolaMon({nom}: HolaMonProps): TSX.Element {
  return (
    <div style={{ padding: '20px', border: '2px solid #646cff', borderRadius: '8px', textAlign: 'center' }}>
      <h1>Hola, {nom}! 👋</h1>
      <p>Aquest és el meu primer component de React amb TypeScript.</p>
    </div>
  );
};
```

## Pas 4: Utilitzar el Component

Ara hem de dir-li a la nostra aplicació que mostri el component que acabem de crear. Obre el fitxer `src/App.tsx` i modifica'l perquè quedi així:

```tsx
import { HolaMon } from './HolaMon'
import './App.css'

function App() {
  return (
    <>
      <HolaMon nom="Estudiant" />
    </>
  )
}

export default App
```

## Pas 5: Veure el resultat al navegador

Finalment, anem a executar el servidor de desenvolupament per veure el resultat de la nostra feina.

Torna al terminal i executa:

```bash
bun dev
```
o
```bash
npm run dev
```

El terminal et mostrarà una URL (normalment `http://localhost:5173/`). Fes `Ctrl + Clic` a l'enllaç per obrir-lo al teu navegador.

Allà veuràs la teva pàgina web amb el missatge "Hola, Estudiant! 👋" dins d'un quadre dissenyat, confirmant que el teu component de React amb TypeScript s'està renderitzant correctament a través de l'arxiu HTML.

Felicitats! 🎉 Has creat amb èxit el teu primer component web amb React i TypeScript.
