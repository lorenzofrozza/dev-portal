# Evidências da validação manual — 29/11/2026

Portal publicado: `https://lorenzofrozza.github.io/dev-portal/`.
Versão: Service Worker `dev-v9` nas capturas de rede, offline e app instalado; `dev-v10` nas demais (a v10 só retirou um aviso do console quando offline, sem mudança visível).
Complementa a [bateria de testes de 15/11](2026-11-15-bateria-de-testes.md), que cobriu a lógica e a interface em ambiente local. A avaliação de usabilidade (SUS) está em [2026-11-29-sus.md](2026-11-29-sus.md).

As capturas de rede foram feitas em **janela anônima do Chrome**, em que as extensões ficam desativadas e não há nada guardado: equivale ao primeiro acesso de um usuário sem extensões (ver "Achados" abaixo).

## 1. Primeiro acesso (RNF03 — nenhum recurso de terceiros)

| Captura | Obtido | |
|---|---|---|
| [primeiro-acesso.png](primeiro-acesso.png) | **17 requisições, 65,2 kB transferidos**, todas para `lorenzofrozza.github.io` (coluna Domain) | ✅ |
| [primeiro-acesso-filtro.png](primeiro-acesso-filtro.png) | filtro `-domain:lorenzofrozza.github.io` → **0 / 17** requisições | ✅ |

As 17 são a página, o CSS, o `app.js`, a ferramenta aberta e o próprio Service Worker guardando os arquivos do portal para uso offline (iniciador `sw.js`).

![Primeiro acesso](primeiro-acesso.png)

## 2. Uso das ferramentas (RNF01 — nenhum dado do usuário na rede)

Protocolo: abrir a ferramenta, limpar a lista da aba Network, usar a ferramenta, conferir a lista.

| Captura | Ação | Requisições durante o uso | |
|---|---|---|---|
| [rede-json.png](rede-json.png) | formatar `{"nome":"Ana","idade":30}` | 0 | ✅ |
| [rede-cpf.png](rede-cpf.png) | gerar 3 CPFs | 0 | ✅ |
| [rede-regex.png](rede-regex.png) | `\d+` em `a1 b22` → 2 ocorrências | 0 | ✅ |
| [rede-diff.png](rede-diff.png) | `a`/`b` × `a`/`c` → +1 / −1 · 1 igual | 0 | ✅ |

## 3. Funcionamento offline (RNF02)

| Captura | Ambiente | Obtido | |
|---|---|---|---|
| [offline-chrome.png](offline-chrome.png) | Chrome, macOS, Wi-Fi desligado (menu aberto na captura) | página recarregada e diff funcionando; **5 requisições, todas servidas pelo Service Worker, 0 B pela rede** | ✅ |
| [pwa-instalado.png](pwa-instalado.png) | app instalado (janela própria), Wi-Fi desligado (ícone riscado) | validação de JSON com erro na linha 1, coluna 8 | ✅ |
| [offline-firefox.png](offline-firefox.png) | Firefox, macOS, Wi-Fi desligado (ícone riscado) | CPF gerado; **5 requisições, todas "service worker", 0 B transferidos** | ✅ |
| [offline-ios.png](offline-ios.png) | Safari, iPhone, modo avião | página recarregada offline e CPF gerado | ✅ |

![Offline no Chrome](offline-chrome.png)

## 4. Telas (RNF05)

Capturas com o modo de dispositivo do Chrome (largura em pixels de tela; os arquivos têm o dobro por causa da tela Retina).

| Captura | Largura | Obtido | |
|---|---|---|---|
| [tela-360-json.png](tela-360-json.png) | 360 | erro do JSON com `^` na coluna, sem rolar para o lado | ✅ |
| [tela-360-cpf.png](tela-360-cpf.png) | 360 | gerador e validador empilhados | ✅ |
| [tela-360-regex.png](tela-360-regex.png) | 360 | flags quebram em linhas, ocorrências destacadas | ✅ |
| [tela-360-diff.png](tela-360-diff.png) | 360 | campos empilhados, diff unificado com sinais + e − | ✅ |
| [tela-768-diff.png](tela-768-diff.png) | 768 | barra lateral visível, campos empilhados | ✅ |
| [tela-1280-diff.png](tela-1280-diff.png) | 1280 | barra lateral, campos lado a lado | ✅ |

Em 360 px o menu de ferramentas vira uma fileira de botões que desliza para o lado — é o padrão do layout móvel (wireframe em `docs/assets/`); a página em si não rola na horizontal.

## 5. Teclado (RNF06)

Percorridas as 4 ferramentas só com Tab, Shift+Tab, Enter e Espaço, sem mouse: todos os controles alcançáveis, foco sempre visível, ações acionadas pelo teclado (inclusive "Mostrar na entrada" no JSON e as flags do regex). ✅

## 6. Achados durante a validação

1. **Extensões do navegador aparecem na aba Network.** Na primeira captura, feita no perfil normal do Chrome, surgiram requisições a `fonts.googleapis.com` e a dois identificadores de extensão. A origem era uma extensão instalada que injeta a fonte Inter em todas as páginas (iniciador: o `app.js` da extensão, com mais de 600 linhas; o do portal tem 103). O código do portal não tem nenhuma referência a essas origens. Porém o Service Worker repassava esses pedidos, e a aba Network mostrava `sw.js` como iniciador — parecia que o portal os fazia. **Corrigido na `dev-v9`:** o Service Worker agora ignora pedidos de outra origem (registro em `DECISOES.md`). As capturas passaram a ser feitas em janela anônima.
2. **Aviso no console quando offline.** Ao abrir o portal sem internet, a checagem de versão nova do Service Worker falhava (esperado) e o erro aparecia no console. **Corrigido na `dev-v10`:** a falha é tratada.

Os dois achados reforçam o protocolo de validação: a aba Network mostra também o que o navegador do usuário faz por conta própria, então a inspeção deve ser feita sem extensões, e o iniciador de cada requisição deve ser conferido.

## 7. Limitações

- **Chrome no Android não testado** (sem aparelho disponível). Apesar de compartilhar a base de renderização do Chrome para macOS, o Chrome no Android tem integração com o sistema, instalação e permissões próprias, então o resultado no computador não vale como validação no Android. Fica como limitação em aberto.
- Capturas de 768 e 1280 px mostram o diff na visualização unificada; a lado a lado foi conferida na bateria de 15/11.
