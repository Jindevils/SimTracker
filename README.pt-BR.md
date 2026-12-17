<p align="center">
  <img src="docs/logo_circulo.png" width="160" alt="Sim Tracker">
</p>

<h1 align="center">Sim Tracker</h1>

<p align="center">
  <b>Um diário vivo da sua cidade em The Sims 3.</b><br>
  Acompanhe os Sims que você escolher e veja tudo o que aconteceu com eles, mesmo quando você não está jogando com eles.
</p>

<p align="center">
  🇺🇸 <a href="README.md">English</a> · 🇧🇷 <b>Português</b>
</p>

> **Status:** em desenvolvimento. Os arquivos do mod ainda não estão disponíveis aqui; esta página mostra o que ele faz.

## Para que serve

A cidade vive sozinha: Sims namoram, casam, se mudam, mudam de emprego, têm filhos e morrem sem você ver. O **Sim Tracker** registra tudo isso com data e hora do jogo e organiza num painel próprio, no estilo da interface do The Sims 3, que abre por um atalho de teclado sem sair do jogo.

![Novidades dos Sims acompanhados](docs/acompanhados.png)

## O que ele faz

**Novidades dos acompanhados**
- Você escolhe quais Sims acompanhar, de qualquer lar da cidade.
- A cada hora do jogo o mod confere o que mudou e transforma em cartões: namoro, noivado, casamento, separação, gravidez, filhos, adoção, emprego, promoção, demissão (com o motivo), aposentadoria, mudança de casa, viagem, mudança de fase, morte (com a causa), habilidades dominadas, traços novos, desejo de vida realizado, melhores amigos e inimigos.
- Acontecimentos do mesmo evento são juntados (o casal que casou, os pais do bebê, a família que se mudou), e cada tipo tem várias frases diferentes para o texto não ficar repetitivo.
- O painel aberto se atualiza sozinho quando algo acontece, e o ícone recolhido mostra quantas novidades você ainda não viu.
- Filtros por tipo de acontecimento, por período e por grupo, além de lembretes do tipo "me avise quando a família da Ágata tiver um bebê".

**Jornal da cidade**

Uma "gazeta" com as manchetes do dia de todos os moradores: casamentos, nascimentos, mudanças, empregos novos, destaques da semana (a família mais rica, o Sim mais agitado).

![Jornal da cidade](docs/cidade.png)

**Ficha de cada Sim**
- Idade e dias até a próxima fase, traços, desejo de vida, trabalho ou escola, família, lar, endereço, gostos e signo.
- **Segredos:** traços e gostos só aparecem depois que a sua família ativa os descobre no jogo, para manter a graça de conhecer os Sims.
- Histórico completo (só do Sim, do lar inteiro ou por geração), marcos da vida, árvore genealógica, relacionamentos, anotações e grupos.
- Clique no endereço ou em **Ir até** e a câmera do jogo vai até a casa ou até o Sim.

![Ficha do Sim](docs/ficha.png)

**Meu Sim e diário**

A família que você está jogando fica no topo, com um diário de páginas datadas e momentos que você mesmo escreve (com ícones), guardados no save.

![Diário](docs/diario.png)

**Sinder** ❤️

Um "aplicativo de namoro" dentro do painel: escolha um Sim solteiro, marque os traços e gostos que ele procura e passe pelos cartões dos moradores compatíveis.
- Dê like e os dois passam a se conhecer no jogo. Dê X e o Sim sai da busca.
- Os perfis podem **mentir**: traços ainda não descobertos aparecem como o Sim *diz* ser, e às vezes não é verdade.
- **Chamar para sair:** o pretendente liga para o seu Sim e, se você aceitar, os dois vão juntos a um lugar público da cidade.
- As novidades amorosas dos pretendentes aparecem no painel.

![Sinder](docs/sinder.png)

**Comparar dois Sims**

Lado a lado: o laço entre eles (com frases como "Bruno é o amor da vida de Ágata" ou "Fábio é uma pedra no sapato de Ágata"), o que têm em comum, traços, gostos e a linha do tempo a dois.

![Comparar](docs/comparar.png)

**E mais**
- Janelinha rápida de novidades, aberta por um segundo atalho ou pelo ícone recolhido.
- Busca avançada (fase, sexo, situação amorosa, traços, trabalho, dinheiro).
- Herdeiros: quando um acompanhado morre, o mod sugere quem continua a história.
- Exportar a história de um Sim como um resumo em texto corrido.
- Três visuais (The Sims 3, claro e escuro), tamanho de letra ajustável e atalhos configuráveis.
- Em português e inglês, com arquivos de idioma que qualquer pessoa pode traduzir.

<p align="center">
  <img src="docs/janelinha.png" width="300" alt="Janelinha">
  <img src="docs/escuro.png" width="520" alt="Visual escuro">
</p>

## Como funciona

São duas partes, instaladas juntas:

| Arquivo | Onde | O que faz |
|---|---|---|
| `SimTracker.package` | `Documentos\Electronic Arts\The Sims 3\Mods\Packages\` | Mod de script: lê os dados do jogo, registra os acontecimentos e guarda tudo no save. |
| `SimTracker.asi` | `The Sims 3\Game\Bin\` (precisa de um carregador de ASI) | Vigia os atalhos de teclado e abre o painel, que roda numa janela própria por cima do jogo. |

- Atalhos padrão: **Ctrl+Shift+T** abre o painel e **Ctrl+Shift+N** abre a janelinha (dá para trocar nas Configurações).
- Os Sims acompanhados, o histórico, as anotações, os grupos e o diário ficam **no save** e sobrevivem a salvar, sair, viajar e mudar de cidade.
- Funciona com o jogo base; conteúdo de expansões só aparece se você tiver a expansão.
- Convive com a suíte NRaas (StoryProgression, MasterController, ErrorTrap e outros).

## Requisitos

- The Sims 3 na versão **Steam 1.67** (o painel usa recursos específicos dessa versão; a versão da EA App ainda não é suportada).
- Um carregador de ASI para o `SimTracker.asi`.
- Opcional: NRaas StoryProgression. O Sim Tracker funciona sem ele e registra o que mudar na cidade (a progressão de história do próprio jogo e a sua família ativa); com o StoryProgression a cidade só se mexe mais, e há mais o que contar.

---

<sub>As capturas usam os dados de exemplo da prévia do painel. The Sims 3 é marca registrada da Electronic Arts; este é um mod não oficial, feito por fã.</sub>
