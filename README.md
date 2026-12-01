# Buckshot Orelha — Multiplayer

Versão focada exclusivamente no multiplayer. O pacote mantém:

- salas públicas e privadas, entrada por código e convite de amigos;
- partidas online por conexão direta entre navegadores (WebRTC);
- modos Duelo, Equipes 2v2 e Todos contra todos;
- mesas de treino local contra bots;
- seleção de personagens, histórico de partidas e perfil;
- lista de jogadores, amigos, bloqueios, níveis e cosméticos desbloqueados por XP;
- localização em vários idiomas.

## Executar

Abra `index.html` em um navegador moderno ou publique os arquivos em um host estático. Para partidas online, os navegadores precisam conseguir estabelecer a conexão WebRTC; a descoberta de salas usa os serviços públicos configurados no código.

## Estrutura

- `index.html`: interface e lógica do multiplayer.
- `assets/`: sprites, interface, itens e sons utilizados no multiplayer.
- `pfpack.js`: imagens incorporadas de molduras, fundos, interface e emotes do perfil.
- `i18n.js`: traduções.

O modo história, progressão da campanha, finais, galeria e conquistas da campanha não fazem parte desta versão.
