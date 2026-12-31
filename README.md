# Minha evolução

PWA pessoal para registrar as medições da balança Omron HBF-514C (sem Bluetooth) e acompanhar a evolução.

## O que tem no MVP
- Pesagem: peso, % gordura, % músculo esquelético, gordura visceral, metabolismo basal, idade corporal, IMC (calculado pela altura se ficar vazio)
- Calculados: massa gorda (kg), massa magra (kg), músculo (kg)
- Medidas com fita: cintura, abdômen, quadril, peito, braço, coxa, panturrilha e relação cintura/quadril
- Painel com variações (vs. anterior e vs. início), progresso da meta e gráficos por período
- Histórico com editar, excluir e desfazer
- Vários perfis (pessoas), cada um com histórico, metas e análises próprios
- Primeiro acesso guiado, previsão da meta e marcos de progresso
- Menores de 18 anos: só registro e gráficos, sem metas nem classificação
- Backup/restauração em JSON e exportação CSV (separador `;`, abre direto no Excel em português)
- Funciona offline e pode ser instalado na tela inicial
- Sincronização automática com o Google Drive (Perfil > Conectar Google Drive), no arquivo `Minha evolução - dados.json`

Os dados ficam só no aparelho (IndexedDB). Faça backup de vez em quando.

## Publicar no GitHub Pages
1. Crie um repositório público, por exemplo `minha-evolucao`.
2. Envie todos os arquivos desta pasta para a raiz do repositório (Add file > Upload files).
3. Vá em Settings > Pages > Build and deployment, escolha "Deploy from a branch", branch `main`, pasta `/ (root)`, e salve.
4. Em 1 ou 2 minutos o app fica em `https://SEU-USUARIO.github.io/minha-evolucao/`.
5. Abra esse endereço no Chrome do Android > menu ⋮ > "Instalar app" (ou o botão "Instalar app" no topo do próprio app).

## Atualizar o app
Depois de mudar qualquer arquivo, aumente a versão em `sw.js` (`minha-evolucao-v1` → `v2`) para os aparelhos baixarem a versão nova.

## Arquivos
- `index.html` — o app inteiro (HTML, CSS e JavaScript, sem build)
- `manifest.json` — nome, cores e ícones para instalação
- `sw.js` — service worker para funcionar offline
- `icon-*.png` — ícones

## Google Drive
- Projeto no Google Cloud: `minha-evolucao-517413`, API do Drive ativada, escopo `drive.file` (o app só enxerga o arquivo que ele cria).
- O ID do cliente OAuth fica em `GOOGLE_CLIENT_ID`, no início do script do `index.html`. Ele é público por natureza; a chave secreta não é usada nem deve ir para o repositório.
- O app está em modo "Testando": só os e-mails cadastrados em Google Auth Platform > Público-alvo > Usuários de teste conseguem conectar.
- A sincronização junta os registros dos dois lados pela data da última alteração de cada um, inclusive exclusões.
- A pessoa principal fica na raiz do JSON; as demais, em `outros`. Todos os perfis vão para o mesmo arquivo, no Drive de quem conectou.
