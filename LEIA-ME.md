# Satoshi Mastermind v30: publicação segura

## O que a página já faz sozinha
- O endereço BTC só é aceite se passar a verificação matemática (bech32/bech32m ou base58check).
- Verificação cruzada (`vf`): a página vai buscar o teu endereço a até 4 ficheiros de texto independentes. Se algum **não coincidir**, esconde os donativos e mostra alerta vermelho.
- Mostra sempre o início e o fim do endereço para o visitante comparar.
- Cabeçalhos de segurança em `_headers` (CSP, HSTS, sem iframes).
- Gráficos: carrega `lightweight-charts.js` do teu próprio site primeiro (ver passo 5).

## O que tens de fazer tu (é aqui que os ataques reais acontecem)
1. **2FA com passkey/chave física** no GitHub, no alojamento (Netlify/Cloudflare/Vercel) e no registo do domínio.
2. **Bloqueio de transferência + DNSSEC** no domínio.
3. **Repositório protegido**: branch `main` com pull request obrigatório e commits assinados; desativa deploy por quem não és tu.
4. **Verificação independente**: cria ficheiros de texto só com o teu endereço BTC em sítios que um atacante teria de comprometer separadamente (ex.: `raw.githubusercontent.com/TU/REPO/main/donate.txt`, outro repo/conta, uma página fixada). Põe os URLs em `vf` no topo do `index.html`. Publica também o endereço na bio do X.
5. **Gráficos locais**: descarrega `lightweight-charts.standalone.production.js` (versão 4.2.3) do npm/GitHub oficial, grava como `lightweight-charts.js` ao lado do `index.html`. Depois podes remover `https://unpkg.com` do `script-src` no `_headers`.
6. **Monitor**: a pasta `.github/workflows/integridade.yml` compara de hora a hora o site publicado com o repositório. Define a variável `SITE_URL` nas definições do repo. Ativa notificações por email.
7. **Carteira**: usa uma carteira cujas chaves controlas (idealmente hardware). Faz um donativo de teste mínimo depois de publicar e confirma que chegou.

## Limites honestos
Nenhum código no próprio site consegue defender-se de alguém que controla o site inteiro (conta de alojamento ou DNS): essa pessoa pode remover também a verificação. Por isso o passo 4 (fontes fora do teu site) e os passos 1 a 3 são o que realmente protege. A verificação cruzada deteta a troca e avisa os visitantes; não a impede.
