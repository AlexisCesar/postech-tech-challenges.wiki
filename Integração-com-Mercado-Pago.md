Abaixo estão detalhados os requisitos para que a integração com o Mercado Pago para pagamentos via QR Code funcione:

## Configurando a integração no Mercado Pago
- Criar conta no Mercado Pago;
- Criar uma aplicação para integração pelo portal [Mercado Pago Developers](https://www.mercadopago.com.br/developers), no modelo QR Code Dinâmico (documentação em [https://www.mercadopago.com.br/developers/pt/docs/qr-code/integration-configuration/qr-dynamic/integration]();
- Criar contas de teste (comprador e vendedor) dentro da aplicação criada no Mercado Pago Developers;

- Entrar no Mercado Pago Developers utilizando a conta de teste de vendedor e a partir dela criar uma nova aplicação de integração no modelo QR Code Dinâmico (ℹ neste momento você não deve mais estar logado na sua conta principal do Mercado Pago, e sim na de teste);
- Criar uma [loja e um ponto de venda (POS)](https://www.mercadopago.com.br/developers/pt/docs/qr-code/stores-pos/stores-and-pos) através dos endpoints disponibilizados pelo Mercado Pago (utilizar a Access Key de testes nas credenciais da integração);
- Anotar o external_pos_id (usaremos isso no nosso sistema);
- Anotar a Access Key de produção (mesmo para testes) da integração criada na conta de teste de vendedor;
- Anotar o USER_ID que pode ser encontrado na página inicial da integração no Mercado Pago Developers;
- Atualizar o mercado-pago-config-map.yaml (se estiver rodando pelo Kubernetes) ou o docker-compose.yaml (se estiver rodando pelo Docker) para que as seguintes variáveis de ambiente reflitam os dados da sua integração:
  - USERID
  - ACCESS_KEY
  - POS_ID

## Configurando o Webhook para notificação de pagamento
Para que a confirmação de pagamento funcione localmente e o status do Pedido seja atualizado após pago, é necessário gerar uma URL exposta para a internet localmente (para isso utilizamos o Ngrok), seguindo os próximos passos:

- Ter o [Ngrok](https://ngrok.com/) instalado;
- Expor a URL local da API, por exemplo:
```bash
ngrok http http://localhost:30200
```
- Copiar a URL de forward gerada pelo Ngrok;
- Atualizar o mercado-pago-config-map.yaml (se estiver rodando pelo Kubernetes) ou o docker-compose.yaml (se estiver rodando pelo Docker) para que a seguinte variável de ambiente seja a URL gerada:
  - NOTIFICATION_URL
- Redeployar o sistema (comando upgrade do helm ou docker compose up).

Após isso é possível receber os dados do QR Code após criar um pedido na API e gerar um QR Code com essa informação (com o [QRCode Monkey](https://www.qrcode-monkey.com/pt/#text) por exemplo) e em seguida pagar este QR Code através do aplicativo móvel do Mercado Pago utilizando a conta de teste de comprador.