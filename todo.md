# Painel Administrativo de Gestão de Membros - TODO

## Autenticação e Acesso
- [x] Sistema de login exclusivo para administradores
- [x] Validação de credenciais de admin
- [x] Redirecionamento para dashboard após login
- [x] Logout e gerenciamento de sessão

## Gestão de Membros
- [x] Página "Membros" com CRUD completo
- [x] Campos: Discord User, ID, Nome, Cargo, Telefone, Nome do Recrutador
- [x] Criar novo membro
- [x] Editar informações de membro
- [x] Excluir membro
- [x] Perfil individual de membro (acessível apenas para admins)
- [x] Integração com controle de ausências no perfil

## Controle de Ausências
- [x] Aba "Ausência" em cada perfil de membro
- [x] Registrar motivo da ausência
- [x] Data de início e data de término
- [x] Status: "Justificada" ou "Não justificada"
- [ ] Lógica automática: marcar membro como "Ausente" enquanto ausência ativa
- [ ] Excluir metas atrasadas de semanas com ausência justificada

## Controle de Metas Semanais
- [x] Página "Metas Semanais"
- [x] Registrar metas pagas (Nome do membro, Data do depósito, Semana)
- [ ] Identificar automaticamente se pagamento está em dia ou atrasado
- [ ] Prazo: até domingo 23:59
- [ ] Gerar alerta automático para metas atrasadas
- [x] Calcular quantidade de semanas em atraso por membro
- [ ] Listar membros com metas em dia
- [ ] Listar membros com metas atrasadas
- [ ] Listar membros com ausência justificada

## Dashboard Principal
- [x] Exibir total de membros ativos
- [x] Exibir membros com meta em dia
- [x] Exibir membros com meta atrasada
- [x] Exibir membros ausentes
- [x] Exibir quantidade total de semanas em atraso por membro
- [x] Filtro por cargo
- [x] Filtro por semana
- [x] Filtro por status
- [ ] Gráficos/visualizações de dados

## Sistema de Notificações Internas
- [x] Alertas automáticos no painel (sem e-mail)
- [ ] Notificação: "Fulano está com X semanas de meta atrasada"
- [ ] Notificação: "Ciclano entrou em ausência justificada"
- [ ] Atualização automática de alertas conforme registros

## Exportação de Relatórios
- [x] Exportar relatório em CSV
- [ ] Exportar relatório em PDF
- [ ] Incluir dados de membros, metas e ausências

## Banco de Dados
- [x] Tabela de usuários (administradores)
- [x] Tabela de membros
- [x] Tabela de ausências
- [x] Tabela de metas semanais
- [x] Tabela de notificações

## Testes e Finalização
- [x] Testar autenticação
- [x] Testar CRUD de membros
- [x] Testar lógica de ausências
- [x] Testar lógica de metas
- [x] Testar dashboard e filtros
- [x] Testar notificações
- [x] Testar exportação de relatórios
- [x] Documentação de instalação

## Sistema de Feedback de Desempenho
- [x] Tabela de feedback no banco de dados
- [x] Procedimentos tRPC para CRUD de feedback
- [x] Componente de feedback na página de detalhes do membro
- [x] Visualização de histórico de feedback
- [x] Integração com dashboard
- [x] Testes do novo recurso

## Bugs Reportados
- [x] Erro 404 ao acessar página de Membros - CORRIGIDO (menu de navegação atualizado)
- [x] Carregamento infinito na página de Metas Semanais - CORRIGIDO (import de trpc + memoização de datas)

## Melhorias Solicitadas (Fase 2)
- [x] Validação de telefone com 10 dígitos obrigatórios (sem formatação)
- [x] Exemplos de campos: "ID no Hype" e "Nome no Hype, Exemplo: Don Delacruz"
- [x] Validação obrigatória de todos os campos na criação de membros
- [x] Sistema de múltiplos administradores com distribuição de acesso
- [x] Campo de avaliação de metas semanais (1-5 estrelas)
- [x] Ranking de membros baseado em pontuações de metas
- [x] Página de hierarquia de cargos (Frente, Sub-Líder, Gerente, Soldado, Vapor, Olheiro)
- [x] Menu item para página de hierarquia

## Sistema de Promoção de Administradores (Fase 3)
- [x] Atualizar esquema para armazenar email e senha de administradores
- [x] Implementar procedimentos tRPC para promoção com email e senha
- [x] Criar diálogo de promoção com campos de email e senha
- [x] Implementar lógica de proteção do proprietário original
- [x] Testes do novo sistema de promoção


## Melhorias Solicitadas (Fase 4)
- [x] Recurso de "Esqueci minha senha" para administradores
- [x] Sistema de recuperação de senha por email
- [x] Filtro de membros por cargo na promoção (apenas Frente, Sub-Líder, Gerente)
- [x] Lista de membros registrados no painel para seleção de promoção
- [x] Testes das novas funcionalidades

## Melhorias Solicitadas (Fase 5)
- [x] Graficos de tendencias no Dashboard (Recharts com linha de metas em dia vs atrasadas)
- [x] Pagina de Relatorios com exportacao em PDF
- [x] Relatorio Geral com resumo completo do sistema
- [x] Relatorios Individuais por membro com historico detalhado
- [x] Menu de navegacao atualizado com item "Relatorios"


## Bugs Reportados (Fase 6)
- [x] Erro na pagina de Metas Semanais - componente Select com value invalido - CORRIGIDO
- [x] SelectItem com value vazio na pagina de Metas Semanais - CORRIGIDO (alterado para value="0")


## Melhorias Solicitadas (Fase 6 - Continuacao)
- [x] Filtros avancados nos relatorios (por cargo e data)
- [x] Graficos adicionais (pizza e barras) - Adicionados ao Dashboard
- [ ] Alertas automaticos inteligentes


## Funcionalidades Criticas (Fase 7)
- [x] Investigar e corrigir problema de metas nao aparecerem na pagina de Metas Semanais - CORRIGIDO
- [x] Logica automatica: marcar membro como "Ausente" enquanto ausencia esta ativa - IMPLEMENTADA
- [x] Logica automatica: excluir metas atrasadas de semanas com ausencia justificada - IMPLEMENTADA
- [x] Identificar automaticamente se pagamento esta em dia ou atrasado (prazo: domingo 23:59) - IMPLEMENTADA
- [x] Gerar alerta automatico para metas atrasadas - IMPLEMENTADA
- [x] Listar membros com metas em dia na dashboard - IMPLEMENTADA
- [x] Listar membros com metas atrasadas na dashboard - IMPLEMENTADA
- [x] Notificacao: "Fulano esta com X semanas de meta atrasada" - IMPLEMENTADA
- [x] Notificacao: "Ciclano entrou em ausencia justificada" - IMPLEMENTADA
- [x] Atualizacao automatica de alertas conforme registros - IMPLEMENTADA
