# PaceLife Matches - TODO

## Estrutura Base
- [x] Configurar navegação por abas (Matches, Conversas, Grupos, Perfil)
- [x] Implementar ScreenContainer para todas as telas
- [x] Configurar tema e cores da marca

## Aba Matches
- [x] Criar tela de lista de matches
- [x] Exibir avatar, nome, idade, distância e pace de cada match
- [x] Implementar botão para iniciar chat individual
- [ ] Implementar botão para adicionar a grupo
- [ ] Implementar menu de opções (desfazer match, ver perfil)
- [ ] Adicionar busca/filtro de matches

## Chat Individual
- [x] Criar tela de chat individual
- [x] Implementar histórico de mensagens
- [x] Implementar input de texto com envio
- [ ] Exibir indicador de digitação
- [x] Exibir status online/offline
- [x] Armazenar mensagens localmente (AsyncStorage)
- [x] Implementar scroll automático para última mensagem
- [x] Adicionar timestamp nas mensagens

## Aba Grupos
- [x] Criar tela de lista de grupos
- [x] Exibir nome, membros e última mensagem de cada grupo
- [x] Implementar botão para criar novo grupo
- [x] Implementar menu de opções (sair, deletar, silenciar)

## Criar Grupo
- [x] Criar tela de criação de grupo
- [x] Implementar campo de texto para nome do grupo
- [x] Implementar lista de matches com checkboxes
- [x] Exibir preview de membros selecionados
- [x] Implementar botão de confirmação
- [x] Validar seleção de pelo menos 2 membros

## Chat em Grupo
- [x] Criar tela de chat em grupo
- [x] Implementar histórico de mensagens com nome do remetente
- [x] Implementar input de texto com envio
- [x] Exibir lista de membros do grupo
- [ ] Implementar opção de adicionar novo membro
- [x] Implementar opção de sair do grupo
- [x] Implementar opção de deletar grupo (apenas criador)

## Gerenciamento de Conversas
- [x] Criar tela unificada de conversas
- [ ] Implementar abas: "Mensagens" e "Grupos"
- [x] Exibir lista de conversas com preview
- [ ] Implementar swipe para arquivar/deletar
- [x] Implementar menu de opções
- [x] Exibir indicador de mensagens não lidas
- [ ] Implementar busca de conversas
- [x] Implementar marcar como lido

## Aba Perfil
- [x] Criar tela de perfil do usuário
- [x] Exibir informações do usuário (avatar, nome, idade, bio)
- [x] Exibir estatísticas (total de matches, grupos, etc)
- [ ] Implementar botão de editar perfil
- [ ] Implementar botão de configurações
- [ ] Implementar botão de logout

## Funcionalidades Avançadas
- [ ] Notificações de novas mensagens
- [ ] Sincronização com servidor (opcional)
- [ ] Compartilhamento de localização em chats
- [ ] Compartilhamento de atividades em chats
- [ ] Reações em mensagens (emojis)
- [ ] Mensagens de voz
- [ ] Imagens em mensagens

## Testes e Qualidade
- [ ] Testar navegação entre telas
- [ ] Testar envio e recebimento de mensagens
- [ ] Testar criação de grupos
- [ ] Testar gerenciamento de conversas
- [ ] Testar persistência de dados (AsyncStorage)
- [ ] Testar responsividade em diferentes tamanhos de tela
- [ ] Testar dark mode

## Branding e Assets
- [x] Gerar logo da aplicação
- [x] Atualizar app.config.ts com nome e logo
- [x] Criar splash screen
- [x] Criar ícone para Android


## Sistema de Bate-Papo Funcional
- [x] Criar tela de chat com histórico de mensagens
- [x] Implementar envio e recebimento de mensagens em tempo real
- [x] Adicionar notificações de novas mensagens
- [x] Implementar indicador de digitação
- [x] Adicionar timestamp e status de leitura nas mensagens
- [x] Criar componente de input de mensagem reutilizável
- [x] Implementar persistência de histórico com AsyncStorage
- [ ] Adicionar animações de entrada de mensagens
- [ ] Implementar busca dentro do chat
- [ ] Adicionar opção de limpar histórico


## Compartilhamento de Localização GPS
- [x] Implementar permissões de localização (iOS/Android)
- [x] Criar hook para obter localização GPS atual
- [x] Adicionar botão de compartilhar localização no chat
- [x] Exibir mensagem de localização com mapa integrado
- [x] Calcular distância entre usuários
- [ ] Mostrar direção e tempo estimado até o outro usuário
- [x] Armazenar histórico de localizações compartilhadas
- [ ] Atualizar localização em tempo real durante a conversa
- [ ] Adicionar indicador visual de proximidade


## Integração com Google Maps
- [x] Instalar react-native-maps
- [x] Criar componente de mapa interativo
- [x] Adicionar marcadores de corredores próximos
- [x] Implementar filtro de distância
- [x] Exibir perfil ao clicar em marcador
- [x] Adicionar indicador de localização do usuário
- [x] Implementar zoom automático para corredores
- [x] Adicionar botão de iniciar conversa do mapa
- [x] Mostrar informações de pace e distância no marcador
- [ ] Implementar atualização em tempo real de localizações


## Histórico de Atividades (Aba Corrida)
- [x] Criar modelo de dados para atividades
- [x] Implementar tela de histórico de corridas
- [x] Exibir lista de corridas com data, distância, tempo e pace
- [x] Adicionar filtros por período (semana, mês, ano)
- [x] Criar gráfico de distância semanal
- [ ] Criar gráfico de pace médio
- [x] Exibir estatísticas totais (total de km, total de horas, média de pace)
- [x] Implementar detalhe de corrida individual
- [ ] Adicionar mapa da rota percorrida
- [x] Exibir calorias queimadas estimadas
- [ ] Implementar busca/filtro de corridas
- [ ] Adicionar opção de compartilhar corrida


## Rastreamento GPS em Tempo Real
- [x] Criar hook useRunTracking para gerenciar rastreamento
- [x] Implementar permissões de localização contínua
- [x] Criar tela de corrida ativa com mapa
- [x] Exibir estatísticas ao vivo (distância, tempo, pace, velocidade)
- [x] Implementar botões de iniciar/pausar/terminar corrida
- [x] Calcular distância entre pontos GPS
- [x] Armazenar rota com coordenadas
- [ ] Exibir rota no mapa durante corrida
- [ ] Implementar alertas de velocidade/pace
- [x] Salvar corrida automaticamente ao terminar
- [x] Integrar com histórico de atividades
- [ ] Exibir rota no detalhe da atividade


## Compartilhamento Social de Corridas
- [x] Criar modelo de dados para posts de corrida
- [x] Implementar botão de compartilhar na tela de atividades
- [x] Gerar card/foto da corrida com informações
- [x] Criar tela de feed com posts de corridas de amigos/matches
- [x] Implementar sistema de curtidas em posts
- [x] Implementar sistema de comentários em posts
- [x] Exibir avatar e nome do usuário no post
- [x] Adicionar filtro para mostrar apenas posts de amigos/matches
- [ ] Implementar notificação de nova curtida/comentário
- [x] Adicionar opção de deletar próprio post
- [x] Exibir estatísticas do post (curtidas, comentários)


## Notificações Push de Interações
- [x] Criar tipos e interfaces para notificações
- [x] Implementar hook useNotifications para gerenciar notificações
- [x] Solicitar permissões de notificação (iOS/Android)
- [x] Criar notificação ao receber curtida
- [x] Criar notificação ao receber comentário
- [x] Implementar histórico de notificações
- [x] Criar tela de centro de notificações
- [x] Adicionar badge com contagem de notificações não lidas
- [x] Implementar som e vibração nas notificações
- [x] Adicionar preferências de notificação (ligar/desligar)
- [ ] Implementar notificação de novo match
- [ ] Implementar notificação de nova mensagem no chat


## Perfil Detalhado com Badges
- [x] Criar tipos e interfaces para badges
- [x] Implementar hook useBadges para gerenciar badges
- [x] Criar tela de perfil expandida
- [x] Exibir informações do usuário (avatar, nome, bio, idade)
- [x] Exibir estatísticas principais (total km, total horas, média pace)
- [x] Criar seção de badges conquistadas com descrições
- [x] Implementar sistema de desbloqueio de badges
- [ ] Exibir histórico de últimas corridas no perfil
- [x] Adicionar seção de amigos/seguidores
- [x] Implementar botão de editar perfil
- [ ] Criar modal de edição de informações pessoais
- [ ] Adicionar opção de trocar foto de perfil


## Desafios Semanais com Badges
- [x] Criar tipos e interfaces para desafios
- [x] Implementar hook useWeeklyChallenges para gerenciar desafios
- [x] Criar tela de desafios semanais
- [x] Exibir progresso visual de cada desafio
- [x] Implementar sistema de recompensa ao completar desafio
- [x] Criar badges especiais para desafios completados
- [x] Integrar desafios com histórico de atividades
- [ ] Exibir desafios no feed
- [ ] Criar seção de desafios no perfil
- [x] Implementar sistema de descontos na loja
- [x] Exibir cupons de desconto após completar desafio
- [x] Integrar cupons com produtos da loja
- [ ] Criar notificação ao completar desafio
- [ ] Implementar ranking de desafios entre amigos


## Integração com Backend em Tempo Real
- [x] Configurar servidor Node.js com Socket.IO
- [x] Criar eventos de sincronização de mensagens
- [x] Criar eventos de sincronização de matches
- [x] Criar eventos de sincronização de notificações
- [x] Criar eventos de sincronização de atividades
- [x] Implementar autenticação com JWT
- [x] Criar hook useWebSocket para gerenciar conexão
- [x] Implementar reconexão automática
- [x] Criar sistema de salas (rooms) para chats
- [x] Implementar presença online/offline
- [x] Sincronizar desafios entre usuários
- [ ] Implementar ranking em tempo real


## Mensagens Diretas em Tempo Real
- [x] Criar modelo de dados para mensagens diretas
- [x] Implementar hook useDMChat para gerenciar conversas
- [x] Criar componente DMChatScreen para conversa individual
- [x] Implementar sincronização de mensagens via WebSocket
- [x] Adicionar indicador de digitação em tempo real
- [x] Implementar status de entrega (enviado/entregue/lido)
- [x] Adicionar timestamp e formatação de hora
- [x] Implementar busca de conversas
- [ ] Adicionar notificação de nova mensagem
- [x] Implementar presença online/offline do usuário
- [x] Adicionar reações em mensagens com emojis
- [x] Implementar exclusão de mensagens
- [ ] Adicionar compartilhamento de localização em DM
- [x] Implementar silenciamento de conversa


## Indicador de Digitação Melhorado
- [x] Criar componente TypingIndicator com animações
- [x] Implementar animação de pontos pulsantes
- [ ] Adicionar som de digitação (opcional)
- [x] Melhorar feedback visual do indicador
- [x] Sincronizar com WebSocket em tempo real
- [x] Exibir nome do usuário digitando
- [x] Suportar múltiplos usuários digitando simultaneamente
- [x] Adicionar transição suave de entrada/saída


## Otimização da Barra de Navegação
- [x] Melhorar design visual da tab bar
- [x] Adicionar animação de transição entre abas
- [x] Otimizar espaçamento e padding
- [x] Melhorar feedback visual ao clicar
- [ ] Adicionar badge de notificações nas abas
- [x] Implementar ícones mais claros e modernos
- [x] Adicionar efeito de ripple ou highlight na aba ativa
- [x] Otimizar performance da navegação


## Sistema de Login e Edição de Perfil
- [x] Criar tela de login com email/senha
- [x] Implementar tela de registro de novo usuário
- [x] Criar hook useAuth para gerenciar autenticação
- [x] Adicionar persistência de sessão com AsyncStorage
- [x] Criar tela de edição de perfil
- [ ] Implementar upload de foto de perfil
- [x] Adicionar campos: nome, bio, idade, pace médio
- [x] Exibir matches na aba Perfil
- [x] Exibir estatísticas de corrida no perfil
- [x] Implementar logout
- [x] Adicionar validação de formulários
- [x] Criar modal de confirmação de logout


## Busca e Filtros Avançados de Matches
- [x] Criar componente de barra de busca
- [x] Implementar filtro por distância (input)
- [x] Implementar filtro por pace (input)
- [x] Implementar filtro por idade (input)
- [x] Adicionar botão de limpar filtros
- [x] Implementar busca em tempo real
- [x] Exibir contador de resultados
- [ ] Salvar preferências de filtro
- [x] Adicionar filtro por status online
- [ ] Implementar ordenação (distância, pace, compatibilidade)


## Ordenação de Matches
- [x] Criar componente de seletor de ordenação
- [x] Implementar ordenação por distância (menor/maior)
- [x] Implementar ordenação por pace (mais rápido/mais lento)
- [x] Implementar ordenação por compatibilidade
- [x] Integrar com barra de busca
- [ ] Salvar preferência de ordenação
- [x] Exibir ícone de ordenação ativa


## Matches Favoritos
- [x] Criar hook useFavorites para gerenciar estado de favoritos
- [x] Implementar persistência de favoritos com AsyncStorage
- [x] Adicionar botão de favoritar em cards de matches
- [x] Criar componente FavoritesTab na aba Perfil
- [x] Exibir lista de matches favoritos com avatar, nome e distância
- [x] Implementar opção de remover de favoritos
- [x] Adicionar ícone de coração preenchido para matches favoritados
- [ ] Integrar favoritos com sistema de ordenação existente
- [x] Adicionar contador de favoritos na aba Perfil
- [ ] Implementar busca/filtro em favoritos


## Melhorias de Design UI/UX
- [x] Melhorar design da tela de conversas não encontradas
- [x] Melhorar design da tela de grupos vazios
- [x] Adicionar seção de Dúvidas/FAQ na barra de navegação
- [x] Criar ícone para seção de Dúvidas
- [x] Implementar tela de FAQ com perguntas frequentes
- [ ] Adicionar animações nas telas vazias
- [x] Melhorar feedback visual de estados vazios
- [x] Adicionar chamadas para ação (CTA) nas telas vazias
