# DIO | Resumos Git e GitHub
Repositório sobre aprendizados sobre Git e GitHub do curso de Versionamento de código da [DIO](https://www.dio.me/).

# Documentação 📄
- [Documentação Git](https://git.scm.com/doc)
- [Documentação Github](https://docs.github.com/)

# Aulas 🎓| Resumos
|-----|------|
Git e GitHub - Guia de Estudos Iniciais 🎓
📋 Índice

O que é Git e GitHub?
Configuração Inicial
Comandos Básicos do Git
Trabalhando com Repositórios
Branches e Merge
GitHub - Recursos Principais
SSH e Autenticação
Boas Práticas
Comandos de Emergência
Glossário


🤔 O que é Git e GitHub?
Git

Sistema de controle de versão distribuído
Criado por Linus Torvalds (criador do Linux)
Permite rastrear mudanças no código
Funciona offline
Cada desenvolvedor tem uma cópia completa do histórico

GitHub

Plataforma online que hospeda repositórios Git
Facilita colaboração entre desenvolvedores
Oferece ferramentas extras: Issues, Pull Requests, Actions
Owned by Microsoft (desde 2018)

Analogia Simples
Git = Sistema de salvamento do seu jogo
GitHub = Nuvem onde você guarda seus saves

⚙️ Configuração Inicial
1. Primeira configuração (obrigatória)
bashgit config --global user.name "Seu Nome"
git config --global user.email "seu-email@exemplo.com"
2. Configurações úteis
bash# Editor padrão
git config --global core.editor "code --wait"

# Branch padrão
git config --global init.defaultBranch main

# Visualizar configurações
git config --list
3. Verificar instalação
bashgit --version

📝 Comandos Básicos do Git
Inicializando um repositório
bash# Criar novo repositório
git init

# Clonar repositório existente
git clone https://github.com/usuario/repositorio.git
Ciclo básico de trabalho
bash# 1. Ver status dos arquivos
git status

# 2. Adicionar arquivos para staging
git add arquivo.txt          # Arquivo específico
git add .                    # Todos os arquivos
git add *.py                 # Arquivos por extensão

# 3. Fazer commit
git commit -m "Descrição da mudança"

# 4. Enviar para repositório remoto
git push origin main
Visualizando histórico
bash# Ver commits
git log
git log --oneline            # Versão resumida
git log --graph --oneline    # Com gráfico de branches

# Ver diferenças
git diff                     # Mudanças não commitadas
git diff --staged            # Mudanças no staging
git diff HEAD~1              # Comparar com commit anterior

🌐 Trabalhando com Repositórios
Repositório Local vs Remoto
Local (seu computador) ←→ Remote (GitHub)
Comandos para repositórios remotos
bash# Adicionar repositório remoto
git remote add origin https://github.com/usuario/repo.git

# Ver repositórios remotos
git remote -v

# Buscar mudanças do remoto (sem aplicar)
git fetch origin

# Buscar e aplicar mudanças
git pull origin main

# Enviar mudanças
git push origin main

# Primeiro push (configurar upstream)
git push -u origin main

🌳 Branches e Merge
Conceito de Branches
main    A---B---C---F---G
            |       |
feature     D---E---/
Comandos de Branch
bash# Listar branches
git branch                   # Locais
git branch -r               # Remotas
git branch -a               # Todas

# Criar nova branch
git branch nova-feature
git checkout nova-feature   # Mudar para a branch

# Criar e mudar em um comando
git checkout -b nova-feature

# Mudar de branch
git switch main             # Comando mais novo
git checkout main           # Comando tradicional

# Deletar branch
git branch -d feature-branch
Merge
bash# Fazer merge
git checkout main
git merge nova-feature

# Ver branches já merged
git branch --merged

🐙 GitHub - Recursos Principais
Pull Requests (PRs)

Fork do repositório ou criar branch
Fazer mudanças
Criar Pull Request
Code Review
Merge após aprovação

Issues

Sistema de tickets para bugs e features
Pode ser linkado a commits: closes #123

GitHub Actions

CI/CD integrado
Automatizar testes e deploys

GitHub Pages

Hospedar sites estáticos gratuitamente


🔐 SSH e Autenticação
Gerando chave SSH
bash# Gerar nova chave
ssh-keygen -t ed25519 -C "seu-email@exemplo.com"

# Iniciar ssh-agent
eval "$(ssh-agent -s)"

# Adicionar chave
ssh-add ~/.ssh/id_ed25519

# Copiar chave pública
cat ~/.ssh/id_ed25519.pub
Configurar no GitHub

Ir em Settings → SSH and GPG keys
New SSH key
Colar a chave pública
Testar: ssh -T git@github.com


✅ Boas Práticas
Commits
bash# ✅ Bom
git commit -m "Add user authentication feature"

# ❌ Ruim
git commit -m "fix stuff"
Mensagens de Commit Convencionais
feat: nova funcionalidade
fix: correção de bug
docs: documentação
style: formatação
refactor: refatoração
test: testes
chore: tarefas de manutenção
Estrutura de Branches
main/master     → Produção
develop         → Desenvolvimento
feature/xxx     → Novas funcionalidades
hotfix/xxx      → Correções urgentes
Arquivo .gitignore
bash# Python
*.pyc
__pycache__/
venv/

# Node.js
node_modules/
npm-debug.log

# IDEs
.vscode/
.idea/

# OS
.DS_Store
Thumbs.db

🚨 Comandos de Emergência
Desfazer mudanças
bash# Desfazer mudanças não commitadas
git checkout -- arquivo.txt

# Remover arquivo do staging
git reset HEAD arquivo.txt

# Desfazer último commit (mantém mudanças)
git reset --soft HEAD~1

# Desfazer último commit (remove mudanças)
git reset --hard HEAD~1

# Reverter commit específico
git revert <commit-hash>
Casos extremos
bash# Voltar para estado específico
git checkout <commit-hash>

# Forçar push (CUIDADO!)
git push --force-with-lease origin main

# Limpar tudo e começar do zero
git clean -fd
git reset --hard HEAD

📚 Glossário
Termo Significado 
Repository - Pasta que contém seu projeto e histórico 
GitClone - Copiar repositório remoto para local
Fork - Criar cópia própria de repositório de terceiros
Commit - Snapshot das mudanças no código
Stage/Staging - Área temporária antes do commit
Branch - Linha paralela de desenvolvimento
Merge Juntar 
branchesPull Request - Proposta de mudança no GitHub
Remote - Repositório em servidor (GitHub, GitLab, etc.)
Origin - Nome padrão do repositório remoto
HEAD - Ponteiro para o commit atual
Hash - Identificador único do commit

🎯 Fluxo de Trabalho Típico
bash# 1. Clonar projeto
git clone https://github.com/usuario/projeto.git
cd projeto

# 2. Criar branch para nova feature
git checkout -b minha-feature

# 3. Fazer mudanças
# ... editar arquivos ...

# 4. Adicionar e commitar
git add .
git commit -m "feat: adiciona nova funcionalidade"

# 5. Enviar branch
git push origin minha-feature

# 6. Criar Pull Request no GitHub
# 7. Após aprovação, fazer merge
# 8. Limpar branch local
git checkout main
git branch -d minha-feature


✨ Próximos Passos

Praticar comandos básicos em repositório de teste
Criar seu primeiro repositório no GitHub
Aprender sobre .gitignore para seu tipo de projeto
Explorar GitHub Actions para automação
Estudar Git Flow para projetos maiores