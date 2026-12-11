# Minha evolução

PWA pessoal para registrar as medições da balança Omron HBF-514C (sem Bluetooth) e acompanhar a evolução.

## O que tem no MVP
- Pesagem: peso, % gordura, % músculo esquelético, gordura visceral, metabolismo basal, idade corporal, IMC (calculado pela altura se ficar vazio)
- Calculados: massa gorda (kg), massa magra (kg), músculo (kg)
- Medidas com fita: cintura, abdômen, quadril, peito, braço, coxa, panturrilha e relação cintura/quadril
- Painel com variações (vs. anterior e vs. início), progresso da meta e gráficos por período
- Histórico com editar, excluir e desfazer
- Backup/restauração em JSON e exportação CSV (separador `;`, abre direto no Excel em português)
- Funciona offline e pode ser instalado na tela inicial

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
