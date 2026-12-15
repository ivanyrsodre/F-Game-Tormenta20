# Tormenta20 — RPG tático (projeto de fã)

Projeto independente de fã, em desenvolvimento, feito com Godot 4.3. A proposta é experimentar uma adaptação digital de regras de Tormenta20 em um RPG tático isométrico, com criação de personagens, formação de grupo e combates por turnos.

Este repositório reúne um protótipo jogável e ferramentas de desenvolvimento. **Ainda não é um jogo completo nem uma adaptação oficial.** O foco atual está na criação e progressão de personagens e na simulação de encontros de combate.

## Aviso sobre Tormenta20 e direitos autorais

Este é um projeto de fã, independente e sem fins lucrativos. Não tenho intenção de infringir direitos autorais, marcas ou outros direitos relacionados a Tormenta20. Tormenta20, seu universo, seus nomes, personagens e materiais oficiais pertencem aos respectivos titulares. Este projeto não é afiliado, patrocinado, aprovado ou endossado pela Jambô Editora, pelos autores ou por outros titulares de direitos.

A publicação como projeto de fã e a ausência de lucro não concedem, por si só, autorização para usar ou redistribuir material protegido. O código, os textos, as imagens, os sons, os nomes e os demais recursos do repositório devem ser identificados conforme sua autoria e licença. Recursos de terceiros só devem ser publicados quando houver autorização ou uma licença que permita esse uso. Este projeto não substitui os livros nem os produtos oficiais.

## Como funciona

O jogador cria personagens, organiza um grupo e participa de encontros em mapas táticos. O combate acontece em um mapa dividido em casas, com movimentação, ações, ataques, magias, condições e efeitos de área. Há também uma tela de combate de teste para escolher inimigos e ajustar o tamanho do mapa antes de iniciar o encontro.

O protótipo inclui criação de personagens, seleção de raça e classe, atributos, perícias, poderes e progressão de nível. O grupo pode ter até seis personagens. Os dados do grupo são salvos localmente pelo jogo.

## Mecânicas implementadas

Entre os sistemas presentes no projeto estão:

- Criação e edição de personagens e grupos, com opções de raça, classe, atributos, perícias, poderes e aparência.
- Progressão de personagem do nível 1 ao 20, com experiência, PV, PM e escolhas de evolução.
- Combate tático em mapa isométrico, com iniciativa, deslocamento, ataques corpo a corpo e à distância, inimigos e mapas de teste configuráveis.
- Magias e habilidades com efeitos de combate, testes de resistência, custos de PM, áreas de efeito e efeitos recorrentes.
- Condições de combate, incluindo efeitos sobre atributos, perícias, deslocamento, defesa e ações.
- Inventário, loja, equipamentos, carga, consumíveis, munições e melhorias de itens.
- Companheiros, montarias e formas de transformação em diferentes graus de implementação.
- Acampamento, descanso, recuperação de recursos e alguns serviços de viagem.

A implementação tenta aproximar diversas regras do sistema de mesa, mas algumas decisões foram simplificadas para funcionar em um jogo digital. As regras e os limites de cada mecânica podem ser consultados nos arquivos da pasta `docs/`.

## Estado do desenvolvimento

O projeto está em beta e continua incompleto. A auditoria registrada em `docs/FALTA.md` indica que os poderes gerais listados nessa auditoria têm efeitos mecânicos implementados. Ainda há poderes de classe que aparecem apenas como texto: **43 de 298**. A mesma auditoria lista **25 de 230 itens** sem mecânica implementada.

Algumas magias de exploração, informação ou narrativa ainda não têm efeito simulado no combate. Outras têm apenas parte dos efeitos ou aprimoramentos implementados. Há também regras que dependem de uma mesa e de decisões do mestre e que não se traduzem diretamente para o protótipo.

O projeto não oferece, neste estágio, uma campanha completa com história, missões e mundo explorável. Ainda são necessários testes de ponta a ponta, revisão de regras, correções e ajustes de equilíbrio. Consulte `docs/FALTA.md`, `docs/PENDENCIAS.md` e as notas específicas em `docs/` para ver o que está feito e o que permanece parcial ou pendente.

## Requisitos e execução

- Godot 4.3 ou versão compatível mais recente.
- Abra `project.godot` no Godot Project Manager e execute o projeto com **F5 / Executar Projeto**.
- O projeto usa GDScript e dados em arquivos JSON dentro de `data/`.

## Estrutura do repositório

- `scenes/` — cenas do Godot.
- `scripts/` — lógica de interface, combate, regras e estado do jogo.
- `data/` — dados de raças, classes, poderes, inimigos, magias, itens e configurações.
- `assets/` — recursos gráficos usados pelo protótipo.
- `docs/` — documentação de mecânicas, pendências e limitações.
- `tools/` — ferramentas de geração e manutenção de dados.

## Relatos e sugestões

Relatos de bugs, sugestões e correções podem ser enviados pela aba **Issues** do GitHub. Ao relatar um problema, informe a versão do Godot, os passos para reproduzi-lo e, se possível, inclua uma captura de tela ou a mensagem de erro.

## Licença

O arquivo do projeto recebido para preparar este texto não declara uma licença para o código. Antes de publicar o repositório, defina e inclua uma licença para o conteúdo original que você controla. A licença do código original não concede direitos sobre Tormenta20 nem sobre recursos de terceiros; esses materiais precisam de autorização ou licenciamento próprio.
