# 💥 Exemplo de Situação — Prompt ASK

## Pergunta do usuário

```txt
Minha API Express em Node.js 17 começou a quebrar depois que instalei o node-fetch.

Erro:

Error [ERR_REQUIRE_ESM]: require() of ES Module not supported

Trecho:

const fetch = require('node-fetch')

Uso TypeScript e ts-node-dev.
```

---

# ✅ Resposta esperada do copiloto ASK

## Resumo

Certo. Isso parece incompatibilidade entre CommonJS e um pacote ESM-only.

O `node-fetch` v3 não suporta mais `require()`.

---

## Explicação curta

O Node.js 17 já suporta ESM razoavelmente bem, e o `node-fetch` moderno passou a exportar apenas via `import`.

Então isto quebra:

```js id="c8yshn"
const fetch = require('node-fetch')
```

Porque o runtime está tentando carregar um módulo ESM usando sintaxe CommonJS.

Isso é uma armadilha clássica em projetos TS antigos migrando libs modernas.

---

## Como confirmar

Checks rápidos:

1. Verifique versão:

```bash id="q7j79i"
npm list node-fetch
```

Se for:

* `3.x` → ESM-only.

2. Veja seu package.json:

```json id="zjlwmk"
"type": "module"
```

Se não existir, provavelmente você ainda está em CommonJS.

---

## Opções

### Opção 1 — Migrar para ESM

Mais moderna.

Trocar:

```js id="l3v2vg"
const fetch = require('node-fetch')
```

Por:

```js id="oj9cxw"
import fetch from 'node-fetch'
```

Impacto:

* pode exigir ajuste no tsconfig;
* imports antigos podem quebrar.

---

### Opção 2 — Voltar para node-fetch v2

Mais simples.

`v2` ainda suporta CommonJS.

Impacto:

* solução temporária;
* versão legacy.

---

### Opção 3 — Usar fetch nativo

Node moderno já possui fetch global em versões recentes.

Mas no Node 17 isso depende da versão exata e flags experimentais.

---


