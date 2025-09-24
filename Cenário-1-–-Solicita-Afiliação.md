(Visão Voluntário)
**Objetivo**

Esse cenário mostra o processo que uma pessoa física o segue para solicitar afiliação como voluntária na Rede Mais Social.

**Pré-condições**

O formulário de afiliação precisa estar disponível para o usuário.

**Pós-condições**

Os dados do candidato ficam armazenados.

A situação dele passa a ser "Aguardando aprovação".

**Sequência de Telas**

- Tela Inicial de Afiliação

* Campos: e-mail e CPF (ou CNPJ no caso de pessoa jurídica).

* Botão: "Solicitar Afiliação".

* Mensagens de erro: "Usuário já existe" ou "Dados inválidos".

- Tela de Identificação

* Campos: nome, sexo, data de nascimento, nacionalidade, endereços (residencial e comercial), profissão.

* Botão: "Próximo".

- Tela de Perfil e Interesses

* Opções para selecionar habilidades (ex.: saúde, educação, administração etc.).

* Campos para marcar áreas de interesse.

* Botão: "Próximo".

- Tela de Termo de Compromisso

* Mostra as diretrizes da plataforma.

* Botões: "Aceitar" ou "Recusar".

- Tela de Validação de E-mail

* Mensagem: "Confirme seu e-mail para finalizar a afiliação".

* Sistema envia automaticamente um link de confirmação válido por 24h.

- Tela de Status

* Mensagem final: "Sua solicitação foi registrada e está aguardando análise da Rede Mais Social".



**Variações no Fluxo**

* Se o usuário não aceitar o termo, o status fica como "Bloqueado".

* Se o link do e-mail expirar, ele precisa solicitar outro.

* Para pessoa jurídica (CNPJ), o sistema abre campos extras para envio de certidões e dados do representante legal.



Classes Candidatas
Entities

* * Voluntario – dados pessoais e status da afiliação.

* * Endereco – dados dos endereços residencial e comercial.

* * Perfil – habilidades e áreas de interesse.

* * Documento – tipo e informações de arquivos anexados.

* * EmailValidacao – link e prazo de confirmação do e-mail.

Controls

* * AfiliacaoService – controla o processo de solicitação.

* * ValidadorDados – valida CPF, CNPJ e campos obrigatórios.

* * WorkflowAfiliacao – gerencia as mudanças de status.

* * NotificacaoService – envia os e-mails de confirmação.

Boundaries

* * Telas: TelaAfiliacaoInicialView, TelaIdentificacaoView, TelaPerfilView, TelaTermoView, TelaStatusView.

* * Repositórios: RepositorioVoluntario, RepositorioDocumento.



SOLICITADO DIA 15/09/25 - LISTA DE CLASSES CANDIDATAS 



## Fluxo de Telas
Home → Auth → Perfil → Dashboard → Lista Org → Detalhe Org → Form Solicitação → Upload Docs → Revisão → Confirmação → Status/Notificações

## Classes Candidatas

### Entidades
- **Usuario**
- **Voluntario extends Usuario**
- **Endereco**
- **Organizacao**
- **Unidade**
- **SolicitacaoAfiliacao**
- **Documento**
- **RequisicaoDocumento**
- **Notificacao**

### Serviços / Regras
- **AfiliacaoService**
- **ServicoUpload**
- **ValidacaoSolicitacaoService**

### Repositórios
- UsuarioRepository
- VoluntarioRepository
- OrganizacaoRepository
- UnidadeRepository
- SolicitacaoRepository
- DocumentoRepository
- NotificacaoRepository




SOLICITADO DIA 23/09/25 - Diagrama do Cenário 1 – Solicita Afiliação
```mermaid
classDiagram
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

  Solicitante <|-- PessoaFisica
  Solicitante <|-- PessoaJuridica
  PessoaJuridica "1" o-- "1..*" RepresentanteLegal : possui

  Solicitante "1" *-- "1" Endereco : endereço
  Solicitante "1" -- "1" Contato : contato

  Solicitante "1" -- "0..*" SolicitacaoAfiliacao : cria
  SolicitacaoAfiliacao "1" o-- "0..*" Documento : anexa

```

