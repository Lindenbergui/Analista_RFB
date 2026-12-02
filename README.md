# Questões RFB

Plataforma pessoal de revisão por questões (estilo Anki) para o concurso de Analista-Tributário da Receita Federal, banca FGV.

É um PWA estático: roda no GitHub Pages, instala na tela de início do iPhone, funciona offline e guarda o progresso no próprio aparelho. Você pode acrescentar questões no repositório quantas vezes quiser — **o histórico salvo no celular nunca é apagado por isso**, porque o progresso é gravado por `id` de questão, não por arquivo nem por tópico.

---

## 1. Publicar no GitHub Pages

1. Crie um repositório e suba todo o conteúdo desta pasta na raiz.
2. No GitHub: **Settings › Pages › Source: Deploy from a branch**, branch `main`, pasta `/ (root)`.
3. Aguarde 1–2 minutos. O endereço será `https://SEU-USUARIO.github.io/NOME-DO-REPO/`.

O `.nojekyll` já está incluído, e o `index.html` pede aos buscadores para não indexarem a página.

## 2. Instalar no iPhone

1. Abra o endereço **no Safari** (não funciona pelo Chrome no iOS para instalar).
2. Toque em Compartilhar › **Adicionar à Tela de Início**.
3. Abra sempre pelo ícone. O app roda em tela cheia e offline.

> Use sempre o mesmo endereço. O progresso fica vinculado ao domínio: se mudar o nome do repositório, o histórico antigo não é encontrado (mas pode ser recuperado por backup).

## 3. Rotina de uso

- **Hoje** mostra o que está vencido. Toque em "Revisar tudo" para uma sessão geral, ou escolha uma matéria.
- Dentro da matéria, o **programa do edital** aparece em blocos. Toque em um bloco para abrir seus tópicos, estude o bloco inteiro ou um tópico isolado.
- Responda, veja o gabarito comentado e classifique: **Difícil / Bom / Fácil**. Errou, a questão volta em 10 minutos e é reagendada do zero.
- **Simulado** sorteia questões sem mexer no agendamento. **Revisar erros** junta tudo que você errou na última tentativa.

## 4. Estrutura do edital

Os códigos de `data/index.json` são **os números do próprio conteúdo programático**, para você achar qualquer item olhando o edital. Como cada matéria tem a sua numeração, os códigos só são únicos dentro da matéria: `1.2` é "Limitações constitucionais ao poder de tributar" no Tributário e "Funções da administração" na Administração.

Dentro de uma matéria há dois níveis na tela:

- **bloco** — item do edital que se subdivide. Abre como sanfona e pode ser estudado inteiro (`1.2 Limitações constitucionais ao poder de tributar`).
- **tópico** — item que não se subdivide. É um botão direto (`1.2.1 Imunidades`, ou `1.1 Competência tributária`, que não tem subitens).

Quando um item perde o nome do pai ao virar bloco, o rótulo traz o pai antes de um `·`: `Crédito tributário · Lançamento`.

| # | Módulo | Matéria | Arquivo | Prefixo dos ids |
|---|---|---|---|---|
| 1 | I | Direito Constitucional | `constitucional.json` | `const-` |
| 2 | I | Direito Administrativo | `administrativo.json` | `dadm-` |
| 3 | I | Administração Geral e Pública e Finanças Públicas | `administracao.json` | `adm-` |
| 4 | I | Fluência em Dados | `dados.json` | `dados-` |
| 5 | II | Contabilidade Geral | `contabilidade.json` | `cont-` |
| 6 | II | Direito Tributário | `tributario.json` | `dtrib-` |
| 7 | II | Direito Previdenciário | `previdenciario.json` | `prev-` |
| 8 | II | Legislação Tributária | `legislacao-tributaria.json` | `ltrib-` |
| 9 | II | Legislação Aduaneira | `aduaneira.json` | `lad-` |

Língua Portuguesa está no edital mas ainda não tem estrutura no app — o conteúdo programático recebido não trouxe os itens dela.

Uma questão que **mudou de matéria** numa revisão do edital mantém o id antigo e ganha o campo `materiaOrigem`. É proposital: o id é a chave do seu histórico no celular. Por isso há questões `ltrib-` dentro de `aduaneira.json`.

## 5. Acrescentar questões

### Formato de uma questão

```json
{
  "id": "dtrib-0049",
  "topico": "6.11.5",
  "tipo": "multipla",
  "contexto": "Texto-base opcional, quando a questão depende de um caso concreto.",
  "enunciado": "Pergunta da questão.\n\nAssinale a opção correta.",
  "alternativas": ["A…", "B…", "C…", "D…", "E…"],
  "correta": 2,
  "comentario": "Por que a correta está certa e onde as outras tropeçam.",
  "fundamento": "CTN, art. 151.",
  "dificuldade": "media",
  "tags": ["credito-tributario"],
  "fonte": "FGV 2023 adaptada"
}
```

Regras que importam:

- **`id` é para sempre.** Nunca reutilize nem renomeie um id: ele é a chave do seu histórico. Se uma questão estiver errada, corrija o texto mantendo o id; se ela não servir mais, apague a questão (o histórico órfão é simplesmente ignorado).
- **`correta` é o índice da alternativa, começando em 0.** Na lista acima, `2` é a terceira alternativa.
- `topico` precisa ser um código existente em `data/index.json`, **dentro da matéria daquele arquivo**: o de um tópico (`1.13.5.1`) ou, para questões que atravessam o bloco inteiro, o do próprio bloco (`1.13.5`).
- `tipo` aceita `"multipla"` (padrão FGV, cinco alternativas) ou `"ce"` (certo/errado — nesse caso omita `alternativas` e use `correta: 0` para Certo e `1` para Errado).
- `\n\n` no enunciado vira quebra de parágrafo.
- As alternativas são embaralhadas automaticamente. Se a questão tiver alternativas do tipo "todas as anteriores", acrescente `"naoEmbaralhar": true`.

### Depois de subir novas questões

No celular: **Ajustes › Buscar novas questões**. O app baixa os arquivos atualizados e mantém intacto todo o seu agendamento.

### Conferir antes de publicar

```bash
python3 tools/validar.py              # valida tudo
python3 tools/validar.py --buracos    # lista os tópicos ainda sem questões
python3 tools/validar.py --buracos 6  # idem, só da matéria 6
```

Aponta ids duplicados, gabaritos fora da faixa e tópicos inexistentes. O GitHub Actions roda essa checagem a cada push.

## 6. Backup

O progresso vive no `localStorage` do Safari. É confiável para um app instalado na tela de início, mas não é eterno: reinstalar o app ou limpar dados do Safari apaga tudo.

**Ajustes › Exportar backup** gera um `.json` que você salva no Arquivos/iCloud. Para restaurar, ou para levar o histórico a outro aparelho, use **Importar backup** — a fusão é por questão, mantendo sempre a revisão mais recente. Vale fazer isso uma vez por mês.

## 7. Como o agendamento funciona

Variação do SM-2 (o algoritmo clássico do Anki):

- Questão nova: **Bom** → 1 dia; **Fácil** → 3 dias; **Difícil** → volta em 10 minutos.
- Em revisão: o intervalo é multiplicado pelo fator de facilidade (começa em 2,5, sobe com "Fácil", desce com "Difícil"), com teto de 365 dias.
- Erro: fator de facilidade cai, intervalo zera, a questão reaparece ainda na mesma sessão.
- "Novas por dia" e "Máximo de revisões" limitam o tamanho da sessão (Ajustes).

## 8. Se o edital mudar de novo

Os códigos de tópico são só rótulos: trocá-los não afeta o histórico, que é gravado por `id` de questão. Para migrar, basta gerar um novo `data/index.json` e atualizar o campo `topico` das questões já existentes. Três regras que vale repetir:

1. **Nunca renumere um `id`.** Mudar `topico` é livre; mudar `id` apaga o histórico daquela questão.
2. **Questão cujo assunto mudou de matéria** vai para o arquivo da nova matéria com o id antigo e `materiaOrigem` preenchido.
3. **Questão cujo assunto saiu do edital** é removida, mas o registro correspondente continua no celular sem efeito nenhum — se o assunto voltar, basta reinserir a questão com o mesmo id para o histórico reaparecer.

Ao subir uma reestruturação, troque junto a `VERSAO` em `sw.js`, senão o celular continua servindo a versão antiga do cache.

### Histórico de reestruturações

| Data | O que mudou |
|---|---|
| 2026-10-12 | Primeira renumeração completa do programa. |
| 2026-12-02 | Novo conteúdo programático: códigos passaram a seguir a numeração do edital; Imposto de Importação e de Exportação migraram de Legislação Tributária para Legislação Aduaneira (item 5); 32 questões de assuntos extintos removidas (ver `questoes-removidas-2026-12-02.json`). |

## Estrutura

```
index.html                 shell do app
assets/app.css             estilos
assets/app.js              lógica: dados, repetição espaçada, telas
sw.js                      service worker (offline)
manifest.webmanifest       instalação como app
data/index.json            matérias, blocos e tópicos do edital
data/*.json                bancos de questões por matéria
docs/PROMPT-GERADOR.md     prompt pronto para gerar questões no formato
tools/validar.py           validador do banco
```
