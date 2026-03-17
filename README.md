# Farmácia Marlúa Paradox - Sistema de Faturação

Sistema de faturação e gestão de estoque para farmácias, com acesso em tempo real para gerente e vendas por vendedores. Compatível com iPhone, Android, tablet e computador.

## Usuários do Sistema

| Nome       | Cargo     | Código de Acesso |
|------------|-----------|------------------|
| Caleb Pedro| Gerente   | 790031           |
| Domingas   | Vendedor  | 123456           |
| Manuela    | Vendedor  | 654321           |

## Funcionalidades Principais

- **Acesso seguro via código:** Cada usuário (gerente, vendedor) entra com nome e código único.
- **Gestão de Vendas:** Vendedores registram vendas; gerente acompanha em tempo real.
- **Gestão de Estoque:**  
  - Produtos disponíveis: **verde**  
  - Produtos em falta: **vermelho**  
  - Produtos caducados: **• vermelho**
- **Impressão remota de fatura:** Gerente pode gerar e imprimir faturas de qualquer lugar.
- **Relatório diário:** Vendedor pode gerar relatório das vendas do dia.
- **Impressão de produto vendido:** Vendedor pode imprimir detalhes do produto vendido.
- **Mensagens ao administrador:** Vendedor pode enviar mensagem ao administrador para cadastrar produtos ou informar vendas/impressões feitas por engano.
- **Controle de permissões:** Vendedor não pode visualizar o estoque real.
- **Administração de vendas anuladas:**  
  - Administrador pode cancelar vendas impressas erroneamente.  
  - Ao cancelar, os produtos são reintegrados ao estoque e o valor da venda é restaurado.

## Telas do Sistema

### Login
- Nome
- Código de acesso
- [Entrar]

### Gerente/Admin
- Ver vendas em tempo real
- Ver estoque completo (status por cor)
- Cancelar vendas e restaurar estoque
- Imprimir faturas remotamente

### Vendedor
- Registrar vendas
- Imprimir detalhes de produto vendido
- Gerar relatório diário
- Enviar mensagem ao administrador
- Não visualiza estoque real

## Exemplos de Fluxo

### Cancelamento de Venda

```python
if user.role == "administrador":
    cancelar_venda(venda_id)
    reintegrar_produto_estoque(produto_id)
    restaurar_valor_total()
```

---

## Plataforma Compatível

- iPhone
- Android
- Tablet
- Computador

## Tecnologias sugeridas

- Front-end: React, React Native ou Flutter
- Back-end: Node.js/Express ou Python (Flask/Django)
- Banco de dados: MongoDB, Firebase, PostgreSQL

## Licença

MIT