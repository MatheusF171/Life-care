# LifeCare: registros de pacientes de hospital

> *Cuidado contínuo, história completa.*

Projeto prático da disciplina Programação Web Frontend (II Unidade), estudo de caso 7. É um sistema web feito com HTML, CSS e JavaScript puro, sem frameworks, para cadastrar pacientes, consultar o histórico médico e registrar consultas, exames e tratamentos.

## Como executar

1. Baixe ou clone o repositório.
2. Abra o arquivo `index.html` no navegador (dois cliques bastam). Se preferir, use a extensão Live Server do VS Code.
3. Na primeira vez, o sistema cria alguns pacientes fictícios de exemplo. Para começar do zero, abra o console do navegador (F12) e rode `localStorage.clear()`.

Os dados ficam salvos no próprio navegador, no `localStorage`.

## Funcionalidades (CRUD)

| Operação  | Onde                         | O que faz                                                           |
|-----------|------------------------------|---------------------------------------------------------------------|
| Criar     | Pacientes / Consultas        | Cadastra pacientes e adiciona registros ao prontuário               |
| Ler       | Painel / Pacientes / Consultas | Lista, busca e abre o histórico completo do paciente              |
| Atualizar | Pacientes / Consultas        | Edita dados do paciente, atualiza o plano de tratamento e registros |
| Excluir   | Pacientes / Consultas        | Arquiva pacientes (conforme norma), exclui definitivamente e remove registros |

O sistema também tem alerta vermelho de alergia, busca por nome ou CPF, filtros, o modo Plantão noturno (um tema escuro que cansa menos a vista) e layout que funciona no celular.

## Divisão do código em 3 partes

Todo o JavaScript fica em um só arquivo (`script.js`) e todo o CSS em outro (`estilo.css`), os dois na raiz do projeto, ao lado das páginas. Dentro deles, comentários marcam a área de cada trecho: `// PARTE 1 — ...` no JavaScript e `/* PARTE 1 — ... */` no CSS, que não aceita `//`.

| Parte | Responsável por | Onde está |
|-------|-----------------|-----------|
| 1. Interface e Dashboard | Visual geral, menu, cores, tema noturno, funções comuns e painel | `index.html` e as seções PARTE 1 do `estilo.css` e do `script.js` |
| 2. Cadastro de Pacientes | Formulário, tabela, busca, editar, arquivar e excluir pacientes | `pacientes.html` e as seções PARTE 2 do `estilo.css` e do `script.js` |
| 3. Consultas e Registros Hospitalares | Prontuário, alerta de alergia, plano de tratamento e histórico de atendimentos | `consultas.html` e as seções PARTE 3 do `estilo.css` e do `script.js` |

```
Life-care/
├── index.html          (Parte 1)
├── pacientes.html      (Parte 2)
├── consultas.html      (Parte 3)
├── estilo.css          (Parte 1, Parte 2 e Parte 3, nessa ordem)
├── script.js           (Parte 1, Parte 2 e Parte 3, nessa ordem)
└── assets/             (imagens)
    ├── logo.png        logo com fundo branco arredondado (Parte 1)
    ├── icone.png       ícone da aba do navegador (Parte 1)
    ├── concluido.png   ícone de registro concluído no histórico (Parte 3)
    ├── andamento.png   ícone de registro em andamento no histórico (Parte 3)
    └── alerta.gif      ícone animado do alerta de alergia (Parte 3)
```

As bolinhas da linha do tempo, a animação do alerta e o fundo branco da logo no modo noturno são imagens da pasta `assets`, e não desenhos em CSS. Isso deixa o `estilo.css` menor.

As três páginas carregam o mesmo `script.js`. No fim de cada parte, um `if` verifica se o elemento principal daquela área existe na página aberta (por exemplo, `formPaciente`), e assim cada área só roda na própria página.

> Atenção: a metodologia avaliativa pede que todos os comentários sejam removidos antes da apresentação e da arguição. No VS Code, aperte `Ctrl+H`, ative a expressão regular (`Alt+R`) e substitua por nada `^\s*//.*\n` no `script.js` e `/\*[\s\S]*?\*/\n?` no `estilo.css`.

As explicações de cada parte estão no guia em PDF que acompanha o projeto.

Empresa e dados fictícios, para fins acadêmicos.
