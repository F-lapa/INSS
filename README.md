# INSS Quest — Integração Firebase

## Arquivos
- `index.html` → jogo completo (lê do Firestore + fallback local)
- `questions.json` → 205 perguntas prontas para importar
- `seed-firestore.html` → página para enviar as perguntas ao Firestore

## Passo a passo

### 1. Ativar o Firestore
1. Acesse [Firebase Console](https://console.firebase.google.com/)
2. Projeto **inss-a0257**
3. Menu **Build → Firestore Database**
4. Crie o banco (modo de produção ou teste)

### 2. Configurar regras de segurança (temporário para o seed)
Em **Firestore → Rules**, cole:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /questions/{id} {
      allow read: if true;
      allow write: if true;   // TEMPORÁRIO — só para o seed
    }
  }
}
```

Publique as regras.

### 3. Rodar o seed
1. Suba a pasta `inss-game` em qualquer host estático (Netlify, Vercel, GitHub Pages, ou até `npx serve` local)
2. Abra `seed-firestore.html` no navegador
3. Clique em **Enviar perguntas para o Firestore**
4. Espere a confirmação

### 4. Travar a escrita de novo (importante!)
Volte nas Rules e mude para:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /questions/{id} {
      allow read: if true;
      allow write: if false;  // ninguém escreve pelo client
    }
  }
}
```

### 5. Usar o jogo
Abra o `index.html`. Ele:
- Tenta carregar as perguntas do Firestore
- Se o Firestore estiver vazio ou offline, usa o banco local (205 questões)

## Adicionar mais perguntas depois
1. Me peça um novo lote em JSON
2. Acrescente no `questions.json` (ou crie outro arquivo)
3. Rode o seed de novo (ele faz `set` por ID, então atualiza sem duplicar)

## Observação de segurança
A `apiKey` do Firebase é pública por design. A proteção real está nas **Security Rules**. Nunca deixe `allow write: if true` em produção.
