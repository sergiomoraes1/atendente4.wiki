# Política de Privacidade — atendente4

**Última atualização:** 22/11/2026

Esta Política de Privacidade descreve como o aplicativo **atendente4** trata os dados acessados por meio das APIs do Google.

## 1. Dados acessados
O aplicativo solicita exclusivamente o escopo `https://www.googleapis.com/auth/gmail.readonly` para ler metadados (remetente, destinatário, assunto, data, anexos) e o conteúdo textual de e-mails da conta autorizada pelo próprio usuário.

## 2. Uso das informações
Os dados lidos são utilizados unicamente em tempo real para listar e estruturar e-mails recentes com a finalidade de gerar resumos para o próprio usuário. O aplicativo não envia, altera nem exclui e-mails.

## 3. Armazenamento e compartilhamento
- O aplicativo é executado localmente na máquina do usuário.
- Apenas o token OAuth 2.0 necessário para manter a sessão autenticada é armazenado localmente (`token.json`).
- Nenhum dado de e-mail é armazenado em servidores externos, vendido ou compartilhado com terceiros.

## 4. Revogação de acesso
O usuário pode revogar o acesso do aplicativo a qualquer momento nas configurações da sua Conta Google (Segurança > Acesso de terceiros) e remover o arquivo local `token.json`.

## 5. Contato
Em caso de dúvidas, entre em contato pelo e-mail: sergio.bastos.mmt@gmail.com