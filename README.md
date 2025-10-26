# 🚀 CI/CD com GitHub Actions e AWS AppRunner

Este projeto demonstra a implementação de um pipeline completo de **Integração Contínua e Entrega Contínua (CI/CD)** utilizando GitHub Actions para automatizar o processo de deploy de uma aplicação Node.js no AWS AppRunner.

## 📋 Sobre o Projeto

Este desafio expande os conhecimentos em CI/CD, utilizando GitHub Actions para automatizar o processo de integração contínua e entrega contínua de uma aplicação hospedada no AWS AppRunner.

### 🎯 Objetivos

- Implementar pipeline de CI/CD completo
- Automatizar testes e linting
- Containerizar aplicação com Docker
- Deploy automático para AWS AppRunner
- Monitoramento e notificações

## 🛠️ Tecnologias Utilizadas

- **Backend**: Node.js + Express
- **Containerização**: Docker
- **CI/CD**: GitHub Actions
- **Cloud**: AWS AppRunner + ECR
- **Testes**: Jest + Supertest
- **Linting**: ESLint

## 📁 Estrutura do Projeto

```
CI-CD/
├── src/
│   └── app.js              # Aplicação principal
├── tests/
│   └── app.test.js         # Testes unitários
├── .github/
│   └── workflows/
│       └── cicd.yml        # Pipeline CI/CD
├── Dockerfile              # Configuração Docker
├── package.json            # Dependências Node.js
├── .eslintrc.js           # Configuração ESLint
├── .gitignore             # Arquivos ignorados
└── README.md              # Documentação
```

## 🚀 Funcionalidades da Aplicação

### Endpoints Disponíveis

- `GET /` - Página inicial com informações da aplicação
- `GET /health` - Health check da aplicação
- `GET /api/info` - Informações detalhadas sobre o projeto

### Características

- ✅ API REST com Express
- ✅ Middlewares de segurança (Helmet, CORS)
- ✅ Logging com Morgan
- ✅ Tratamento de erros
- ✅ Health checks
- ✅ Variáveis de ambiente
- ✅ Testes automatizados

## 🔧 Pipeline CI/CD

### Fluxo do Pipeline

1. **Trigger**: Push para `main` ou `develop`, ou Pull Request
2. **Testes**: Execução de linting e testes unitários
3. **Build**: Construção da imagem Docker
4. **Push**: Upload da imagem para Amazon ECR
5. **Deploy**: Deploy automático para AWS AppRunner
6. **Notificação**: Confirmação do deploy

### Jobs do GitHub Actions

#### 1. **Test** 🧪
- Setup do Node.js
- Instalação de dependências
- Execução de linting (ESLint)
- Execução de testes (Jest)
- Upload de relatórios de cobertura

#### 2. **Build and Push** 🐳
- Build da imagem Docker
- Login no Amazon ECR
- Push da imagem com tags (commit SHA + latest)

#### 3. **Deploy** 🚀
- Verificação de serviço existente
- Criação ou atualização do serviço AppRunner
- Configuração automática de variáveis de ambiente
- Aguardar conclusão do deploy

#### 4. **Notify** 📢
- Notificações de sucesso/falha
- Comentários em Pull Requests

## ⚙️ Configuração

### Pré-requisitos

- Node.js 18+
- Docker
- Conta AWS com acesso ao AppRunner e ECR
- Repositório GitHub

### Variáveis de Ambiente Necessárias

Configure os seguintes secrets no GitHub:

```
AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_key
```

### Configuração AWS

1. **ECR Repository**: `cicd-apprunner-demo`
2. **AppRunner Service**: `cicd-apprunner-demo`
3. **Região**: `us-east-1` (configurável)

## 🚀 Como Executar Localmente

### Instalação

```bash
# Clone o repositório
git clone <repository-url>
cd CI-CD

# Instale as dependências
npm install

# Execute em modo desenvolvimento
npm run dev

# Execute os testes
npm test

# Execute o linting
npm run lint
```

### Docker

```bash
# Build da imagem
docker build -t cicd-apprunner-demo .

# Executar container
docker run -p 3000:3000 cicd-apprunner-demo
```

## 📊 Monitoramento

### Health Check

A aplicação inclui um endpoint de health check em `/health` que retorna:

- Status da aplicação
- Tempo de uptime
- Uso de memória
- Timestamp

### Logs

Os logs são configurados com Morgan para registrar todas as requisições HTTP.

## 🔄 Fluxo de Desenvolvimento

1. **Desenvolvimento**: Crie uma branch para suas alterações
2. **Pull Request**: Abra um PR para a branch `main`
3. **CI**: O pipeline executará testes automaticamente
4. **Review**: Revise o código e aprove o PR
5. **Deploy**: Merge para `main` dispara o deploy automático
6. **Monitoramento**: Acompanhe o deploy no GitHub Actions

## 📈 Benefícios do CI/CD

- ✅ **Automação**: Deploy automático a cada push
- ✅ **Qualidade**: Testes e linting executados automaticamente
- ✅ **Consistência**: Ambiente de produção sempre atualizado
- ✅ **Rastreabilidade**: Histórico completo de deploys
- ✅ **Rollback**: Possibilidade de reverter deploys
- ✅ **Escalabilidade**: AWS AppRunner escala automaticamente

## 🛡️ Segurança

- Imagem Docker otimizada com usuário não-root
- Variáveis de ambiente para configurações sensíveis
- Secrets do GitHub para credenciais AWS
- Middlewares de segurança (Helmet, CORS)

## 📚 Recursos Adicionais

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [AWS AppRunner Documentation](https://docs.aws.amazon.com/apprunner/)
- [Docker Best Practices](https://docs.docker.com/develop/dev-best-practices/)
- [Node.js Security Best Practices](https://nodejs.org/en/docs/guides/security/)

## 🤝 Contribuição

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo `LICENSE` para mais detalhes.

## 🎓 Rocketseat

Este projeto faz parte do desafio de CI/CD da Rocketseat, expandindo conhecimentos em DevOps e automação de pipelines.

---

**Desenvolvido com ❤️ para a comunidade Rocketseat**
