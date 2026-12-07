# PALFINGER Gantt - Marketing LATAM

## Publicar
1. Extraia os arquivos do ZIP.
2. Crie um repositorio no GitHub e envie `index.html` e `README.md` na raiz.
3. No Vercel: Add New > Project > Import Git Repository > Deploy.
4. Framework Preset: Other. Nao e necessario comando de build.

## Dados e exportacao
O app salva projetos e tarefas no localStorage do navegador. Isso NAO sincroniza entre pessoas ou dispositivos.
Use Backup JSON regularmente para restaurar os dados. Exportar CSV gera uma planilha de tarefas para Excel.
A publicacao no Vercel hospeda apenas o aplicativo, nao os dados.

## Proxima etapa recomendada
Para edicao colaborativa: banco de dados (por exemplo Supabase/Postgres), login, permissoes e backups automaticos.
Nao armazene credenciais secretas no codigo do navegador.
