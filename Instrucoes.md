# Visualiar mdo Market
Ctrl + Shift + v

# Clonar repositorio
1. Crie um projeto novo
-- ou
-- Abra o projeto a ser atualizado
npm.cmd create vite@latest minha-escola -- --template react

>- Enter

>- Enter

2. Entre na pasta src do projeto
cd minha-escola/src

3. Excluir o conteudo da pasta src 
Remove-Item .\* -Recurse -Force

4. clone
git clone https://github.com/jonasprodrigues/senai-src-aula9-professor.git .

5. Voltar a pasta inicial do projeto 
cd..

6. Instalar a biblioteca solicitada na aula 4
npm.cmd install react-router-dom

7. Instalar a biblioteca Supabase
npm.cmd install @supabase/supabase-js

8. Criar arquivo env com credenciais da sua conta supabase
@"
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
"@ | Set-Content .env

9. Rodar o projeto
npm.cmd run dev
 
# Carregar projeto no GIT e subir para repositorio novo

1. Inicializar o Git na Pasta src
cd src
git remote set-url origin https://github.com/jonasprodrigues/senai-src-aula9-professor.git
git init
 
2. Adicionar os arquivos
git add .

3. Criar o primeiro commit
git commit -m "Minha Escola - aula 9 "

4. Criar um novo repositório no GitHub
https://github.com/jonasprodrigues/senai-src-aula9-professor.git

5. Conectar ao novo repositório
git branch -M main
git remote add origin https://github.com/jonasprodrigues/senai-src-aula9-professor.git

6. Enviar o projeto
git push -u origin main

# Criar novo commit e subir para o github

1. Adicionar os arquivos
git add .

2. Criar o primeiro commit
git commit -m "Minha Escola - aula 6 "

3. Enviar o projeto
git push -u origin main