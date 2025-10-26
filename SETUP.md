# 📋 Instruções para Configurar o Repositório GitHub

## 1. Criar Repositório no GitHub

1. Acesse [GitHub](https://github.com) e faça login
2. Clique em "New repository" ou acesse https://github.com/new
3. Configure o repositório:
   - **Repository name**: `cicd-apprunner-demo`
   - **Description**: `CI/CD project with GitHub Actions and AWS AppRunner - Rocketseat Challenge`
   - **Visibility**: Public (para compartilhar no site da Rocketseat)
   - **Initialize**: ❌ NÃO marque nenhuma opção (já temos os arquivos)

## 2. Conectar Repositório Local ao GitHub

Execute os seguintes comandos no terminal:

```bash
cd /home/leandro/Projetos/Rocketseat/Docker/CI-CD

# Adicionar remote origin (substitua USERNAME pelo seu usuário GitHub)
git remote add origin https://github.com/USERNAME/cicd-apprunner-demo.git

# Fazer push do código
git push -u origin main
```

## 3. Configurar Secrets do GitHub

Para o pipeline funcionar, configure os seguintes secrets no GitHub:

1. Acesse o repositório no GitHub
2. Vá em **Settings** → **Secrets and variables** → **Actions**
3. Clique em **New repository secret** e adicione:

### AWS_ACCESS_KEY_ID
- **Name**: `AWS_ACCESS_KEY_ID`
- **Secret**: Sua AWS Access Key ID

### AWS_SECRET_ACCESS_KEY
- **Name**: `AWS_SECRET_ACCESS_KEY`
- **Secret**: Sua AWS Secret Access Key

## 4. Configurar AWS

### Criar ECR Repository
```bash
aws ecr create-repository --repository-name cicd-apprunner-demo --region us-east-1
```

### Configurar Permissões IAM
O usuário AWS precisa das seguintes permissões:
- `AmazonEC2ContainerRegistryFullAccess`
- `AWSAppRunnerFullAccess`
- Ou criar uma policy customizada com as permissões mínimas necessárias

## 5. Testar o Pipeline

1. Faça uma pequena alteração no código
2. Commit e push:
   ```bash
   git add .
   git commit -m "test: trigger CI/CD pipeline"
   git push
   ```
3. Acesse **Actions** no GitHub para acompanhar o pipeline
4. Após o deploy, acesse a URL do AppRunner para ver a aplicação funcionando

## 6. Compartilhar no Site da Rocketseat

Após o projeto estar funcionando:

1. Acesse o [site da Rocketseat](https://app.rocketseat.com.br/)
2. Vá na seção de desafios
3. Encontre o desafio de CI/CD
4. Cole o link do seu repositório GitHub
5. Adicione uma descrição do projeto

## 🎯 Próximos Passos

- [ ] Criar repositório no GitHub
- [ ] Configurar secrets
- [ ] Testar pipeline
- [ ] Compartilhar no site da Rocketseat
- [ ] Documentar experiência no README

---

**Boa sorte com o desafio! 🚀**
