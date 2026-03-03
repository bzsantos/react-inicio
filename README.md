Siga estes passos no terminal do seu VS Code:

1. Criar o projeto
Abra o terminal (Ctrl + ') e digite o comando abaixo:

Bash
npm create vite@latest meu-projeto-react -- --template react
meu-projeto-react: É o nome da pasta que será criada (você pode mudar).

--template react: Já configura tudo para JavaScript com React.

2. Entrar na pasta e instalar as dependências
O comando acima cria a estrutura, mas não baixa os arquivos pesados da biblioteca ainda. Você precisa fazer isso manualmente:

Bash
cd meu-projeto-react
npm install
3. Rodar o projeto
Agora, para ver a mágica acontecer no navegador:

Bash
npm run dev
O terminal vai te dar um link (geralmente http://localhost:5173). Segure Ctrl e clique no link para abrir.

Onde colocar o código que te mandei?
Dentro do VS Code, você verá uma estrutura de pastas. O arquivo principal onde a diversão acontece é o src/App.jsx.

Abra o arquivo src/App.jsx.

Apague todo o conteúdo que veio por padrão.

Cole o exemplo do CartaoVisita que te mandei na mensagem anterior.

Salve o arquivo (Ctrl + S). O navegador vai atualizar sozinho!

Estrutura básica que você vai ver:
node_modules/: Onde ficam as bibliotecas (não mexa aqui).

public/: Arquivos estáticos como o favicon.

src/: Aqui é o seu lugar! É onde você cria seus componentes .jsx.

index.html: O ponto de entrada da sua página.

Dica: Se o VS Code perguntar se você confia nos autores da pasta, diga que sim.

Quer que eu te ajude a limpar o CSS padrão que o Vite cria? Ele vem com uns estilos centralizados que podem atrapalhar o visual do seu primeiro teste!
