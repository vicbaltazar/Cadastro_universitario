# 🚌 Cadastro Ônibus Universitário

Sistema de cadastro de estudantes universitários para controle de passe de ônibus, estruturado em JSON com dados de universidades e estudantes da região de Ribeirão Preto - SP.

---

## 📁 Estrutura do Projeto

```
onibus_universitario/
└── onibus_universitario.json
```

---

## 🗂️ Estrutura do JSON

O arquivo `onibus_universitario.json` contém duas listas principais:

### Universidades

| Campo | Tipo | Descrição |
|---|---|---|
| `id_universidade` | string | Identificador único (ex: U001) |
| `nome` | string | Nome completo da instituição |
| `sigla` | string | Sigla da instituição |
| `campus` | string | Cidade do campus |
| `endereco` | string | Endereço completo |

### Estudantes

| Campo | Tipo | Descrição |
|---|---|---|
| `id_estudante` | string | Identificador único (ex: 001) |
| `nome` | string | Nome completo do estudante |
| `curso` | string | Curso matriculado |
| `turno` | string | Matutino, Vespertino ou Noturno |
| `id_universidade` | string | Vínculo com a universidade |
| `cadastro_ativo` | boolean | Se o passe está ativo |
| `data_cadastro` | string | Data no formato YYYY-MM-DD |

---

## 🏫 Universidades Cadastradas

| ID | Sigla | Nome |
|---|---|---|
| U001 | USP | Universidade de São Paulo |
| U002 | FATEC | Faculdade de Tecnologia do Estado de São Paulo |
| U003 | UNIP | Universidade Paulista |
| U004 | SENAC | Serviço Nacional de Aprendizagem Comercial |
| U005 | CBM | Centro Universitário Barão de Mauá |

---

## 👨‍🎓 Estudantes Cadastrados

| ID | Nome | Curso | Turno | Universidade | Ativo |
|---|---|---|---|---|---|
| 001 | João Silva | Engenharia de Computação | Matutino | CBM | ✅ |
| 002 | Maria Oliveira | Administração | Vespertino | UNIP | ❌ |
| 003 | Gustavo Pereira | Design Gráfico | Noturno | UNIP | ❌ |
| 004 | Ana Costa | Direito | Matutino | FATEC | ✅ |
| 005 | Lucas Fernandes | Medicina | Vespertino | USP | ✅ |

---

## 📝 Observações

- O vínculo entre estudante e universidade é feito pelo campo `id_universidade`
- Estudantes com `cadastro_ativo: false` estão com o passe inativo
- Todas as universidades estão localizadas em Ribeirão Preto - SP
