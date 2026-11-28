# Mybudget — versão mobile aprimorada (PWA)

Aplicativo web responsivo para autônomos e pequenos empreendedores, com armazenamento local no dispositivo.

## Recursos
- Orçamentos, clientes e catálogo de serviços.
- Formulários em painel inferior (mobile) com rolagem e área de salvar acessível, acima da navegação do celular.
- Finanças: registrar receitas, despesas e aportes/investimentos; selecionar mês; resumo de saldo; gráficos de receitas x despesas e despesas por categoria; listagem e remoção de lançamentos.
- Exportar/importar backup JSON.
- PWA instalável e cache básico offline.

## Instalação para teste
1. Publique os arquivos desta pasta em um site HTTPS, por exemplo GitHub Pages.
2. Android: abra a URL no Chrome; menu ⋮ > Instalar aplicativo ou Adicionar à tela inicial.
3. iPhone: abra no Safari; Compartilhar > Adicionar à Tela de Início.

## APK Android
Este pacote é uma PWA, não um APK compilado. Após publicar em HTTPS, use https://www.pwabuilder.com/ para empacotar e gerar um APK/AAB para teste, conforme opções disponíveis.

## Dados e limitações
Os dados ficam no `localStorage` do navegador/dispositivo. Não existe login, servidor, sincronização entre aparelhos nem garantia de segurança para dados sensíveis. Os gráficos financeiros são relatórios de lançamentos inseridos pelo usuário, não integração bancária nem aconselhamento de investimento.
