# Migration de MarkItDown vers TypeScript - Guide Complet

## Vue d'ensemble

MarkItDown est un outil de conversion de documents vers Markdown développé par Microsoft. Cette documentation détaille l'architecture actuelle en Python et propose un plan de migration complet vers TypeScript.

## 1. Architecture Actuelle (Python)

### 1.1 Structure du Projet

```
markitdown/
├── src/markitdown/
│   ├── _markitdown.py          # Classe principale MarkItDown
│   ├── _base_converter.py      # Classes de base abstraites
│   ├── _stream_info.py         # Métadonnées des flux
│   ├── _exceptions.py          # Exceptions personnalisées
│   ├── _uri_utils.py           # Utilitaires URI
│   └── converters/             # Implémentations des convertisseurs
│       ├── _pdf_converter.py
│       ├── _docx_converter.py
│       ├── _xlsx_converter.py
│       ├── _pptx_converter.py
│       ├── _html_converter.py
│       ├── _image_converter.py
│       └── ...
```

### 1.2 Mécanisme de Conversion

Le système fonctionne selon ces principes :

1. **Pattern Strategy** : Chaque type de fichier a son propre convertisseur
2. **Chain of Responsibility** : Les convertisseurs sont testés par ordre de priorité
3. **Stream-based** : Utilisation de BinaryIO pour la lecture des fichiers
4. **Plugin System** : Support des plugins via entry_points

### 1.3 Flux de Conversion

```python
# Flux principal
1. Source → StreamInfo (métadonnées)
2. StreamInfo → Converter.accepts() (vérification)
3. Si accepté → Converter.convert()
4. DocumentConverterResult → Markdown normalisé
```

### 1.4 Classes Principales

#### DocumentConverter (Base)
```python
class DocumentConverter:
    def accepts(file_stream: BinaryIO, stream_info: StreamInfo) -> bool
    def convert(file_stream: BinaryIO, stream_info: StreamInfo) -> DocumentConverterResult
```

#### MarkItDown (Orchestrateur)
```python
class MarkItDown:
    - Gestion des convertisseurs
    - Détection MIME avec magika
    - Conversion multi-sources (local, URL, stream)
    - Système de priorités
```

## 2. Dépendances et Équivalents TypeScript

### 2.1 Mapping des Dépendances

| Python | TypeScript | Usage |
|--------|------------|-------|
| beautifulsoup4 | cheerio / jsdom | Parsing HTML |
| requests | axios / fetch | Requêtes HTTP |
| markdownify | turndown | HTML → Markdown |
| magika | file-type / mime-types | Détection MIME |
| charset-normalizer | chardet / jschardet | Détection encoding |
| defusedxml | xml2js (sécurisé) | Parsing XML sécurisé |
| pdfminer.six | pdf-parse / pdfjs-dist | Extraction PDF |
| mammoth | mammoth | Conversion DOCX |
| pandas | exceljs / xlsx | Manipulation Excel |
| python-pptx | pptx-parser (custom) | Parsing PowerPoint |
| pydub | node-wav / fluent-ffmpeg | Audio processing |
| SpeechRecognition | @google-cloud/speech | Transcription audio |
| youtube-transcript-api | youtube-transcript | Transcripts YouTube |

### 2.2 Dépendances Node.js Recommandées

```json
{
  "dependencies": {
    "cheerio": "^1.0.0",
    "axios": "^1.6.0",
    "turndown": "^7.1.0",
    "file-type": "^18.0.0",
    "mime-types": "^2.1.0",
    "jschardet": "^3.0.0",
    "xml2js": "^0.6.0",
    "pdf-parse": "^1.1.0",
    "mammoth": "^1.6.0",
    "exceljs": "^4.4.0",
    "node-stream-zip": "^1.15.0",
    "fluent-ffmpeg": "^2.1.0"
  }
}
```

## 3. Architecture TypeScript Proposée

### 3.1 Structure du Projet

```
markitdown-ts/
├── src/
│   ├── core/
│   │   ├── MarkItDown.ts
│   │   ├── DocumentConverter.ts
│   │   ├── StreamInfo.ts
│   │   └── exceptions.ts
│   ├── converters/
│   │   ├── PdfConverter.ts
│   │   ├── DocxConverter.ts
│   │   ├── XlsxConverter.ts
│   │   ├── HtmlConverter.ts
│   │   └── ...
│   ├── utils/
│   │   ├── uri.ts
│   │   ├── mime.ts
│   │   └── stream.ts
│   └── index.ts
├── tests/
├── package.json
└── tsconfig.json
```

### 3.2 Interfaces TypeScript

```typescript
// StreamInfo.ts
export interface StreamInfo {
  mimetype?: string;
  extension?: string;
  charset?: string;
  filename?: string;
  localPath?: string;
  url?: string;
}

// DocumentConverter.ts
export abstract class DocumentConverter {
  abstract accepts(stream: NodeJS.ReadableStream, info: StreamInfo): Promise<boolean>;
  abstract convert(stream: NodeJS.ReadableStream, info: StreamInfo): Promise<DocumentConverterResult>;
}

// DocumentConverterResult.ts
export class DocumentConverterResult {
  constructor(
    public markdown: string,
    public title?: string
  ) {}
}

// MarkItDown.ts
export class MarkItDown {
  private converters: Map<number, DocumentConverter[]> = new Map();
  private mimeDetector: MimeDetector;
  
  async convert(source: string | Buffer | NodeJS.ReadableStream): Promise<DocumentConverterResult> {
    // Implémentation
  }
  
  registerConverter(converter: DocumentConverter, priority: number = 0): void {
    // Implémentation
  }
}
```

### 3.3 Exemple d'Implémentation - PdfConverter

```typescript
import pdfParse from 'pdf-parse';
import { DocumentConverter, DocumentConverterResult, StreamInfo } from '../core';

export class PdfConverter extends DocumentConverter {
  private static readonly ACCEPTED_MIMES = ['application/pdf', 'application/x-pdf'];
  private static readonly ACCEPTED_EXTENSIONS = ['.pdf'];
  
  async accepts(stream: NodeJS.ReadableStream, info: StreamInfo): Promise<boolean> {
    const mimetype = info.mimetype?.toLowerCase() || '';
    const extension = info.extension?.toLowerCase() || '';
    
    if (PdfConverter.ACCEPTED_EXTENSIONS.includes(extension)) {
      return true;
    }
    
    return PdfConverter.ACCEPTED_MIMES.some(mime => mimetype.startsWith(mime));
  }
  
  async convert(stream: NodeJS.ReadableStream, info: StreamInfo): Promise<DocumentConverterResult> {
    const buffer = await this.streamToBuffer(stream);
    const data = await pdfParse(buffer);
    
    return new DocumentConverterResult(data.text);
  }
  
  private async streamToBuffer(stream: NodeJS.ReadableStream): Promise<Buffer> {
    const chunks: Uint8Array[] = [];
    for await (const chunk of stream) {
      chunks.push(chunk);
    }
    return Buffer.concat(chunks);
  }
}
```

## 4. Plan de Migration en 5 Phases

### Phase 1 : Infrastructure de Base (Semaine 1-2)

**Objectifs :**
- Créer la structure du projet TypeScript
- Implémenter les classes de base
- Configurer l'environnement de développement

**Tâches :**
1. Initialiser le projet Node.js/TypeScript
2. Configurer tsconfig.json, ESLint, Prettier
3. Implémenter DocumentConverter, StreamInfo, DocumentConverterResult
4. Créer le système d'exceptions
5. Implémenter les utilitaires de base (URI, stream)
6. Configurer les tests unitaires (Jest)

**Livrables :**
- Structure de base fonctionnelle
- Classes abstraites et interfaces
- Tests unitaires des composants de base

### Phase 2 : Système de Détection et Orchestration (Semaine 3-4)

**Objectifs :**
- Implémenter la classe principale MarkItDown
- Système de détection MIME
- Gestion des priorités de convertisseurs

**Tâches :**
1. Implémenter MimeDetector avec file-type
2. Créer le système de registration des convertisseurs
3. Implémenter la logique de sélection par priorité
4. Gérer les différentes sources (fichier, URL, stream)
5. Implémenter le système de fallback
6. Tests d'intégration

**Livrables :**
- MarkItDown.ts fonctionnel
- Système de détection complet
- Tests d'intégration

### Phase 3 : Convertisseurs Prioritaires (Semaine 5-7)

**Objectifs :**
- Implémenter les convertisseurs les plus utilisés
- Assurer la compatibilité avec l'API Python

**Tâches :**
1. **Semaine 5 :**
   - HtmlConverter (cheerio + turndown)
   - PlainTextConverter
   - CsvConverter (csv-parser)

2. **Semaine 6 :**
   - PdfConverter (pdf-parse)
   - DocxConverter (mammoth)
   - Tests unitaires

3. **Semaine 7 :**
   - XlsxConverter (exceljs)
   - PptxConverter (custom parser)
   - ImageConverter (avec OCR optionnel)

**Livrables :**
- 7+ convertisseurs fonctionnels
- Suite de tests complète
- Documentation API

### Phase 4 : Convertisseurs Avancés et Plugins (Semaine 8-9)

**Objectifs :**
- Implémenter les convertisseurs restants
- Créer le système de plugins

**Tâches :**
1. **Convertisseurs spécialisés :**
   - AudioConverter (transcription)
   - VideoConverter
   - ZipConverter
   - EpubConverter
   - OutlookMsgConverter

2. **Système de plugins :**
   - Interface de plugin
   - Chargement dynamique
   - API d'extension
   - Documentation pour développeurs

**Livrables :**
- Tous les convertisseurs migrés
- Système de plugins fonctionnel
- Guide de développement de plugins

### Phase 5 : Optimisation et Déploiement (Semaine 10)

**Objectifs :**
- Optimiser les performances
- Préparer le déploiement
- Migration des utilisateurs

**Tâches :**
1. **Optimisation :**
   - Analyse des performances
   - Mise en cache
   - Streaming optimisé
   - Parallélisation

2. **Déploiement :**
   - Package npm
   - CI/CD (GitHub Actions)
   - Documentation complète
   - Guide de migration

3. **Compatibilité :**
   - CLI compatible
   - API REST optionnelle
   - Docker image

**Livrables :**
- Package npm publié
- Documentation complète
- Guide de migration Python → TypeScript

## 5. Configuration TypeScript

### tsconfig.json
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "commonjs",
    "lib": ["ES2022"],
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "resolveJsonModule": true,
    "moduleResolution": "node",
    "allowSyntheticDefaultImports": true,
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist", "tests"]
}
```

### package.json
```json
{
  "name": "markitdown",
  "version": "1.0.0",
  "description": "Convert various file formats to Markdown",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "scripts": {
    "build": "tsc",
    "dev": "ts-node-dev --respawn src/index.ts",
    "test": "jest",
    "lint": "eslint src/**/*.ts",
    "format": "prettier --write src/**/*.ts"
  },
  "keywords": ["markdown", "converter", "pdf", "docx", "html"],
  "license": "MIT",
  "engines": {
    "node": ">=18.0.0"
  }
}
```

## 6. Exemple d'Utilisation

### API TypeScript
```typescript
import { MarkItDown } from 'markitdown';

// Initialisation
const converter = new MarkItDown({
  enableBuiltins: true,
  enablePlugins: false
});

// Conversion depuis un fichier
const result = await converter.convert('/path/to/document.pdf');
console.log(result.markdown);

// Conversion depuis une URL
const webResult = await converter.convert('https://example.com/document.docx');
console.log(webResult.markdown);

// Conversion depuis un Buffer
const buffer = fs.readFileSync('document.xlsx');
const bufferResult = await converter.convert(buffer);
console.log(bufferResult.markdown);

// Enregistrer un convertisseur personnalisé
class CustomConverter extends DocumentConverter {
  async accepts(stream, info) {
    return info.extension === '.custom';
  }
  
  async convert(stream, info) {
    // Logique de conversion
    return new DocumentConverterResult('# Custom Document');
  }
}

converter.registerConverter(new CustomConverter(), 5);
```

### CLI
```bash
# Installation globale
npm install -g markitdown

# Utilisation
markitdown document.pdf > output.md
markitdown --url https://example.com/page > output.md
markitdown --format pdf document.bin > output.md
```

## 7. Tests et Validation

### Structure des Tests
```typescript
// tests/converters/PdfConverter.test.ts
import { PdfConverter } from '../../src/converters/PdfConverter';
import { StreamInfo } from '../../src/core/StreamInfo';
import fs from 'fs';

describe('PdfConverter', () => {
  let converter: PdfConverter;
  
  beforeEach(() => {
    converter = new PdfConverter();
  });
  
  test('should accept PDF files', async () => {
    const info: StreamInfo = { extension: '.pdf' };
    const stream = fs.createReadStream('test.pdf');
    
    const accepts = await converter.accepts(stream, info);
    expect(accepts).toBe(true);
  });
  
  test('should convert PDF to markdown', async () => {
    const stream = fs.createReadStream('test.pdf');
    const result = await converter.convert(stream, {});
    
    expect(result.markdown).toContain('Expected text');
  });
});
```

### Matrice de Tests
- Tests unitaires pour chaque convertisseur
- Tests d'intégration pour le flux complet
- Tests de performance
- Tests de compatibilité avec l'API Python
- Tests de régression

## 8. Avantages de la Migration TypeScript

### 8.1 Avantages Techniques
- **Type Safety** : Détection d'erreurs à la compilation
- **Performance** : V8 engine optimisé
- **Écosystème** : NPM avec plus de packages
- **Async/Await natif** : Meilleure gestion asynchrone
- **Streaming** : Support natif des streams Node.js

### 8.2 Avantages pour le Développement
- **IDE Support** : Autocomplétion et refactoring
- **Maintenance** : Code plus maintenable avec les types
- **Documentation** : Types auto-documentés
- **Debugging** : Meilleurs outils de debugging
- **Testing** : Écosystème de test mature

### 8.3 Avantages pour l'Intégration
- **Web** : Utilisation directe dans le navigateur
- **Serverless** : Déploiement facile sur Lambda/Vercel
- **Microservices** : Architecture modulaire
- **API REST/GraphQL** : Intégration native
- **WebAssembly** : Compilation possible

## 9. Risques et Mitigation

### Risques Identifiés
1. **Dépendances manquantes** : Certaines librairies Python n'ont pas d'équivalent exact
2. **Performance** : Certaines opérations peuvent être plus lentes
3. **Compatibilité** : Différences subtiles dans le parsing
4. **Mémoire** : Gestion différente des grandes files

### Stratégies de Mitigation
1. **Développement incrémental** : Migration progressive
2. **Tests exhaustifs** : Suite de tests comparative Python/TS
3. **Benchmarking** : Mesure de performance continue
4. **Fallback** : Possibilité d'appeler le code Python si nécessaire
5. **Documentation** : Guide de migration détaillé

## 10. Conclusion

La migration de MarkItDown vers TypeScript est techniquement réalisable et offre de nombreux avantages. Le plan en 5 phases permet une migration progressive avec des livrables concrets à chaque étape. L'architecture proposée maintient la flexibilité du système original tout en profitant des avantages de TypeScript.

### Prochaines Étapes
1. Validation du plan avec l'équipe
2. Création du repository TypeScript
3. Début de la Phase 1
4. Revue hebdomadaire du progrès
5. Ajustements selon les retours

### Ressources Nécessaires
- 1-2 développeurs TypeScript senior
- 10 semaines de développement
- Infrastructure de CI/CD
- Accès aux cas de test Python existants
- Support de l'équipe originale pour clarifications

### Métriques de Succès
- 100% de parité fonctionnelle avec la version Python
- Performance équivalente ou supérieure
- Couverture de tests > 90%
- Documentation complète
- Adoption par la communauté