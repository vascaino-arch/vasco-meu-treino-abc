# JUAN — Meu Treino ABC 18.12

Aplicativo pessoal de musculação com catálogo de exercícios, fichas A/B/C/ABS, diário de treino e sincronização entre dispositivos.

## Publicação

O aplicativo é publicado gratuitamente pelo GitHub Pages:
https://vascaino-arch.github.io/vasco-meu-treino-abc/

## Ativar login e sincronização (Supabase)

1. Crie um projeto em https://supabase.com/dashboard usando um e-mail que você consiga acessar.
2. Escolha a região South America (São Paulo), se disponível.
3. No projeto, abra **SQL Editor** → **New query**, cole todo o conteúdo de `supabase-setup.sql` e execute.
4. No **Connect dialog** do projeto (ou em **Settings → API Keys**), copie o **Project URL** e a chave **publishable** (ou a chave legada **anon public**).
5. Edite `supabase-config.js` neste repositório e preencha os campos `url` e `anonKey`. Essas duas informações são próprias para uso público no cliente. **Nunca use `service_role`, secret key ou senha do banco no navegador ou neste arquivo.**
6. Em **Authentication → URL Configuration**, defina a Site URL e adicione esta URL à lista de Redirect URLs:
   `https://vascaino-arch.github.io/vasco-meu-treino-abc/`
7. Mantenha o provedor **Email** habilitado. Crie a conta pelo painel de sincronização do aplicativo e confirme o e-mail, se o Supabase solicitar.

## Como funciona a sincronização

- Use o mesmo e-mail e senha em todos os aparelhos.
- Fichas, cargas, equipamentos, ciclos e histórico são sincronizados pela nuvem.
- As alterações são salvas localmente primeiro e enviadas automaticamente quando houver internet.
- Realtime atualiza os outros aparelhos; ao voltar ao app ou à internet, ele também consulta a versão mais recente.
- Se dois aparelhos alterarem dados ao mesmo tempo, o aplicativo pede que você escolha qual versão manter, evitando sobrescrita silenciosa.
- A primeira conexão envia os dados locais se ainda não houver cópia na nuvem. Em um aparelho novo sem dados locais, baixa a cópia da nuvem automaticamente.
- O backup JSON continua disponível como proteção adicional.

## Segurança e privacidade

- O repositório e o site são públicos, mas as linhas da tabela têm RLS e cada usuário autenticado só pode ler a própria linha.
- A gravação é feita por uma função que usa o ID obtido da sessão autenticada e valida conflitos de versão.
- A chave publishable/anon pode aparecer no código público; a proteção real depende das políticas RLS e da função SQL instaladas.
- Nunca publique a chave `service_role`, uma secret key ou a senha do banco.
- O banco contém os registros de treino associados ao ID da conta autenticada.

## Arquivos importantes

- `index.html` e `app.html`: aplicativo.
- `supabase-setup.sql`: tabela, RLS, função segura de gravação e Realtime.
- `supabase-config.js`: URL e chave pública do projeto.
- `sw.js`: cache do app e suporte offline básico.

No plano Free, o Supabase oferece uma cota inicial adequada a projetos pessoais, mas pode pausar projetos com pouca atividade durante uma semana. Os dados permanecem guardados e o projeto pode ser reativado pelo painel. Confira os limites vigentes antes de depender do serviço para uso contínuo.

A hospedagem GitHub Pages e o uso do Supabase dependem dos limites e condições dos planos vigentes.

## Aeróbico diário (18.0)
Ficha independente, registro de sessões com duração, velocidade, inclinação, frequência cardíaca, distância e resistência opcionais. Dados no objeto `state.cardio18`, incluído no backup e no payload existente do Supabase, sem migração SQL. Atualize todos os dispositivos antes de registrar novos treinos.


## Versão 18.3
Instruções de instalação do PWA específicas para Brave desktop e Android, apresentadas quando o navegador não fornece o prompt automático de instalação.


## Layout responsivo — versão 18.5
- Desktop em paisagem: aproveita a largura do monitor e mantém painéis em colunas.
- Monitor em retrato: reorganiza o conteúdo em uma coluna, com navegação compacta.
- Celular: botões e formulários adaptados ao toque, sem rolagem horizontal.
- Manifesto PWA configurado para permitir orientação horizontal ou vertical.


## Faixas de frequência cardíaca — versão 18.6
- Idade editável, com valor inicial de 37 anos e salvamento junto aos dados do treino.
- FC máxima estimada por 220 − idade.
- Faixa moderada de referência: 65–75% da FC máxima estimada.
- Faixa vigorosa: 76–96% da FC máxima estimada.
- Referência de intervalos intensos voltados ao VO₂máx: 90–95% da FC máxima estimada.
- As faixas são referências populacionais, não substituem teste individual; FatMax varia entre pessoas e condições.


## Versão 18.7 — 08/12/2026
Cronômetro de ficha A/B/C/ABS com pausa, retomada e encerramento ao abrir o registro. A duração em segundos é gravada no diário, calendário, backup e payload existente da nuvem. Registros anteriores não recebem duração inventada. A duração mensal de musculação exclui ABS e aeróbico. Atualize todos os dispositivos antes de registrar novas sessões. O aeróbico mantém o fluxo manual.


## Versão 18.8 — 08/12/2026
Ao iniciar, escolha A/B/C/ABS em uma janela. A contagem começa na seleção e abre a ficha correspondente. Cronômetro flutuante compacto e semitransparente com pausa/retomada e finalizar/registrar; tocar no tempo volta à ficha ativa. Mantém a duração e a sincronização existentes. Aeróbico sem mudanças.


## Versão 18.9 — 08/12/2026
O cronômetro flutuante tem botão × para cancelar e zerar a sessão em andamento, com confirmação, sem excluir fichas ou histórico. Fundo com opacidade de 62% (antes 84%) e menor desfoque. Demais funções preservadas.


## Versão 18.10 — 17/12/2026
O menu de atalhos permanece fixo no topo durante a rolagem. Em celulares, os sete destinos ficam em uma faixa horizontal compacta e deslizável, preservando o acesso a Mapa muscular, Biblioteca, Minha ficha, Equipamentos, Aeróbico, Progresso e Backup sem cobrir grande parte do conteúdo.


## Versão 18.11 — 17/12/2026
Ao iniciar um treino, a ficha escolhida fica flutuante e fixa abaixo do menu de atalhos, mostrando exercícios, séries, repetições e cargas durante toda a sessão. Ao pausar o cronômetro, o painel volta ao lugar normal e libera a tela para pesquisar no restante do aplicativo; ao retomar, a ficha torna-se fixa novamente. Ao finalizar ou cancelar, o comportamento normal é restaurado.


## Versão 18.13

- Faixa da ficha ativa integrada à borda superior, com transparência, e cronômetro flutuante mais compacto e translúcido.

## Versão 18.12 — 18/12/2026
Correção do modo de treino: o menu de atalhos fica preso no topo e a ficha ativa encaixa imediatamente abaixo, sem deslocar a página ao iniciar o cronômetro. A ficha usa posicionamento fixo reforçado durante toda a rolagem. Ao pausar, a ficha libera a tela; ao retomar, volta à posição fixa.
