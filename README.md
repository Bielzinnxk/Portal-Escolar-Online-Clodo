# Portal Escolar

Projeto web estático em HTML, CSS e JavaScript. O arquivo principal é `index.html`.

## Publicar na Vercel

1. Envie todos os arquivos desta pasta para a raiz do repositório GitHub.
2. Na Vercel, importe/conecte esse repositório.
3. Para este projeto HTML estático, deixe o diretório raiz como `./` e não configure comando de build.
4. Clique em **Deploy**. Quando fizer novos commits no GitHub, a Vercel poderá publicar as atualizações automaticamente.

## Firebase usado pelo projeto

O HTML contém a configuração do Firebase do projeto `sistema-escolar-9de8a` e inicializa:

- Firebase Authentication com e-mail e senha para o Administrador Mestre;
- Cloud Firestore;
- leitura do documento `portalEscolar/dadosEscolares` após o login Mestre;
- gravação dos arrays `alunos`, `aulas`, `notas` e `registros` quando as rotinas existentes do portal são acionadas pelo Mestre.

### Configuração necessária no Firebase

1. No Firebase Console, confirme que o provedor **E-mail/senha** está habilitado em Authentication.
2. Cadastre `sistemaescolaradmin@gmail.com` em Authentication e confirme o endereço de e-mail.
3. Em Firestore Database → Rules, publique o conteúdo de `firestore.rules`.
4. Teste com dados fictícios antes de usar qualquer informação real.

As regras permitem leitura e gravação somente quando o usuário está autenticado com o e-mail Mestre autorizado e verificado. Todo o restante fica bloqueado.

## Importante: o banco não fica dentro do ZIP

O Cloud Firestore é um serviço hospedado na nuvem do Firebase. Este ZIP inclui o código que se conecta ao banco e o arquivo de regras, mas não contém uma cópia dos dados que já estejam armazenados no Firebase. Os dados continuam no projeto Firebase online.

## Limitações e segurança

- O login real integrado neste pacote é o do Administrador Mestre. Os acessos de aluno e administrador comum ainda são demonstrações locais e não devem ser tratados como autenticação segura.
- A persistência implementada guarda os dados escolares em um único documento Firestore. Para uma implantação escolar real, recomenda-se separar coleções, validar permissões no servidor e revisar a arquitetura e as regras.
- Não use dados pessoais reais de estudantes até concluir revisão de segurança, privacidade e testes.
- Nunca publique senhas, tokens privados ou credenciais de serviço no GitHub.
