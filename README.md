# [PT-BR] Versão Brasileira (Gold / Silver / Crystal)

Porte da tradução PT-BR dos jogos *Pokémon Gold*, *Pokémon Silver* e *Pokémon Crystal*, feitos pelo antigo grupo Tradu-Roms, para o formato de **mod para o gen1recomp**.

Em se tratando de traduções para os jogos de Pokémon Gold/Silver/Crystal (GSC), as mais difundidas tem sido as do grupo Tradu-Roms, feitas entre 2001~2005 pelos membros R_Lopes, Night_Shadown e fserve, [com destaque para a do Crystal](https://romhackers.org/traducoes/portatil/game-boy-color/pokemon-crystal-version-tradu-roms/). Foram traduções que seguiram bastante à risca o anime de Pokémon que passava na época, adotando sua mesma terminologia e contando com diversas revisões até 2005. É uma tradução relativamente sólida para a sua época, mesmo estando defasada com relação às terminologias mais atuais.

Com o passar dos anos, o grupo Tradu-Roms se desfez, porém um dos membros antigos do grupo, o fserve, agora faz parte do grupo [Elite dos Quatro Traduções](https://e4t.com.br/), que tem traduzido jogos mais recentes da série e mantendo as mesmas terminologias oficiais. Sempre tem havido o desejo de revisitar as traduções antigas de Pokémon GSC, então o fserve nos concedeu permissão para atualizar as traduções antigas, desde que creditando todos os envolvidos no processo.

Assim surgiu esse projeto. A ideia é fazer uso pleno do [gen1recomp](https://github.com/bryanthaboi/gen1recomp), que possibilita implementar vários aprimoramentos de QoL no jogo original, principalmente a fonte [Fusion Pixel](https://github.com/TakWolf/fusion-pixel-font), de largura variável, o que nos permitirá desabreviar um monte de coisas e também resultará em diálogos bem mais dinâmicos e com menos pausas. Também contará com gráficos expandidos, podendo aumentar eles se necessário.

Na parte textual, optei por usar IA para inicialmente extrair todos os textos da fã-tradução do Pokémon Crystal para um arquivo .txt, e em seguida portá-los para uma mod de tradução do gen1recomp. Isso resultou em cerca de 80% dos textos portados, e os 20% restante terá de ser retraduzido do zero. E também será preciso fazer uma revisão completa nos scripts para fazerem o devido uso da fonte nova, o que será possível de ser feito com a ferramenta [game-dialog-previewer](https://github.com/leomontenegro6/game-dialog-previewer) que desenvolvi para este fim.

Os arquivos foram subidos para o repositório pra fazer uso de versionamento e evitar perda de trabalho. A ideia será fazer o porte/retradução/revisão aos poucos e seguir commitando correções sempre que determinados marcos forem atingidos. Está marcado como WIP (Work in Progress), mas será atualizado no futuro. Bugs e pendências serão anotados no [TODO.md](TODO.md).

A mod foi testada por mim tanto no PC como no meu celular, e também tanto com o jogo avulso como combinando com algumas mods. Ela funcionou muito bem em conjunto com as seguintes mods:

- [Gmarc's Gen 2 Voxel Mod](https://github.com/gmarcmods/gmarcs_gen2_voxel_mod): Adiciona cenários 3D com voxels. É a mod de voxels mais estável dentre as que testei. É um tanto pesado e requer consumo adicional de armazenamento para o precache das texturas.
- [Kanto Gear](https://github.com/AverageConsumer/kanto-gear): Adiciona uma tela touch inferior, com diversos widgets complementares ao jogo. Excelente para jogadores de portáteis com duas telas, ou jogadores querendo jogar o jogo com o celular na vertical. Ela inclusive conta com uma tradução PT-BR que ajudei a fazer, junto aos criadores.
- [Nuzlocke](https://github.com/Deluxe0111/nuzlocke): Permite gerar partidas customizadas configuráveis, com regras tipo: morte permanente, aleatorizador de pokémon e itens em regiões, etc. Usei mais pelo aleatorizador, e funcionou muito bem.
- [Gen1Arena](https://github.com/wild1walker/Gen1Arena): Troca os fundos de batalha padrões por imagens 2D, variando de acordo com o local que o jogador se encontra. Inclui um conjunto padrão de backgrounds feitos pela comunidade, aparentemente feitos com IA.

E é isso. Espero que usufruam do gen1recomp com essa tradução, tal qual também usufruímos no processo.

## Créditos

- **Tradu-Roms**: Tradução original de GSE para GBC, lançada no começo dos anos 2000 por R_Lopes, Night_Shadown e fserve;
- **Elite dos Quatro Traduções**: Atualização da terminologia da tradução, e retradução de diversas partes do jogo;
- **Solid One**: Criação do mod, port dos textos, e revisão.
- **Hyd**: Suporte técnico, revisão, e pitacos profissionais.

## Trabalho Humano vs Inteligência Artificial

Decidi adicionar esse aviso nos meus projetos para fins de transparência, quanto a quais áreas dele teve envolvimento de IA e quais não tiveram.

Na parte criativa, todos os textos traduzidos, gráficos editados, revisão textual e testes ingame foram todos feitos manualmente pelo pessoal da Tradu-Roms lá em 2001~2005.

Na parte das ferramentas, o grosso do trabalho de porte de scripts, consistindo num gigantesco trabalho de ctrl+c e ctrl+v de linhas, foi fortemente automatizado por IA num processo que gastou vários tokens de IA. Utilizei bastante GitHub Copilot dentro do VSCode, onde nele configurei um workspace contendo o arquivo .txt com a tradução da Tradu-Roms numa pasta, os arquivos de uma mod de tradução em outra, e um AGENTS.md contendo todas as instruções de qual é o objetivo final a ser atingido. Isso permitiu fazer em semanas o que normalmente levariam meses.

Dito isso, estimo que cerca de metade do projeto consiste de trabalho humano, e o restante de inteligência artificial, usado largamente para fins de automação e desenvolvimento assistido por IA.

## Imagens

![alt text](screenshots/PNG/01.png) ![alt text](screenshots/PNG/02.png)

![alt text](screenshots/PNG/03.png) ![alt text](screenshots/PNG/04.png)

![alt text](screenshots/PNG/05.png) ![alt text](screenshots/PNG/06.png)

![alt text](screenshots/PNG/07.png) ![alt text](screenshots/PNG/08.png)

![alt text](screenshots/PNG/09.png) ![alt text](screenshots/PNG/10.png)

## Instalação

1. Assegure-se de ter importado as roms do Pokémon Gold, Silver e/ou Crystal.
2. Vá na seção releases do repositório, baixe o arquivo .zip da versão mais recente, e instale no gen1recomp através de sua interface.
3. Execute o jogo e verifique se o mesmo passa a ficar em português.