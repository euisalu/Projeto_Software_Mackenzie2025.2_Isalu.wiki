**(Visão Rede Mais Social/Admin)**

**Objetivo**

Esse cenário descreve o processo em que um representante da Rede Mais Social avalia os pedidos de afiliação feitos por voluntários e decide se aprova ou rejeita cada solicitação.

**Pré-condições**

* O representante da Rede Mais Social precisa estar autenticado no sistema.

* Devem existir candidatos pendentes de aprovação.

**Pós-condições**

* O status do voluntário passa a ser aprovado ou rejeitado.

* Recomendações de ONGs e campanhas podem ser registradas.

* Login e senha são enviados por e-mail quando o voluntário é aprovado.

**Sequência de Telas**

* Tela de Login do Administrador

* * O representante acessa com usuário e senha válidos.

* Tela de Lista de Candidatos Pendentes

* * Exibe todos os voluntários aguardando análise.

* * Caso não haja nenhum, o sistema mostra a mensagem: "Nenhum candidato pendente".

* Tela de Detalhes do Candidato

* * Exibe informações completas: identificação, perfil, habilidades, documentos.

* * Botões disponíveis: "Aprovar" ou "Rejeitar".

* Tela de Aprovação com Recomendação

* * Mostra o perfil do voluntário.

* * Sugere ONGs e campanhas compatíveis com o perfil.

* * Botão: "Confirmar Aprovação".

* Tela de Resultado da Análise

* * Aprovação: login e senha são gerados e enviados por e-mail.

* * Rejeição: campo para inserir justificativa e mensagem "Voluntário rejeitado".

* Tela de Retorno à Lista de Pendentes

* * O sistema volta à listagem para que outros candidatos possam ser analisados.



**Variações no Fluxo**

Se não houver candidatos, o sistema exibe a mensagem e retorna à página inicial.

Se o voluntário for rejeitado, o administrador deve inserir o motivo, que é registrado e enviado por e-mail.

Se não existirem ONGs compatíveis no momento, a aprovação é feita mesmo assim e o sistema informa que as recomendações serão encaminhadas depois.

**Classes Candidatas**

**Entities**

* Voluntario – informações e status da afiliação.

* Avaliacao – resultado da análise, justificativa, avaliador e data.

* ONG – informações sobre as organizações cadastradas.

* Campanha – campanhas disponíveis na plataforma.

* CredencialAcesso – login e senha gerados para voluntários aprovados.

**Controls**

* AprovacaoService – gerencia aprovações e rejeições.

* RecomendacaoService – sugere ONGs e campanhas de acordo com o perfil.

* GeradorCredencial – cria login e senha para os voluntários.

* EmailService – envia notificações de aprovação ou rejeição.

**Boundaries**

* Telas: TelaListaPendentesView, TelaDetalhesCandidatoView, TelaAprovacaoView, TelaResultadoView.

* Repositórios: RepositorioVoluntario, RepositorioONG, RepositorioCampanha.


SOLICITADO DIA 15/09/25 - LISTA DE CLASSES CANDIDATAS


## Fluxo de Telas
Login → Pendentes → Detalhe → Verificação Docs → Decisão → Confirmação → Auditoria

## Classes Candidatas

### Entidades
- **Administrador extends Usuario**
- **FluxoAprovacao**
- **DecisaoAfiliacao**
- **Auditoria**

### Serviços / Regras
- **PainelAprovacoesService**
- **RelatorioAuditoriaService**
- **NotificacaoService**

### Repositórios
- AdministradorRepository
- DecisaoRepository
- AuditoriaRepository



SOLICITADO DIA 23/09/25 - Diagrama do Cenário 2 – Aprova Afiliação


```mermaid 
classDiagram
  class SolicitacaoAfiliacao {
    +id: UUID
    +status: enum(rascunho,enviada,em_analise,aprovada,reprovada)
  }

  class Administrador {
    +id: UUID
    +nome: string
    +matricula: string
  }

  class Avaliacao {
    +id: UUID
    +data: datetime
    +parecer: text
    +decisao: enum(aprovar,reprovar)
  }

  class HistoricoStatus {
    +id: UUID
    +data: datetime
    +de: string
    +para: string
    +motivo: text
  }

  class Afiliacao {
    +id: UUID
    +dataInicio: date
    +dataFim: date?
    +situacao: enum(ativa,suspensa,encerrada)
  }

  SolicitacaoAfiliacao "1" -- "0..1" Avaliacao : recebe
  Avaliacao "1" -- "1" Administrador : realizadaPor
  SolicitacaoAfiliacao "1" -- "0..*" HistoricoStatus : gera
  SolicitacaoAfiliacao "1" -- "0..1" Afiliacao : cria

```




