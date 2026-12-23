# BarberConnect

Protótipo de plataforma web para conectar clientes a barbearias, desenvolvido como Trabalho de Conclusão de Curso (TCC) por Rhuan Victor e Aquiles Ascar. O repositório contém a página inicial do projeto, o cadastro de clientes e o login com sessão, usando PHP e MySQL.

## O que foi implementado

- **Página inicial** (`Tela Inicial/html/initial.html`): apresentação da BarberConnect com seções de serviços, portfólio de cortes, história do projeto, equipe e contato, além de botões para login e cadastro.
- **Cadastro de clientes** (`Tela de Cadastro/index.php`):
  - Formulário com nome, sobrenome, endereço (logradouro, bairro, CEP, número), e-mail, telefone, CPF e senha.
  - Máscaras de CPF e telefone aplicadas em JavaScript durante a digitação.
  - Verifica no banco se o e-mail ou o CPF já estão cadastrados antes de inserir o novo cliente.
- **Login e sessão** (`Login/`):
  - `login.php`: autentica o cliente por e-mail e senha na tabela `cliente` e grava `id_cliente` e `nome` na sessão PHP.
  - `protect.php`: bloqueia o acesso a páginas restritas para quem não está logado.
  - `telaBarber.php`: página restrita de boas-vindas, exibindo o nome do cliente logado.
  - `logout.php`: encerra a sessão.
- **Conexão com o banco** (`Backend/conexao.php`): conexão MySQL via `mysqli`, compartilhada pelo cadastro e pelo login.

## O que é código próprio e o que é de terceiros

O visual das telas foi construído sobre templates prontos, adaptados para o projeto:

- **Tela Inicial**: baseada no tema *Agency* da Start Bootstrap (licença MIT, crédito mantido nos arquivos `css/styles.css` e `js/initial.js`).
- **Login** e **Tela de Cadastro**: baseadas em templates de formulário de terceiros, com as bibliotecas em `Login/vendor/`, `Login/fonts/`, `Tela de Cadastro/scss/bootstrap/` e os arquivos `.min.js`/`.min.css`.
- Bibliotecas usadas: Bootstrap, jQuery, Popper, Owl Carousel, Select2, Animate.css, Animsition, Font Awesome, entre outras incluídas nessas pastas.

O trabalho próprio está principalmente nos arquivos PHP (`Backend/conexao.php`, `Login/login.php`, `Login/protect.php`, `Login/logout.php`, `Login/telaBarber.php` e a lógica PHP de `Tela de Cadastro/index.php`), nas máscaras de CPF e telefone em `Tela de Cadastro/js/main.js` e no conteúdo e adaptação da página inicial e dos formulários.

## Tecnologias

- PHP (sessões e `mysqli`)
- MySQL
- HTML, CSS e JavaScript
- Bootstrap e jQuery (via templates)

## Estrutura

```
Backend/conexao.php       # conexão com o banco
Login/                    # login, proteção de páginas e logout
Tela de Cadastro/         # cadastro de clientes
Tela Inicial/             # página inicial (html/, css/, js/, assets/)
```

## Como executar

1. Tenha um servidor web com PHP (extensão `mysqli`) e um servidor MySQL, e coloque a pasta do projeto no diretório do servidor web.
2. Crie um banco chamado `barberconnect` com a tabela `cliente`. O repositório não inclui script SQL; pelo código, a tabela precisa das colunas `id_cliente`, `nome`, `sobrenome`, `cpf`, `telefone`, `email`, `rua`, `bairro`, `numero`, `cep` e `senha`.
3. Ajuste usuário, senha, host e nome do banco em `Backend/conexao.php`, se necessário.
4. Acesse pelo navegador:
   - `Tela Inicial/html/initial.html` (página inicial)
   - `Tela de Cadastro/index.php` (cadastro)
   - `Login/login.php` (login)

## Limitações conhecidas

- As senhas são gravadas e comparadas em texto puro, e parte dos campos do cadastro é inserida no SQL sem tratamento; o código tem finalidade acadêmica.
- O formulário de contato da página inicial vem do template e não está integrado a nenhum serviço.
- O botão "Cadastre-se" da página inicial aponta para `Tela de Cadastro/index.html`, mas o arquivo do cadastro é `index.php`.

## Autores

- Rhuan Victor ([@RhuanAzevedo](https://github.com/RhuanAzevedo))
- Aquiles Ascar ([@aquilesascar](https://github.com/aquilesascar))

Trabalho de Conclusão de Curso (TCC) do curso Técnico em Informática do IFMG – Campus Ouro Branco.
