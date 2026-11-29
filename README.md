# Better xCloud para TizenBrew (Samsung Tizen)

Módulo TizenBrew que abre o Xbox Cloud Gaming (`xbox.com/pt-BR/play`) com o
[Better xCloud](https://github.com/redphx/better-xcloud) 6.7.12 do redphx, com o
co-op local (vários controles) ligado por padrão.

## Arquivos

- `better-xcloud.user.js`: release oficial v6.7.12, sem alterações
  (sha256 bb78931b4ec94d68cb18da97fa4ae1f88e6b3103bc159905931b2238a51b517e).
- `bx-wrapper.js`: o mesmo script dentro de um invólucro que (1) só roda em www.xbox.com,
  (2) espera o `<html>` existir (o Better xCloud quebra se rodar antes), (3) evita carga dupla e
  (4) liga `localCoOp.enabled` se ainda não houver preferência.
- `service.js`: serviço do módulo (roda no TizenBrew, na TV). Conecta ao DevTools local da página e
  registra o `bx-wrapper.js` com `Page.addScriptToEvaluateOnNewDocument`, para ele rodar **antes**
  do carregador de scripts do Xbox, condição para os patches (incluindo o de co-op) pegarem. Se a
  página abriu antes do registro, recarrega uma vez. Também retoma páginas pausadas pelo depurador
  (o login da Microsoft trava sem isso) e reconecta quando a página troca de processo.

## Botão "Co-op local"

O `bx-wrapper.js` também põe um botão **Co-op local** no cabeçalho do xCloud. Ele lista os jogos da lista de
co-op do Better xCloud que estão no catálogo de nuvem do Game Pass (mercado BR), sem os relatados como não
funcionando, e abre a página do jogo. Navega por controle (direcional, A abre, B fecha) e pelo controle remoto da TV.
Código legível em `coop-menu.js`.

## Site novo (play.xbox.com)

Desde nov/2026 a Microsoft manda parte dos acessos de `www.xbox.com/play` para o site novo `play.xbox.com`,
onde o Better xCloud 6.7.x não funciona (e onde a TV recebe "Não há suporte para streaming neste dispositivo").
O redirecionamento é sorteado pela Akamai a cada carregamento, e o cookie `migrationuserstate=completed` o torna
permanente. Quando a página cai no `play.xbox.com`, o `bx-wrapper.js` passa pelo `/migration/clear` do próprio site
(que apaga esse cookie e volta para `www.xbox.com/pt-BR/play`) e repete até abrir o site antigo. Desiste após
15 tentativas em 2 minutos e mostra um aviso, para o caso de a Microsoft desligar o site antigo; aí só uma versão
do Better xCloud portada para o site novo resolve.

Motivo: no TizenBrew 2.0.5, `evaluateScriptOnDocumentStart` não abre o site, e a injeção normal
chega tarde quando os scripts do Xbox já estão em cache.

Instalação: TizenBrew → Module Manager → Add GitHub Module → `marcusvitalesilva-dot/tizenbrew-better-xcloud@<commit>` (fixar o commit evita o cache do jsDelivr).

Licença do Better xCloud: MIT (ver `LICENSE-better-xcloud`). Sem afiliação com Microsoft/Xbox.
