1. Fazer login em https://basedosdados.org/ ou https://staging.basedosdados.org/ 
2. Clicar em Dados e no botão azul ‘Criar Conjunto’ acima da lista de conjuntos
3. Se o botão azul ‘Criar Conjunto’ não estiver aparecendo entrar em contato com admins do ckan para pedir permissão de adm
4. Preencher os campos ‘Nome’, ‘Título’ e ‘Descrição’ conforme nosso [manual de estilo](https://basedosdados.github.io/mais/style_data/)
5. Para preencher ‘Owner Org’ é necessário inserir o código de id da organização. Siga esse passo a passo para descobrir esse código:
6. Digite: https://basedosdados.org/api/3/action/organization_show?id={nome organização}
7. Caso ao abrir a página apareça um texto preto e branco sem espaçamento ou parágrafos significa que você precisa instalar um leitor de json no seu navegador. Faça isso e depois continue. 
8. Copie a sequência de números, letras e traços do campo ‘id’	
9. Cole esse número no campo Owner Org
10. Caso a organização seja nova crie uma nova organização nesse [link](https://basedosdados.org/organization/new)
11. Após preencher esses campos clique em ‘Submit’