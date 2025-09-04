# Guide d'utilisation de la bibliothèque ACP TypeScript

Ce guide fournit une explication détaillée sur l'utilisation de la bibliothèque TypeScript du Protocole Agent Client (ACP) pour effectuer des opérations sur les fichiers. Vous apprendrez à lire, écrire, modifier et supprimer des fichiers en utilisant les fonctionnalités de la bibliothèque.

## Concepts de base

Le Protocole Agent Client (ACP) définit la communication entre un **Client** (généralement un éditeur de code ou un EDI) et un **Agent** (un programme d'IA qui effectue des tâches).

- **`ClientSideConnection`**: Utilisée par le client pour se connecter à un agent. Le client est responsable de la gestion de l'environnement, de l'interface utilisateur et de l'accès aux ressources comme le système de fichiers.
- **`AgentSideConnection`**: Utilisée par l'agent pour se connecter à un client. L'agent demande au client d'effectuer des actions, comme lire ou écrire des fichiers.

## Configuration de la connexion

La communication est établie en faisant apparaître un processus agent depuis le client et en configurant des flux de communication (généralement `stdin`/`stdout`).

**Exemple de code client :**
```typescript
// client.ts
import { spawn } from 'node:child_process';
import { ClientSideConnection, PROTOCOL_VERSION } from '@zed-industries/agent-client-protocol';

// Implémentez votre logique client
class MyClient implements acp.Client {
  // ... implémentations des méthodes
}

// Faites apparaître l'agent
const agentProcess = spawn('node', ['agent.js']);

// Créez la connexion côté client
const client = new MyClient();
const connection = new ClientSideConnection(
  (_agent) => client,
  agentProcess.stdin,
  agentProcess.stdout
);

// Initialisez la connexion en annonçant les capacités
await connection.initialize({
  protocolVersion: PROTOCOL_VERSION,
  clientCapabilities: {
    fs: {
      readTextFile: true,
      writeTextFile: true,
    },
  },
});
```

**Exemple de code agent :**
```typescript
// agent.ts
import { AgentSideConnection, Agent } from '@zed-industries/agent-client-protocol';

// Implémentez votre logique d'agent
class MyAgent implements Agent {
  private connection: AgentSideConnection;

  constructor(connection: AgentSideConnection) {
    this.connection = connection;
  }
  // ... implémentations des méthodes
}

// Créez la connexion côté agent
new AgentSideConnection(
  (conn) => new MyAgent(conn),
  process.stdout,
  process.stdin
);
```

## Opérations sur les fichiers

Les opérations sur les fichiers sont initiées par l'agent. L'agent envoie une requête au client, et le client exécute l'opération et renvoie une réponse.

### Lecture de fichiers

Pour lire un fichier, l'agent utilise la méthode `readTextFile` sur son instance `AgentSideConnection`.

**Côté agent :**
```typescript
// Dans votre classe MyAgent
async function doWork(sessionId: string) {
  try {
    const fileContent = await this.connection.readTextFile({
      sessionId: sessionId,
      path: '/path/to/your/file.txt',
    });
    console.log('File content:', fileContent.content);
  } catch (error) {
    console.error('Error reading file:', error);
  }
}
```

**Côté client :**
Le client doit implémenter la méthode `readTextFile` pour gérer la requête de l'agent.

```typescript
// Dans votre classe MyClient
import { promises as fs } from 'fs';

async readTextFile(params: acp.ReadTextFileRequest): Promise<acp.ReadTextFileResponse> {
  try {
    const content = await fs.readFile(params.path, 'utf-8');
    return { content };
  } catch (error) {
    // Gérez les erreurs (par exemple, fichier non trouvé)
    throw new Error(`Could not read file: ${error.message}`);
  }
}
```

### Écriture et modification de fichiers

Pour écrire dans un fichier, l'agent utilise la méthode `writeTextFile`. Cette méthode peut être utilisée pour créer un nouveau fichier ou écraser un fichier existant.

**Côté agent :**
```typescript
// Dans votre classe MyAgent
async function writeFile(sessionId: string, path: string, newContent: string) {
  try {
    await this.connection.writeTextFile({
      sessionId: sessionId,
      path: path,
      content: newContent,
    });
    console.log('File written successfully.');
  } catch (error) {
    console.error('Error writing file:', error);
  }
}
```

**Côté client :**
Le client implémente la méthode `writeTextFile`.

```typescript
// Dans votre classe MyClient
import { promises as fs } from 'fs';

async writeTextFile(params: acp.WriteTextFileRequest): Promise<acp.WriteTextFileResponse> {
  try {
    await fs.writeFile(params.path, params.content, 'utf-8');
    return null; // La réponse est nulle en cas de succès
  } catch (error) {
    throw new Error(`Could not write file: ${error.message}`);
  }
}
```

Pour **modifier** un fichier, l'agent doit d'abord le lire, modifier le contenu en mémoire, puis le réécrire.

### Suppression de fichiers

La spécification actuelle du protocole ACP **n'inclut pas** de méthode `deleteFile` dédiée.

Pour contourner ce problème, vous pouvez implémenter la suppression de fichier de l'une des manières suivantes :
1.  **Écrire une chaîne vide :** Utilisez la méthode `writeTextFile` pour écrire une chaîne vide dans le fichier. Cela videra le fichier mais ne le supprimera pas du système de fichiers.
2.  **Implémenter un outil personnalisé :** L'agent peut définir un outil personnalisé (par exemple, `delete_file`) que le client sait comment gérer. Cela sort du cadre des opérations de base du système de fichiers ACP mais offre plus de flexibilité.

**Exemple de contournement (vider le fichier) :**
```typescript
// Côté agent, pour "supprimer" un fichier
await this.connection.writeTextFile({
  sessionId: sessionId,
  path: '/path/to/file/to/delete.txt',
  content: '', // Écrire une chaîne vide
});
```

## Exemple complet

Voici un exemple plus complet d'un agent qui lit un fichier, y ajoute du contenu et le réécrit.

**`agent.ts`**
```typescript
import { AgentSideConnection, Agent, PROTOCOL_VERSION } from '@zed-industries/agent-client-protocol';
import * as schema from '@zed-industries/agent-client-protocol/schema';

class FileEditingAgent implements Agent {
  private connection: AgentSideConnection;

  constructor(connection: AgentSideConnection) {
    this.connection = connection;
  }

  async initialize(params: schema.InitializeRequest): Promise<schema.InitializeResponse> {
    return { protocolVersion: PROTOCOL_VERSION, agentCapabilities: {} };
  }

  async newSession(params: schema.NewSessionRequest): Promise<schema.NewSessionResponse> {
    const sessionId = 'session-' + Date.now();
    this.editFile(sessionId, '/path/to/your/file.txt', '\nAppended by the agent!');
    return { sessionId };
  }

  async editFile(sessionId: string, path: string, textToAppend: string) {
    try {
      // 1. Lire le fichier
      const response = await this.connection.readTextFile({ sessionId, path });
      const currentContent = response.content;

      // 2. Modifier le contenu
      const newContent = currentContent + textToAppend;

      // 3. Écrire le contenu modifié
      await this.connection.writeTextFile({ sessionId, path, content: newContent });

      console.log(`Agent: Successfully edited ${path}`);
    } catch (error) {
      console.error(`Agent: Error editing file: ${error.message}`);
    }
  }

  // Implémentez les autres méthodes de l'agent requises...
  async authenticate(params: schema.AuthenticateRequest): Promise<void> {}
  async prompt(params: schema.PromptRequest): Promise<schema.PromptResponse> { return { stopReason: 'end_turn' }; }
  async cancel(params: schema.CancelNotification): Promise<void> {}
}

new AgentSideConnection(
  (conn) => new FileEditingAgent(conn),
  process.stdout,
  process.stdin
);
```

**`client.ts`**
```typescript
import { spawn } from 'node:child_process';
import { promises as fs } from 'fs';
import { ClientSideConnection, Client, PROTOCOL_VERSION } from '@zed-industries/agent-client-protocol';
import * as schema from '@zed-industries/agent-client-protocol/schema';

class FileSystemClient implements Client {
  async readTextFile(params: schema.ReadTextFileRequest): Promise<schema.ReadTextFileResponse> {
    console.log(`Client: Reading file ${params.path}`);
    const content = await fs.readFile(params.path, 'utf-8');
    return { content };
  }

  async writeTextFile(params: schema.WriteTextFileRequest): Promise<schema.WriteTextFileResponse> {
    console.log(`Client: Writing to file ${params.path}`);
    await fs.writeFile(params.path, params.content, 'utf-8');
    return null;
  }

  // Implémentez les autres méthodes du client requises...
  async requestPermission(params: schema.RequestPermissionRequest): Promise<schema.RequestPermissionResponse> {
    // Accordez automatiquement la permission pour cet exemple
    return { outcome: { outcome: 'selected', optionId: params.options[0].optionId } };
  }
  async sessionUpdate(params: schema.SessionNotification): Promise<void> {}
}

async function main() {
  // Assurez-vous qu'un fichier de test existe
  await fs.writeFile('/path/to/your/file.txt', 'Initial content.', 'utf-8');

  const agentProcess = spawn('node', ['agent.js']);
  const connection = new ClientSideConnection(
    () => new FileSystemClient(),
    agentProcess.stdin,
    agentProcess.stdout
  );

  await connection.initialize({
    protocolVersion: PROTOCOL_VERSION,
    clientCapabilities: { fs: { readTextFile: true, writeTextFile: true } },
  });

  await connection.newSession({ cwd: process.cwd(), mcpServers: [] });
}

main().catch(console.error);
```
