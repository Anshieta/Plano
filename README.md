# Livre — versão inicial

## O que já funciona
- Painel com saldo, valor pago, saldo restante e progresso.
- Registro de pagamentos com histórico.
- Orçamento mensal básico.
- Simulador inicial de antecipação do FGTS.
- Salvamento local no navegador e exportação de backup JSON.
- Estrutura PWA para instalação no Android.

## Como testar
Abra `index.html` em um navegador. Para instalar como PWA, publique os arquivos em um endereço HTTPS (por exemplo, hospedagem estática) e abra o endereço no Chrome do Android; use o menu do navegador e escolha instalar/adicionar à tela inicial.

## Limitações importantes
- Os dados ficam somente no aparelho/navegador e não sincronizam entre dispositivos.
- Não há conexão com bancos, credores ou sistemas do FGTS.
- O simulador é uma triagem simplificada, não calcula CET automaticamente nem substitui uma proposta formal.
- O prazo estimado ignora juros e encargos futuros.
- Faça backup usando o botão Exportar.

Próximas melhorias recomendadas: importar backup, editar/excluir pagamentos, múltiplas dívidas, amortização com juros/CET, gráficos mensais, PIN/biometria via recursos nativos e sincronização segura.
