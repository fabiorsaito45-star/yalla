# Auditoria técnica do YALLA

## Tecnologia

- HTML, CSS e JavaScript puro em arquivo único
- Sem framework, TypeScript, build ou `package.json`
- Rotas por hash
- Imagens embutidas no próprio arquivo

## Funcionalidades

- Home: carrossel, três cartões de opção, fornecedores, filtros, nove viagens de exemplo
- Detalhe da viagem: roteiro dia a dia, incluído, valores, ocupação
- Criar viagem: assistente em seis etapas, cotações, taxa de 1%
- Área do organizador: viagens, cotações recebidas, mensagens, cadastro
- Área do fornecedor: oportunidades, cotações, mensagens, cadastro
- Cadastro de fornecedor em três abas

## Real x demonstração

Tudo roda só no navegador de quem usa, sem troca de dados entre pessoas.

## Banco de dados

Não existe. Uso do armazenamento local do navegador (cerca de 5 MB, apagado ao limpar os dados).

## Autenticação

Não existe. As áreas são apenas troca de tela.

## Integrações

Nenhuma. Sem pagamento, e-mail, WhatsApp, mapas ou análise.

## Riscos

- Sem servidor nem fonte única de dados
- Sem login nem permissão por perfil
- Valores e taxas alteráveis pelo navegador
- Dados pessoais sem proteção (LGPD)
- Sem trilha de auditoria nas negociações
- Risco de injeção de script em campos livres
- Perda de dados ao limpar o navegador

## Recomendações

- Banco gerenciado (Postgres) como fonte única
- Interface de programação no servidor com permissão por perfil
- Login por provedor pronto, com verificação de e-mail
- Imagens em serviço próprio, com endereços permanentes
- Pagamento com repasse automático e retorno por aviso do servidor
- Histórico no Git, ambientes separados, monitoramento e cópia de segurança
- Termos de uso, política de privacidade e consentimento

## Plano de migração

1. Preservar o protótipo no repositório
2. Transformar o modelo de dados do protótipo em tabelas
3. Criar banco, servidor e login
4. Trocar a camada local pelas chamadas ao servidor
5. Implantar pagamento e repasses
6. Publicar, registrar domínio, tratar LGPD e testar
