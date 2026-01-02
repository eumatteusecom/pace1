# Design da Aplicação PaceLife Matches

## Visão Geral

A aplicação PaceLife Matches é uma plataforma de conexão para corredores, permitindo que usuários façam matches com outros corredores e se comuniquem através de chats individuais ou em grupo. A interface segue os padrões do iOS Human Interface Guidelines com orientação em retrato (9:16) e otimização para uso com uma mão.

## Lista de Telas

1. **Home (Feed)** - Feed de atividades dos matches
2. **Matches** - Lista de todos os matches realizados
3. **Chat Individual** - Conversa 1:1 com um match
4. **Grupos** - Lista de grupos criados
5. **Criar Grupo** - Interface para criar novo grupo com múltiplos matches
6. **Chat em Grupo** - Conversa com múltiplos participantes
7. **Gerenciamento de Conversas** - Visualizar, arquivar ou deletar conversas
8. **Perfil** - Informações do usuário e configurações

## Conteúdo Primário e Funcionalidade

### Home (Feed)
- **Conteúdo**: Posts de atividades de corredores (distância, pace, tempo)
- **Componentes**: 
  - Card de desafio semanal no topo
  - Lista de posts com avatares, nomes e métricas de corrida
  - Botões de like e comentário
- **Funcionalidade**: Visualizar atividades recentes dos matches

### Matches
- **Conteúdo**: Lista de usuários com os quais houve match
- **Componentes**:
  - Cada match exibe: avatar, nome, idade, distância, pace
  - Ícone de chat para iniciar conversa
  - Ícone de mais opções (menu)
- **Funcionalidade**: 
  - Iniciar chat individual
  - Adicionar a grupo
  - Ver perfil completo
  - Desfazer match

### Chat Individual
- **Conteúdo**: Histórico de mensagens com um match específico
- **Componentes**:
  - Header com nome do match e status online
  - Lista de mensagens (próprias à direita, do outro à esquerda)
  - Input de texto com botão enviar
  - Indicador de digitação
- **Funcionalidade**:
  - Enviar/receber mensagens
  - Ver histórico
  - Compartilhar localização ou atividade

### Grupos
- **Conteúdo**: Lista de grupos de conversa
- **Componentes**:
  - Card de cada grupo com nome, avatar do criador, número de membros
  - Preview da última mensagem
  - Horário da última mensagem
  - Ícone de mais opções
- **Funcionalidade**:
  - Abrir chat em grupo
  - Sair do grupo
  - Deletar grupo (se criador)
  - Silenciar notificações

### Criar Grupo
- **Conteúdo**: Seleção de múltiplos matches para criar grupo
- **Componentes**:
  - Campo de texto para nome do grupo
  - Lista de matches com checkboxes
  - Botão "Criar Grupo"
  - Preview dos membros selecionados
- **Funcionalidade**:
  - Selecionar múltiplos matches
  - Definir nome do grupo
  - Confirmar criação

### Chat em Grupo
- **Conteúdo**: Conversa com múltiplos participantes
- **Componentes**:
  - Header com nome do grupo e número de membros
  - Lista de mensagens com nome do remetente
  - Input de texto com botão enviar
  - Opções do grupo (adicionar membro, sair, etc)
- **Funcionalidade**:
  - Enviar/receber mensagens
  - Ver histórico
  - Adicionar novos membros
  - Sair do grupo

### Gerenciamento de Conversas
- **Conteúdo**: Aba unificada com todas as conversas (individuais e grupos)
- **Componentes**:
  - Abas: "Mensagens" e "Grupos"
  - Lista de conversas com preview
  - Ícone de arquivar/deletar (swipe ou menu)
  - Indicador de mensagens não lidas
- **Funcionalidade**:
  - Visualizar todas as conversas
  - Arquivar conversa
  - Deletar conversa
  - Buscar conversa
  - Marcar como lido

## Fluxos Principais de Usuário

### Fluxo 1: Fazer Match e Iniciar Chat
1. Usuário abre aba "Matches" (ou tela de descoberta)
2. Visualiza lista de corredores disponíveis
3. Clica em "Fazer Match" com um perfil
4. Sistema registra o match
5. Usuário toca no match para abrir chat individual
6. Envia primeira mensagem

### Fluxo 2: Criar Grupo e Conversar
1. Usuário abre aba "Grupos"
2. Clica em "Criar Novo Grupo"
3. Seleciona múltiplos matches (checkbox)
4. Define nome do grupo
5. Confirma criação
6. Sistema abre chat do grupo automaticamente
7. Usuário envia primeira mensagem

### Fluxo 3: Gerenciar Conversas
1. Usuário abre aba "Conversas" (gerenciamento)
2. Visualiza lista de chats individuais e grupos
3. Pode fazer swipe para arquivar/deletar
4. Ou toca em "..." para mais opções
5. Seleciona ação desejada (arquivar, deletar, silenciar)

## Cores da Marca

| Elemento | Cor | Hex |
|----------|-----|-----|
| Primária | Preto | #000000 |
| Secundária | Branco | #FFFFFF |
| Acentuação | Cinza Escuro | #1E1E1E |
| Fundo | Cinza Claro | #F5F5F5 |
| Texto Principal | Preto | #11181C |
| Texto Secundário | Cinza Médio | #687076 |
| Borda | Cinza Claro | #E5E7EB |
| Sucesso | Verde | #22C55E |
| Aviso | Laranja | #F59E0B |
| Erro | Vermelho | #EF4444 |

## Padrões de Interação

- **Pressão em Botões**: Escala 0.97 com feedback háptico leve
- **Swipe em Listas**: Ações de arquivar/deletar
- **Indicadores de Status**: Online/offline, digitando, lido
- **Animações**: Transições suaves (250-300ms) entre telas
- **Feedback Visual**: Mudança de opacidade em itens interativos

## Considerações de Segurança e Performance

- Mensagens armazenadas localmente com AsyncStorage (sem servidor por padrão)
- Avatares em cache para reduzir requisições
- Lazy loading de histórico de mensagens
- Otimização de listas com FlatList
