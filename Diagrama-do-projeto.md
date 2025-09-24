classDiagram
  %% --- Pessoas / Entidades ---
  class Solicitante {
    <<abstract>>
    +id: UUID
    +tipo: enum(PF|PJ)
  }
  class PessoaFisica {
    +cpf: string
    +nome: string
    +dataNascimento: date
  }
  class PessoaJuridica {
    +cnpj: string
    +razaoSocial: string
    +nomeFantasia: string
  }
  class RepresentanteLegal {
    +id: UUID
    +nome: string
    +cpf: string
    +cargo: string
  }
  class Endereco {
    +logradouro: string
    +numero: string
    +complemento: string
    +bairro: string
    +cidade: string
    +uf: string
    +cep: string
  }
  class Contato {
    +email: string
    +telefone: string
  }
  class Usuario {
    +id: UUID
    +login: string
    +senhaHash: string
    +papel: enum(solicitante,admin)
  }

  %% --- Processo de Afiliação ---
  class SolicitacaoAfiliacao {
    +id: UUID
    +dataCriacao: datetime
    +status: enum(rascunho,enviada,em_analise,aprovada,reprovada)
    +tipo: enum(PF,PJ)
    +observacoes: text
  }
  class Documento {
    +id: UUID
    +tipo: string
    +arquivoUrl: string
    +dataEnvio: datetime
    +validado: boolean
  }
  class HistoricoStatus {
    +id: UUID
    +data: datetime
    +de: string
    +para: string
    +motivo: text
  }
  class Avaliacao {
    +id: UUID
    +data: datetime
    +parecer: text
    +decisao: enum(aprovar,reprovar)
  }
  class Administrador {
    +id: UUID
    +nome: string
    +matricula: string
  }
  class Afiliacao {
    +id: UUID
    +dataInicio: date
    +dataFim: date?
    +situacao: enum(ativa,suspensa,encerrada)
  }

  %% --- Heranças ---
  Solicitante <|-- PessoaFisica
  Solicitante <|-- PessoaJuridica

  %% --- Estrutura PF/PJ ---
  PessoaJuridica "1" o-- "1..*" RepresentanteLegal : possui
  Solicitante "1" *-- "1" Endereco : endereço
  Solicitante "1" -- "1" Contato : contato
  Solicitante "1" -- "0..*" SolicitacaoAfiliacao : cria
  Usuario "1" -- "1" Solicitante : representa

  %% --- Processo / Workflow ---
  SolicitacaoAfiliacao "1" o-- "0..*" Documento : anexa
  SolicitacaoAfiliacao "1" -- "0..*" HistoricoStatus : gera
  SolicitacaoAfiliacao "1" -- "0..1" Avaliacao : recebe
  Avaliacao "1" -- "1" Administrador : realizadaPor
  SolicitacaoAfiliacao "1" -- "0..1" Afiliacao : criaQuandoAprovada
  Afiliacao "1" -- "1" Solicitante : pertenceA
