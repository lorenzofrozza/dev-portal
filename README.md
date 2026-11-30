# .DEV — Ferramentas para desenvolvedores que não enviam seus dados

Formatar JSON, gerar CPF/CNPJ de teste, testar regex e comparar textos — **com tudo processado no seu navegador**. Nada do que você digita é enviado pela rede, e o portal funciona offline depois do primeiro acesso.

**👉 Acesse: https://lorenzofrozza.github.io/dev-portal/**

![Comparador de textos do .DEV](docs/validacao-resultados/tela-1280-diff.png)

## Por que existe

Ferramentas on-line como essas fazem parte da rotina de quem desenvolve e testa software, mas muitas processam no próprio servidor o que você cola — e o que se cola costuma ter dados de clientes, tokens e senhas. Em novembro de 2025, por exemplo, dois formatadores populares expuseram anos de conteúdo salvo por usuários, com milhares de credenciais.

O .DEV resolve isso pela arquitetura, não por promessa: **se funciona sem internet, é porque nada depende de enviar seus dados para fora.** E você pode conferir (veja abaixo).

## Ferramentas

| Ferramenta | O que faz |
|---|---|
| **Formatador / Validador JSON** | Formata, minifica e, se houver erro, aponta **linha e coluna** com o motivo em português. Preserva os valores exatamente como vieram (inclusive inteiros grandes). |
| **Gerador CPF/CNPJ** | Gera números **fictícios** válidos (dígito verificador módulo 11), com ou sem pontuação, e valida números digitados. Histórico só na memória da aba. |
| **Testador de Regex** | Destaca as ocorrências e lista os grupos de captura. Padrões que travariam a página, como `(a+)+$`, são interrompidos em 2 segundos. |
| **Diff de Código** | Compara dois textos linha a linha, unificado ou lado a lado, e copia o resultado no formato `diff -u`. |

## Usar no computador ou no celular

Basta abrir o link. Para usar como aplicativo, inclusive sem internet:

- **Chrome ou Edge no computador:** clique no ícone de instalar na barra de endereço.
- **Android (Chrome):** menu ⋮ → **Instalar app**.
- **iPhone (Safari):** Compartilhar → **Adicionar à Tela de Início**.

Espere o selo verde **"Offline pronto"** aparecer uma vez com internet. A partir daí, o portal abre e funciona sem conexão.

## Como funciona

![Arquitetura do .DEV](docs/assets/figura1_arquitetura.png)

- **Não existe servidor de aplicação nem API.** O GitHub Pages só entrega os arquivos estáticos no primeiro acesso.
- Um **Service Worker** guarda o portal no navegador e responde a partir desse cache — por isso funciona offline.
- Cada ferramenta é um **Web Component** independente, carregado só quando aberto.
- O que você digita é processado **em memória**, pela própria ferramenta. Não há `fetch`, formulário nem armazenamento com o seu conteúdo.
- **Nenhum recurso de terceiros:** sem CDN, sem fontes externas, sem analytics, sem anúncios.

## Verifique você mesmo

1. Abra o portal numa **janela anônima** (extensões do navegador fazem requisições próprias e confundem a inspeção).
2. Abra as ferramentas de desenvolvedor (**F12** ou **Cmd+Option+I**) → aba **Network**.
3. Abra uma ferramenta, limpe a lista (🚫) e use à vontade: **nenhuma requisição aparece**.
4. Desligue a internet e recarregue a página: **tudo continua funcionando**.

## Resultados da validação

| Verificação | Resultado |
|---|---|
| Requisições durante o uso das 4 ferramentas | **0** |
| Primeiro acesso | 17 requisições, todas para o próprio site (65 kB) |
| Offline | ✅ Chrome, Firefox, Safari no iPhone e app instalado |
| Testes automatizados | ✅ 22 de 22, incluindo milhares de entradas aleatórias |
| Telas de 360, 768 e 1280 px e uso só com teclado | ✅ |
| Usabilidade (escala SUS, 3 participantes) | **90,8** (meta: 70) |

Relatórios completos e capturas de tela em [`docs/validacao-resultados/`](docs/validacao-resultados/).

## Tecnologias

HTML, CSS e JavaScript (ES2022) **sem framework** · Web Components · Service Worker e Cache API · Web Worker · Tailwind CSS v4, compilado no build · testes com `node:test`.

Zero dependências em execução: o que roda no navegador é só o código deste repositório.

## Rodar localmente

Requer Node 20+ e Python 3.

```bash
npm install        # só dependências de build (Tailwind)
npm run css        # compila os estilos em assets/styles.css
npm run serve      # http://localhost:8080 (o Service Worker não funciona via file://)
npm test           # testes automatizados da lógica das ferramentas
```

Durante o desenvolvimento, deixe `npm run watch` rodando em outro terminal. Cada push na branch `main` é publicado automaticamente no GitHub Pages.

Quer contribuir ou adaptar? Leia antes as [regras do projeto](docs/REGRAS.md): a principal é que **nenhum dado do usuário pode ir para a rede**, e todo arquivo novo precisa entrar na lista do `sw.js` para continuar funcionando offline.

## Documentação

- [Requisitos](docs/REQUISITOS.md) — funcionais e não funcionais
- [Arquitetura](docs/ARQUITETURA.md) — estrutura de pastas e como adicionar uma ferramenta
- [Decisões técnicas](docs/DECISOES.md) — cada escolha não óbvia e o motivo
- [Protocolo de validação](docs/VALIDACAO.md) — casos de teste, inspeção de rede e teste offline
- [Plano de desenvolvimento](docs/PLANO.md) — os ciclos incrementais

## Sobre o projeto

Trabalho de conclusão (Projeto de Desenvolvimento de Software) do curso de Análise e Desenvolvimento de Sistemas da ULBRA Torres, 2026/2.

**Autor:** Lorenzo Taborda Frozza · **Orientador:** Daniel Ricardo de Souza
